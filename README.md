# Online Retail – Phân tích và dự đoán chi tiêu khách hàng

Đồ án IE313: phân tích dữ liệu giao dịch bán lẻ trực tuyến và dự đoán mỗi khách hàng sẽ chi bao nhiêu trong **N tháng tới** sau khi dữ liệu kết thúc, bằng các mô hình hồi quy.

## Giới thiệu bộ dữ liệu

Bộ dữ liệu [Online Retail](https://archive.ics.uci.edu/dataset/352/online+retail) do UCI Machine Learning Repository cung cấp, ghi lại các giao dịch từ 01/12/2010 đến 09/12/2011 của một doanh nghiệp bán lẻ trực tuyến tại Anh. Doanh nghiệp chủ yếu bán quà tặng, nhiều khách hàng là người mua sỉ.

**Bài toán:** hồi quy ở mức khách hàng. Từ 6 tháng mua hàng gần nhất của một khách, mô hình dự đoán **mức chi trung bình mỗi tháng** (`MonthlySpend`, GBP/tháng) của khách đó trong thời gian tới. Dự đoán cho N tháng = mức chi × N, nên người dùng chọn N tùy ý. Độ chính xác được kiểm tra tới N = 6 tháng; với N lớn hơn, hàm dự đoán vẫn chạy nhưng có cảnh báo vì dữ liệu chỉ có 12 tháng.

### Tổng quan bộ dữ liệu

| Thuộc tính | Mô tả |
| --- | --- |
| Nguồn | UCI Machine Learning Repository, mã dataset `352` |
| Lĩnh vực | Bán lẻ trực tuyến, kinh doanh |
| Tác giả | Daqing Chen |
| Thời gian | 01/12/2010 đến 09/12/2011 |
| Kích thước | 541.909 dòng × 8 cột; một dòng là một dòng hàng trong hóa đơn |
| Định dạng | Excel `.xlsx`, một sheet có dòng tiêu đề |
| Đơn vị tiền | Bảng Anh (GBP) |
| Giấy phép | [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/) |
| DOI | [10.24432/C5BW33](https://doi.org/10.24432/C5BW33) |
| SHA256 file gốc | `43465a06f2ccf7c8b5bd2892bc7defb52f97487934fe93b16ae4c3936424676d` |

### Từ điển dữ liệu gốc

| Nhóm | Biến | Loại | Ý nghĩa |
| --- | --- | --- | --- |
| Hóa đơn | `InvoiceNo` | Định danh | Mã hóa đơn 6 ký tự; bắt đầu bằng `C` là hóa đơn hủy |
| Sản phẩm | `StockCode` | Định danh | Mã hàng; hàng hóa có 5 chữ số, có thể kèm hậu tố chữ cái |
| Sản phẩm | `Description` | Văn bản | Tên hàng |
| Dòng hàng | `Quantity` | Số | Số lượng trên dòng hàng |
| Hóa đơn | `InvoiceDate` | Thời gian | Ngày giờ lập hóa đơn |
| Dòng hàng | `UnitPrice` | Số | Đơn giá, GBP |
| Khách hàng | `CustomerID` | Định danh | Mã khách hàng 5 chữ số (Excel lưu dạng số) |
| Khách hàng | `Country` | Phân loại | Quốc gia của khách |

### Bảng khách hàng dùng cho mô hình

Notebook `analysis/` tạo `dataset/Nhom02_Du_lieu_mo_hinh.csv`. Mỗi dòng là một khách trong một **cửa sổ thời gian** (cột `Window`); X luôn tính từ 6 tháng trước mốc, y từ 3 tháng ngay sau mốc.

| Cửa sổ | Lịch sử (X) | y | Số khách | Dùng để |
| --- | --- | --- | --- | --- |
| `W1` | 01/12/2010 – 31/05/2011 | 06–08/2011 | 2.712 | Chọn mô hình (train 70%) và đánh giá (test 30%) |
| `W2` | 01/03/2011 – 31/08/2011 | 09–11/2011 | 2.805 | Thêm vào khi fit mô hình cuối |
| `F` | 10/06/2011 – 09/12/2011 | chưa có (tương lai) | 3.470 | Dự đoán N tháng sau 09/12/2011 |

| Biến | Vai trò | Định nghĩa | Đơn vị |
| --- | --- | --- | --- |
| `Monetary` | X | Tổng chi tiêu 6 tháng lịch sử, đã trừ hàng hủy trước mốc | GBP |
| `Frequency` | X | Số hóa đơn khác nhau (không tính hóa đơn đã hủy hết) | hóa đơn |
| `Recency` | X | Số ngày từ lần mua cuối đến mốc (có phần lẻ) | ngày |
| `Tenure` | X | Số ngày từ lần mua đầu trong 6 tháng đến mốc (có phần lẻ) | ngày |
| `Products` | X | Số mã hàng khác nhau | mã hàng |
| `IsUK` | X | Quốc gia phổ biến trong lịch sử là United Kingdom | 0/1 |
| `MonthlySpend` | y | Chi tiêu trung bình mỗi tháng trong 3 tháng sau mốc, đã trừ hàng hủy; khách không mua nhận 0 | GBP/tháng |
| `Actual_1` … `Actual_6` | Kiểm tra | Chỉ có ở W1: chi tiêu thật trong N tháng đầu sau 01/06/2011, dùng đo độ chính xác theo N | GBP |
| `Split` | Phép chia | Chỉ có ở W1: `train` (70%) hoặc `test` (30%), `random_state = 42` | |

### Lưu ý chất lượng dữ liệu và mô hình hóa

- **Dữ liệu khuyết:** trang UCI ghi không khuyết, nhưng file thực tế thiếu `CustomerID` ở 24,93% số dòng, thiếu `Description` ở 1.509 dòng (ô trống hoặc `?`) và có 446 dòng `Country = Unspecified`. Không điền `CustomerID` vì đây là mã định danh.
- **Hóa đơn hủy:** mỗi dòng hủy được ghép với dòng mua gốc (cùng khách, cùng mã hàng, lập trước lúc hủy) và số lượng hủy được trừ khỏi dòng mua đó. X chỉ trừ các đơn hủy đã xảy ra trước mốc để không dùng thông tin tương lai.
- **Giao dịch ngoài phạm vi:** `Quantity`/`UnitPrice` không dương (đều không phải đơn mua của khách) và mã phí/dịch vụ (`POST`, `M`, `AMAZONFEE`, ...) bị loại; 5.268 dòng trùng toàn bộ 8 cột bị loại.
- **Rò rỉ dữ liệu:** X chỉ dùng giao dịch trước mốc; EDA liên quan y, chọn biến, chuẩn hóa và chọn mô hình chỉ dùng tập train của W1. Các tháng 09–11/2011 không dùng khi chọn và đánh giá mô hình.
- **Phân phối lệch và ngoại lai:** khoảng một nửa số khách có y = 0 và y lệch phải mạnh. Theo quy tắc IQR, khoảng 9,5% khách là ngoại lai (khách thật mua nhiều lần, không phải lỗi dữ liệu) nhưng nắm hơn một nửa chi tiêu; RMSE và R² bị nhóm này chi phối, nên báo cáo thêm MAE, WAPE và sai số riêng cho khách thường. Bỏ ngoại lai hoặc lấy log đã được thử và không tốt hơn.
- **Mùa vụ:** dữ liệu chỉ có 1 năm nên mô hình không học được mùa vụ. Tổng dự đoán cho giai đoạn sau 09/12/2011 (sau Giáng sinh) nhiều khả năng cao hơn thực tế; kết quả phù hợp để xếp hạng khách hơn là dự báo tổng doanh thu.

## Quy trình

| Notebook | Phase | Nội dung |
| --- | --- | --- |
| `analysis/Nhom02_Phan_tich.ipynb` | 1. Thu thập và hiểu dữ liệu | Tổng quan; biểu đồ ô khuyết, số giá trị khác nhau, khoảng thời gian, phạm vi giá trị; quốc gia (top 10 + Khác = 100%) |
| | 2. Tiền xử lý | Giá trị khuyết, lọc tuần tự, ghép hóa đơn hủy; bức tranh bán hàng (doanh thu và tỷ lệ hủy theo tháng, sản phẩm theo tháng, phân tích hủy, nhóm khách); tạo bảng khách theo cửa sổ W1/W2/F, chia train/test, chuẩn hóa, xuất dữ liệu |
| | 3. EDA (train W1) | Thống kê mô tả, phân phối, Pearson + p-value, ANOVA; chọn biến quan trọng |
| `predict/Nhom02_Du_doan.ipynb` | 4. Chuẩn bị dữ liệu cho mô hình | Biến đầu vào từng mô hình, tương quan giữa các biến |
| | 5. Mô hình hóa | SLR, MLR, đa thức, Pipeline, over/underfitting theo bậc, Ridge + Grid Search; chọn bằng CV 5 fold theo quy tắc một sai số chuẩn |
| | 6. Đánh giá | MSE, RMSE, MAE, R², RSE, RAE trên test; biểu đồ chẩn đoán; độ chính xác khi N = 1…6 tháng; khách ngoại lai (IQR) và thử cách xử lý |
| | 7. Dự đoán tương lai | Fit lại trên W1 + W2; hàm `du_doan(N)`; so sánh với cùng kỳ năm trước |
| | Bổ sung cho báo cáo | Step 27: kiểm tra sau khi chọn mô hình (so với M/6 trên W1 và W2, khách vượt tập train, chặn dự đoán âm, xếp hạng khách); Step 28: ghép các hình notebook đã lưu thành Hình 2–6 của thân bài và Hình PL1–PL7 của phụ lục (dựa vào `figures/panels.json`) |

## Cách chạy

Dùng Python 3.12. Cài thư viện và JupyterLab (hoặc dùng VS Code có hỗ trợ notebook):

```bash
python -m pip install -r Nhom02_Requirements.txt jupyterlab
python -m jupyter lab
```

Chạy lần lượt từ đầu đến cuối, **notebook `analysis/` trước**, sau đó `predict/`. Notebook predict báo lỗi rõ ràng nếu chưa có các file do analysis tạo.

Dự đoán cho số tháng khác: trong notebook predict, đổi `N_THANG` (Step 26) hoặc gọi `du_doan(N)` với N bất kỳ > 0. Với N ≤ 6, hàm in kèm sai số đo được; với N > 6, hàm in cảnh báo.

Notebook tìm dữ liệu ở thư mục hiện tại hoặc ở `../dataset`, nên chạy được theo hai cách đặt file:

- **Cấu trúc repo:** giữ nguyên các thư mục như bên dưới.
- **Nộp từng file:** đặt hai notebook và `Nhom*_Online_Retail.xlsx` chung một thư mục.

Kết quả luôn được ghi vào thư mục `Nhom*_Ket_qua/` cạnh file dữ liệu. Tiền tố nhóm (`Nhom02`) lấy theo tên file dữ liệu, nên đổi tên file thì không phải sửa code. Thư mục làm việc của kernel phải là thư mục chứa notebook (mặc định của JupyterLab và VS Code).

## Cấu trúc thư mục

```text
ecomanalysis/
|-- README.md
|-- Nhom02_Requirements.txt                 # Phiên bản thư viện đã dùng để chạy
|-- analysis/
|   `-- Nhom02_Phan_tich.ipynb              # Phase 1–3: hiểu dữ liệu, tiền xử lý, EDA
|-- predict/
|   `-- Nhom02_Du_doan.ipynb                # Phase 4–7: mô hình hóa, đánh giá, dự đoán N tháng tới
`-- dataset/
    |-- Nhom02_Online_Retail.xlsx           # Dữ liệu gốc UCI, giữ nguyên byte
    |-- Nhom02_Du_lieu_mo_hinh.csv          # Bảng khách hàng theo cửa sổ W1/W2/F (do analysis tạo)
    `-- Nhom02_Ket_qua/                     # Kết quả do hai notebook tạo (không đưa lên git)
        |-- figures/                        # 01–13 từ analysis, 14–23 từ predict
        |-- cleaning_audit.csv, pearson_train.csv
        |-- analysis_summary.json           # Tóm tắt Phase 1–3, biến được chọn; đầu vào cho predict
        |-- degree_curve.csv, ridge_grid.csv, model_selection.csv, test_metrics.csv
        |-- accuracy_by_months.csv          # Độ chính xác theo N = 1…6 tháng
        |-- outlier_treatments.csv, outlier_segments.csv  # Khách ngoại lai: cách xử lý (CV) và sai số theo nhóm (test)
        |-- summary.json                    # Tóm tắt toàn bộ kết quả
        |-- report_numbers.csv              # Các con số dùng trong báo cáo (Step 27)
        `-- report_figures/                 # Hình 1–6 và PL1–PL7 của báo cáo, ghép từ figures/ (Step 28)
```

Báo cáo, slide và hướng dẫn nội bộ được nộp riêng theo yêu cầu môn học, không lưu trong repo này.

## Tài liệu tham khảo

- **Dữ liệu:** Chen, D. (2015). *Online Retail* [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5BW33.
- **scikit-learn:** [Common pitfalls and recommended practices](https://scikit-learn.org/stable/common_pitfalls.html), [GridSearchCV](https://scikit-learn.org/stable/modules/generated/sklearn.model_selection.GridSearchCV.html), [Metrics and scoring](https://scikit-learn.org/stable/modules/model_evaluation.html).
- **SciPy:** [scipy.stats.pearsonr](https://docs.scipy.org/doc/scipy/reference/generated/scipy.stats.pearsonr.html), [scipy.stats.f_oneway](https://docs.scipy.org/doc/scipy/reference/generated/scipy.stats.f_oneway.html).
