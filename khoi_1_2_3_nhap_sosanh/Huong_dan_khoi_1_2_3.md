# Hướng Dẫn Thiết Kế Mạch Khóa Số Điện Tử Trên Quartus (Khối 1, 2, 3)

Tài liệu này hướng dẫn chi tiết cách vẽ mạch theo phương pháp **phân cấp (Hierarchical Schematic - `.bdf`)** trên Quartus II / Quartus Prime bằng các cổng logic cơ bản và IC họ 74xx có sẵn, tương thích với kiến trúc hệ thống 7 khối có bộ điều khiển trung tâm (FSM).

---

## Tổng quan giao tiếp tín hiệu (Khối 1 – 3)

| Tên tín hiệu | Chiều kết nối | Độ rộng | Ý nghĩa hoạt động |
| :--- | :--- | :---: | :--- |
| `CLK` | Input hệ thống | 1 bit | Xung nhịp đồng bộ toàn mạch |
| `RST` | Input hệ thống | 1 bit | Reset hệ thống về trạng thái gốc (`Active High = 1`) |
| `K0` .. `K9` | Input → Khối 1 | 10 × 1 bit | Bàn phím số thập phân (`1` = nhấn, `0` = nhả) |
| `KEYPAD_LOCK` | Khối 6 → Khối 1 | 1 bit | `1` = khóa bàn phím (khi đang bị phạt sai 5 lần) |
| `INPUT_CLR` | Khối 6 → Khối 1 | 1 bit | `1` = xóa bộ đệm nhập và đưa bộ đếm số ký tự về `0` |
| `INPUT_FULL` | Khối 1 → Khối 6 | 1 bit | `1` = người dùng đã nhập đủ 4 chữ số |
| `IN[15..0]` | Khối 1 → Khối 3, 7 | 16 bit | Chuỗi 4 chữ số mã BCD đang nhập |
| `PASS_WE` | Khối 6 → Khối 2 | 1 bit | `1` = cho phép ghi đè mật khẩu mới (khi đang mở khóa) |
| `PASS[15..0]` | Khối 2 → Khối 3 | 16 bit | Mật khẩu gốc 4 chữ số mã BCD đang lưu |
| `MATCH` | Khối 3 → Khối 6 | 1 bit | `1` = `IN[15..0]` trùng khớp hoàn toàn với `PASS[15..0]` |

> **Quy tắc chung khi nối dây trên Quartus:**
> * Dùng **Orthogonal Bus Tool (nét đậm)** cho đường bus nhiều bit (`[3..0]`, `[15..0]`) và **Orthogonal Node Tool (nét mảnh)** cho dây 1 bit.
> * Dải bit trong tên bus bắt buộc dùng đúng **2 dấu chấm** (`..`), ví dụ `IN[15..0]`.
> * Kéo dư thân bus tổng qua nhánh cuối cùng để các nhánh nối vào luôn tạo giao điểm chữ **T** (có chấm tròn), tránh bẻ góc chữ **L** gây lỗi trùng tên bus.

---

## Khối 1: Nhập liệu & Lưu đệm (`Block1_Input_Buffer.bdf`)

Khối 1 gồm 3 file `.bdf` phân cấp: **`Reg_4bit.bdf`** $\rightarrow$ **`Input_Shift_16bit.bdf`** và **`Keypad_Controller.bdf`** $\rightarrow$ ghép chung thành **`Block1_Input_Buffer.bdf`**.

### Bước 1.1: Thanh ghi 4-bit (`Reg_4bit.bdf`)
* **Linh kiện:** 4 × `dffe` (`primitives/storage/dffe`), 1 × `vcc`, Input (`D[3..0]`, `CLK`, `ENA`, `CLRN`), Output (`Q[3..0]`).
* **Cách nối:**
  1. Kéo 2 đường bus đậm dọc cho `D[3..0]` (bên trái) và `Q[3..0]` (bên phải).
  2. Tách dây mảnh từ chân `D` và `Q` của 4 `dffe` chạm vuông góc vào 2 bus đậm, đặt tên bit lần lượt từ trên xuống dưới: `D[3]`–`Q[3]`, `D[2]`–`Q[2]`, `D[1]`–`Q[1]`, `D[0]`–`Q[0]`.
  3. Nối chung `CLK`, `ENA`, `CLRN` cho cả 4 `dffe`; nối tất cả chân `PRN` lên `vcc`.
  4. Lưu file, kiểm tra biên dịch (`Ctrl + K`), vào **File $\rightarrow$ Create/Update $\rightarrow$ Create Symbol Files for Current File** để xuất `Reg_4bit.bsf`.

