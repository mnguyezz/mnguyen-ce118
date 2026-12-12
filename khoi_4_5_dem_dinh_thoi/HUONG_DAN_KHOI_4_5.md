# Tài liệu Thiết kế Khối 4 & Khối 5 — Đồ án CE118 (Khóa số điện tử)

**Phụ trách:** Hoàng Phong  
**Phần mềm:** Quartus II 13.0 SP1 (Pure Schematic `.bdf` + `.bsf`)  
**Thiết bị mục tiêu:** Cyclone II `EP2C35F672C6` (DE2)

---

## 1. Danh sách file trong thư mục `khoi_4_5_dem_dinh_thoi/`

| Tên file | Mô tả |
| :--- | :--- |
| `doan_ce118_k45.qpf`, `khoi4_5_top.qsf` | File dự án Quartus II 13.0 SP1 |
| `khoi4_err_counter.bdf` / `.bsf` | **Khối 4:** Bộ đếm số lần nhập sai (0 → 5, bão hòa tại 5, xuất `ERR_MAX`) |
| `khoi5_timer_countdown.bdf` / `.bsf` | **Khối 5:** Bộ định thời đếm ngược (5 → 0, xuất `TIME_UP`) + chia tần `BLINK_CLK` |
| `khoi4_5_top.bdf` / `.bsf` | Mạch ghép hoàn chỉnh Khối 4 + Khối 5 (dùng để mô phỏng và ghép với nhóm) |
| `test_khoi4_5.vwf` | File mô phỏng sóng Waveform kiểm tra đầy đủ các kịch bản Khối 4 & Khối 5 |

---

## 2. Thiết kế Khối 4: Bộ đếm số lần nhập sai (`khoi4_err_counter`)

### 2.1. Bảng chân tín hiệu
| Tên chân | Chiều | Độ rộng | Ý nghĩa |
| :--- | :---: | :---: | :--- |
| `CLK` | Input | 1 bit | Xung nhịp hệ thống |
| `RST` | Input | 1 bit | Reset bất đồng bộ toàn khối về `0` (Active High = `1`) |
| `ERR_INC` | Input | 1 bit | `1` = tăng bộ đếm sai lên `+1` ở cạnh lên `CLK` (từ Khối 6) |
| `ERR_RST` | Input | 1 bit | `1` = reset đồng bộ bộ đếm sai về `0` (khi nhập đúng hoặc hết giờ phạt) |
| `ERR_MAX` | Output | 1 bit | `1` = đã nhập sai đủ **5 lần** (`ERR_CNT = 101`) |
| `ERR_CNT[2..0]` | Output | 3 bit | Số lần nhập sai hiện tại (`0` đến `5`) |

### 2.2. Phương trình logic rút gọn (dùng 3 D-Flip-Flop: `C2, C1, C0`)
- Reset bất đồng bộ: `CLRN = NOT(RST)`, `PRN = VCC` → khi `RST = 1` đưa ngay `C2 C1 C0 = 000`.
- Cờ đạt ngưỡng 5 lần sai (`101`):
  - `ERR_MAX = C2 · C0`
- Tín hiệu cho phép tăng đếm (chỉ tăng khi `ERR_INC = 1` và chưa đạt 5 → **bão hòa tại 5**, không tràn về 0):
  - `inc0 = ERR_INC · ERR_MAX'`
  - `inc1 = inc0 · C0`
  - `inc2 = inc0 · C1 · C0`
- Ngõ vào 3 D-Flip-Flop (có reset đồng bộ `ERR_RST` để tránh vòng lặp tổ hợp khi ghép với Khối 6):
  - `D0 = ERR_RST' · (C0 ⊕ inc0)`
  - `D1 = ERR_RST' · (C1 ⊕ inc1)`
  - `D2 = ERR_RST' · (C2 ⊕ inc2)`

---

## 3. Thiết kế Khối 5: Bộ định thời đếm ngược & Chia tần (`khoi5_timer_countdown`)

### 3.1. Bảng chân tín hiệu
| Tên chân | Chiều | Độ rộng | Ý nghĩa |
| :--- | :---: | :---: | :--- |
| `CLK` | Input | 1 bit | Xung nhịp hệ thống |
| `RST` | Input | 1 bit | Reset bất đồng bộ (`TIMER_VAL = 5`, `BLINK_CLK = 0`) |
| `TIMER_START` | Input | 1 bit | `1` = bắt đầu/duy trì đếm ngược (`S2_UNLOCKED` hoặc `S3_LOCKOUT`); `0` = nạp lại giá trị đầu |
| `TIME_UP` | Output | 1 bit | `1` = đếm ngược về `0` (trong lúc `TIMER_START = 1`) |
| `BLINK_CLK` | Output | 1 bit | Xung chia tần (`CLK / 2`) cấp cho Khối 7 nhấp nháy LED đỏ & còi báo động |
| `TIMER_VAL[3..0]` | Output | 4 bit | Giá trị đếm ngược hiện tại (`5 → 4 → 3 → 2 → 1 → 0`) |

