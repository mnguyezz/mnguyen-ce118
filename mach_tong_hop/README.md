# Mạch tổng hợp (Top-level) — Hệ thống Khóa số điện tử 7 khối

Thư mục này chứa dự án Quartus II 13.0 SP1 hoàn chỉnh (`doan_ce118_full.qpf`) ghép toàn bộ 7 khối từ 3 thành viên:
- **`khoa_so_dien_tu_top.bdf`** + **`test_khoa_so_full.vwf`**: Bản mô phỏng toàn hệ thống 7 khối (đã biên dịch 0 lỗi & pass 100% mô phỏng ModelSim-Altera).
- **`de2_khoa_so_top.bdf`** + **`de2_khoa_so_top.qsf`**: Bản nạp thực tế lên Kit Altera DE2 (`EP2C35F672C6`), đã gán sẵn toàn bộ chân `SW`, `KEY`, `LEDG`, `LEDR`, `HEX0..HEX7` và bộ chia tần `CLOCK_50 → ~1.5 Hz`.

Xem chi tiết hướng dẫn chạy mô phỏng và demo Kit DE2 tại [HUONG_DAN_MACH_TONG_HOP.md](HUONG_DAN_MACH_TONG_HOP.md).
