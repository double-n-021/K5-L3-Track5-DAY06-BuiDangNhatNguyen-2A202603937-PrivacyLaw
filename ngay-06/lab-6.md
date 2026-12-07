# Lab 6 · Ghi kết quả · Bùi Đặng Nhật Nguyên · 2A202603937 (@double-n-021)

> Ghi đúng kết quả máy in ra. Mỗi "…" phải được thay trước khi chạy `python3 -m labkit`.

## Chu trình 1 · Cơ sở pháp lý

- Việc nhóm cãi nhau lâu nhất (mã H3 / H7), và kết luận sau khi chữa: `H7` (dùng số chuyến đã gộp theo quận để điều phối xe) và `H3` (đọc danh bạ gợi ý mời bạn bè có ô bật sẵn). Với `H7`, nếu đã tổng hợp thực sự không còn khả năng nhận dạng lại cá nhân thì thoát khỏi phạm vi dữ liệu cá nhân (cần kiểm bằng k-ẩn danh và l-đa dạng) và phục vụ điều phối theo `THOA_THUAN`. Với `H3`, dù có vẻ là tính năng xã hội phụ, ô tick sẵn vi phạm Nghị định 356/2025 Điều 6 khoản 3 và thu thừa dữ liệu người thứ ba nên kết luận `KHONG`.
- Một việc cùng dữ liệu nhưng khác mục đích thì khác kết luận (nêu cặp mã): Cặp `H1` và `H5` (cùng dùng dữ liệu hành trình chuyến đi và vị trí nhưng `H1` dùng điểm đón/trả để ghép tài xế và tính cước thì `DUOC` theo `THOA_THUAN`, còn `H5` bán lịch sử chuyến cho công ty bảo hiểm để định giá phí xe thì `KHONG` vì cấm mua bán dữ liệu cá nhân và thiếu cơ sở pháp lý); tương tự với cặp `H1` (`DUOC`) và `H2` (`KHONG` do dùng lịch sử chuyến để gửi SMS tiếp thị khi chưa có đồng ý).
- Màn hình đồng ý duy nhất hợp lệ, và điều kiện hỏng của màn hình C: Màn hình **B** là màn hình duy nhất hợp lệ (đáp ứng cả 5 điều kiện trong `ngay-06/dong-y.csv`). Màn hình **C** (bật nhận chuyến FaceCheck) hỏng điều kiện **tự nguyện (`tu_nguyen = khong`)** theo Luật 91/2025 Điều 9 khoản 2 và khoản 4 vì nếu bấm "Để sau" tài xế bị khóa nhận cuốc, không có quyền từ chối thực chất mà không mất sinh kế.

## Chu trình 2 · Yêu cầu của chủ thể

| Yêu cầu | Hạn thực hiện máy tính | Tình trạng máy in | Nhóm có đồng ý không |
|---|---|---|---|
| Y02 (xóa) | 05/12 (30 ngày) | phản hồi trễ 3 ngày | Đồng ý: `ngay_nhan = 2026-11-05`, hạn phản hồi 2 ngày làm việc là `09/11` nhưng phản hồi ngày `12/11` (trễ 3 ngày); hạn xóa có bên ngoài là 30 ngày (`05/12`), hoàn thành `04/12` |
| Y05 (phản đối dùng để huấn luyện) | 12/12 (15 ngày) | phản hồi trễ 1 ngày; CHƯA XONG, còn 4 ngày | Đồng ý: nhận `27/11`, hạn phản hồi 2 ngày làm việc là `01/12` (bỏ thứ Bảy, Chủ nhật `28-29/11`) nhưng phản hồi `02/12` (trễ 1 ngày); phạm vi `HUAN_LUYEN` chỉ chạm `tap_huan_luyen_goi_y` (`CASECO`) nên hạn thực hiện là 15 ngày (`12/12`), tính tới `08/12` còn 4 ngày |
| Y06 (rút đồng ý tiếp thị) | 23/12 (20 ngày) | CHƯA PHẢN HỒI · TRỄ; CHƯA XONG, còn 15 ngày | Đồng ý: nhận `03/12`, hạn phản hồi `07/12` (qua cuối tuần `05-06/12`), tính tới `08/12` đã trễ phản hồi; phạm vi `TIEP_THI` chạm 4 hệ thống gồm `cong_cu_sms` (`BEN_XU_LY`) và `danh_sach_quang_cao` (`BEN_THU_BA`) nên hạn thực hiện là 20 ngày (`23/12`) |
| Y08 (xóa) | 30/12 (30 ngày) | CHƯA XONG, còn 22 ngày | Đồng ý: nhận `30/11`, phản hồi `02/12` đúng hạn 2 ngày làm việc; xử lý 9 hệ thống gồm bên ngoài nên hạn 30 ngày (`30/12`), trừ `he_thong_ke_toan` giữ theo luật |

