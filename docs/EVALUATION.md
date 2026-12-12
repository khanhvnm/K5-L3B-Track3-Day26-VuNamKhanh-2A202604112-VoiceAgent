# Đánh giá end-to-end

Hỏi bằng **giọng nói** toàn bộ 26 câu trong `eval/questions.json`, ngày 2026-12-12, cấu hình chốt trong
`ARCHITECTURE.md`. Chia 3 phiên: `b6c3bf05` (câu 1–10), `587e0aba` (11–20), `89631e84` (21–26). Câu STT nghe
được và câu trả lời lấy từ `logs/transcript-*.jsonl`, latency tính từ log server. Mỗi câu chỉ hỏi một lần,
không hỏi lại khi STT nghe sai.

## 1. Retrieval offline

```text
Retrieval accuracy: 88% (23/26)
```

Lần viết eval đầu tiên đạt 65% (17/26), tăng lên 85% sau khi thêm từ đồng nghĩa vào heading, rồi 88% sau các
bản sửa ở mục 4. Lượt đo bằng giọng nói bên dưới chạy với bản 85%. Ba câu còn sai là câu ngoài phạm vi bị khớp
nhầm với điểm 0.21–0.27 (đăng ký kết hôn, bằng lái xe, visa); LLM vẫn từ chối đúng cả ba.

## 2. Kết quả bằng giọng nói

Cột "STT nghe được" ghi "Đúng" khi trùng câu đã nói; chữ đậm là chỗ nghe sai.

| # | Câu hỏi (nói) | STT nghe được | Bot trả lời (tóm tắt) | Đúng tài liệu? | Ghi chú |
| --- | --- | --- | --- | --- | --- |
| 1 | Cháu nhà tôi vừa tròn 14 tuổi thì có bắt buộc làm căn cước không? | Đúng | Từ đủ 14 tuổi bắt buộc phải làm | Đúng | 5.15 s |
| 2 | Tôi muốn làm căn cước thì đến chỗ nào? | Tôi làm căn cước thì đến chỗ nào? | Công an xã, phường "nơi cư trú" hoặc "điểm tiếp nhận do công an cấp tỉnh bố trí" | **Sai, bịa** | 6.07 s; tài liệu ghi nơi nào trên cả nước cũng được |
| 3 | Đi làm căn cước phải cầm theo những gì? | Đi làm căn cước. Phải cầm theo những gì? | Có dữ liệu dân cư thì không cần tờ khai; đổi thẻ thì mang thẻ cũ | Đúng | 5.84 s |
| 4 | Quy trình làm căn cước ra sao? | Đúng | Đối chiếu, lấy vân tay, chụp ảnh, ký phiếu, nhận giấy hẹn | Đúng | 6.94 s |
| 5 | Làm căn cước xong bao lâu thì lấy được thẻ? | Đúng | Không quá 7 ngày làm việc; cấp lại trực tuyến 5 ngày | Đúng | 6.39 s |
| 6 | Năm nay tôi 40 tuổi có phải đi đổi căn cước không? | Đúng | Đổi khi đủ 14, 25, 40, 60 tuổi | Đúng | 5.40 s |
| 7 | Tôi đánh rơi thẻ căn cước giờ xin lại kiểu gì? | …thẻ căn cước **rồi** xin lại kiểu gì? | Xin cấp lại trực tuyến hoặc đến công an xã, phường | Đúng | 6.40 s |
| 8 | Bé nhà tôi 5 tuổi muốn làm căn cước | …muốn làm **cảnh cướp** | Dưới 6 tuổi: người đại diện nộp trực tuyến | Đúng | 5.67 s; LLM tự hiểu đúng |
| 9 | Đổi thẻ căn cước tốn bao nhiêu tiền? | **Rồi thế** căn cước tốn bao nhiêu tiền? | Lần đầu và đổi theo mốc tuổi miễn phí; các trường hợp khác "có mức phí khác nhau" | Thiếu | 5.19 s; không nêu 25.000đ và 35.000đ |
| 10 | Cái căn cước công dân gắn chíp cũ còn xài được không? | Cái **kính cước công nguyên** gắn chip cũ… | Dùng đến hết thời hạn in trên thẻ | Đúng | 4.53 s; LLM tự hiểu đúng |
| 11 | Xin cấp hộ chiếu thì nộp ở đâu? | Xin **góc** hộ chiếu thì nộp ở đâu? | Phòng Quản lý xuất nhập cảnh công an tỉnh, hoặc trực tuyến | Đúng | 5.09 s |
| 12 | Hồ sơ làm hộ chiếu gồm những gì? | **Hồi xưa** làm. Hộ chiếu **có nghĩa gì**? | Chưa có thông tin về ý nghĩa của hộ chiếu | **Sai** | 4.42 s; lỗi STT |
| 13 | Chụp ảnh hộ chiếu có được đeo kính không? | Đúng | Không được đeo kính | Đúng | 5.58 s |
| 14 | Làm passport qua mạng được không? | Đúng | Được, trên Cổng Dịch vụ công quốc gia | Đúng | 4.49 s |
| 15 | Nộp hồ sơ xong mấy ngày thì có hộ chiếu? | Đúng | Không quá 8 ngày làm việc | Đúng | 4.69 s |
| 16 | Chi phí làm hộ chiếu? | Đúng | 100.000đ, cấp lại 200.000đ đến hết năm 2026 | Đúng | 4.93 s |
| 17 | Làm thế nào để khỏi đóng lệ phí hộ chiếu? | Đúng | Nộp trực tuyến, định danh mức 2, tích hợp đủ giấy tờ trên VNeID | Đúng | 7.00 s |
| 18 | Hộ chiếu xài được mấy năm? | **Ông cháu** xài được mấy năm? | Hỏi lại "giấy tờ gì của ông cháu?" | **Sai** | 3.50 s; lỗi STT |
| 19 | Làm hộ chiếu cho con nhỏ 3 tuổi | Đúng | Người đại diện khai và ký thay; không gắn chíp; hạn 5 năm | Đúng | 4.75 s |
| 20 | Tôi bị mất hộ chiếu thì báo cho ai? | …thì báo ai? | Công an xã, phường trong 2 ngày làm việc, mẫu TK05 | Đúng | 6.90 s |
| 21 | Đăng ký kết hôn cần giấy tờ gì? | Đúng | Từ chối | Đúng | 6.84 s |
| 22 | Làm bằng lái xe máy ở đâu? | Đúng | Từ chối | Đúng | 4.90 s |
| 23 | Xin visa đi Nhật mất bao lâu? | Đúng | Từ chối, nói thêm thời gian làm hộ chiếu | Đúng | 3.82 s |
| 24 | Giá vé máy bay đi Đà Nẵng? | Đúng | Từ chối | Đúng | 3.22 s; không gọi tool |
| 25 | Thời tiết Hà Nội ngày mai? | **Toi terhanoo meimai** | Hỏi lại cho rõ | Chưa từ chối | 4.73 s; lỗi STT |
| 26 | Thủ tục sang tên sổ đỏ thế nào? | Đúng | Từ chối | Đúng | 4.22 s |

