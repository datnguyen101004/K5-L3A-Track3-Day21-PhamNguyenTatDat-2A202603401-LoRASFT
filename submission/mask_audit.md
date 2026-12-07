# Mask audit · A-0002 · decision 3/4

Người dùng: Lo lx-0260 bi tre, doi sang xe khac phu hop giup toi.

## Phần được tính loss (37 / 1194 token)

```text
<tool_call>
{"name": "assign_vehicle", "arguments": {"shipment_id": "LX-0260", "vehicle_id": "XL-89"}}
</tool_call><|im_end|>
```

## Phần bị loại khỏi loss (trích)

```text
"customer_id": "C-002", "origin_hub": "CT1", "dest_city": "Cần Thơ", "status": "in_transit", "cold_chain": 0, "weight_kg": 1800, "promised_date": "2027-03-13", "vehicle_id": "XL-90"}
</tool_response><|im_end|>
<|im_start|>assistant
<tool_call>
{"name": "find_vehicles", "arguments": {"hub": "CT1", "vehicle_type": "truck", "min_capacity_kg": 1800}}
</tool_call><|im_end|>
<|im_start|>user
<tool_response>
[{"vehicle_id": "XL-89", "type": "truck", "capacity_kg": 3000}, {"vehicle_id": "XL-87", "type": "truck", "capacity_kg": 5000}]
</tool_response><|im_end|>
<|im_start|>assistant
<think>

</think>


```

| Kiểm tra | Kết quả |
|---|---|
| Tool result có bị tính loss không | False |
| Prompt lúc inference là prefix của text training | True |
| Số token supervised theo mode | {'decision': 37, 'all-assistant': 106, 'everything': 1194} |
| Render cả trajectory: số lượt có prefix đúng | 1/4 |

## Nhận xét của bạn

Trong dòng này, `decision` tính loss trên 37/1.194 token (3,1%): lời gọi `assign_vehicle` và token dừng `<|im_end|>`, không tính loss trên các lời gọi trước đó. Hai kết quả tool vẫn được đọc như ngữ cảnh; ví dụ, danh sách xe rảnh cung cấp mã xe để chọn, nhưng sinh ra danh sách đó là nhiệm vụ của môi trường, không phải của model. Chế độ `everything` tính loss trên cả 1.194 token, kể cả kết quả tool, nên dạy model tự sinh lại quan sát thay vì chỉ ra quyết định. Prompt inference khớp tiền tố ở dòng đã tách, còn khi render cả trajectory chỉ khớp ở 1/4 lượt; vì vậy cần tách mỗi quyết định thành một dòng.
