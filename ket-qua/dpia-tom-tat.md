# Tóm tắt DPIA (máy sinh)

```mermaid
flowchart LR
    n0["app_tai_xe"] -->|"tai_xe_id, anh_khuon_mat, thoi_diem_quet ⚠"| n1["kho_tai_xe"]
    n1["kho_tai_xe"] ==>|"tai_xe_id, anh_khuon_mat, anh_cccd ⚠"| n2["facecheck_sg"]
    n2["facecheck_sg"] -->|"tai_xe_id, vector_khuon_mat, ket_qua_khop, thoi_diem_quet ⚠"| n1["kho_tai_xe"]
    n0["app_tai_xe"] -->|"tai_xe_id, toa_do_gps, toc_do, gia_toc ⚠"| n1["kho_tai_xe"]
    n1["kho_tai_xe"] -->|"tai_xe_id, diem_an_toan, muc_uu_tien"| n3["he_thong_xep_chuyen"]
    n1["kho_tai_xe"] -->|"tai_xe_id, ho_ten, diem_an_toan, thu_nhap_tuan"| n4["bo_phan_thuong_ky_luat"]
    n1["kho_tai_xe"] ==>|"tai_xe_id, anh_khuon_mat, vector_khuon_mat, anh_cccd, toa_do ⚠"| n5["sao_luu_dam_may_sg"]
    n0["app_tai_xe"] ==>|"danh_ba_dien_thoai, danh_sach_ung_dung ⚠"| n6["sdk_phan_tich_ngoai"]
```

Mũi tên đậm: ra nước ngoài · ⚠: có dữ liệu nhạy cảm

- Dữ liệu nhạy cảm trong luồng: anh_cccd, anh_khuon_mat, danh_sach_ung_dung, toa_do_gps, vector_khuon_mat
- Ra nước ngoài: kho_tai_xe → facecheck_sg (3 trường, nhạy cảm: anh_khuon_mat, anh_cccd)
- Ra nước ngoài: kho_tai_xe → sao_luu_dam_may_sg (6 trường, nhạy cảm: anh_khuon_mat, vector_khuon_mat, anh_cccd, toa_do_gps)
- Ra nước ngoài: app_tai_xe → sdk_phan_tich_ngoai (2 trường, nhạy cảm: danh_sach_ung_dung)
-   → cần hồ sơ đánh giá tác động chuyển dữ liệu cá nhân ra nước ngoài (báo cáo Mẫu số 09, nộp kèm Mẫu 01a/01b; Nghị định 356/2025, Điều 18), gửi cơ quan chuyên trách của Bộ Công an (A05) trong 60 ngày kể từ ngày đầu tiên chuyển (Luật 91, Điều 20)
- Thu thập nhưng không mục đích nào cần (tối thiểu hóa): danh_ba_dien_thoai, danh_sach_ung_dung
