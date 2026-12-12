# Voice Agent Architecture Record

Team cập nhật tài liệu này cùng source. Ghi quyết định kiểm chứng được (số liệu, file, lệnh),
không ghi API key. `voice-agent submission-check` fail nếu còn chữ `TODO`.

> 👀 Xem bài mẫu đã điền đầy đủ, có sơ đồ và biểu đồ: [`ARCHITECTURE.example.md`](docs/examples/ARCHITECTURE.example.md)

## 1. System overview

Mô tả luồng từ âm thanh người dùng đến âm thanh trả lời, gồm transport, VAD, STT, LLM, tool,
TTS và nơi ghi transcript. Sửa sơ đồ nếu bạn thay đổi pipeline.

```text
Mic ─► WebRTC ─► VAD ─► STT ─► LLM ◄──► search_knowledge
                                │
Loa ◄── WebRTC ◄──────── TTS ◄──┘
```

**Domain:** thủ tục làm căn cước và hộ chiếu phổ thông trong nước. **Người dùng:** người dân cần hỏi nhanh bằng
giọng nói trước khi đi làm giấy tờ.

**Phạm vi:** nơi làm, giấy tờ, các bước, thời hạn giải quyết, lệ phí, mốc tuổi đổi thẻ, làm lại khi mất, trẻ em
dưới 14 tuổi. Mọi chủ đề khác (kết hôn, bằng lái, visa, sổ đỏ…) phải từ chối.

Một lượt hỏi: trình duyệt gửi âm thanh qua WebRTC; Silero VAD phát hiện im lặng và smart-turn quyết định người
dùng đã nói xong; STT chuyển thành chữ; LLM gọi `search_knowledge` để tìm trong `knowledge/faq.md` rồi trả lời;
TTS đọc từng câu. Nội dung hai bên được ghi vào `logs/transcript-<session>.jsonl`.

## 2. Thành phần và cấu hình chốt

| Thành phần | Provider / model | Tham số chính | Lý do chọn |
| --- | --- | --- | --- |
| STT | OpenAI `gpt-4o-transcribe` | `AGENT_LANGUAGE=vi`, `STT_PROMPT` chứa từ vựng của domain | Nghe đúng hơn bản mini khi đo ở mục 4 |
| LLM | OpenAI `gpt-4.1-mini` | `temperature=0.3`, `max_tokens=300` | Đúng 5/5 ở mục 4, `gpt-4o-mini` từ chối nhầm một câu. Thỉnh thoảng vẫn bỏ qua tool (xem `docs/EVALUATION.md` mục 5) |
| TTS | OpenAI `gpt-realtime-2.1-mini` | `voice=marin`, `speed=1.0` | Mặc định của lab, chưa so sánh giọng khác |
| VAD / turn-taking | Silero VAD + smart-turn của Pipecat | `VAD_STOP_SECS=0.2`, `VAD_CONFIDENCE=0.7`, `ALLOW_INTERRUPTIONS=true` | Tăng lên 0.6 chỉ làm chậm thêm |
| Knowledge base | `knowledge/faq.md`, 20 mục, nguồn ghi ở đầu file | `KB_TOP_K=3`, `KB_MIN_SCORE=0.2` | Ngưỡng 0.3 tăng eval nhưng không tăng trên bộ kiểm chứng riêng |

`.env` không được commit, nên ghi lại các giá trị đã đổi so với `.env.example`:

```text
AGENT_NAME=Trợ lý Giấy tờ
AGENT_GREETING=Xin chào, mình là trợ lý hướng dẫn làm căn cước và hộ chiếu. Bạn cần hỏi về thủ tục nào?
AGENT_PERSONA=Bạn thân thiện, kiên nhẫn, nói ngắn gọn, dễ hiểu như cán bộ hướng dẫn ở quầy một cửa.
STT_PROMPT=Người dùng hỏi bằng tiếng Việt về thủ tục làm thẻ căn cước, căn cước công dân gắn chíp, hộ chiếu, passport, VNeID, hồ sơ, lệ phí.
```

## 3. Grounding và an toàn

- **Khi nào gọi tool:** mọi câu hỏi kiến thức, kể cả câu nối tiếp. Chào hỏi, cảm ơn thì không cần.
- **`found=false`:** nói chưa có thông tin trong tài liệu rồi gợi ý chủ đề khác.
- **`found=true` nhưng lạc đề:** tìm kiếm theo từ khoá có thể khớp nhầm, nên prompt yêu cầu từ chối khi không
  mục nào trả lời trực tiếp, không đoán con số, thời gian, địa điểm hay mức phạt, và không lấy quy định của thủ
  tục này trả lời cho thủ tục khác.
- **Giới hạn:** các quy tắc trên nằm trong prompt nên chỉ giảm chứ không loại trừ được việc LLM bịa. Kết quả
  đo và lỗi đã gặp ở `docs/EVALUATION.md`.
- **Log:** chỉ ghi nội dung hội thoại, không ghi âm thanh và API key. Thư mục `logs/` không được commit.

## 4. Thí nghiệm tuning

Đo latency = từ lúc ngừng nói đến lúc nghe tiếng đầu tiên của bot (bấm giờ hoặc đọc TTFB
trong log). Mỗi cấu hình hỏi cùng ≥ 5 câu.