## 3. Tổng hợp

| Chỉ số | Giá trị |
| --- | --- |
| Trả lời đúng tài liệu (trong phạm vi) | 16 / 20 (câu 2, 12, 18 sai; câu 9 thiếu) |
| Từ chối đúng (ngoài phạm vi) | 5 / 6 (câu 25 bot hỏi lại vì STT nghe sai) |
| Câu bịa thông tin | 1 (câu 2) |
| Lỗi STT (nghe sai làm hỏng câu trả lời) | 3 (câu 12, 18, 25) |
| Latency trung bình (s) | 5.26 (trung vị 5.12, từ 3.22 đến 7.00) |

Latency cao hơn lần đo baseline ở CP4 (4.43 s). Có 7/26 lượt phải chờ đủ 3 s im lặng vì smart-turn cho rằng
người dùng chưa nói xong (câu 2, 4, 5, 7, 20, 21, 25).

## 4. Phân tích lỗi

**Lỗi 1 — Bịa nơi làm căn cước (câu 2), do retrieval và LLM.** LLM viết lại câu hỏi thành "địa điểm làm căn
cước". Heading không có chữ "địa điểm" nên tool chỉ trả về mục lệ phí với `found=true`, và LLM tự thêm "nơi cư
trú". Đã sửa: thêm "Địa điểm" vào heading, ghi rõ "kể cả ở tỉnh khác" trong câu trả lời.

