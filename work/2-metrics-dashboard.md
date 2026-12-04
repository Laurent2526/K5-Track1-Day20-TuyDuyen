# Chặng 2 — Đo và dựng dashboard

**Nguyên tắc xuyên suốt:** Tất cả tỷ lệ trong báo cáo đều ghi rõ **tử số / mẫu số** và **khoảng thời gian quan sát**. Ngoại trừ các phép kiểm tra độ nhạy ở phần Lọc tài khoản và Năm ngã rẽ, bộ chỉ số chính thức được tính trên vùng log chung `06/10–30/11/2026` (giai đoạn cả `02_app_sessions`, `04_video_events`, `05_tutor_chat`, `06_ai_classmate_messages` cùng ghi nhận đồng bộ), sau khi loại tài khoản test/nội bộ (`2,036` tài khoản hợp lệ, trong đó `589` người có hoạt động thực tế trong vùng log chung; riêng Sổ hiểu bài tính từ ngày ra mắt `17/11–30/11` với `314` người hoạt động).

---

## Bộ metric (Bước 1)

| Nhóm | Tên chỉ số | Công thức (tử số / mẫu số & khoảng thời gian) | Giá trị | Loại | Giải thích lựa chọn |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **North Star** | Tỷ lệ người học đạt giá trị cốt lõi (Activation toàn kỳ) | Người hoạt động trong `06/10–30/11` hoàn thành `≥ 1` video (`dedup ≥ 80%`) **hoặc** viết `≥ 1` mục Sổ hiểu bài / Tổng người hoạt động `06/10–30/11` | **36.8%** (`217 / 589`) | Outcome | Phản ánh trực tiếp việc người học thật sự hoàn tất ít nhất một đơn vị tiếp thu kiến thức trước buổi học thay vì chỉ bấm mở app. |
| **Activation** | Tỷ lệ kích hoạt trong 7 ngày đầu | Người hoạt động `06/10–30/11` đạt `≥ 1` video `dedup ≥ 80%` hoặc `≥ 1` mục Sổ trong `7` ngày kể từ ngày hoạt động đầu / Tổng người hoạt động `06/10–30/11` | **32.4%** (`191 / 589`) | Outcome | Cho thấy tốc độ chạm giá trị cốt lõi ngay tuần đầu (`25.5%` tức `150 / 589` trong 3 ngày đầu; `36.8%` nếu tính cả kỳ). |
| **Video (Core)** | Tỷ lệ hoàn thành cặp người × video (`dedup ≥ 80%`) | Cặp `(ma_hv, video)` đạt thời lượng xem đã khử trùng `≥ 80%` độ dài video / Tổng cặp có độ dài hợp lệ (`06/10–30/11`) | **42.5%** (`2,095 / 4,931`) | Outcome | Đo độ trọn vẹn khi xem bài giảng, tránh bẫy tua đến cuối hoặc tua đi xem lại đoạn đầu; tỷ lệ theo người xem `≥ 1` video là **35.6%** (`208 / 584`). |
| **Trợ giảng AI** | Tỷ lệ người học **tự gõ** tương tác AI | Người có `≥ 1` tin tự gõ trong `05_tutor_chat` (loại bỏ `2` mẫu câu bấm nút sẵn) / Tổng người hoạt động `06/10–30/11` | **29.9%** (`176 / 589`) | Output → Outcome | Đo nhu cầu hỏi chủ động thực sự; tách khỏi `bam_nut` (`525 / 1,636` tin = `32.1%`) để không thổi phồng tỷ lệ dùng AI. |
| **Bạn học AI** | Tỷ lệ người phản hồi bạn học AI | Người có `≥ 1` tin `kieu = reply` trả lời bạn học AI / Tổng người hoạt động `06/10–30/11` | **6.8%** (`40 / 589`) | Outcome | So trực tiếp hiệu quả tương tác hai chiều với `16,343` tin AI tự gợi chuyện (chỉ `167` lượt đáp = `1.0%` phản hồi/lời nhắc). |
| **Sổ hiểu bài** | Tỷ lệ người học viết Sổ hiểu bài | Người tạo `≥ 1` mục trong `07_notebook_entries` (`17/11–30/11`) / Tổng người hoạt động từ `17/11–30/11` | **8.0%** (`25 / 314`) | Outcome | Đo khả năng chuyển từ xem thụ động sang tự diễn đạt và ghi chép; người mở tab xem là `36.0%` (`113 / 314`). |
| **Retention (6 thành phần)** | Tỷ lệ quay lại tuần kế tiếp (`Day 7–13`) | *(1) Người hợp lệ active `06/10–30/11` có `Day 0 ≤ 17/11`; (2) Hành động: có event ở `02/04/05/06/08`; (3) Mốc `Day 0`: ngày active đầu; (4) Cửa sổ: `Day 7–13`; (5) Tỷ lệ: `172 / 521`; (6) Cách đọc: giữ chân theo nhịp lớp hàng tuần* | **33.0%** (`172 / 521`) | Outcome | Khớp nhịp dùng hàng tuần theo lịch buổi học (`Day 1–7` là `325 / 534 = 60.9%`). Cohort 5 đạt `36.8%` (`161 / 437`), khóa cũ `3A/3B` chỉ còn `13.1%` (`11 / 84`). |
| **Canh chừng (Guardrail)** | Tỷ lệ phản hồi AI chậm (`> 5s`) & Chuyển tab | Tin chat `06/10–30/11` có `do_tre_ms > 5,000` / Tổng tin chat cùng kỳ; và Cặp video có `so_lan_chuyen_tab > 0` / Tổng cặp mở video | **7.5%** (`123 / 1,636`) chậm `>5s`; **48.9%** (`2,428 / 4,962`) chuyển tab | Output | Canh chừng trải nghiệm kỹ thuật (trung vị trễ `2,443 ms`, P90 `4,733 ms`) và mức mất tập trung / tua bỏ câu hỏi (`25` lượt trên `13` người). |

