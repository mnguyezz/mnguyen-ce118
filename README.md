# Đồ án CE118 - Thiết kế Luận lý số: Khóa số điện tử

Hiện thực khóa số điện tử mở khóa bằng mật khẩu trên **Quartus**, hỗ trợ các chức năng thực tế (kiểm tra mật khẩu, giới hạn tối đa 5 lần nhập sai, đếm ngược thời gian khóa phạt/tự đóng, hiển thị trạng thái).

---

## 1. Phân công công việc (Nhóm 3 thành viên)

| Thư mục | Phụ trách | Các khối đảm nhận |
| :--- | :--- | :--- |
| `khoi_1_2_3_nhap_sosanh/` | Minh Tân | **Khối 1:** Nhập liệu & Lưu đệm (Keypad → BCD + Thanh ghi)<br>**Khối 2:** Lưu trữ mật khẩu<br>**Khối 3:** So sánh mật khẩu |
| `khoi_4_5_dem_dinh_thoi/` | Hoàng Phong | **Khối 4:** Đếm số lần nhập sai (tối đa 5 lần)<br>**Khối 5:** Định thời / Đếm ngược (kèm Clock) |
| `khoi_6_7_dieukhien_khoa/` | Minh Nguyện | **Khối 6:** Điều khiển trung tâm (FSM)<br>**Khối 7:** Khối Khóa & Hiển thị (Ngõ ra) |
| `mach_tong_hop/` | Cả nhóm | **Hoàn chỉnh 7 khối (`doan_ce118_full.qpf`):** bản mô phỏng (`khoa_so_dien_tu_top`) + bản nạp Kit DE2 (`de2_khoa_so_top` đã gán chân) |
| `docs/` | Cả nhóm | Lưu file `.pdf` xuất từ `.bdf`, ảnh mô phỏng Waveform, sơ đồ FSM, báo cáo |

---

## 2. Quy ước chân tín hiệu giao tiếp giữa các khối (Cần nhóm chốt chung)

> **Lưu ý:** Trước khi bắt đầu vẽ/code chi tiết, 3 bạn kiểm tra lại bảng dưới đây để thống nhất tên chân và mức tích cực (`1` = Active High, `0` = Active Low).

### Tín hiệu chung toàn hệ thống
| Tên tín hiệu | Chiều | Độ rộng | Ý nghĩa |
| :--- | :---: | :---: | :--- |
| `CLK` | Input | 1 bit | Xung nhịp hệ thống |
| `RST` | Input | 1 bit | Reset toàn mạch về trạng thái ban đầu (Active High = `1`) |
| `LOCK_BTN` | Input → Khối 6 | 1 bit | Nút bấm đóng khóa nhanh khi đang mở cửa (`1` = đóng ngay) |
| `BLINK_CLK` | Input → Khối 7 | 1 bit | Xung nhấp nháy đèn đỏ và còi báo động khi sai đủ 5 lần |

### Giao tiếp giữa Khối 1–3 (Nhập & So sánh) ↔ Khối 6 (Điều khiển)
| Tên tín hiệu | Từ → Đến | Độ rộng | Ý nghĩa |
| :--- | :---: | :---: | :--- |
| `ENTER` | Input → Khối 6 | 1 bit | Xác nhận kiểm tra mật khẩu (xung `1`) |
| `CLEAR` | Input → Khối 6 | 1 bit | Xóa mật khẩu đang nhập |
| `INPUT_FULL` | Khối 1 → Khối 6 | 1 bit | `1` = đã nhập đủ số ký tự (VD: 4 số) |
| `MATCH` | Khối 3 → Khối 6 | 1 bit | `1` = mật khẩu đúng, `0` = mật khẩu sai |
| `KEYPAD_LOCK` | Khối 6 → Khối 1 | 1 bit | `1` = khóa bàn phím không cho nhập (khi đang bị phạt) |
| `INPUT_CLR` | Khối 6 → Khối 1 | 1 bit | `1` = xóa thanh ghi nhập tạm để nhập lượt mới |

### Giao tiếp giữa Khối 4–5 (Đếm sai & Định thời) ↔ Khối 6 (Điều khiển)
| Tên tín hiệu | Từ → Đến | Độ rộng | Ý nghĩa |
| :--- | :---: | :---: | :--- |
| `ERR_INC` | Khối 6 → Khối 4 | 1 bit | `1` = tăng bộ đếm số lần sai lên +1 |
| `ERR_RST` | Khối 6 → Khối 4 | 1 bit | `1` = reset bộ đếm sai về 0 (khi nhập đúng hoặc hết giờ phạt) |
| `ERR_MAX` | Khối 4 → Khối 6 | 1 bit | `1` = đã nhập sai đủ 5 lần |
| `TIMER_START` | Khối 6 → Khối 5 | 1 bit | `1` = kích hoạt bộ đếm ngược |
| `TIME_UP` | Khối 5 → Khối 6 | 1 bit | `1` = đã đếm ngược về 0 (hết thời gian khóa phạt / tự khóa) |

### Giao tiếp từ Khối 6 (Điều khiển) → Khối 7 (Khóa & Hiển thị)
| Tên tín hiệu | Từ → Đến | Độ rộng | Ý nghĩa |
| :--- | :---: | :---: | :--- |
| `DOOR_UNLOCK` | Khối 6 → Khối 7 | 1 bit | `1` = mở khóa (LED xanh), `0` = đóng khóa (LED đỏ) |
| `ALARM_ON` | Khối 6 → Khối 7 | 1 bit | `1` = bật báo động (khi sai đủ 5 lần) |
| `STATE_OUT[1..0]` | Khối 6 → Khối 7 | 2 bit | Mã trạng thái hiện tại (`00`: IDLE, `01`: WRONG, `10`: UNLOCKED, `11`: LOCKOUT) |

---

## 3. Hướng dẫn làm việc nhóm với Git + Quartus

1. **Mỗi thành viên chỉ làm việc trong thư mục của mình** để tránh xung đột file (conflict).
2. **Đóng gói khối con (nếu vẽ `.bdf`):** Sau khi vẽ xong khối trên Quartus, chọn `File → Create/Update → Create Symbol Files for Current File` để tạo file `.bsf` rồi đẩy cả `.bdf` và `.bsf` lên Git.
3. **Xuất thêm file `.pdf` để xem trực tiếp trên GitHub:** Trên Quartus chọn `File → Print → Save as PDF`, lưu vào thư mục của mình (hoặc `docs/`) để cả nhóm xem được hình mạch trực tiếp trên web mà không cần mở Quartus.
4. **File rác đã được lọc tự động:** File `.gitignore` đã loại bỏ các thư mục build nặng của Quartus (`db/`, `incremental_db/`, `output_files/`, `simulation/`).
5. **Quy trình lệnh cơ bản mỗi khi cập nhật bài:**
   ```bash
   git pull
   git add .
   git commit -m "Mo ta ngan gon nhung gi ban vua lam"
   git push
   ```