- Bản sao mà lineage cho thấy nhưng bản đồ ban đầu không có: `file_excel_doi_tac` (nhân viên xuất Excel từ `kho_phan_tich` gửi đối tác bảo hiểm tháng 9/2026 theo `du-lieu/lineage.csv`). Đã bổ sung `file_excel_doi_tac` vào `ngay-06/ban-do-muc-dich.csv` để xóa cả bản sao này và không còn cảnh báo bỏ sót.
- Khách Y02 đòi xóa, hệ thống nào phải giữ lại và vì sao: `he_thong_ke_toan` phải giữ lại chứng từ hóa đơn và giao dịch theo Luật Kế toán 88/2015/QH13 Điều 41 và Nghị định 174/2016/NĐ-CP Điều 13 (bắt buộc lưu trữ tối thiểu 10 năm), nhưng phải ngừng sử dụng bản ghi đó cho các mục đích khác như chăm sóc khách hàng hay tiếp thị; 9 nơi còn lại (`app_dat_xe`, `crm_cskh`, `cong_cu_sms`, `kho_phan_tich`, `danh_sach_quang_cao`, `ghi_am_tong_dai`, `tap_huan_luyen_goi_y`, `sao_luu`, `file_excel_doi_tac`) đều phải xóa.

## Chu trình 3 · k-ẩn danh

- Quy tắc khái quát cho bảng 12 dòng, k và l máy in: `"tuoi": {"khoang": 10}, "quan": "giu", "gioi_tinh": "giu"`; kết quả `scripts/kiem_an_danh.py` in `12 dòng · 4 nhóm · k = 3 · l = 1 · bỏ 0 dòng (0.0%)` -> `ĐẠT`.
- Nhóm nào vẫn lộ dù đã 3-ẩn danh, vì sao: Nhóm **`30–39 · Quận 3 · Nữ`** (3 dòng cuối trong `du-lieu/bang-12.csv`) vẫn lộ thông tin nhạy cảm dù đạt 3-ẩn danh, vì cả 3 hành khách trong nhóm đều có cùng một giá trị `diem_den` là **`Bệnh viện Ung bướu`** (`l = 1`). Kẻ tấn công chỉ cần biết tuổi nằm trong `30–39`, sống ở `Quận 3` và giới tính `Nữ` sẽ suy ra chắc chắn 100% họ đi Bệnh viện Ung bướu (**tấn công đồng nhất / Homogeneity Attack**).
- (Mở rộng, nếu làm) quy tắc cho tập 300 chuyến, k, l, tỷ lệ dòng bị bỏ: Đã kiểm thử bằng script trên `du-lieu/chuyen-di-cong-bo.csv` (`k = 5, l = 2, bo_nhom_nho = true, bo_toi_da = 0.05`) với quy tắc `"tuoi": {"khoang": 15, "tren": 60}, "quan": {"vung": true}, "gioi_tinh": "bo"`: kết quả tạo `12` nhóm, đạt **`k = 6`**, **`l = 3`**, bỏ **`8/300` dòng (`2.7% <= 5%`)**. (Ghi chú: file `ngay-06/khai-quat.json` giữ cấu hình bảng 12 dòng đúng theo yêu cầu nộp chính của `RUBRIC.md`).

## Lab 6 · DPIA

