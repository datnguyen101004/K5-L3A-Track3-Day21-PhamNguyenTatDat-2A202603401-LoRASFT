# LAB 21 · Báo cáo (1 trang)

Sinh viên: **Phạm Nguyễn Tất Đạt** · MSSV: **2A202603401** · Lớp: **L3A** · Bài cá nhân

Đường: **LogiX** · Model: `Qwen/Qwen3-0.6B` · Máy chạy: **Google Colab Pro (NVIDIA L4, bf16)**

Repo: `K5-L3A-Track3-Day21-PhamNguyenTatDat-2A202603401-LoRASFT` · Công cụ AI đã dùng: ChatGPT, Antigravity (hỗ trợ chạy lệnh và tổng hợp số liệu từ `results/`)

## 1 · Mask audit
Ở `A-0002` (decision 3/4), chế độ `decision` chỉ tính loss trên lời gọi `assign_vehicle` và `<|im_end|>`: **37 / 1.194 token (3,1%)** (`all-assistant`: 106, `everything`: 1.194). Kết quả tool bị loại khỏi loss vì đó là quan sát từ môi trường; prompt inference khớp tiền tố của dòng train (`prompt_alignment_ok = true`). Xem [mask audit](mask_audit.md) và [mask_audit.json](../results/mask_audit.json).

## 2 · Train
Dữ liệu ([data_split.json](../results/data_split.json)): **1.058 → 782 PASS → 727 trajectory** sau khử trùng; tách riêng contract `tool` thu được **1.040 dòng train** từ **360 `task_id`** (trùng dev = **0**), tổng **1.118.648** token, trong đó **34.400** token mang loss (**3,08%**), độ dài p50 = 1.068, p95 = 1.329, max = 1.428.

Cấu hình: LoRA `r=16`, `α=32`, `dropout=0.05`, `all-linear`, `lr=2e-4`, `1 epoch`, `effective_batch=8`, `max_length=1536`, `seed=21`, `bf16` trên NVIDIA L4. Tham số train: **10.092.544 / 606.142.464 (1,67%)**; **130 step** trong **332,5 giây (5,5 phút)**; training loss giảm từ `0.6802` (step 5) xuống `0.0052` (step 130). Không dùng loss để kết luận chất lượng task mà kiểm chứng trên tập dev ở mục 3.

## 3 · Base vs adapted (`DEV_LIMIT = 20` mỗi contract, `k = 3`, tất cả `live`)

| run | contract | mode | pass^1 | pass^k | format | prompt tok/call | tok/solved | label |
|---|---|---|---|---|---|---|---|---|
| `base-tool-zero` | tool | zero | 0.20 | 0.20 | 1.00 | 944 | 8435 | live |
| `base-tool-few` | tool | few | 0.40 | 0.40 | 1.00 | 1917 | 9893 | live |
| `adapted-tool-zero` | tool | zero | **1.00** | **1.00** | 1.00 | 1037 | **3052** | live |
| `base-sql-few` (regression) | sql | few | 0.32 | 0.20 | 0.72 | 471 | 1594 | live |
| `adapted-sql-few` (regression) | sql | few | 0.47 | 0.45 | 1.00 | 471 | 1094 | live |

**Kết luận ([compare.json](../results/compare.json), [summary.md](../results/summary.md)):** Baseline mạnh nhất của base là `few` (`pass^k = 0.40`, `9.893` tok/solved). Adapter chạy `zero` thắng rõ rệt với `pass^k = 1.00` (+0.60) và giảm ~69% chi phí token còn `3.052` tok/solved. Trên contract B (SQL, không train), `pass^k` tăng từ `0.20` lên `0.45` (`delta = +0.25`, `format` tăng `0.72 → 1.00`), chứng tỏ fine-tune không gây regression mà còn cải thiện tuân thủ format SQL.

## 4 · Export GGUF và round-trip (`export.json`)

Kiểm tra trên cùng 20 task dev (`k = 3`, `same_task_ids = true`, `template_kwargs_sent = true`), chat template có mặt trong GGUF (`template_in_gguf = true`, 4.168 ký tự):

| Phiên bản | Kích thước (MB) | pass^1 | pass^k | format |
|---|---|---|---|---|
| `adapted (HF, trước export)` | — | 1.00 | 1.00 | 1.00 |
| `n21-f16.gguf` | 1198.2 | 1.00 | 1.00 | 1.00 |
| `n21-Q8_0.gguf` | 639.4 | 1.00 | 1.00 | 1.00 |
| `n21-Q4_K_M.gguf` | 396.7 | 1.00 | 1.00 | 1.00 |

Export và lượng tử hoá (kể cả `Q4_K_M` giảm ~3 lần dung lượng so với `f16`) giữ nguyên **pass^k = 1.00**, không làm mất điểm so với bản HF.

**Link Adapter & GGUF:** https://drive.google.com/drive/folders/1hTgjEbNv-Rxw04N42bwj59XZS1bJpxHY?usp=sharing (Google Drive — `n21-lora/`, `n21-f16.gguf`, `n21-Q8_0.gguf`, `n21-Q4_K_M.gguf`, chia sẻ công khai).

## 5 · Giới hạn
- Do hạn chế thời gian, phần đánh giá bước 3 và round-trip bước 4 chạy trên lát dev `DEV_LIMIT = 20` task mỗi contract thay vì toàn bộ 60 task dev.
- Toàn bộ các lượt train, so sánh và export đều chạy `live` trên GPU NVIDIA L4 của Google Colab Pro.