---

## Ba giả thuyết

1. **Giả thuyết 1 (Chat AI & Hoàn thành video):** *Người tự gõ hỏi trợ giảng AI sẽ hoàn thành nhiều video hơn người không dùng chat vì được gỡ vướng kịp thời trong lúc xem.*
   - **Kiểm chứng (`06/10–30/11`, `n = 589`):** Nhóm có tự gõ chat (`n = 176`) có **64.8%** người hoàn thành `≥ 1` video (trung bình **7.78** video hoàn thành/người), cao gấp `3.5×` nhóm không chat (`n = 384`: **18.2%**, trung bình **0.74** video). Tuy nhiên nhóm chỉ bấm nút (`n = 29`) lại đạt **82.8%** (trung bình **15.24** video). Điều này cho thấy tương quan dương rõ rệt nhưng có **thiên lệch chọn lọc (selection bias)**: người càng kiên trì xem sâu vào bài càng có nhiều cơ hội bấm nút gợi ý hoặc đặt câu hỏi, chứ chưa đủ chứng minh chỉ riêng việc chat tạo ra hoàn thành bài.
2. **Giả thuyết 2 (Sổ hiểu bài & Quay lại):** *Người viết Sổ hiểu bài sẽ có thói quen quay lại app học đều đặn hơn trong giai đoạn `17/11–30/11`.*
   - **Kiểm chứng (`17/11–30/11`, `n = 313` người có dữ liệu đối chiếu nhóm Sổ):** Nhóm có viết Sổ (`n = 25`) hoạt động trung bình **3.16 ngày**, cao hơn nhóm không dùng Sổ (`n = 200`, **2.34 ngày**, số video hoàn thành trung bình `5.54`), nhưng gần như tương đương nhóm chỉ mở tab xem rồi thoát (`n = 88`, **3.11 ngày**, trung bình `6.61` video hoàn thành). Sổ hiểu bài có thể giữ chân `16 / 25` (`64.0%`) người viết quay lại nhờ AI nhận xét `≥ 2` lần, nhưng nút mở Sổ đang chủ yếu thu hút sẵn nhóm chăm học chứ chưa kéo thêm nhiều ngày học mới.
