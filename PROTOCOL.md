# Giao thức Smart Room (backend ⇄ ESP32), bản v1.1



## Kết nối

- ESP32 là **TCP server**, cổng **3333**, IP tĩnh **192.168.50.2** (mask 255.255.255.0). Laptop đặt **192.168.50.1/24**.
- Một lúc phục vụ **1 client** (backend). Mỗi tin nhắn là **một dòng ASCII kết thúc bằng `\n`**, tối đa 63 ký tự.
- Tên lệnh không phân biệt hoa thường; phần sau dấu `:` giữ nguyên.

## Backend → ESP32 (lệnh)

| Lệnh | Tác dụng | Phản hồi |
|---|---|---|
| `L1_ON` / `L1_OFF` | Đèn 1 (D11, IO2) | `OK` + `STATE:...` |
| `L2_ON` / `L2_OFF` | Đèn 2 (D12, IO15) | `OK` + `STATE:...` |
| `FAN_ON` / `FAN_OFF` | Yêu cầu bật/tắt quạt (board chưa có mạch điều khiển quạt) | `OK` + `STATE:...` |
| `MSG:<nội dung>` | Hiện lên LCD **10 giây**, ≤ 32 ký tự ASCII, chiếm cả 2 dòng (16 ký tự/dòng). Đang báo gas/nhiệt thì cảnh báo được ưu tiên | `OK` |
| `SET_GAS_TH:<0..4095>` | Đặt ngưỡng báo khí gas (ADC thô), đổi ngay khi đang chạy | `OK` + `STATE:...` |
| `GET_STATUS` | Hỏi trạng thái | `STATE:...` |
| `PING` | Kiểm tra kết nối | `PONG` |

Lệnh sai: `ERR:UNKNOWN_CMD`, `ERR:EMPTY`, `ERR:TOO_LONG`, `ERR:BAD_VALUE`. `OK`/`ERR` chỉ dùng để trả lời lệnh, ESP32 không tự gửi.

## ESP32 → Backend

| Dòng | Khi nào gửi |
|---|---|
| `DATA:T=28.5,H=65.0,GAS=312` | Mỗi **2 giây**, khi cả DHT11 và MQ-2 còn dữ liệu mới. T: °C, H: %, GAS: ADC thô 0–4095 |
| `FAULT:DHT=1,GAS=0` | Thay cho `DATA` khi cảm biến nào mất dữ liệu (1 = lỗi) |
| `STATE:L1=1,L2=0,FAN=0,TH=2000,ALM=0,HOT=0,FANPWR=0` | Ngay khi client kết nối, sau mỗi lệnh đổi trạng thái, **và tự đẩy khi có gì đổi** (kể cả do nút nhấn/cảnh báo trên board) |
| `ALARM:GAS=1,VAL=2150` / `ALARM:GAS=0,VAL=1700` | Khi khí gas vượt ngưỡng / về mức an toàn, gửi ngay trước dòng `STATE` |

Trường trong `STATE`: `L1`, `L2`, `FAN` là trạng thái yêu cầu; `TH` là ngưỡng gas hiện tại; `ALM` là cảnh báo gas; `HOT` là cảnh báo nhiệt độ cao (> 40 °C); `FANPWR` là quạt đang thực sự có điện (đọc IO14, 1 = có điện).

## Quy tắc báo động 

- Gas báo khi ADC **> ngưỡng**, hết báo khi ADC **< ngưỡng trừ 10 %**. Còi kêu khi `ALM=1` hoặc `HOT=1`, LCD dòng 2 hiện `GAS`/`HOT`.
- Cảnh báo chạy trên board, **không phụ thuộc** dashboard hay mạng.

## Thử bằng tay

PuTTY, chọn *Raw*, IP 192.168.100.2, cổng 3333. Kết nối xong sẽ thấy ngay một dòng `STATE:...`. Gõ `PING` + Enter, nhận `PONG`.
