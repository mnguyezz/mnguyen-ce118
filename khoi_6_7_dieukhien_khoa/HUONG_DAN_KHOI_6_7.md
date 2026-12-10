# Tài liệu Thiết kế Khối 6 & Khối 7 — Đồ án CE118 (Khóa số điện tử)

**Phụ trách:** Minh Nguyện  
**Phần mềm:** Quartus II 13.0 SP1 (Pure Schematic `.bdf` + `.bsf`)  
**Thiết bị mục tiêu:** Cyclone II `EP2C35F672C6` (DE2)

---

## 1. Danh sách file trong dự án `C:\CE118_1\DOAN_CE118`

| Tên file | Mô tả |
| :--- | :--- |
| `doan_ce118.qpf`, `khoi6_7_top.qsf` | File dự án Quartus II 13.0 SP1 |
| `khoi6_fsm_control.bdf` / `.bsf` | **Khối 6:** Máy trạng thái điều khiển trung tâm (FSM) |
| `khoi7_lock_display.bdf` / `.bsf` | **Khối 7:** Khối Khóa (Relay) & Hiển thị (LED, Buzzer, LED 7 đoạn) |
| `khoi6_7_top.bdf` / `.bsf` | Mạch ghép hoàn chỉnh Khối 6 + Khối 7 (dùng để mô phỏng và ghép với nhóm) |
| `test_khoi6_7.vwf` | File mô phỏng sóng Waveform kiểm tra đủ 10 kịch bản |

---

## 2. Thiết kế Khối 6: Điều khiển trung tâm (`khoi6_fsm_control`)

### 2.1. Bảng mã hóa 4 trạng thái (dùng 2 D-Flip-Flop: `Q1`, `Q0`)

| Trạng thái | `Q1 Q0` | Ý nghĩa | Ký tự trên LED 7 đoạn |
| :--- | :---: | :--- | :---: |
| **`S0_IDLE`** | `00` | Khóa đang đóng, chờ người dùng nhập mật khẩu | **`L`** (Lock) |
| **`S1_WRONG`** | `01` | Mật khẩu sai (1 chu kỳ): kích xung tăng bộ đếm sai (`ERR_INC=1`), xóa đệm nhập (`INPUT_CLR=1`) | **`E`** (Error) |
| **`S2_UNLOCKED`** | `10` | Mở khóa thành công: mở chốt (`DOOR_UNLOCK=1`), xóa đếm sai (`ERR_RST=1`), chạy đếm ngược tự khóa (`TIMER_START=1`) | **`O`** (Open) |
| **`S3_LOCKOUT`** | `11` | Khóa phạt & báo động (sai đủ 5 lần): khóa bàn phím (`KEYPAD_LOCK=1`), bật báo động (`ALARM_ON=1`), đếm ngược thời gian phạt (`TIMER_START=1`) | **`A`** (Alarm) |

### 2.2. Bảng chuyển trạng thái (State Transition)

Đặt tín hiệu kiểm tra: `CHECK = ENTER · INPUT_FULL`.  
Khi `RST = 1` (tích cực cao), chân `CLRN = NOT(RST) = 0` đưa ngay FSM về **`S0_IDLE (00)`**.

| Trạng thái hiện tại | Điều kiện ngõ vào | Trạng thái kế tiếp |
| :--- | :--- | :--- |
| **`S0_IDLE (00)`** | `ERR_MAX = 1` | **`S3_LOCKOUT (11)`** |
| **`S0_IDLE (00)`** | `ERR_MAX = 0`, `CHECK = 1`, `MATCH = 1` | **`S2_UNLOCKED (10)`** |
| **`S0_IDLE (00)`** | `ERR_MAX = 0`, `CHECK = 1`, `MATCH = 0` | **`S1_WRONG (01)`** |
| **`S0_IDLE (00)`** | Các trường hợp còn lại | **`S0_IDLE (00)`** |
| **`S1_WRONG (01)`** | `ERR_MAX = 1` | **`S3_LOCKOUT (11)`** |
| **`S1_WRONG (01)`** | `ERR_MAX = 0` | **`S0_IDLE (00)`** |
| **`S2_UNLOCKED (10)`** | `TIME_UP = 1` hoặc `LOCK_BTN = 1` | **`S0_IDLE (00)`** |
| **`S2_UNLOCKED (10)`** | `TIME_UP = 0` và `LOCK_BTN = 0` | **`S2_UNLOCKED (10)`** |
| **`S3_LOCKOUT (11)`** | `TIME_UP = 1` | **`S0_IDLE (00)`** |
| **`S3_LOCKOUT (11)`** | `TIME_UP = 0` | **`S3_LOCKOUT (11)`** |

### 2.3. Phương trình hàm logic rút gọn của Khối 6

- Giải mã trạng thái:
  - `is_S0 = Q1' · Q0'`
  - `is_S1 = Q1' · Q0`
  - `is_S2 = Q1 · Q0'`
  - `is_S3 = Q1 · Q0`
- Ngõ vào 2 D-Flip-Flop:
  - `D1 = (Q1' · ERR_MAX) + (is_S0 · ERR_MAX' · CHECK · MATCH) + (is_S2 · TIME_UP' · LOCK_BTN') + (is_S3 · TIME_UP')`
  - `D0 = (Q1' · ERR_MAX) + (is_S0 · ERR_MAX' · CHECK · MATCH') + (is_S3 · TIME_UP')`