3. **Giả thuyết 3 (Bạn học AI chủ động):** *Các lời nhắc tự động của bạn học AI (Ducky, Naveen, Cụt, Dino) sẽ kích thích người học thảo luận hai chiều rộng rãi.*
   - **Kiểm chứng (`06/10–30/11`):** Hệ thống đã đẩy ra tới **16,343** tin nhắn bạn học AI tới **396** học viên, nhưng chỉ thu về **167** lượt phản hồi (`reply`) từ **40** người (**6.8%** trên `589` người hoạt động, tức chỉ **1.0%** tỷ lệ phản hồi trên số tin nhắn gợi chuyện). Giả thuyết bị **bác bỏ** ở quy mô đại trà: đa số người học coi thông báo của bạn học AI là nhiễu hoặc chỉ một nhóm nhỏ sẵn sàng tranh luận.

---

## Lọc tài khoản (Bước 2)

- **Quy tắc lọc chính thức (Phương án 1):** Bắt đầu từ **2,115** tài khoản trong `01_learners.csv`, chúng tôi loại:
  1. `nhom_lop = 'dev'` (**5** tài khoản — chứa tài khoản test dày đặc như `HV11B9E8` với `81` tin chat, `HV3A97C8` `53` tin chat, `HVE51EB5` `98` video events).
  2. `nhom_lop = 'labcoach-k3'` (**21** tài khoản — toàn bộ `0` hoạt động trên Preclass).
  3. `nhom_lop = '(không ghi)'` (**53** tài khoản — rà soát log cho thấy chứa các tài khoản UAT/tester nội bộ như `HVE1C9C5`, `HV28D59A`, `HV730E6C` cùng người thử nghiệm ngoài lớp).
  4. **Tổng loại bỏ:** **79** tài khoản (`3.7%`), giữ lại **2,036** tài khoản học viên hợp lệ. Tiếp theo, tách riêng **tài khoản chưa từng mở/hoạt động** (`1,362` tài khoản toàn kỳ `16/09–30/11`, hay `1,447` nếu xét vùng log chung `06/10–30/11`) ra khỏi mẫu số hành vi trong app để tránh làm loãng chỉ số tính năng bởi những người chưa bao giờ đăng nhập.
- **Mức độ làm thay đổi số liệu:**
  - Nếu giữ `(không ghi)` (`2,089` tài khoản hợp lệ — Phương án 2), số người hoạt động trong vùng chung `06/10–30/11` tăng thêm **+7** người (từ **589** lên **596**), Retention `Day 7–13` nhích từ **33.0%** (`172 / 521`) xuống **32.7%** (`172 / 526`).
  - Nếu **không tách tài khoản chưa từng dùng (`2,036`)** khỏi mẫu số dùng tính năng, mọi tỷ lệ kích hoạt/sử dụng sẽ tụt khống còn chưa tới một phần ba (ví dụ tỷ lệ viết Sổ từ `8.0%` tụt xuống `25 / 2,036 = 1.2%`, tỷ lệ tự gõ chat từ `29.9%` tụt xuống `8.6%`).

---

## Năm ngã rẽ (Bước 3)

### Ngã rẽ 1 (N1): Lọc tài khoản nào để tính cho học viên thật?

| Tiêu chí | Phương án A (Đã chọn) | Phương án B (Loại bỏ) |
| :--- | :--- | :--- |
| **Định nghĩa** | Loại `dev` (`5`), `labcoach-k3` (`21`), và `(không ghi)` (`53`) → còn **2,036** tài khoản. | Chỉ loại `dev` (`5`) và `labcoach-k3` (`21`), giữ `(không ghi)` → còn **2,089** tài khoản. |
| **Con số thu được** | `589` người active (`06/10–30/11`); Retention `Day 7–13` = **33.0%** (`172 / 521`). | `596` người active (`06/10–30/11`); Retention `Day 7–13` = **32.7%** (`172 / 526`). |
| **Lý do chọn / loại** | Chọn A vì `05_tutor_chat` cho thấy `(không ghi)` chứa các ca test kỹ thuật/UAT (`HVE1C9C5`, `HV28D59A`, `HV730E6C`); nếu giữ sẽ trộn chat thử hệ thống vào tiếng nói học viên thật. | Loại B vì thêm `7` tài khoản nhiễu nội bộ vào tập active và kéo giảm nhẹ retention thật của lớp. |

### Ngã rẽ 2 (N2): Thế nào là "người hoạt động" và trong khoảng thời gian nào?

