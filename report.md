# Báo cáo Dự án: Dự đoán Giá Xe với Linear Regression

## 1. Giới thiệu & Mục tiêu
- Mục tiêu: xây dựng mô hình hồi quy tuyến tính dự đoán giá bán (USD) cho từng mẫu xe trong tập dữ liệu `CarPrice_dataset.csv`.
- Quy mô dữ liệu: 205 quan sát, 26 cột (bao gồm 23 đặc trưng mô tả xe, 1 chỉ số định danh `car_ID`, 1 tên xe `CarName`, và biến mục tiêu `price`).
- Tệp notebook chính: `Car_Prediction/notebook.ipynb`.

## 2. Quy trình & Tiền xử lý
1. **Làm sạch tối thiểu**: loại bỏ `car_ID` và `CarName` để tránh rò rỉ thông tin định danh.
2. **Tách dữ liệu**:
   - Biến mục tiêu: `price`.
   - 14 biến số (ví dụ: `enginesize`, `curbweight`, `horsepower`, `citympg`, …).
   - 9 biến phân loại (ví dụ: `fueltype`, `carbody`, `drivewheel`, …).
3. **Pipeline xử lý**:
   - Numeric: `StandardScaler`.
   - Categorical: `OneHotEncoder(handle_unknown="ignore")`.
   - Kết hợp bởi `ColumnTransformer`, gộp cùng mô hình `LinearRegression` trong `Pipeline`.
4. **Chia tập**: train/test = 80/20, `random_state=42`.

## 3. Khám phá dữ liệu & Giải thích biểu đồ

### 3.1 Phân phối giá (Histogram + Boxplot)
- **Mục đích**: hiểu phân phối và outlier của `price`.
- **Nhận xét**:
  - Phân phối lệch phải (skew), nhiều xe dưới 20.000 USD.
  - Boxplot phơi bày outlier ở vùng giá cao (>30.000 USD), gợi ý cân nhắc robust scaling khi thử các mô hình khác.

### 3.2 Heatmap tương quan (numeric-only)
- **Mục đích**: đánh giá mức độ tương quan giữa các biến số và phát hiện multicollinearity.
- **Nhận xét chính**:
  - `enginesize`, `curbweight`, `horsepower`, `carlength` có tương quan dương mạnh với `price`.
  - `citympg` và `highwaympg` tương quan âm nhẹ, phản ánh xe tiết kiệm nhiên liệu thường rẻ hơn.
  - Một số cặp biến vật lý cũng tương quan chặt (ví dụ `carlength` vs `curbweight`), cần chú ý khi mở rộng sang mô hình kém chịu đa cộng tuyến.

### 3.3 Regplot “Giá vs Biến quan trọng”
- **Biểu đồ**: 4 scatter + đường hồi quy cho `enginesize`, `curbweight`, `horsepower`, `citympg`.
- **Ý nghĩa**:
  - Cho thấy quan hệ gần tuyến tính giữa `price` với các biến động cơ/khối lượng.
  - Độ dốc lớn ở `horsepower` và `enginesize` → tác động mạnh tới giá.
  - `citympg` dốc âm và phân tán hơn → mối quan hệ yếu hơn, gợi ý thêm biến tương tác.

### 3.4 Bar chart “Giá trung bình theo Car Body”
- **Mục đích**: so sánh phân khúc thân xe.
- **Nhận xét**:
  - Convertible/Hardtop thường có giá cao hơn Hatchback/Wagon.
  - Chênh lệch này cung cấp insight cho việc định giá sản phẩm theo kiểu thân xe.
  - Lưu ý: biểu đồ sử dụng `sns.barplot` với `palette="viridis"`; warning về palette khi không có `hue` có thể bỏ qua hoặc chuyển sang `sns.barplot(data=...)`.

### 3.5 Scatter “Giá thực vs Giá dự đoán”
- **Mục đích**: đánh giá chất lượng mô hình.
- **Nhận xét**:
  - Điểm dữ liệu bám sát đường chéo → mô hình tuyến tính tái tạo tốt xu hướng chung.
  - Một vài điểm lệch xa (outlier) trùng với các quan sát có giá cao nhất, cho thấy cần mô hình phức tạp hơn hoặc xử lý outlier.

## 4. Kết quả mô hình
- **Training**: Linear Regression trong pipeline.
- **Hiệu suất trên test set**:
  - RMSE ≈ **3,172.90 USD**.
  - R² ≈ **0.872** (87,2% phương sai giá được giải thích).
- **Cross-validation (5-fold)**:
  - Điểm R²: `[0.602, 0.621, 0.084, 0.572, -0.494]`.
  - Trung bình ± độ lệch chuẩn: `0.277 ± 0.434` → dữ liệu nhỏ, biến động cao theo từng fold.

## 5. Đánh giá & Hướng phát triển
- **Ưu điểm**:
  - Pipeline linh hoạt: thay mô hình khác chỉ cần đổi bước cuối.
  - Các biểu đồ hỗ trợ giải thích mô hình và insight kinh doanh.
  - Notebook đã được xuất PDF (`Car_Prediction/notebook.pdf`) phục vụ trình bày.
- **Hạn chế**:
  - Linear Regression nhạy cảm outlier; cross-val dao động lớn.
  - Các biến phân loại chưa được gom nhóm hay giảm chiều.
- **Đề xuất**:
  - Thử Ridge/Lasso/ElasticNet để giảm phương sai.
  - Bổ sung đặc trưng tương tác (vd. `enginesize * aspiration`, `horsepower / curbweight`).
  - Phân tích sai số theo phân khúc giá để ưu tiên tối ưu.

## 6. Tệp & Tài liệu liên quan
- Notebook phân tích: `Car_Prediction/notebook.ipynb`.
- Bản PDF: `Car_Prediction/notebook.pdf`.
- Báo cáo Markdown (tài liệu hiện tại): `Car_Prediction/report.md`.

