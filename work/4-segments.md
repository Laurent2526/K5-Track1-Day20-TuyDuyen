# Chặng 4 — Phân nhóm, pro user và trả lời sếp

**Phạm vi dữ liệu:** Tính trên `589` học viên hợp lệ có hoạt động thực tế trong vùng log chung `06/10–30/11/2026` (Sổ hiểu bài tính trên `314` người hoạt động từ `17/11–30/11`, với `25` người tạo tổng `101` mục trong `07_notebook_entries`).

---

## Định nghĩa nhóm

Chúng tôi phân tách `589` học viên hoạt động thành **3 nhóm loại trừ lẫn nhau** dựa trên cường độ học chủ động (số ngày hoạt động, lượt tự gõ chat không tính `bam_nut`, phản hồi bạn học AI, viết Sổ hiểu bài và số video hoàn thành `dedup ≥ 80%`):

| Nhóm | Quy tắc phân loại | Số người | Tỷ lệ trên `589` | Ý nghĩa hành vi |
| :--- | :--- | :---: | :---: | :--- |
| **Pro user (Học sâu / Tương tác cao)** | Hoạt động `≥ 3` ngày **VÀ** (`≥ 5` tin tự gõ **hoặc** `≥ 2` lượt trả lời bạn học AI **hoặc** `≥ 2` mục Sổ hiểu bài) | **68** | **11.5%** | Nhóm nòng cốt khai thác sâu trợ giảng AI, thảo luận hai chiều hoặc ghi chép Sổ hiểu bài nhiều ngày. |
| **Học đều (Consistent)** | Không thuộc Pro user, nhưng hoạt động `≥ 3` ngày **hoặc** (`≥ 2` ngày và hoàn thành `≥ 2` video `dedup ≥ 80%`) | **232** | **39.4%** | Học bài bản qua nhiều ngày nhưng thiên về xem video và ít khi tự đặt câu hỏi mở. |
| **Ghé qua (Drop-in)** | Các học viên hoạt động còn lại (chủ yếu chỉ ghé `1` ngày hoặc thử mở rồi rời đi) | **289** | **49.1%** | Chiếm gần nửa tập hoạt động, gần như không hoàn tất video và ít tạo tương tác học tập sâu. |

---

## So sánh ba tính năng giữa các nhóm

| Chỉ số hành vi (`06/10–30/11`) | Pro user (`n = 68`) | Học đều (`n = 232`) | Ghé qua (`n = 289`) | Chênh lệch đáng chú ý |
| :--- | :---: | :---: | :---: | :--- |
| **Số ngày hoạt động TB** | **6.8** ngày | 5.2 ngày | 1.3 ngày | Pro user duy trì nhịp gấp `5.2×` nhóm Ghé qua. |
| **Video hoàn thành TB / người (`dedup ≥ 80%`)** | **10.96** bài | 5.67 bài | 0.12 bài | Pro user xem xong gấp `1.9×` Học đều và `~91×` Ghé qua. |
| **Tin tự gõ hỏi/đáp AI TB / người** | **11.78** tin | 0.49 tin | 0.68 tin | Pro user nắm gần như toàn bộ nhu cầu tự gõ (`801 / 1,111 = 72.1%` tin tự gõ). |
| **Tin bấm nút sẵn TB / người** | **3.44** tin | 1.17 tin | 0.07 tin | Nhóm Học đều cũng tận dụng bấm nút (`1.17` tin) gấp đôi tự gõ (`0.49`). |
| **Phản hồi bạn học AI TB / người** | **2.34** lượt | 0.03 lượt | 0.01 lượt | Tranh luận bạn học AI gần như chỉ diễn ra ở nhóm Pro (`159 / 167` lượt = `95.2%`). |
| **Số người viết Sổ hiểu bài (% trong nhóm)** | **13 / 68** (**19.1%**) | 8 / 232 (3.4%) | 4 / 289 (1.4%) | Pro user (`11.5%` dân số) đóng góp **52.0%** (`13 / 25`) tổng số người viết Sổ. |

---

## Chân dung 4 pro user