| Tiêu chí | Phương án A (Đã chọn) | Phương án B (Loại bỏ) |
| :--- | :--- | :--- |
| **Định nghĩa** | Có ít nhất 1 sự kiện ở bất kỳ bảng log nào (`02/04/05/06/08`) trong **vùng log chung `06/10–30/11/2026`**. | Tính trên toàn bộ khoảng `16/09–30/11/2026` (kể cả trước ngày `02_app_sessions` và `04_video_events` được bật log). |
| **Con số thu được** | **589** người hoạt động (`28.9%` của `2,036`); riêng Sổ hiểu bài dùng `17/11–30/11` = **314** người. | **674** người hoạt động (`33.1%` của `2,036`), dư **85** người mà phần lớn (`73` người) chỉ có log chat trước `06/10`. |
| **Lý do chọn / loại** | Chọn A để **cùng một mẫu số và cửa sổ thời gian** khi so sánh Video (`04`), Chat (`05`), App (`02`) và Bạn học AI (`06`). | Loại B vì trước `06/10`, bảng video `04` chưa tồn tại (`0` dòng), nếu gộp chung sẽ bị oan là `73` người kia "chat mà không chịu xem video". |

### Ngã rẽ 3 (N3): Thế nào là "xem hết" một video?

| Tiêu chí | Phương án A (Đã chọn) | Phương án B (Loại bỏ) |
| :--- | :--- | :--- |
| **Định nghĩa** | Hợp nhất (khử trùng lặp) các khoảng thời gian trong `cac_doan_da_xem` của mỗi cặp `(ma_hv, video)`, đạt **`≥ 80%` `do_dai_giay`**. | B1: Dùng cờ `video_ended`; hoặc B2: Cộng thô tổng độ dài `cac_doan_da_xem` đạt `≥ 80%` không khử trùng lặp. |
| **Con số thu được** | **42.5%** cặp (`2,095 / 4,931`); **35.6%** người xem đạt `≥ 1` bài (`208 / 584`). Ngưỡng `≥ 90%` là `41.2%`, `≥ 100%` là `37.5%`. | B1 (`video_ended`): **39.8%** (`1,977 / 4,962`) — có **87 ca dương tính giả** do tua tới cuối.<br>B2 (cộng thô): **43.4%** (`2,140 / 4,931`) — có **45 ca dương tính giả** do xem đi xem lại đoạn đầu. |
| **Lý do chọn / loại** | Chọn A vì phản ánh đúng diện tích bài giảng người học đã thực sự xem qua (`10/10` khớp kiểm tay), cho phép dư `20%` phần credits/kết video hoặc ngắt sớm hợp lý. | Loại B1 vì bỏ sót ca gần hết mà không chạm frame cuối và dính `87` ca tua lướt; loại B2 vì tính trùng đoạn xem lại (`raw > 100%`). |

### Ngã rẽ 4 (N4): Ai là người dùng Sổ hiểu bài, và chia cho mẫu số nào?

| Tiêu chí | Phương án A (Đã chọn) | Phương án B (Loại bỏ) |
| :--- | :--- | :--- |
| **Định nghĩa** | Tử số: Người tạo `≥ 1` mục trong `07_notebook_entries`. Mẫu số: Người hoạt động thực tế **từ ngày tính năng Sổ ra mắt (`17/11–30/11`)**. | B1: Chia cho toàn bộ người hoạt động cả kỳ (`06/10–30/11` hoặc `16/09–30/11`); hoặc B2: Đếm cả người chỉ mở tab (`so_hieu_bai_opened`). |
| **Con số thu được** | **8.0%** (`25 / 314` người hoạt động `17/11–30/11`), trong đó `16 / 25` (`64.0%`) quay lại nhận xét `≥ 2` lần. | Chia cho `589`: **4.2%** (`25 / 589`); chia cho `2,036`: **1.2%** (`25 / 2,036`). Nếu đếm mở tab: **36.0%** (`113 / 314`). |
| **Lý do chọn / loại** | Chọn A để công bằng về mặt thời gian (`07/08` chỉ ghi từ `17/11`), không đổ lỗi cho những người học ở tháng `10` chưa từng thấy nút Sổ. | Loại B1 vì lệch cửa sổ thời gian tử số (`14` ngày) và mẫu số (`56` ngày); dùng `113 / 314` làm số mở tab bổ trợ (tầng phễu trên), không gọi nhầm là người viết. |

### Ngã rẽ 5 (N5): Thế nào là "quay lại" (Retention)?

