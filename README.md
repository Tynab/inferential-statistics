# Thống Kê Suy Luận (Inferential Statistics)

Bài tập Machine Learning 03: thực hành kiểm định giả thuyết bằng Python trong notebook `ML03_BaiTap_An.ipynb`.

# BÀI TẬP
Kiểm định giả thuyết không có sự khác nhau về điểm trung bình giữa học sinh tham gia và không tham gia bài kiểm tra trước khoá học. Lựa chọn $\alpha$ = 0.05.
1. Hãy thực hiện theo ít nhất 1 trong những cách sau: sử dụng công thức (nếu được, tham khảo [Wikipedia](https://en.wikipedia.org/wiki/Student%27s_t-test#Equal_or_unequal_sample_sizes,_unequal_variances_(sX1_%3E_2sX2_or_sX2_%3E_2sX1))) và sử dụng thư viện.
2. Vẽ phân bố xác suất tương ứng và vị trí của các điểm statistic và critical.

# KẾT QUẢ
Bác bỏ giả thuyết không (Welch t-test, t = 8.59, p ≈ 4.4e-17). Nhóm hoàn thành bài kiểm tra trước khoá học có điểm trung bình cao hơn 7.63 điểm, khoảng tin cậy 95% là [5.89, 9.37].

# CÁCH CHẠY
Notebook đã được chạy thử với Python 3.13 và các phiên bản trong `requirements.txt`.

```bash
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

Mở notebook bằng VS Code hoặc Jupyter, chọn kernel của môi trường trên rồi chọn **Restart & Run All**. Để chạy từ dòng lệnh:

```bash
python -m nbconvert --to notebook --execute --inplace ML03_BaiTap_An.ipynb
```

# DỮ LIỆU
- `data/students_performance.csv`: điểm toán, đọc, viết và thông tin của 1000 học sinh.
- `data/ab_data.csv`: tỷ lệ chuyển đổi theo ngày của hai phiên bản website trong 30 ngày.