### Bước 1.2: Thanh ghi dịch 4 chữ số (`Input_Shift_16bit.bdf`)
* **Linh kiện:** 4 × `Reg_4bit` (đặt tên `REG1` đến `REG4` từ trái sang phải), 1 × `not`, Input (`DATA_IN[3..0]`, `CLK`, `SHIFT_EN`, `INPUT_CLR`), Output (`IN[15..0]`).
* **Cách nối:**
  1. Nối `DATA_IN[3..0]` $\rightarrow$ `REG1.D[3..0]`, sau đó nối tầng `REG1.Q` $\rightarrow$ `REG2.D` $\rightarrow$ `REG3.D` $\rightarrow$ `REG4.D` bằng Bus nét đậm.
  2. Kéo 1 đường bus đậm `IN[15..0]` nối ra chân output `IN[15..0]`. Rẽ nhánh từ đầu ra các thanh ghi chạm vuông góc vào bus tổng và đặt tên:
     * Sau `REG1`: **`IN[3..0]`** (chữ số vừa bấm / bên phải nhất)
     * Sau `REG2`: **`IN[7..4]`**
     * Sau `REG3`: **`IN[11..8]`**
     * Sau `REG4`: **`IN[15..12]`** (chữ số đầu tiên / bên trái nhất)
  3. Nối chung `CLK` vào chân `CLK` của cả 4 khối; nối `SHIFT_EN` vào chân `ENA` của cả 4 khối; đưa `INPUT_CLR` qua cổng `not` rồi nối chung vào chân `CLRN` của cả 4 khối.
  4. Lưu file, chạy `Ctrl + K` và xuất `Input_Shift_16bit.bsf`.

### Bước 1.3: Mã hóa bàn phím & Đếm đủ 4 số (`Keypad_Controller.bdf`)
* **Linh kiện:** 2 × `or6`, 2 × `or4`, 1 × `or2`, 2 × `dff`, 1 × `74161` (`others/maxplus2/74161`), 1 × `and2`, 1 × `and3`, 4 × `not`, `vcc`, `gnd`, Input (`K0`..`K9`, `CLK`, `KEYPAD_LOCK`, `INPUT_CLR`), Output (`DATA_IN[3..0]`, `SHIFT_EN`, `INPUT_FULL`).
* **Cách nối:**
  1. **Mã hóa phím sang BCD:** Gắn nhãn `K0`..`K9` cho từng dây ngắn tại chân input. Nối các cổng `OR` rồi gom qua bus đậm **`DATA_IN[3..0]`**:
     * `DATA_IN[0]` (`or6`): nối `K1, K3, K5, K7, K9` (chân 6 nối `gnd`).
     * `DATA_IN[1]` (`or4`): nối `K2, K3, K6, K7`.
     * `DATA_IN[2]` (`or4`): nối `K4, K5, K6, K7`.
     * `DATA_IN[3]` (`or2`): nối `K8, K9`.
  2. **Tạo xung đơn 1 chu kỳ (`KEY_PULSE`):**
     * Dùng cổng `or6` còn lại gom `DATA_IN[3]`, `DATA_IN[2]`, `DATA_IN[1]`, `DATA_IN[0]`, `K0` (chân 6 nối `gnd`) tạo dây `ANY_KEY`.
     * Đưa `INPUT_CLR` qua cổng `not` tạo dây `RST_N`.
     * Mắc nối tiếp 2 `dff` (`ANY_KEY` $\rightarrow$ `FF1.D`, `FF1.Q` $\rightarrow$ `FF2.D`, chung `CLK`, `PRN = vcc`, `CLRN = RST_N`). Lấy `FF1.Q` và `NOT(FF2.Q)` qua cổng `and2` được dây **`KEY_PULSE`**.
  3. **Khóa phím & Đếm 4 số (`INPUT_FULL`):**
     * Cổng `and3` nhận 3 ngõ vào: `KEY_PULSE`, `NOT(KEYPAD_LOCK)`, `NOT(INPUT_FULL)` $\rightarrow$ ngõ ra là **`SHIFT_EN`**.
     * Trên IC `74161`: `CLK` $\leftarrow$ `CLK`, `CLRN` $\leftarrow$ `RST_N`, `LDN` $\leftarrow$ `vcc`, `A, B, C, D` $\leftarrow$ `gnd`, `ENP` và `ENT` nối chung `SHIFT_EN`. Ngõ ra **`QC`** (trạng thái đếm = `4`) nối ra chân output **`INPUT_FULL`** (và gắn nhãn `INPUT_FULL` lên dây này để hồi tiếp về `and3`).
  4. Lưu file, chạy `Ctrl + K` và xuất `Keypad_Controller.bsf`.