| Tiêu chí | Phương án A (Đã chọn) | Phương án B (Loại bỏ) |
| :--- | :--- | :--- |
| **Định nghĩa** | Người đủ cửa sổ quan sát (`Day 0 ≤ 17/11`) có sự kiện học tập thật (`02/04/05/06/08`) quay lại trong **tuần kế tiếp `Day 7–13`**. | B1: Quay lại trong `Day 1–7`; hoặc B2: Tỷ lệ có `≥ 2` ngày hoạt động / `≥ 2` `session_started` bất kỳ trong kỳ. |
| **Con số thu được** | **33.0%** (`172 / 521`); riêng Cohort 5 là **36.8%** (`161 / 437`), khóa `3A/3B` là **13.1%** (`11 / 84`). | `Day 1–7`: **60.9%** (`325 / 534`). Có `≥ 2` ngày hoạt động: **67.9%** (`400 / 589`); `≥ 2` `session_started`: **55.5%** (`327 / 589`). |
| **Lý do chọn / loại** | Chọn A vì nhịp Preclass gắn với buổi học trên lớp hằng tuần (xem Chặng 1: cao điểm Thứ 2, Thứ 3, Thứ 6), nên cửa sổ `Day 7–13` đo đúng sự quay lại cho buổi học sau. | Loại B1/B2 làm số chính vì `Day 1–7` và `≥ 2 ngày` lẫn nhiều người học nốt cùng một bài trong 2 ngày liên tiếp thay vì gắn bó sang tuần mới (`session_started` còn sót `73` người không kích hoạt lại phiên mới khi reload tab). |

---

## Kiểm tay 10 cặp người × video (Bước 4)

Chúng tôi lấy mẫu phân tầng ngẫu nhiên (`seed = 20`) gồm `10` cặp `(ma_hv, video)`: `4` ca đạt `dedup ≥ 80%`, `3` ca chưa đạt và không có `video_ended`, `2` ca rơi vào nhóm **bẫy `video_ended = True` nhưng `dedup < 80%`** (`87` ca toàn tập), và `1` ca rơi vào nhóm **bẫy `raw ≥ 80%` nhưng `dedup < 80%`** (`45` ca toàn tập).

| # | Cặp `(ma_hv × video)` | Độ dài (`s`) | `dedup` (%) | `raw` (%) | `video_ended` | Dấu vết log kiểm tay & Kết luận thực tế | Kết luận `dedup ≥ 80%` |
| :-: | :--- | :---: | :---: | :---: | :---: | :--- | :---: |
| 1 | `HV0158DA × d06-r1-v05` | `202.6` | **100.0%** | 100.0% | `True` | Xem liền mạch `0–145.8` (pause) rồi `145.8–202.6` (ended). **Hoàn thành thật.** | Đạt (Khớp) |
| 2 | `HV2BD82D × d01-r1-v05` | `276.8` | **100.0%** | 200.0% | `True` | Xem trọn 1 lượt `01:56–02:03`, sau đó mở xem lại trọn vẹn lượt 2 (`02:04–02:07`). Nếu cộng thô sẽ thành `200%`, khử trùng giữ đúng `100%`. **Hoàn thành thật.** | Đạt (Khớp) |
| 3 | `HV2CCF09 × d05-r2-v03` | `225.0` | **100.0%** | 100.0% | `True` | Xem qua nhiều quãng nghỉ/chuyển tab (`0–5.3`, `5.3–109.3`, `109.3–144.3`, `144.3–184.7`, `184.7–225`), không tua bỏ. **Hoàn thành thật.** | Đạt (Khớp) |
| 4 | `HVB7E652 × d09-r2-v01` | `262.2` | **100.0%** | 100.0% | `True` | Xem đủ 4 đoạn liên tiếp `0–86.7–149.7–211.8–262.2`. **Hoàn thành thật.** | Đạt (Khớp) |
| 5 | `HV834062 × d02-r2-v01` | `352.7` | **0.0%** | 0.0% | `False` | Mở 2 lần (`26/11`, `30/11`), thoát tab (`hidden`) ngay không phát sinh đoạn xem hợp lệ. **Chưa xem.** | Không đạt (Khớp) |
| 6 | `HV6C22B1 × d04-r3-v01` | `233.3` | **0.0%** | 0.0% | `False` | Mở rồi rời tab sau `14` giây (`hidden`), không xem. **Chưa xem.** | Không đạt (Khớp) |
| 7 | `HV20F49D × d09-v01-...` | `652.1` | **0.9%** | 0.9% | `False` | Xem `0–0.3s`, tua từ `0.5 → 96s` nhảy qua câu hỏi (`tua_qua_cau_hoi = 1`), xem tới `101.8s` rồi thoát. **Bỏ dở.** | Không đạt (Khớp) |
| 8 | `HV536254 × d05-r2-v06` | `189.8` | **48.6%** | 48.6% | `True` ⚠️ | Xem `0–31.2s` rồi tua liên tiếp `31.2→48.1→57.2→81.8→96→128.8` để kết thúc video. Bẫy `video_ended`! **Không hoàn thành thật.** | Không đạt (Khớp) |
| 9 | `HVD29C27 × d26-r1-v01` | `778.4` | **32.3%** | 32.3% | `True` ⚠️ | Mở `0s` tua thẳng tới `664.2s`, mở lại `88.7s` tua tới `527.2–778.4` để kích hoạt `ended`. Bẫy `video_ended`! **Không hoàn thành thật.** | Không đạt (Khớp) |
| 10 | `HVE3FF21 × d01-r1-v01` | `343.8` | **60.4%** | **174.8%** ⚠️ | `False` | Mở lặp lại rất nhiều lượt (`110` events) quanh đoạn đầu nên tổng thô đạt `600.8s` (`174.8%`), nhưng hợp nhất các đoạn thực tế chỉ mới phủ `207.5s` (`60.4%`). Bẫy cộng thô! **Chưa xem hết.** | Không đạt (Khớp) |