- Các tín hiệu ngõ ra điều khiển:
  - `DOOR_UNLOCK = is_S2`
  - `ALARM_ON = is_S3`
  - `KEYPAD_LOCK = Q1 + Q0` (chỉ mở bàn phím khi ở `S0_IDLE`)
  - `ERR_INC = is_S1`
  - `ERR_RST = is_S2 + (is_S3 · TIME_UP)`
  - `TIMER_START = Q1` (chạy đếm ngược khi `S2_UNLOCKED` hoặc `S3_LOCKOUT`)
  - `INPUT_CLR = CLEAR + KEYPAD_LOCK`
  - `STATE_OUT[1..0] = {Q1, Q0}`

---

## 3. Thiết kế Khối 7: Khối Khóa & Hiển thị (`khoi7_lock_display`)

### 3.1. Điều khiển chốt khóa, LED trạng thái & Còi báo (Buzzer)
- `LOCK_RELAY = DOOR_UNLOCK` (`1` = mở chốt khóa điện từ, `0` = đóng khóa)
- `LED_GREEN = DOOR_UNLOCK` (sáng xanh khi mở khóa)
- `LED_RED = (DOOR_UNLOCK' · ALARM_ON') + (ALARM_ON · BLINK_CLK)`
  - Khóa đóng (`S0`) / Sai (`S1`): sáng đỏ cố định
  - Mở khóa (`S2`): tắt đỏ
  - Báo động (`S3`): **nhấp nháy đỏ** theo nhịp `BLINK_CLK`
- `LED_ERR = S1' · S0` (sáng đèn báo lỗi khi vừa nhập sai `S1_WRONG`)
- `BUZZER = (S1' · S0) + (ALARM_ON · BLINK_CLK)` (kêu bíp ngắn khi sai 1 lần; kêu bíp liên tục theo `BLINK_CLK` khi báo động sai 5 lần)

### 3.2. Giải mã LED 7 đoạn `HEX_SEG[6..0]` (Active-Low chuẩn kit DE2: `0` = sáng, `1` = tắt)

| `STATE_OUT[1..0]` | Ký tự | `a[0]` | `b[1]` | `c[2]` | `d[3]` | `e[4]` | `f[5]` | `g[6]` | Mã Hex |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| `00` (`S0_IDLE`) | **`L`** | `1` | `1` | `1` | `0` | `0` | `0` | `1` | `0x47` |
| `01` (`S1_WRONG`) | **`E`** | `0` | `1` | `1` | `0` | `0` | `0` | `0` | `0x06` |
| `10` (`S2_UNLOCKED`) | **`O`** | `0` | `0` | `0` | `0` | `0` | `0` | `1` | `0x40` |
| `11` (`S3_LOCKOUT`) | **`A`** | `0` | `0` | `0` | `1` | `0` | `0` | `0` | `0x08` |

Phương trình rút gọn cực gọn (chỉ cần 2 cổng `NOT`, 2 cổng `AND2` và `GND`):
- `HEX_SEG[0] (a) = S1' · S0'`
- `HEX_SEG[1] (b) = S1'`
- `HEX_SEG[2] (c) = S1'`
- `HEX_SEG[3] (d) = S1 · S0`
- `HEX_SEG[4] (e) = 0 (GND)`
- `HEX_SEG[5] (f) = 0 (GND)`
- `HEX_SEG[6] (g) = S0'`

---

## 4. Cách mở, biên dịch, mô phỏng và xuất `.pdf` trên Quartus II 13.0 SP1

1. Mở **Quartus II 13.0sp1** → `File → Open Project...` → chọn `C:\CE118_1\DOAN_CE118\doan_ce118.qpf`.
2. Bấm **Start Compilation** (hoặc `Ctrl + L`) để biên dịch toàn mạch.
3. Mở file `test_khoi6_7.vwf` → chọn **Simulation → Run Functional Simulation** để xem dạng sóng kiểm chứng đủ các trường hợp:
   - `0–40ns`: Reset → `STATE_OUT = 00`, `HEX_SEG = 47h ('L')`, `LED_RED = 1`.
   - `80–120ns`: Nhập đúng mật khẩu → `STATE_OUT = 10`, `LOCK_RELAY = 1`, `LED_GREEN = 1`, `HEX_SEG = 40h ('O')`, `ERR_RST = 1`, `TIMER_START = 1`.
   - `160–200ns`: Bấm `LOCK_BTN = 1` → đóng cửa về `00 ('L')`.
   - `200–320ns`: Mở khóa lại rồi `TIME_UP = 1` → tự động đóng khóa về `00 ('L')`.
   - `320–400ns`: Nhập sai (chưa đủ 5 lần) → `STATE_OUT = 01`, `ERR_INC = 1`, `LED_ERR = 1`, `BUZZER = 1`, `HEX_SEG = 06h ('E')` rồi quay về `00`.
   - `440–680ns`: Nhập sai lần 5 (`ERR_MAX = 1`) → vào `STATE_OUT = 11`, `ALARM_ON = 1`, `KEYPAD_LOCK = 1`, `HEX_SEG = 08h ('A')`, `LED_RED` & `BUZZER` nhấp nháy theo `BLINK_CLK`. Khi `TIME_UP = 1` → xuất `ERR_RST = 1` và quay về `00`.
4. **Xuất file `.pdf` gửi lên Git cho nhóm xem:** Mở từng file `.bdf` → `File → Print...` → chọn máy in **Microsoft Print to PDF** → lưu vào thư mục.
