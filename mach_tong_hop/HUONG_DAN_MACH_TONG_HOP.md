# Hướng Dẫn Mạch Tổng Hợp 7 Khối & Nạp Kit DE2 — Đồ Án CE118

**Đề tài:** Hiện thực khóa số điện tử mở khóa bằng mật khẩu (thuần Schematic `.bdf` + `.bsf` trên Quartus II 13.0 SP1)  
**Nhóm thực hiện:** Minh Tân (Khối 1–3) · Hoàng Phong (Khối 4–5) · Minh Nguyện (Khối 6–7 & Ghép tổng)  
**Mật khẩu mặc định:** **`1234`** (BCD `0001 0010 0011 0100`)

---

## 1. Cấu trúc dự án `doan_ce118_full.qpf`

Dự án Quartus trong thư mục `mach_tong_hop/` có sẵn **2 cấu hình (Revision)** dùng chung toàn bộ 7 khối của 3 thành viên:

| Revision (trong Quartus) | Top-level Entity | Mục đích sử dụng |
| :--- | :--- | :--- |
| **`khoa_so_dien_tu_top`** *(mặc định)* | `khoa_so_dien_tu_top.bdf` | **Chạy mô phỏng Waveform** (`test_khoa_so_full.vwf`) kiểm chứng đủ 7 khối + giải mã LED 7 đoạn |
| **`de2_khoa_so_top`** | `de2_khoa_so_top.bdf` | **Biên dịch ra file `.sof` nạp trực tiếp lên Kit DE2** (`EP2C35F672C6`), đã gán sẵn toàn bộ chân Pin Planner + chia tần `50 MHz → ~1.5 Hz` + đảo nút nhấn `KEY[3..0]` |

### Các khối con trong `mach_tong_hop/`
- **Khối 1–3 (Minh Tân):** `khoi1_2_3_top`, `khoi1`, `khoi2`, `khoi3`, `keypad`, `khoiphiendich`, `reg4bit`, `comparator`
- **Khối 4–5 (Hoàng Phong):** `khoi4_5_top`, `khoi4_err_counter`, `khoi5_timer_countdown`
- **Khối 6–7 (Minh Nguyện):** `khoi6_7_top`, `khoi6_fsm_control`, `khoi7_lock_display`
- **Khối phụ trợ hiển thị & DE2:** `bcd_to_7seg` (giải mã BCD `0..9` ra LED 7 đoạn Active-Low), `clk_div_de2` (chia tần 25 tầng DFF: `50 MHz / 2^25 ≈ 1.49 Hz`)

---

## 2. Sơ đồ kết nối giữa 3 cụm khối trong `khoa_so_dien_tu_top.bdf`

```text
K0..K9 ──► [ Khối 1-2-3 ] ──► IN_BCD[15..0] ──► 4× bcd_to_7seg ──► HEX7..HEX4
           (Minh Tân)     ──► INPUT_FULL ──┐
                          ──► MATCH ───────┼──► [ Khối 6-7 ] ──► LOCK_RELAY, LED_GREEN, LED_RED,
   RST ──► OR2 ──► Input_CLR               │    (Minh Nguyện)    LED_ERR, BUZZER, HEX0 (L/E/O/A)
            ▲                              │       ▲    │
            └────── fsm_input_clr ◄────────┼───────┘    │
                                           │            ▼
              KEYPAD_LOCK ◄────────────────┴────► ERR_INC, ERR_RST, TIMER_START
                                                        │
                                                        ▼
                                                  [ Khối 4-5 ] ──► ERR_MAX, TIME_UP, BLINK_CLK (về Khối 6-7)
                                                  (Hoàng Phong)──► ERR_CNT[2..0]   ──► bcd_to_7seg ──► HEX2
                                                               ──► TIMER_VAL[3..0] ──► bcd_to_7seg ──► HEX1
```

---

## 3. Cách chạy Mô phỏng Toàn Hệ thống trên Quartus II 13.0 SP1

