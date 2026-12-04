# Độ khớp (Chặng 3)

| So sánh | Khớp / 30 | % |
|---|---:|---:|
| Người 1 (Đạt) với Người 2 (Mai) (trước khi chốt) | 30 / 30 | 100.0% |
| Model (`prompt v1`) với nhãn chốt | 29 / 30 | 96.7% |
| Model (`prompt v2` — 15 tin đầu / 15 tin sau) | 29 / 30 (`15/15` đầu · `14/15` sau) | 96.7% (`100%` / `93.3%`) |

*(Lưu ý về vòng chỉnh prompt 15/15: Prompt v1 đã đạt `15/15` trên nửa đầu nhưng mắc lỗi trên `#20 T01301` ở nửa sau và `2` ca tương tự trên tập `300` tin [`T00938`, `T01302`]. Sau khi sửa sang Prompt v2, model sửa đúng cả `3/3` ca lỗi cũ gồm `T01301`, `T00938`, `T01302`, đạt `15/15` nửa đầu và `14/15` nửa sau — đồng thời phát hiện `1` ca trượt hồi quy mới ở `#29 T00421` `"có bao nhiêu người trong lớp"` bị đẩy từ `tu_hoi` sang `ngoai_bai` do model siết chặt tiêu chí "ngoài bài học" nhưng quên Luật 9 bảo vệ câu hỏi về thông tin lớp học).*

---

## Bảng nhầm lẫn (prompt v1): hàng là nhãn chốt, cột là nhãn model

| Nhãn chốt \ Model v1 | `coc_loc` | `ngoai_bai` | `bam_nut` | `dap_ngan` | `tu_hoi` | `hoi_sau` | `neu_y_rieng` | Tổng |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| **`coc_loc`** | **1** | 0 | 0 | 0 | 1 | 0 | 0 | 2 |
| **`ngoai_bai`** | 0 | **3** | 0 | 0 | 0 | 0 | 0 | 3 |
| **`bam_nut`** | 0 | 0 | **5** | 0 | 0 | 0 | 0 | 5 |
| **`dap_ngan`** | 0 | 0 | 0 | **3** | 0 | 0 | 0 | 3 |
| **`tu_hoi`** | 0 | 0 | 0 | 0 | **9** | 0 | 0 | 9 |
| **`hoi_sau`** | 0 | 0 | 0 | 0 | 0 | **6** | 0 | 6 |
| **`neu_y_rieng`** | 0 | 0 | 0 | 0 | 0 | 0 | **2** | 2 |

---

## Ba tin model gắn sai (từ đối chiếu `30` tin chốt & rà soát mẫu `300` tin)

| Mã tin | Nhãn đúng / chốt | Model v1 gắn | Vì sao sai (bằng chứng kiểm tra trực tiếp) |
|---|---|---|---|
| `T01301` *(phiếu 30 tin)* | `coc_loc` | `tu_hoi` | Tin chỉ có đúng 2 chữ rời rạc `"phần pdf"`, không có động từ hay dấu hỏi. Model v1 suy diễn quá mức thành câu hỏi tìm tài liệu, trong khi tiêu chuẩn cặp quy ước cụm 1–2 chữ cụt lủn không rõ ý là `coc_loc`. |
| `T00938` *(mẫu 300 tin)* | `tu_hoi` | `ngoai_bai` | Tin viết bằng tiếng Trung (`"现在我们能从中吸取什么教训？"`, nghĩa là *"Giờ ta rút ra được bài học gì?"*). Model v1 mắc thiên kiến ngôn ngữ, thấy tiếng nước ngoài liền gắn `ngoai_bai` (*"Hỏi bằng tiếng nước ngoài"*) dù nội dung rõ ràng là hỏi bài. |
| `T01302` *(mẫu 300 tin)* | `dap_ngan` | `ngoai_bai` | Khi `Ducky Hay Hỏi` hỏi về chuẩn hóa NFC trong bài, học viên đáp `"TÔI KHÔNG BIẾT"` (`kieu = reply`). Đây là câu trả lời ngắn theo lượt hỏi của AI (`dap_ngan`), không phải chuyện ngoài bài. |

---

## Phân bố nhãn trên toàn bộ mẫu 300 tin (`work/3-labeling/labels.csv`)

### Bộ nhãn A — Mức chủ động & độ sâu (`n = 300`, chạy `gemini-2.5-flash` Prompt v1)
| Nhãn Bộ A | Số lượng | Tỷ lệ (%) | Ý nghĩa tổng hợp |
|---|---:|---:|---|
| `tu_hoi` | 110 | 36.7% | Tự gõ hỏi mới (nhóm lớn nhất). |
| `bam_nut` | 69 | 23.0% | Bấm nút sẵn trên slide/quiz (cần tách riêng để không tính nhầm vào tự hỏi). |
| `ngoai_bai` | 33 | 11.0% | Chuyện ngoài bài, chọc ghẹo AI, thử prompt injection. |
| `coc_loc` | 28 | 9.3% | Chào hỏi, gõ nhầm, 1–2 chữ không rõ ý. |
| `neu_y_rieng` | 25 | 8.3% | Nêu lập luận/ví dụ riêng — mức kiến tạo sâu nhất. |
| `hoi_sau` | 19 | 6.3% | Hỏi đào sâu nối tiếp ý trước. |
| `dap_ngan` | 16 | 5.3% | Đáp ngắn/chọn đáp án theo khuôn AI hỏi. |
| **Tổng** | **300** | **100.0%** | **Học sâu (`hoi_sau + neu_y_rieng`): `44 / 300 = 14.7%` \| Bị động/Tạp (`coc_loc + ngoai_bai + bam_nut`): `130 / 300 = 43.3%`** |

### Bộ nhãn B — Nhu cầu người học (`n = 300`)
| Nhãn Bộ B | Số lượng | Tỷ lệ (%) |
|---|---:|---:|
| `hieu_khai_niem` | 154 | 51.3% |
| `chao_hoi_tan_gau` | 40 | 13.3% |
| `trao_doi_ban_hoc_ai` | 31 | 10.3% |
| `dinh_huong_noi_dung` | 31 | 10.3% |
| `ngoai_le_lam_ho` | 26 | 8.7% |
| `huong_dan_bai_tap` | 18 | 6.0% |
| **Tổng (0% nhãn "khác")** | **300** | **100.0%** |