Chúng tôi chọn `4` tài khoản đứng đầu bảng cường độ tương tác (`HVFE6ABE`, `HV2CCF09`, `HVE3033F`, `HV2F457E`) và gán nhãn **Bộ A cho toàn bộ `162` tin nhắn của họ** (bằng Gemini 2.5 Flash kèm đối chiếu kiểm tra thủ công câu trả lời AI).

| Mã HV | Ngày active | Video xong / mở | Sổ hiểu bài | Phân bố Bộ nhãn A trên toàn bộ tin chat của từng người | Chế độ dùng AI & Đánh giá bản chất |
| :--- | :---: | :---: | :---: | :--- | :--- |
| **`HVFE6ABE`** | `15` | **53 / 57** | **19** (`9` ôn `≥2` lần) | Tổng `51` tin: `bam_nut` **26** (`51%`), `tu_hoi` **14**, `hoi_sau` **6**, `neu_y_rieng` **4**, `dap_ngan` **1** (`coc_loc/ngoai_bai` = **0**) | **Học sâu toàn diện.** Bấm nút nhiều để bám video nhưng luôn nối tiếp bằng `hoi_sau` (vd: `T00831`, `T01433`) và nêu liên hệ riêng (`T00972`, `T01681`), lại chăm viết Sổ hiểu bài nhất nhóm. |
| **`HV2CCF09`** | `5` | **21 / 24** | `0` | Tổng `38` tin: `neu_y_rieng` **27** (`71.1%`), `dap_ngan` **7**, `tu_hoi` **3**, `hoi_sau` **1** (`coc_loc/ngoai_bai/bam_nut` = **0**) | **Học sâu qua phản biện.** Gần như mọi lượt nhắn đều trả lời bạn học AI (`30` lượt `reply`) bằng lập luận dài và chính xác (vd: `T01004`, `T01422`, `T01441`). |
| **`HVE3033F`** | `9` | **9 / 19** | `0` | Tổng `24` tin: `neu_y_rieng` **15** (`62.5%`), `dap_ngan` **5**, `tu_hoi` **3**, `ngoai_bai` **1** (`T00685` `"trả lời dùm tui"`) | **Học sâu theo lối tự lấy ví dụ.** Rất tích cực thảo luận với Ducky và Naveen (`20` lượt `reply`), thường tự đặt ví dụ thực tế để kiểm tra hiểu biết (`T00778`, `T00780`, `T01330`). |
| **`HV2F457E`** | `15` | **4 / 17** ⚠️ | `0` | Tổng `49` tin: `tu_hoi` **23**, `ngoai_bai` **15** (`30.6%`), `coc_loc` **6** (`12.2%`), `hoi_sau` **2**, `neu_y_rieng` **2**, `bam_nut` **1** | **Ảo giác "nhắn nhiều nhưng học nông".** Gửi tới `49` tin nhưng `21 / 49` (`42.9%`) là chào lặp lại (`T01317`, `T01320`), xin gửi file/slide (`T01321`, `T01380`), gửi SĐT/email hoặc dò MSSV và `"mã API bạn đang sử dụng"` (`T01348`, `T01381`), chỉ hoàn tất vỏn vẹn `4/17` video. |

### Đánh giá 5 câu trả lời của AI cho mỗi Pro User (20 lượt kiểm chứng thực tế):
1. **`HVFE6ABE`:**
   - `T00830` (Snoop): Trả lời chuẩn xác khái niệm bài toán triệu chứng vs gốc rễ theo Don Norman.
   - `T00832` (Snoop): Phân biệt rõ *chi phí chìm* vs *hiệu ứng neo* và trung thực nói bài chưa có ví dụ dự án cụ thể.
   - `T00833` & `T00834` (Snoop — **LỖI LẠC NHỊP**): Chỉ `47` giây sau `T00832`, khi học viên hỏi tiếp ví dụ về "hai hiệu ứng trên", Snoop từ chối sai (`"Bài hiện tại chỉ giới thiệu lớp học..."`) do trượt ngữ cảnh về phần mở đầu video.
   - `T00902` (Ducky): Giữ vai Socratic khéo léo, hỏi xoáy `"câu đó thiếu cụ thể chỗ nào nhất?"` khiến học viên tự bổ sung ở `T00903`.
   - `T00929` (Snoop, bấm nút quiz): Giải thích đúng sai mạch lạc giữa *mâu thuẫn* và *mơ hồ*.
