# Chặng 1 · Hiểu sản phẩm

## Bản đồ dấu vết (Bước 1)

| Bước bạn làm | File và sự kiện | Cột quan trọng | Dấu vết này nói được gì, không nói được gì |
|---|---|---|---|
| **1. Đăng nhập & mở app, chuyển màn hình** | `02_app_sessions.csv`: `logged_in`, `session_started`, `view_opened` | `ma_hv`, `thoi_diem_vn`, `su_kien`, `thiet_bi`, `man_hinh` | **Nói được:** vào app lúc nào, dùng máy tính hay điện thoại, mở tab nào (`classroom`, `courses`...). **Không nói được:** có học thật hay chỉ mở tab để đó rồi đi làm việc khác. |
| **2. Mở & xem video bài giảng (dừng, chuyển tab, tua, hết video)** | `04_video_events.csv`: `video_opened`, `video_segments_flushed`, `video_seeked`, `video_ended` | `video`, `ngay_hoc`, `mo_tu_giay`, `cac_doan_da_xem`, `ly_do_ghi`, `so_lan_chuyen_tab`, `tua_tu_giay`, `tua_den_giay`, `tua_qua_cau_hoi` | **Nói được:** phát những đoạn giây nào, tua đi đâu, chuyển tab mấy lần (`hidden`), có tua qua câu hỏi giữa bài không (`tua_qua_cau_hoi=1`). **Không nói được:** mắt người học có nhìn màn hình lúc video chạy không (có thể mở tab khác hoặc tua tới giây cuối để kích hoạt `video_ended` dù chỉ xem 32–49% bài). |
| **3. Hỏi trợ giảng Snoop hoặc bôi đen slide / bấm nút "Vì sao sai"** | `05_tutor_chat.csv` (`kenh=video_question`, `kieu=question`) | `ma_tin`, `ngay_hoc`, `vi_tri_trong_video_giay`, `cau_hoc_vien_viet`, `cau_ai_tra_loi`, `dang_lam_bai`, `do_tre_ms` | **Nói được:** người học vướng ở giây nào, tự gõ hay bấm nút có sẵn (`"giải thích giúp mình..."`, `"Vì sao mình chọn sai câu này?"`), Snoop trả lời mất bao lâu. **Không nói được:** sau khi đọc câu trả lời của Snoop, người học có **thật sự hiểu** hay vẫn mơ hồ rồi bỏ đi. |
| **4. Bạn học AI lên tiếng & người học trả lời / `@tên`** | `06_ai_classmate_messages.csv` (khi AI hiện lời); `05_tutor_chat.csv` (`kieu=reply` hoặc `mention`, `kenh=video_discussion_reply`) | `agent`, `loi_ai_ma`, `vi_tri_trong_video_giay`, `dang_tra_loi_loi_ai_ma`, `cau_hoc_vien_viet` | **Nói được:** câu của bạn học AI nào kích thích người học đáp lại và người học trả lời gì. **Không nói được:** khi thấy lời bạn học AI hiện ra ở file 06, người học có đọc hay bỏ qua hoàn toàn. *(Ngoài ra, hệ thống không ghi lại dấu vết khi học viên gõ nháp mà không bấm gửi.)* |
| **5. Mở Sổ hiểu bài, viết ý chính, nhờ Snoop nhận xét & ôn lại** | `08_notebook_events.csv` (`so_hieu_bai_opened`, `reviewed`, `nghe_lai`, `on_tap_shown/clicked`, `bang_the_opened`); `07_notebook_entries.csv` | `module`, `y_chinh`, `che_do` (`viet`/`on_tap`), `hoc_vien_viet`, `snoop_nhan_xet`, `so_lan_nho_nhan_xet`, `tra_loi_khi_on_tap`, `so_giay` | **Nói được:** ai mở Sổ, viết lại mấy lần (`so_lan_nho_nhan_xet >= 2`), có bấm nghe lại đoạn giảng hay trả lời ôn tập không. **Không nói được:** chất lượng hiểu thực tế nếu chỉ đọc `08_notebook_events.csv` mà chưa chấm nội dung `hoc_vien_viet` ở file 07; file 07 chỉ lưu **bản cuối cùng** chứ không lưu lịch sử từng bản nháp trước khi sửa. |