**Kết quả kiểm tay:** Phương án `dedup ≥ 80%` cho độ chính xác **10/10** trên tập kiểm tra, trong khi `video_ended` sai **2/10** ca (`#8`, `#9`) và cộng thô sai **1/10** ca (`#10`).

---

## Đối chiếu với AI (Bước 4)

Chúng tôi đưa nguyên câu hỏi dữ liệu cho **Gemini 2.5 Flash** (kèm `docs/data-dictionary.md` và tóm tắt bảng CSV) trước khi chốt con số cuối.

### Nguyên văn câu trả lời của AI:
```text
Chào bạn, đây là phân tích của tôi:

1.  **Bao nhiêu % người học xem hết video?**
    *   **93.47%**
    *   **Cách tính:** Lấy số lượt cặp người-video đã xem hết (1.977 cặp) chia cho tổng số người học (2.115 tài khoản).
        (1.977 / 2.115) * 100% = 93.47%

2.  **Bao nhiêu % người học dùng trợ giảng AI?**
    *   **14.14%**
    *   **Cách tính:** Lấy số tài khoản đã gửi tin nhắn cho trợ giảng AI (299 tài khoản) chia cho tổng số người học (2.115 tài khoản).
        (299 / 2.115) * 100% = 14.14%
```

### Đối chiếu và bắt lỗi AI:
1. **Lỗi sai đơn vị nghiêm trọng ở câu 1 (`93.47%` vs `42.5%` cặp / `35.6%` người):** AI lấy **tử số là số cặp `(người × video)`** (`1,977` lần `video_ended`) đem chia cho **mẫu số là số tài khoản** (`2,115`) — một học viên xem 20 video có thể kéo tỷ lệ vượt quá `100%`! Ngoài ra, AI tin vào `video_ended` (bị `87` ca tua giả), không lọc `79` tài khoản `dev/labcoach-k3/(không ghi)`, và không tách `1,531` tài khoản chưa mở video. Số hợp lệ của nhóm là **42.5%** cặp (`2,095 / 4,931`) hoặc **35.6%** người xem hoàn thành `≥ 1` bài (`208 / 584`).
2. **Lỗi lệch mẫu số và gộp tin bấm nút ở câu 2 (`14.14%` vs `29.9%` tự gõ / `34.8%` tổng chat):** AI lấy `299` người (gộp cả tài khoản `dev/tester`, cả người chỉ bấm nút sẵn, và cả `73` người từ `16/09–05/10` trước ngày log chung) chia cho toàn bộ `2,115` tài khoản (gồm hơn `1,400` người chưa từng vào app). Khi lọc đúng mẫu số người hoạt động vùng chung `06/10–30/11` (`589` người), tỷ lệ có dùng bất kỳ hình thức nào là **34.8%** (`205 / 589`), và tỷ lệ **tự gõ chủ động** là **29.9%** (`176 / 589`).