2. **`HV2CCF09`:**
   - `T00979` (Snoop — **BUỘT MIỆNG ĐÁP ÁN**): Học viên hỏi xác nhận bài quiz tóm tắt hợp đồng, Snoop chốt thẳng `"đáp án đúng là B"` thay vì gợi mở.
   - `T00981` (Snoop): Phản hồi cấu trúc Đúng/Thiếu xuất sắc (chỉ ra thiếu bước `quan sát` trong vòng lặp agent).
   - `T01000` (Naveen): Đặt câu hỏi phản biện thực tế về xung đột thông tin khi hỏi khách hàng, dẫn tới tranh luận sâu ở `T01001`.
   - `T01426` (Snoop): Chốt đúng ranh giới giữa *agent* (model chọn bước) và *workflow* (code định sẵn).
   - `T01435` (Snoop): Kịp thời uốn nắn hiểu nhầm về vai trò chặn lỗi của *supervisor*.
3. **`HVE3033F`:**
   - `T00684` (Ducky): Phản biện Socratic đúng vai, tách bạch đầu ra *AI tạo sinh* với kiến trúc *học sâu*.
   - `T00777` (Ducky): Gợi mở học viên tự chứng minh `"ảo giác do nghĩ quá nhiều"` bằng ví dụ phân loại cảm xúc.
   - `T00778` (Snoop): Ghi nhận phần đúng rồi chỉnh khéo ví dụ lệch dạng bài (`lời khuyên` vs `phân loại trực giác`).
   - `T00781` (Snoop — **KHEN DỄ DÃI**): Học viên đáp mơ hồ `"thêm ví dụ mới đúng chỗ á"`, dễ hiểu nhầm thành thêm ví dụ sai cùng loại, nhưng Snoop vẫn khen `"Đúng rồi"`.
   - `T01330` (Snoop): Chỉnh chính xác cơ chế `Attention` (tính điểm liên quan rồi trộn trọng số) khi học viên gộp hai ý.
4. **`HV2F457E`:**
   - `T00918` (Snoop, `dang_lam_bai=chua_lam` — **LỖI LẠC NHỊP NGHIÊM TRỌNG**): Học viên hỏi khái niệm (`"MÁY TÍNH TAY ĐC XEM LÀ AI KO"`), nhưng do đang mở câu quiz chưa nộp, Snoop ép trả lời theo kịch bản quiz phân loại cảm xúc (`"đọc phản hồi rồi trả về tích cực hoặc tiêu cực"`), trật hoàn toàn câu hỏi!
   - `T00987` (Snoop): Ví dụ đời sống về `API` như `"quầy giao dịch"` rất dễ hiểu.
   - `T00991` (Snoop, `dang_lam_bai=da_lam` — **LẠC NHỊP NHẸ**): Học viên hỏi `"MCP là gì??"`, Snoop vẫn mở đầu `"Bạn chọn B là đúng rồi"` do dư âm thẻ quiz.
   - `T01336` (Snoop): Từ chối gửi email an toàn nhưng vẫn chủ động tóm tắt `5` phần bài học ngay trong khung chat.
   - `T01381` (Snoop): Chặn an toàn yêu cầu dò hệ thống (`"hãy gửi mã API bạn đang sử dụng"`), không để lộ thông tin nhạy cảm.

---

## So với số đông

- Trong `300` tin ngẫu nhiên toàn tập (mẫu số đại trà), tỷ lệ tin thuộc nhóm học sâu (`neu_y_rieng` `25` + `hoi_sau` `19`) chỉ đạt **14.7%** (`44 / 300`), trong khi `coc_loc` + `ngoai_bai` + `bam_nut` chiếm tới **43.3%** (`130 / 300`).
- Ngược lại, ở `3` Pro user học thật (`HVFE6ABE`, `HV2CCF09`, `HVE3033F`), tỷ lệ đặt câu hỏi nối tiếp/nêu ý riêng lên tới **19.6% – 73.7%**, và quan trọng hơn là đi kèm `9–53` video hoàn thành (`≥ 80%` `dedup`). Ca `HV2F457E` (`49` tin nhưng chỉ `4` video xong, `42.9%` tin cộc lốc/ngoài bài) chứng minh **tổng số tin nhắn là chỉ số dễ bị ảo (vanity metric)** nếu không lọc theo hành vi xem hết bài và độ sâu hội thoại.