**Câu hỏi Snoop, Sổ hiểu bài và nhận xét thực tế khi dùng thử (`https://preclass-online.com/`):**

1. **Lê Tuấn Đạt (Người 1):**
   - *Hỏi Snoop:* `"Tại sao AI lại bùng nổ vào thời điểm hiện tại mà không phải trước đó, yếu tố nào là quan trọng nhất?"`
   - *Nhận xét:* Snoop trả lời có giúp hiểu bài, vì tóm đúng `3` yếu tố cốt lõi từ video (`dữ liệu`, `kiến trúc Transformer + attention 2017`, `GPU`), dẫn mốc `AlexNet 2012` và trỏ chính xác đoạn video `04:14–05:01` để xem lại; điểm mạnh là grounded theo nội dung bài giảng thay vì nói chung chung. Sổ hiểu bài viết ý `"Vì sao AI bùng nổ bây giờ"` được Snoop đánh giá **Hiểu tốt**.
   - ![Snoop hỏi đáp - Đạt](./img/snoop-1.jpg)
   - ![Sổ hiểu bài - Đạt](./img/snoop-so-1.jpg)

2. **Đỗ Thanh Mai (Người 2):**
   - *Hỏi Snoop:* `"LLM khác chatbot thông thường ở điểm nào, tại sao chatbot cũ không làm được những gì LLM làm?"`
   - *Nhận xét:* Snoop giỏi ở chỗ phân tầng khái niệm mà người học hay nhầm (`LLM ≠ chatbot ≠ AI tạo sinh`) kèm mốc `02:53` và `03:12`. Hạn chế là Snoop chỉ trả lời trong phạm vi video, nếu hỏi ứng dụng thực tế ngoài bài giảng thì từ chối — vừa giúp chính xác theo bài vừa giới hạn khả năng khai phá sâu hơn. Sổ hiểu bài viết ý `"LLM và chatbot"` được Snoop đánh giá **Hiểu tốt**.
   - ![Snoop hỏi đáp - Mai](./img/snoop-2.jpg)
   - ![Sổ hiểu bài - Mai](./img/snoop-so-2.jpg)

---

## Core Action Card (Bước 2)

**Core job của người học:** Trước buổi học trên lớp, nắm được các khái niệm cốt lõi và chỗ mình còn mơ hồ trong bài mới để vào lớp theo kịp thảo luận và làm được bài thực hành — dù dùng Preclass hay đọc tài liệu tự học.