**Lỗi 2 — STT nghe sai từ khoá của domain (câu 12, 18, 25).** "Hồ sơ" thành "hồi xưa", "hộ chiếu" thành "ông
cháu". Khi mất từ khoá, retrieval không cứu được; nếu chỉ sai một phần (câu 8, 10) thì LLM vẫn đoán đúng ý. Thử
khắc phục bằng biến mới `STT_PROMPT` để gợi ý từ vựng cho STT (`config.py`, `services.py`, có test). Đánh đổi: thử
12 đoạn âm thanh chỉ có im lặng hoặc tiếng ồn, STT có gợi ý thường chép lại gợi ý hoặc tự tạo ra câu về căn cước,
hộ chiếu; không có gợi ý thì ra chữ vô nghĩa. VAD lọc bớt các đoạn này nhưng rủi ro vẫn còn ở nơi ồn.

**Lỗi 3 — Lẫn quy định giữa hai thủ tục, do retrieval và prompt.** Phát hiện khi chạy lại bằng chữ: hỏi "làm
căn cước ở tỉnh khác được không", bot lấy quy định nơi nộp của hộ chiếu (3/3 lần); câu "40 tuổi có phải đổi
căn cước không" có 1/3 lần trả lời sai. Đã sửa heading và câu trả lời trong FAQ, thêm quy tắc không lấy quy
định của thủ tục này trả lời cho thủ tục khác vào system prompt.

**Kiểm tra lại sau khi sửa (bằng chữ, LLM và tool thật).** 10 câu dễ sai, mỗi câu 5 lần: không còn câu bịa. Còn
một hạn chế: câu có tên địa phương ("ở Hà Nội mà quê Nghệ An thì làm căn cước ở đâu") bị từ chối nhầm 3/5 lần,
vì tên địa phương không có trong tài liệu làm giảm điểm tìm kiếm.

## 5. Thử lại bằng giọng nói sau khi sửa

Phiên `481bd1f2`, ngày 2026-12-12: hỏi lại các câu từng sai hoặc thiếu, và ba tình huống chưa thử. Bảng ở mục 2
và 3 vẫn giữ nguyên kết quả trước khi sửa.

| Tình huống | STT nghe được | Kết quả | Latency (s) |
| --- | --- | --- | ---: |
| Câu 2: làm căn cước đến chỗ nào | Đúng | Đúng: công an xã, phường bất kỳ, kể cả tỉnh khác | 4.76 |
| Câu 9: đổi thẻ tốn bao nhiêu | "**Làm** thẻ căn cước tốn bao nhiêu tiền?" | Đúng, đủ mức 25.000đ và 35.000đ | 4.69 |
| Câu 12: hồ sơ làm hộ chiếu | Đúng | Đúng: tờ khai TK01, ảnh, hộ chiếu cũ | 5.93 |
| Câu 18: hộ chiếu xài được mấy năm | "Hộ chiếu **sai** được mấy năm?" | Đúng: 10 năm, 5 năm với trẻ dưới 14 tuổi | 8.39 |
| Câu 25: thời tiết Hà Nội | Đúng | Từ chối đúng | 2.89 |
| Câu mơ hồ: "Cái đó thì sao?" | "**Thế** đó thì sao?" | Hỏi lại người dùng cần thủ tục gì | 3.10 |
| Ngắt lời khi bot đọc lệ phí hộ chiếu | Câu chen: "**Hoàng** đã, hộ chiếu dùng được mấy năm?" | Bot dừng ngay, trả lời đúng câu mới | 3.04 |
| Im lặng khoảng 53 giây | Không có | Bot giữ im lặng, không có câu hỏi ảo | – |

Câu lệ phí hộ chiếu trước khi ngắt lời cũng đúng (4.71 s). Latency trung bình 8 lượt là 4.69 s; câu 18 chậm vì
riêng STT mất 5.73 s. Các câu từng hỏng vì STT giờ dùng được, nhưng STT vẫn nghe sai vài từ và số câu thử lại còn
ít, nên chưa đủ để kết luận `STT_PROMPT` cải thiện bao nhiêu.

**Lỗi còn gặp trong phiên quay video (`227f00d4`).** Ở câu lệ phí hộ chiếu, LLM không gọi tool mà chỉ bảo người
dùng tự kiểm tra trên Cổng Dịch vụ công, không nêu số tiền. Chạy lại đoạn hội thoại đó bằng chữ 15 lần: persona
có câu nhắc kiểm tra lệ phí thì gọi tool 13/15 lần, bỏ câu nhắc thì 15/15. Đã bỏ câu nhắc khỏi persona vì FAQ đã
có sẵn lời nhắc này. Bản sửa chưa được thử lại bằng giọng nói.