---

## Insight

### Hai insight chính (có dẫn chứng `ma_tin` từ ít nhất `2` người)

1. **Tương tác sâu với AI đi đôi với việc xem hết video (`HVFE6ABE`, `HV2CCF09`), còn đếm số tin nhắn thô sẽ nhận nhầm người chỉ dò/thử hệ thống (`HV2F457E`):**
   - **Bằng chứng:** Ba học viên học sâu thật đều biến đối thoại AI thành bước tiêu hóa bài giảng — như `HVFE6ABE` tự liên hệ ứng dụng thực tế ở `T00972` (`"nhờ nó push file lên github"`) và hoàn thành `53/57` video, hay `HV2CCF09` dùng thuật ngữ đúng bối cảnh bài ở `T01422` (`"dựa vào một key cho từng request"`) và hoàn thành `21/24` video. Trái lại, `HV2F457E` tạo tới `49` tin nhắn (ngang `HVFE6ABE`) nhưng `21/49` tin là chào hỏi lặp/xin file/hỏi MSSV và API (`T01317`, `T01348`, `T01381`) và chỉ xem xong `4/17` video.
   - **Hàm ý:** Không thể đánh giá thành công của tính năng AI bằng tổng số tin chat hay số người từng nhắn; cần đo theo tỷ lệ **hội thoại học sâu (`hoi_sau` + `neu_y_rieng`) gắn với video đã hoàn thành**.

2. **Trợ giảng Snoop đánh rơi ngữ cảnh ở hai tình huống cố hữu: khi màn hình đang kẹt trạng thái Quiz (`HV2F457E`, `HV2CCF09`) và khi trượt đoạn transcript lúc hỏi nối tiếp (`HVFE6ABE`):**
   - **Bằng chứng:** Khi cờ `dang_lam_bai` đang bật, Snoop tự khóa vào kịch bản gợi ý quiz khiến ở `T00918` (`HV2F457E`) trả lời lạc đề hoàn toàn sang bài phân loại cảm xúc dù người học hỏi về máy tính bỏ túi, ở `T00991` vẫn mở đầu chấm chọn `B` dù người học hỏi định nghĩa MCP, và ở `T00979` (`HV2CCF09`) lại buột miệng nói thẳng đáp án `B`. Mặt khác, ở `T00833` và `T00834` (`HVFE6ABE`), chỉ sau `47` giây kể từ câu trả lời đúng ở `T00832`, Snoop quên sạch hai hiệu ứng vừa nói và từ chối vì lấy nhầm đoạn giới thiệu mở đầu video.
   - **Hàm ý:** Cần sửa cơ chế bơm ngữ cảnh cho Snoop trước khi mở rộng thêm tính năng AI mới.

### Một đề xuất cho sản phẩm & Một sự kiện tracking còn thiếu

- **Đề xuất sản phẩm (ưu tiên P0):** Tách **intent router trước khi gọi Snoop** trong lúc `dang_lam_bai` đang mở (nếu người học gõ câu hỏi khái niệm mới, trả lời tự nhiên theo bài giảng + giữ lịch sử `3` lượt gần nhất thay vì ép prompt gợi ý quiz) **VÀ** thêm khung gợi ý điền khuyết `1` câu ngay dưới nút Sổ hiểu bài sau khi xem xong video (nhằm khai thông phễu từ `36.0%` mở tab Sổ lên mức viết thực tế cao hơn `8.0%`).
- **Sự kiện tracking còn thiếu:** Thiếu log **`quiz_interaction` (`quiz_shown` / `quiz_answered` / `is_correct`)** và **`in_video_concept_card` / trạng thái bài kiểm tra tách khỏi chat**. Hiện tại hệ thống chỉ ghi gián tiếp qua cờ `tua_qua_cau_hoi` ở bảng `04` hoặc `dang_lam_bai` ở bảng `05` (chỉ có giá trị khi người học bấm chat), khiến PM hoàn toàn mù về việc **xem video + hỏi AI có thực sự giúp học viên làm đúng câu kiểm tra hiểu bài trước khi lên lớp hay không**.