> **Lưu ý về thời gian đếm ngược khi mô phỏng vs. nạp kit DE2:**  
> Để quan sát trọn vẹn quá trình đếm ngược trên Waveform `.vwf`, bộ đếm ngược được nạp giá trị **`5` (`0101`)** và đếm theo xung `CLK`. Khi nạp thực tế lên kit DE2 (50 MHz), chỉ cần đặt thêm bộ chia tần 50 MHz → 1 Hz cấp vào `CLK` (hoặc chỉnh giá trị nạp ban đầu) mà không đổi giao tiếp chân.

### 3.2. Phương trình logic rút gọn (4 DFF đếm ngược `T3..T0` + 1 DFF chia tần `DIV0`)
- Reset bất đồng bộ về `0101` (`5`):
  - `T2, T0`: nối `PRN = NOT(RST)`, `CLRN = VCC` → về `1` khi `RST = 1`.
  - `T3, T1`: nối `CLRN = NOT(RST)`, `PRN = VCC` → về `0` khi `RST = 1`.
- Phát hiện về `0` và điều khiển nạp/đếm:
  - `is_zero = T3' · T2' · T1' · T0'`
  - `TIME_UP = TIMER_START · is_zero`
  - `load = TIMER_START' + is_zero` (nạp lại `0101` khi dừng đếm hoặc sau khi đã xuất `TIME_UP`)
  - `dec = TIMER_START · is_zero'`
- Tín hiệu mượn (borrow) cho bộ đếm xuống:
  - `b2 = T1' · T0'`
  - `b3 = T2' · T1' · T0'`
- Ngõ vào 4 D-Flip-Flop (nạp `0101` khi `load = 1`, giảm 1 khi `dec = 1`):
  - `D0 = load + (dec · T0')`
  - `D1 = dec · ((T1 · T0) + (T1' · T0'))`
  - `D2 = load + (dec · (T2 ⊕ b2))`
  - `D3 = dec · (T3 ⊕ b3)`
- Chia tần `BLINK_CLK`:
  - `DIV0`: DFF với `D = DIV0'`, `CLRN = NOT(RST)` → `BLINK_CLK = DIV0` (tần số `CLK / 2`).

---

## 4. Cách mở, biên dịch, mô phỏng và xuất `.pdf` trên Quartus II 13.0 SP1

1. Mở **Quartus II 13.0sp1** → `File → Open Project...` → chọn `doan_ce118_k45.qpf` trong thư mục `khoi_4_5_dem_dinh_thoi/`.
2. Bấm **Start Compilation** (`Ctrl + L`) để biên dịch toàn mạch `khoi4_5_top`.
3. Mở file `test_khoi4_5.vwf` → chọn **Simulation → Run Functional Simulation** để kiểm chứng đầy đủ các kịch bản (chu kỳ `CLK = 40ns`, tổng `1000ns`):
   - `0–40ns`: `RST = 1` → `ERR_CNT = 0`, `ERR_MAX = 0`, `TIMER_VAL = 5`, `TIME_UP = 0`, `BLINK_CLK = 0`.
   - `80–440ns`: 5 xung `ERR_INC = 1` → `ERR_CNT` tăng lần lượt `1 → 2 → 3 → 4 → 5`; tại `420ns` (đủ 5 lần) cờ **`ERR_MAX = 1`**.
   - `480–520ns`: Thử kích thêm `ERR_INC = 1` lần 6 → kiểm chứng **bão hòa**, `ERR_CNT` giữ nguyên `5` và `ERR_MAX = 1`.
   - `440–680ns`: `TIMER_START = 1` → `TIMER_VAL` đếm ngược `5 → 4 → 3 → 2 → 1 → 0`; tại `620–660ns` (`TIMER_VAL = 0`) xuất **`TIME_UP = 1`**.
   - `640–680ns`: Kích `ERR_RST = 1` (hết giờ phạt) → tại `660ns`, `ERR_CNT` reset về `0`, `ERR_MAX = 0`, đồng thời `TIMER_VAL` nạp lại `5`, `TIME_UP = 0`.
   - `720–840ns`: `TIMER_START = 1` trong 3 chu kỳ (`5 → 4 → 3 → 2`) rồi tắt giữa chừng (giả lập bấm `LOCK_BTN`) → `TIMER_VAL` tự nạp lại `5` ở `860ns`, `TIME_UP` không bật.
   - `880–920ns`: Kích `ERR_INC = 1` sau reset → `ERR_CNT = 1`, `ERR_MAX = 0`.
   - Xuyên suốt `60–1000ns`: `BLINK_CLK` đảo trạng thái đều mỗi chu kỳ `CLK` (tần số `CLK / 2`).
4. **Xuất file `.pdf` gửi lên Git cho nhóm xem:** Mở từng file `.bdf` → `File → Print...` → chọn **Microsoft Print to PDF** → lưu vào thư mục `khoi_4_5_dem_dinh_thoi/` hoặc `docs/`.