### Bước 1.4: Ghép hoàn chỉnh Khối 1 (`Block1_Input_Buffer.bdf`)
* Lấy `Keypad_Controller` và `Input_Shift_16bit` từ thư mục **Project**, nối thẳng các cặp chân tương ứng (`DATA_IN[3..0]`, `SHIFT_EN`, chung `CLK` và `INPUT_CLR`), xuất `INPUT_FULL` và `IN[15..0]` ra chân `output`, sau đó xuất file **`Block1_Input_Buffer.bsf`**.

---

## Khối 2: Lưu trữ & Đổi mật khẩu (`Block2_Pass_Storage.bdf`)

Mạch lưu mật khẩu 16-bit BCD và tự động nạp mật khẩu gốc **`1234`** (`0001 0010 0011 0100`) khi nhấn `RST = 1`.

* **Linh kiện:** 16 × `dffe`, 1 × `not`, `vcc`, Input (`CLK`, `RST`, `PASS_WE`, `IN[15..0]`), Output (`PASS[15..0]`).
* **Cách nối:**
  1. Kéo dây ngắn gắn nhãn **`CLK`** và **`PASS_WE`** từ 2 chân input tương ứng; đưa `RST` qua cổng `not` để tạo nhãn **`RST_N`**.
  2. Đặt 16 khối `dffe` theo thứ tự từ bit `15` xuống bit `0`. Gắn nhãn `CLK` vào chân `CLK` và nhãn `PASS_WE` vào chân `ENA` của cả 16 khối.
  3. **Cài đặt giá trị gốc `1234` qua chân `PRN` và `CLRN`:**
     * **5 bit có giá trị `1` (Bit `12`, `9`, `5`, `4`, `2`):** Nối `PRN` với nhãn **`RST_N`**, nối `CLRN` lên **`vcc`**.
     * **11 bit có giá trị `0` (Các bit còn lại):** Nối `CLRN` với nhãn **`RST_N`**, nối `PRN` lên **`vcc`**.
  4. Kéo bus đậm `IN[15..0]` bên trái và `PASS[15..0]` bên phải, tách dây mảnh nối đúng cặp `IN[15]`–`PASS[15]` xuống `IN[0]`–`PASS[0]`.
  5. Lưu file, chạy `Ctrl + K` và xuất **`Block2_Pass_Storage.bsf`**.

> *Lưu ý:* Nếu hệ thống không cần chức năng đổi mật khẩu, có thể thay thế Khối 2 bằng mạch cố định: nối 5 bit (`PASS[12], PASS[9], PASS[5], PASS[4], PASS[2]`) vào `vcc` và 11 bit còn lại vào `gnd`.

---

## Khối 3: Bộ so sánh mật khẩu 16-bit (`Block3_Comp_16bit.bdf`)

### Bước 3.1: Bộ so sánh 4-bit (`Comp_4bit.bdf`)
* **Linh kiện:** 4 × `xnor` (`primitives/logic/xnor`), 1 × `and4`, Input (`A[3..0]`, `B[3..0]`), Output (`EQ4`).
* **Cách nối:** Kéo 2 đường bus đậm `A[3..0]` và `B[3..0]`. Dùng dây mảnh đưa từng cặp bit `(A[3], B[3])` xuống `(A[0], B[0])` vào 4 cổng `xnor`, sau đó gom 4 ngõ ra vào cổng `and4` $\rightarrow$ output **`EQ4`**. Lưu, biên dịch `Ctrl + K` và xuất `Comp_4bit.bsf`.

### Bước 3.2: Ghép bộ so sánh 16-bit (`Block3_Comp_16bit.bdf`)
* **Linh kiện:** 4 × `Comp_4bit` (`COMP3` đến `COMP0`), 1 × `and4`, Input (`IN[15..0]`, `PASS[15..0]`), Output (`MATCH`).
* **Cách nối:**
  1. Kéo 2 đường bus tổng nét đậm `IN[15..0]` và `PASS[15..0]`.
  2. Dùng **Bus Tool (nét đậm)** tách từng cụm 4 bit chạm vuông góc vào 2 bus tổng:
     * `COMP3`: `IN[15..12]` và `PASS[15..12]`
     * `COMP2`: `IN[11..8]` và `PASS[11..8]`
     * `COMP1`: `IN[7..4]` và `PASS[7..4]`
     * `COMP0`: `IN[3..0]` và `PASS[3..0]`
  3. Gom 4 ngõ ra `EQ4` bằng dây mảnh đưa vào cổng `and4` $\rightarrow$ output **`MATCH`**.
  4. Lưu file, chạy `Ctrl + K` và xuất **`Block3_Comp_16bit.bsf`**.