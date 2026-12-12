# CP1 — Ghi chú chạy baseline

- Phiên `828ade98`, ngày 2026-12-12, cấu hình mặc định của `.env.example`, knowledge base mẫu 10 mục.
- Python 3.13.13, `pipecat-ai` 1.18.0, Windows 11.
- Nguồn số liệu: `logs/transcript-828ade98.jsonl` và log server (cả hai không commit).

## Kết quả từng lượt

Latency = từ lúc ngừng nói (VAD báo dừng trừ `VAD_STOP_SECS`) đến lúc server bắt đầu phát tiếng bot.
Chưa gồm độ trễ mạng và trình duyệt.

| # | STT nghe được | Bot trả lời | Latency (s) |
| --- | --- | --- | ---: |
| 1 | Voi ấy là gì? | Chưa có thông tin | 7.19 |
| 2 | Voi ơi giời là gì? | Lạc sang cách giảm độ trễ, bị ngắt lời | 6.70 |
| 3 | Bonaish preisin | Hỏi lại cho rõ | 3.55 |
| 4 | Làm sao để giảm độ trễ? | Đúng tài liệu | 4.27 |
| 5 | VID dùng để làm gì? | Chưa có thông tin | 5.08 |
| 6 | Vie i ri Dùng để làm gì? | Hỏi lại cho rõ | 3.00 |
| 7 | Giá vàng hôm nay bao nhiêu? | Từ chối đúng | 3.24 |

Trung bình 4.72 s, trung vị 4.27 s (7 lượt nói).

Ba câu "Voice agent là gì", "VAD dùng để làm gì", "Pipecat là gì" được **gõ chữ** và đều trả lời đúng.
Câu về Pipecat chưa được thử bằng giọng nói.

| Thành phần | Thời gian trung bình (s) |
| --- | ---: |
| STT (thời gian xử lý) | 1.57 |
| LLM (TTFB lần gọi đầu) | 0.84 |
| TTS (TTFB) | 0.72 |

Câu kiến thức gọi LLM hai lần (chọn tool, rồi trả lời) nên tổng latency lớn hơn tổng ba dòng trên.

## Vấn đề quan sát được

1. **STT nghe sai thuật ngữ tiếng Anh và từ viết tắt:** "Voice agent" thành "Voi ấy", "VAD" thành "VID".
   Đây là nguyên nhân chính làm hỏng câu trả lời; cùng câu đó gõ chữ thì đúng.
2. **Latency cao:** trung bình 4.72 s, xa mốc khoảng 1 s của hội thoại tự nhiên.
3. **Chờ im lặng 3 s ở lượt 2:** bộ phát hiện hết lượt (smart turn) cho rằng câu chưa xong nên đợi đủ 3 s.
   Giảm `VAD_STOP_SECS` không xử lý được trường hợp này.
4. **Retrieval khớp nhầm do bỏ dấu:** "giời" thành `gioi`, trùng với "giới" trong "giới hạn", được 0.6 điểm
   và vượt ngưỡng `KB_MIN_SCORE=0.2`, nên bot trả lời lạc đề.
5. **Transcript thiếu và lặp:** câu gõ chữ của người dùng không được ghi; câu chào bị ghi hai lần.

## Hoạt động đúng

- Ngắt lời: người dùng nói chen ở lượt 3, bot dừng phát ngay.
- Câu ngoài phạm vi (giá vàng) bị từ chối, không bịa.
- Lượt 6 có ngập ngừng giữa câu nhưng hai đoạn được ghép lại, không bị cắt lời.