---

## Dashboard (Bước 5)

Dashboard được dựng bằng HTML/SVG sạch và xuất ảnh tại [work/dashboard/dashboard.png](./dashboard/dashboard.png) (mã nguồn [dashboard.html](./dashboard/dashboard.html)), gồm 3 phần A, B, C theo đúng đặc tả.

### A. Tổng quan (tối đa 6 thẻ)

1. **Tài khoản hoạt động (`06/10–30/11`):** **589 / 2,036** (**28.9%**) — học viên hợp lệ (đã loại `79` tài khoản test/nội bộ) phát sinh sự kiện trong vùng log chung.
2. **North Star / Kích hoạt toàn kỳ:** **36.8%** (**217 / 589**) — người hoạt động đạt `≥ 1` video `dedup ≥ 80%` hoặc `≥ 1` mục Sổ hiểu bài (`32.4%` tức `191 / 589` trong `7` ngày đầu).
3. **Hoàn thành video (`dedup ≥ 80%`):** **42.5%** (**2,095 / 4,931** cặp) — theo người học là **35.6%** (**208 / 584** người xem hoàn thành `≥ 1` bài).
4. **Dùng trợ giảng AI (tự gõ):** **29.9%** (**176 / 589**) — loại trừ `bam_nut` (`34.8%` nếu tính cả bấm nút; `6.8%` phản hồi bạn học AI).
5. **Viết Sổ hiểu bài (`17/11–30/11`):** **8.0%** (**25 / 314**) — tính trên mẫu số người hoạt động từ ngày tính năng ra mắt (`36.0%` mở tab).
6. **Giữ chân tuần kế tiếp (`Day 7–13`):** **33.0%** (**172 / 521**) — `Cohort 5`: `36.8%` (`161 / 437`), khóa `3A/3B`: `13.1%` (`11 / 84`); `Day 1–7`: `60.9%` (`325 / 534`).

### B. Theo tính năng

- **Video bài giảng (Đường rơi rụng theo % đã xem khử trùng lặp, `n = 4,931` cặp):** Đứt gãy mạnh nhất nằm ngay ngưỡng **`10%` đầu tiên**: từ `100%` mở video (`4,931` cặp) tụt thẳng xuống **53.2%** (`2,622` cặp đạt `≥ 10%`). Sau đó đường cong đi ngang rất ổn định: `50.4%` (`≥ 20%`), `45.8%` (`≥ 50%`), **42.5%** (`≥ 80%`), và `37.5%` (`≥ 100%`). Guardrail: `48.9%` cặp có chuyển tab (`2,428 / 4,962`) và `25` lần tua qua câu hỏi giữa bài.
- **Trợ giảng AI & Bạn học AI (Phân bố vị trí hỏi, loại tin nhắn & độ trễ):** Tổng `1,636` tin trong vùng `06/10–30/11` (`1,111` tự gõ = `67.9%`, `525` bấm nút = `32.1%`). Hoạt động hỏi tập trung dày đặc ở `ngay_hoc = 1` (`496` tin), giảm dần sang ngày `4` (`208`), ngày `3` (`176`), ngày `2` (`140`). Trung vị độ trễ AI là **2,443 ms**, nhưng có **7.5%** (`123 / 1,636`) tin chậm trên `5` giây (P90 = `4,733 ms`).
- **Sổ hiểu bài (Phễu hằng ngày `17/11–30/11`):** Lượng mở tab giữ mức `4–11` người/ngày và bùng lên đột biến vào **ngày `27/11` với `45` người mở** (trước buổi học/hạn bài cuối tuần), nhưng tỷ lệ chuyển từ mở tab sang viết thực tế vẫn thấp (`113` người mở trong kỳ → `25` người viết thực sự = `22.1%` chuyển đổi; `16 / 25` quay lại nhờ AI nhận xét `≥ 2` lần).

### C. Phân nhóm người dùng

