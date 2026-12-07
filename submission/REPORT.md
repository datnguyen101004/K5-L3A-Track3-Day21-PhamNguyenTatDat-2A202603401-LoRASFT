# LAB 21 · Báo cáo (1 trang)

Sinh viên: **Phạm Nguyễn Tất Đạt** · MSSV: **2A202603401** · Lớp: **L3A** · Bài cá nhân

Đường: **LogiX** · Model: `Qwen/Qwen3-0.6B` · Máy chạy kiểm tra dữ liệu: Windows/CPU

Repo: `K5-L3A-Track3-Day21-PhamNguyenTatDat-2A202603401-LoRASFT` · Công cụ AI đã dùng: ChatGPT (hỗ trợ chạy lệnh và tổng hợp bằng chứng)

## 1 · Mask audit
Ở `A-0002`, mask `decision` chỉ tính loss trên lời gọi `assign_vehicle` và token kết thúc: **37/1.194 token (3,1%)**. Kết quả tool là ngữ cảnh, không phải đích dự đoán; prompt inference khớp tiền tố của dòng train. Xem [mask audit](mask_audit.md) và [JSON gốc](../results/mask_audit.json).

## 2 · Train
[Kiểm tra dữ liệu](../results/data_split.json): **1.058 → 782 PASS → 727 trajectory sau khử trùng** trên cả hai contract. Dùng riêng tool-call thu được **1.040 dòng train** từ **360 `task_id`**, giao với dev bằng **0**. Sau tokenize, **3,08%** token mang loss, chiều dài p95 là **1.329** token.

Cấu hình dự kiến: LoRA `r=16`, `α=32`, `all-linear`, LR `2e-4`, 1 epoch. Đã dựng đầy đủ corpus; chưa có adapter hoặc thời gian train. Không dùng training loss để kết luận model làm đúng task: checker đánh giá kết quả tác vụ trên dev.

## 3 · Base vs adapted

Chưa đo `pass^k` hoặc token/lượt PASS, nên chưa kết luận adapted thắng hay thua. Thiết kế chạy: chọn baseline tốt hơn giữa base `zero` và `few`, so với adapted `zero` trên cùng task ID và `k=3`. Regression dùng SQL chưa được train, cùng prompt `few` cho base và adapted.

## 4 · Export
Chưa có `export.json` hoặc link adapter/GGUF. Sau khi có adapter, merge rồi xuất f16, Q8_0 và Q4_K_M; kiểm tra template trong GGUF và chạy lại đúng lát dev để so với HF trước export.

## 5 · Giới hạn và cách chạy tiếp

Môi trường PyTorch hiện dùng CPU; lần cài PyTorch CUDA và lần tải checkpoint cục bộ chưa hoàn tất. Dùng [notebook Colab](../notebooks/Lab21_colab.ipynb) trên **T4 GPU** để chạy smoke, train, so sánh và export. Sao chép các file `results/` và metadata train từ Colab, rồi cập nhật các mục trên từ kết quả thật; tải adapter/GGUF lên Drive hoặc HF và ghi link trước khi nộp.