| # | Thay đổi so với baseline | Latency TB (s) | Số lần bị cắt lời | Đúng / tổng | Nhận xét |
| --- | --- | ---: | ---: | ---: | --- |
| 0 | Baseline (`.env.example`) | 4.43 | 0 | 5/5 | STT nghe đúng cả 5 câu; câu có quãng ngừng được ghép thành một lượt |
| 1 | `STT_MODEL=gpt-4o-mini-transcribe` | 5.16 | 1 | 4/5 | STT nghe sai 2 câu ("thế căn cước", "mộ chiều"); một câu bot bịa thời gian làm thẻ |
| 2 | `VAD_STOP_SECS=0.6` | 5.06 | 1 | 5/5 | Chậm hơn khoảng 0.6 s, vẫn bị cắt ở câu có quãng ngừng |
| 3 | `LLM_MODEL=gpt-4o-mini` | 4.38 | 1 | 4/5 | Không gọi tool ở câu lệ phí nên từ chối nhầm; bỏ câu đó thì latency TB là 4.78 s |

**Cách đo.** Ngày 2026-12-12, mỗi cấu hình một phiên, hỏi bằng giọng nói cùng 5 câu: làm thẻ căn cước mất bao
lâu; mất hộ chiếu trình báo ở đâu; hộ chiếu của tôi… (ngừng khoảng 1 s) …dùng được mấy năm; lệ phí làm hộ
chiếu; đăng ký kết hôn cần giấy tờ gì (ngoài phạm vi). Latency tính từ log server: từ lúc ngừng nói (VAD báo
dừng trừ `VAD_STOP_SECS`) đến `Bot started speaking`, chưa gồm mạng và trình duyệt. "Bị cắt lời" là số câu
bị tách thành hai lượt khi người nói ngừng giữa câu.

**Thời gian của một lượt** (baseline, câu lệ phí hộ chiếu, tổng 3.95 s): chờ hết lượt và STT 1.28 s, LLM gọi
tool 0.84 s, LLM ra token đầu 0.64 s, chờ LLM viết xong câu đầu tiên 0.61 s, TTS ra tiếng 0.58 s.

**Kết luận: giữ cấu hình 0.**

- STT mini không nhanh hơn trong lần đo này mà nghe sai nhiều hơn, nên giữ `gpt-4o-transcribe`.
- Tăng `VAD_STOP_SECS` làm mọi lượt chậm đi nhưng không ngăn được cắt lời, vì smart-turn mới là bên quyết định
  người dùng đã nói xong chưa.
- `gpt-4o-mini` nhanh tương đương nhưng có lần bỏ qua tool, không chấp nhận được với agent phải bám tài liệu.
- Hạn chế: mỗi cấu hình chỉ có 5 câu và một câu có quãng ngừng, nên chênh lệch vài phần mười giây và số lần
  cắt lời có thể do ngẫu nhiên. Cấu hình 3 dùng cùng VAD với baseline mà vẫn bị cắt 1 lần.

**Sửa lỗi grounding phát hiện khi tuning.** Ở cấu hình 1, LLM tìm "căn cước công dân" và nhận về mục lạc đề
với `found=true`, rồi tự đoán. Thử bằng chữ 11 câu khó, mỗi câu 3 lần, với LLM và tool thật:

| | Câu trả lời bịa | Từ chối nhầm |
| --- | ---: | ---: |
| Trước khi sửa | 8/33 | 2/33 |
| Sau khi sửa | 0/33 | 0/33 |

Đã sửa: system prompt bắt từ chối khi không mục nào trả lời trực tiếp (`prompts.py`), mô tả tool yêu cầu giữ
nguyên từ khoá người dùng (`tools.py`), thêm từ khoá vào 4 heading (`knowledge/faq.md`). Số liệu ở bảng tuning
được đo trước khi sửa.

## 5. Failure policy

| Tình huống | Hành vi mong muốn | Đã kiểm tra? |
| --- | --- | --- |
| Câu hỏi ngoài tài liệu | Từ chối lịch sự, gợi ý chủ đề khác | Có: 5/6 câu ngoài phạm vi bị từ chối, câu còn lại STT nghe sai nên bot hỏi lại |
| STT nghe sai / câu mơ hồ | Hỏi lại một câu ngắn | Có: câu 18, 25 và câu "Cái đó thì sao?" trong `docs/EVALUATION.md`, bot hỏi lại thay vì đoán |
| Người dùng ngắt lời | Dừng phát ngay, nghe và trả lời câu mới | Có: phiên `481bd1f2`, bot dừng phát ngay khi phát hiện tiếng nói và trả lời đúng câu chen |
| Provider lỗi 401/429/timeout | `voice-agent check --online` báo lỗi rõ ràng trước khi chạy | Một phần: đã thử key sai, báo "key bị từ chối (HTTP 401)". Chưa thử lỗi xảy ra giữa cuộc gọi |
| Người dùng im lặng lâu | Giữ kết nối và chờ, không tự nói | Có: im lặng khoảng 53 giây, bot không tự nói. Code chưa có lời nhắc hay tự kết thúc |

## 6. Reproducibility

- **Phần mềm:** Windows 11, Python 3.13.13, `pipecat-ai` 1.18.0, model như mục 2.
- **Chạy:** `python -m pip install -e ".[dev]"`, tạo `.env` từ `.env.example`, điền key và các giá trị ở mục 2, rồi
  `voice-agent check --online` và `voice-agent run`.
- **Kiểm tra offline:** `ruff check .`, `pytest -q`, `voice-agent eval`.
- **Đo latency:** server và trình duyệt chạy trên cùng một máy, gọi API OpenAI qua Internet. Kết quả phụ thuộc
  mạng tại thời điểm đo nên lần đo lại có thể khác.