| | Core action (ai · làm gì · với cái gì · thế nào là xong) | Core value event | Vì sao không phải chỉ là thao tác |
|---|---|---|---|
| **Cả Preclass** | **Người học** tự học một module trước giờ lên lớp bằng cách **xem qua phần lớn video bài giảng, gỡ vướng điểm khó qua hỏi/đáp hoặc kiểm chứng lại bằng cách tự diễn đạt ý chính**; xong khi hoàn thành ít nhất 1 video trọng tâm (`dedup ≥ 80%`) hoặc tự viết và được nhận xét xong 1 ý trong Sổ hiểu bài. | Hoàn thành thực chất ≥ 1 video bài giảng (`dedup ≥ 80%` độ dài, không tua bỏ qua) **hoặc** viết và được Snoop nhận xét ít nhất 1 ý trong Sổ hiểu bài (`07_notebook_entries`). | Mở app (`logged_in`) hay mở video (`video_opened`) mới là **bắt đầu thao tác** (46.8% cặp mở video rơi rụng trước mốc 10% độ dài); phải xem trọn vẹn phần lớn nội dung hoặc tự diễn đạt lại kiến thức mới mang lại giá trị hiểu bài. |
| **Xem video** | **Người học** xem xuyên suốt một video bài giảng và trả lời câu hỏi kiểm tra giữa bài (nếu có); xong khi tỷ lệ thời lượng thực xem đã khử đoạn lặp (`dedup`) đạt **≥ 80%** độ dài video. | Tổng độ dài hợp nhất các đoạn trong `cac_doan_da_xem` đạt ≥ 80% `do_dai_giay` (không chỉ dựa vào `video_ended`). | Bấm `video_opened` hoặc tua thẳng tới giây cuối để kích hoạt `video_ended` không chứng minh người học đã xem bài (data có **87/1.977** ca `video_ended` nhưng thực xem `< 80%`). |
| **Trợ giảng AI** | **Người học** gặp điểm khựng trong bài nên **tự diễn đạt thắc mắc hoặc trả lời/phản biện lại câu hỏi gợi mở của bạn học AI**, đọc giải thích rồi tiếp tục học xong đoạn đó; xong khi có ít nhất 1 lượt hỏi/đáp có nội dung thực chất (`tu_hoi`, `hoi_sau`, `neu_y_rieng`) gắn với tiến độ học tiếp theo. | Gửi ít nhất 1 tin nhắn tự viết hỏi/đáp về bài (`05_tutor_chat` loại trừ nút bấm sẵn/cộc lốc) và không bỏ ngang video ngay sau đó. | AI trả lời xong mới chỉ là **output của model**; thậm chí bấm nút giải thích nhanh hoặc gõ `"ok"`, `"hi"` chưa chứng tỏ người học hiểu ra nếu họ không đọc tiếp hoặc không hỏi đào sâu/tự giải thích lại. |
| **Sổ hiểu bài** | **Người học** **tự viết lại ý chính của bài bằng lời của mình** (`che_do = viet`), đọc nhận xét của Snoop và chỉnh sửa/ôn lại chỗ còn thiếu; xong khi lưu bản viết được nhận xét (`so_lan_nho_nhan_xet ≥ 1`, sâu hơn là `≥ 2` hoặc hoàn thành `on_tap`). | Có bản ghi hoàn chỉnh ở `07_notebook_entries.csv` kèm `so_hieu_bai_reviewed` (đặc biệt khi học viên viết lại `≥ 2` lần hoặc làm `tra_loi_khi_on_tap`). | Chỉ bấm mở tab Sổ (`so_hieu_bai_opened`, 113 người mở nhưng chỉ 25 người thực sự viết) là thao tác tò mò giao diện, chưa tạo ra giá trị tự kiểm chứng hiểu bài. |

---

## Kết luận nhịp (Bước 3)

> Với người học Preclass, core action **học bài mới và giải đáp thắc mắc** thường xảy ra **theo đợt ngay trước các buổi học chính thức (đặc biệt đầu tuần Thứ Hai–Thứ Ba và Thứ Sáu, tập trung vào khung 08:00–10:00 trước/đầu ca học và 22:00–23:00 tối hôm trước)**, vì đây là app **học chuẩn bị trước buổi lớp** theo lộ trình `ngay_hoc` 1–28 của khoá học rather than một ứng dụng giải trí hay thói quen hằng ngày. Vì vậy nhịp đo hợp là **nhịp theo tuần học / chu kỳ buổi học (weekly / per-module cohort retention)**, không phải **tỷ lệ quay lại từng ngày liên tiếp (DAU/MAU hằng ngày)**.

**Quan sát từ `02_app_sessions.csv` và `04_video_events.csv`:**
- Trong `02_app_sessions.csv` (lọc `session_started`), lượt vào app **không trải đều** trong tuần mà dồn mạnh vào **Thứ Hai (`440` phiên)**, **Thứ Ba (`382` phiên)** và **Thứ Sáu (`325` phiên)**, giảm mạnh vào **Thứ Bảy (`163`)** và **Chủ Nhật (`112`)**; khung giờ cao điểm là **09:00 (`380` phiên)**, **14:00 (`198`)**, **08:00 (`148`)** (ngay giờ vào ca sáng/chiều) và **22:00–23:00 (`204` phiên)** (ôn/xem bài đêm trước).
- Kiểm tra `04_video_events.csv` của nhóm `AI20K Level 3-4` cho thấy nội dung từng `ngay_hoc` tăng sóng đồng bộ theo ngày mở bài trên lịch lớp (ví dụ `Day 1–2` bùng nổ ngày `09/11`, `Day 3–4` vào `10–11/11`, `Day 5` vào `12/11`, `Day 6` vào `13/11`, `Day 8` vào `16/11`, `Day 9` vào `17/11`), chứng tỏ một học viên tốt có thể chỉ đăng nhập **2–3 lần/tuần** khớp đúng lịch các buổi học mà vẫn hoàn thành bài đầy đủ.