1. Mở **Quartus II 13.0sp1** → `File → Open Project...` → chọn `mach_tong_hop/doan_ce118_full.qpf`.
2. Đảm bảo Revision đang chọn là **`khoa_so_dien_tu_top`** (xem ở thanh công cụ trên cùng).
3. Bấm **Start Compilation** (`Ctrl + L`).
4. Mở file `test_khoa_so_full.vwf` → chọn **Simulation → Run Functional Simulation**.
5. Kịch bản kiểm chứng tự động trong `test_khoa_so_full.vwf` (`0 – 2800 ns`):
   - `0 – 40 ns`: `RST = 1` → Toàn mạch về `S0_IDLE`, `HEX0 = 47h ('L')`, `IN_BCD = 0000`, `ERR_CNT = 0`, `TIMER_VAL = 5`.
   - `60 – 320 ns`: Nhập đúng **`1-2-3-4`** + bấm `ENTER` → Mở khóa `S2_UNLOCKED`, `HEX0 = 40h ('O')`, `LOCK_RELAY = 1`, `LED_GREEN = 1`.
   - `320 – 435 ns`: Tự động đếm ngược `TIMER_VAL`: **`5 → 4 → 3 → 2 → 1 → 0`** → Tự đóng khóa về `S0_IDLE ('L')`.
   - `480 – 800 ns`: Nhập đúng **`1-2-3-4`** → Mở khóa (`'O'`) → Bấm `LOCK_BTN = 1` → Đóng khóa ngay lập tức về `'L'`.
   - `840 – 2300 ns`: Nhập sai 5 lần liên tiếp (`9999`, `8888`, `7777`, `6666`, `5555`) → Mỗi lần báo `'E'` (`0x06`) + kêu bíp `BUZZER`, `ERR_CNT` tăng đều **`1 → 2 → 3 → 4 → 5`**.
   - `2335 – 2455 ns`: Đủ 5 lần sai → Vào **`S3_LOCKOUT`** (`HEX0 = 08h ('A')`), `ALARM_ON = 1`, `KEYPAD_LOCK = 1` (thử bấm `K1` bị chặn), `LED_RED` & `BUZZER` nhấp nháy theo `BLINK_CLK`, `TIMER_VAL` đếm ngược phạt `5 → 0` rồi tự động reset `ERR_CNT = 0` và quay về `S0_IDLE ('L')`.
   - `2500 – 2760 ns`: Nhập lại đúng **`1-2-3-4`** + `ENTER` → Mở khóa thành công (`'O'`).

---

## 4. Cách biên dịch & Nạp thực tế lên Kit Altera DE2 (`EP2C35F672C6`)

1. Trong dự án `doan_ce118_full.qpf`, chọn menu **Project → Revisions...** → chọn **`de2_khoa_so_top`** → bấm **Set Current**.
2. Bấm **Start Compilation** (`Ctrl + L`) → Quartus tự động gán toàn bộ chân DE2 và tạo file `output_files/de2_khoa_so_top.sof`.
3. Cắm nguồn và cáp USB-Blaster cho Kit DE2 → mở **Tools → Programmer** → chọn file `de2_khoa_so_top.sof` → bấm **Start**.

### Bảng quy ước nút bấm & hiển thị khi demo trên Kit DE2

| Thiết bị trên Kit DE2 | Chức năng | Ghi chú thao tác |
| :--- | :--- | :--- |
| **`SW[9..0]`** | Phím số **`9` .. `0`** | Gạt lên giữ ~1 giây (1 nhịp clock) rồi gạt xuống để nhập 1 chữ số |
| **`KEY[0]`** | **`RST`** (Reset toàn mạch) | Nhấn giữ ~1 giây để đưa về trạng thái ban đầu (`L`, `0000`, `ERR=0`, `TMR=5`) |
| **`KEY[1]`** | **`ENTER`** (Xác nhận mật khẩu) | Nhấn sau khi đã nhập đủ 4 số (`LEDG[2]` sáng) |
| **`KEY[2]`** | **`CLEAR`** (Xóa số đang nhập) | Nhấn để xóa nhập lại nếu gạt nhầm số |
| **`KEY[3]`** | **`LOCK_BTN`** (Đóng khóa nhanh) | Nhấn khi cửa đang mở (`O`) để đóng khóa ngay không cần chờ đếm ngược |
| **`HEX7 .. HEX4`** | 4 chữ số mật khẩu đang nhập | Hiện trực tiếp số vừa gạt (VD: `1 2 3 4`) |
| **`HEX2`** | Số lần nhập sai (`0` – `5`) | Tăng sau mỗi lần sai, tự về `0` khi mở đúng hoặc hết giờ phạt |
| **`HEX1`** | Bộ đếm ngược (`5` → `0`) | Đếm ngược tự khóa (khi mở) hoặc thời gian phạt (khi sai 5 lần) |
| **`HEX0`** | Trạng thái hệ thống | **`L`** (Đang khóa) · **`E`** (Sai) · **`O`** (Mở khóa) · **`A`** (Báo động khóa phím) |
| **`LEDG[0..3]`** | Đèn trạng thái xanh | `LEDG[0]`: Mở khóa · `LEDG[1]`: Relay chốt · `LEDG[2]`: Đủ 4 số · `LEDG[3]`: Khớp MK |
| **`LEDR[0..3]`, `LEDR[17]`** | Đèn cảnh báo đỏ | `LEDR[0]`: Khóa/Nháy báo động · `LEDR[1]`: Báo sai · `LEDR[2]`: Còi Buzzer · `LEDR[3]`: Alarm · `LEDR[17]`: Khóa bàn phím |