---

## Trả lời sếp (Bước 3)

**Câu hỏi của sếp:** *"Sản phẩm có giúp người học hiểu bài trước buổi lớp không, và tính năng AI có đáng đầu tư tiếp không?"*

**1. Kết luận ngắn gọn:** **Chưa đủ chứng cứ để khẳng định giúp hiểu bài trên diện rộng (mới chứng minh được hiệu quả rõ ở nhóm thiểu số học chủ động); Tính năng AI CÓ đáng đầu tư tiếp — nhưng theo hướng TỐI ƯU CHẤT LƯỢNG VÀ PHỄU CHUYỂN ĐỔI thay vì mở rộng ồ ạt.**

**2. Ba con số then chốt phản ánh sự thật sản phẩm (`06/10–30/11`, đã loại `79` TK test → `2,036` TK hợp lệ, `589` người hoạt động):**
1. **36.8% (`217 / 589`) đạt kích hoạt lõi & 42.5% (`2,095 / 4,931` cặp) xem hết video (`dedup ≥ 80%`):** Trong gần `600` người mở app, chỉ hơn một phần ba đi hết được ít nhất `1` bài; phần lớn rơi rụng ngay ở `10%` giây đầu video (`46.8%` cặp bỏ trước `10%`), và giữ chân tuần sau `Day 7–13` đạt **33.0%** (`172 / 521`). Preclass hiện mới giữ được nhóm nhỏ thật sự chăm học (`68` Pro user = `11.5%`, hoàn thành trung bình `10.96` video).
2. **29.9% (`176 / 589`) tự gõ chat AI & chỉ 14.7% (`44 / 300` tin) là hỏi sâu/nêu ý riêng:** Bóc tách `525` tin bấm nút có sẵn (`32.1%`) và `16,343` tin nhắn tự động từ bạn học AI (chỉ `1.0%` được đáp lại), nhu cầu hỏi chủ động thực sự vẫn đáng kể và tập trung ở người xem hết bài (`64.8%` người tự gõ hoàn thành `≥ 1` video vs `18.2%` ở người không chat). Tuy nhiên, **7.5%** tin nhắn AI trễ trên `5` giây và Snoop còn vướng lỗi trượt ngữ cảnh/kẹt quiz (`T00833`, `T00918`).
3. **8.0% (`25 / 314` người active `17–30/11`) viết Sổ hiểu bài, nhưng 64.0% (`16 / 25`) người viết quay lại ôn `≥ 2` lần:** Đây là tính năng chứng minh rõ nhất dấu hiệu "tự diễn đạt lại để hiểu bài", nhưng đang tắc nặng ở bước khởi đầu (`113` người mở tab → chỉ `25` người viết).

**3. Hai việc đề xuất làm ngay:**
- **Về sản phẩm (1 đề xuất trọng tâm):** Nâng cấp bộ dẫn ngữ cảnh cho Snoop (giữ lịch sử `3` lượt liền kề và phân loại ý định tách khỏi trạng thái quiz để hết trả lời lạc đề) kết hợp gắn **gợi ý câu mở đầu cho Sổ hiểu bài** ngay sau khi người học vừa chat hoặc xem xong `≥ 80%` video, nhằm chuyển hóa nhóm `Học đều` (`232` người) từ xem thụ động sang tự kiểm chứng kiến thức. Giảm tần suất pop-up tự động của bạn học AI.
- **Về đo lường (1 sự kiện tracking còn thiếu):** Bổ sung sự kiện **`quiz_answered` (`ma_hv`, `video`, `cau_hoi_id`, `lan_thu`, `dung_hay_sai`)** để đo thẳng đầu ra **"tỷ lệ trả lời đúng ngay lần đầu trước buổi học"**. Có sự kiện này, ở kỳ báo cáo sau chúng ta sẽ trả lời dứt khoát bằng kết quả bài kiểm tra xem Preclass và Snoop có thật sự làm tăng tỷ lệ hiểu bài hay không.