*(Chi tiết phân nhóm, so sánh `3` tính năng giữa `Pro user` (`68`, `11.5%`), `Học đều` (`232`, `39.4%`), `Ghé qua` (`289`, `49.1%`) và đối chiếu 4 pro user được trình bày đầy đủ ở [work/4-segments.md](./4-segments.md) và tích hợp vào Phần C trên [dashboard.png](./dashboard/dashboard.png).)*

### Ba insight

1. **Rào cản lớn nhất không nằm ở giữa hay cuối video, mà ở `10%` giây đầu tiên:**
   - **Điều thấy:** Trong `4,931` cặp mở video, có tới **46.8%** (`2,309` cặp) rơi rụng trước khi qua được mốc `10%` thời lượng; nhưng một khi người học đã vượt qua mốc `10%` (`2,622` cặp), có tới **79.9%** trong số đó (`2,095 / 2,622`) xem trọn tới ngưỡng `≥ 80%`. Đồng thời `48.9%` cặp mở video có chuyển tab (`2,428 / 4,962`).
   - **Giả thuyết vì sao:** Nhiều học viên bấm mở để kiểm tra xem video có gì, gặp hook mở đầu chậm hoặc nhảy sang tab khác rồi bỏ dở ngay phút đầu; ngược lại, nội dung bên trong video giữ chân rất tốt một khi họ thực sự bắt đầu nghe.
   - **Việc nên làm tiếp:** Rà soát `top 10` video có tỷ lệ rụng trước `10%` cao nhất để cắt gọn phần mở bài hoặc đặt câu hỏi dẫn nhập trong `30` giây đầu, và giảm ma sát khi tải player.

2. **Tài khoản hoạt động và tương tác AI tụt nhanh sau `Ngày học 1`, trong khi Bạn học AI chủ động có tỷ lệ đáp rất thấp (`1.0%`):**
   - **Điều thấy:** Tin nhắn chat đổ dồn vào `Ngày học 1` (`496 / 1,636 = 30.3%` toàn kỳ `06/10–30/11`), chỉ `6.8%` người hoạt động (`40 / 589`) từng trả lời lại Bạn học AI dù nhận `16,343` tin nhắc (`167` phản hồi = `1.0%`). Đồng thời `7.5%` phản hồi AI chậm `> 5` giây và giữ chân tuần sau `Day 7–13` chỉ đạt `33.0%` (`172 / 521`).
   - **Giả thuyết vì sao:** Ở ngày 1 học viên tò mò thử app và thử AI nên chat nhiều, nhưng pop-up liên tục từ 4 nhân vật bạn học AI gây quá tải/nhiễu thay vì kích thích suy nghĩ; cộng thêm độ trễ `> 5s` ở `7.5%` lượt hỏi làm giảm hứng thú quay lại ở các ngày học tiếp theo.
   - **Việc nên làm tiếp:** Giảm tần suất bạn học AI tự nhảy tin nhắn (chỉ kích hoạt sau khi người học vừa xem xong ý chính hoặc trả lời sai quiz) và tối ưu độ trễ AI dưới `3s` ở p90.

3. **Sổ hiểu bài giúp `64%` người viết quay lại tự ôn, nhưng đang bị nghẽn ở bước chuyển từ "mở xem" sang "viết chữ đầu tiên":**
   - **Điều thấy:** Trong `17/11–30/11`, có `113 / 314` (`36.0%`) người hoạt động bấm mở Sổ hiểu bài (đỉnh `45` người vào `27/11`), nhưng chỉ `25 / 314` (`8.0%`) thật sự gõ viết một mục hoàn chỉnh. Tuy nhiên, trong `25` người đã viết đó, có `16` người (`64.0%`) nhờ Snoop nhận xét lại `≥ 2` lần và `20` người nghe lại/ôn trên `08_notebook_events`.
   - **Giả thuyết vì sao:** Viết tóm tắt từ trang trắng đòi hỏi nỗ lực nhận thức lớn hơn nhiều so với bấm xem video hay bấm nút hỏi AI; một khi vượt qua được trang trắng và nhận được nhận xét cá nhân hóa từ Snoop, học viên thấy giá trị nên quay lại ôn.
   - **Việc nên làm tiếp:** Gắn khung gợi ý `1` câu điền khuyết (prompt scaffold) từ ngay các ý chính người học vừa hỏi Snoop trong video để hạ rào cản gõ chữ đầu tiên.