- Số chặng ra nước ngoài máy tìm được: `3` chặng (`kho_tai_xe -> facecheck_sg`, `kho_tai_xe -> sao_luu_dam_may_sg`, `app_tai_xe -> sdk_phan_tich_ngoai`) · số trường thu thừa: `2` trường (`danh_ba_dien_thoai`, `danh_sach_ung_dung`).
- Rủi ro còn lại cao nhất sau biện pháp: `3` (tại rủi ro `R1` lộ ảnh khuôn mặt/CCCD từ máy chủ nhà cung cấp hoặc sao lưu Singapore, mức hại tối đa vẫn là 3 dù khả năng giảm từ 2 xuống 1) · kết luận trong `dpia.md`: `DUNG`.
- Câu hỏi nhóm muốn gửi Pháp chế: (1) Tài xế đối tác ký hợp đồng hợp tác với CaseCo có bị coi là "người lao động" theo Bộ luật Lao động và thuộc phạm vi Điều 25 khoản 3 Luật 91/2025/QH15 về giám sát công nghệ tại nơi làm việc không? (2) Nếu màn hình C không tự nguyện, mục đích FaceCheck chống cho mượn tài khoản có đủ căn cứ áp dụng Điều 19 khoản 1 điểm d (thực hiện thỏa thuận) đối với dữ liệu sinh trắc học không? (3) Điều khoản FaceCheck giữ ảnh đầu vào 90 ngày và huấn luyện mô hình riêng có khiến họ thành Bên kiểm soát độc lập hay không? (4) DPIA đạt và tuân thủ Luật 91/NĐ 356 đã đủ để chạy FaceCheck/SafeScore theo Luật Trí tuệ nhân tạo 134/2025 chưa? (5) Nghĩa vụ kỹ thuật với trọng số mô hình AI khi người dùng phản đối hoặc rút đồng ý (như `Y05`) xử lý tới mức nào?

## Ghi nguồn hỗ trợ AI và Kiểm chứng nhóm (theo RULES.md)

- Công cụ AI hỗ trợ nháp ban đầu bản phân tích điều khoản, cấu trúc bảng CSV (`co-so-phap-ly.csv`, `dong-y.csv`, `ban-do-muc-dich.csv`, `luong-du-lieu.csv`, `muc-dich.csv`, `rui-ro.csv`), kịch bản `khai-quat.json` và khung văn bản `dpia.md`, `dpia-nhap.md`, `charter-v0.md`.
- Nhóm đã tự kiểm chứng lại toàn bộ bằng cách: đối chiếu trực tiếp với `docs/handouts/16-huong-dan-lab-6.md`, `du-lieu/mo-ta-tinh-nang.md`, `du-lieu/sdk-thu-thap.csv`, `du-lieu/lineage.csv`, `du-lieu/man-hinh-dong-y.md`, bảng lịch sử Day 03/05 và chạy xác nhận đầu ra thực tế từ 5 script (`kiem_co_so.py`, `kiem_dong_y.py`, `kiem_yeu_cau.py`, `kiem_an_danh.py`, `kiem_dpia.py`) cùng `python -m labkit --capstone`.
- Lưu ý đối chiếu văn bản gốc: `docs/handouts/16-huong-dan-lab-6.md` có lỗi đánh máy ghi `BAO_VE_TINH_MANG` là "Điều 19 khoản 1 điểm d điểm a", trong khi `scripts/_chung.py` ghi `Điều 19.1.a` và `THOA_THUAN` là `Điều 19.1.d`; các điều khoản chưa xác minh bản ký chính thức (như Luật Trí tuệ nhân tạo 134/2025 và phạm vi miễn DPIA Điều 41 NĐ 356) đều giữ nhãn `[CẦN PHÁP CHẾ XÁC NHẬN]`.

**Kết luận:** Dừng triển khai bản 0.9 của FaceCheck và SafeScore (`DUNG`) do còn 2 mục đích thiếu cơ sở pháp lý (`P2`, `P4`), thu thừa `danh_ba_dien_thoai` và `danh_sach_ung_dung`, chuyển dữ liệu nhạy cảm ra nước ngoài chưa có Hồ sơ Mẫu 09 và thiếu cơ chế khiếu nại tự động minh bạch; chỉ xem xét lại sau khi hoàn thành đủ 6 điều kiện tiên quyết nêu tại mục 6 của `ngay-06/dpia.md`.
