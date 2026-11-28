# CLV Project Plan: từ xử lý dữ liệu đến ra quyết định

Tài liệu này là spec cho Claude Code. Làm **lần lượt từng phase**. Sau mỗi phase: dừng lại, tóm tắt kết quả (số liệu chính, hình, vấn đề phát hiện được) và chờ xác nhận trước khi sang phase tiếp theo.

---

## 0. Mục tiêu và ràng buộc

### Mục tiêu
Xây dựng pipeline CLV cho bối cảnh **không hợp đồng** (e-commerce):
1. Làm sạch dữ liệu giao dịch, tính RFM.
2. Fit 3 mô hình: **BG/NBD** (tần suất + churn), **Gamma–Gamma** (giá trị đơn), **Cox PH** (thời gian đến lần mua tiếp theo, giải thích bằng biến X).
3. Kiểm tra mô hình trên giai đoạn holdout.
4. Tính CLV 12 tháng và P(alive) cho từng khách, phân khúc, chạy kịch bản what-if.
5. Đề xuất treatment theo segment và mô phỏng A/B test để ra quyết định.

### Ràng buộc bắt buộc
- **Chỉ dùng dữ liệu công khai** (Online Retail II, UCI). Không dùng dữ liệu khách hàng thật hay dữ liệu production. Unit test dùng **dữ liệu tổng hợp (synthetic)**.
- **Hỏi trước khi chạy** lệnh cài package (`pip install`), tải file (`curl`, `wget`), xóa file (`rm`), `git push`, hoặc ghi ra ngoài thư mục project. Giải thích lý do khi hỏi.
- Không đọc, ghi hay in secrets (`.env`, key, credential…). Không hardcode secret.
- Code chỉ được push lên GitHub organization của công ty. Không tạo repo public, không push lên tài khoản cá nhân.
- Khi `git add`, stage từng file cụ thể, không dùng `git add .` hay `git commit -a`.
- Cố định random seed (`config.yaml`) để kết quả tái lập được.
- Kiểm tra API của thư viện theo **phiên bản đã cài** (đọc docstring hoặc docs) thay vì đoán, vì API của các thư viện CLV thay đổi giữa các phiên bản.

---

## 1. Môi trường và cấu trúc project

### Thư viện
- `pandas`, `numpy`, `openpyxl` (đọc file Excel)
- `pymc-marketing` (module `clv`: BetaGeoModel, GammaGammaModel). Mặc định fit nhanh bằng MAP; chỉ dùng MCMC khi cần phân phối đầy đủ của tham số.
  - Nếu `pymc-marketing` cài không được, dùng `lifetimes` làm phương án dự phòng (lưu ý thư viện này đã ngừng phát triển, có thể lỗi với pandas/numpy mới).
- `lifelines` (Cox PH, Kaplan–Meier, kiểm định giả định PH)
- `scipy`, `statsmodels` (kiểm định, power analysis)
- `matplotlib` (vẽ hình)
- `pytest`

### Cấu trúc thư mục
```
clv-project/
├── config.yaml              # ngày cắt, horizon, seed, ngưỡng segment, margin, discount rate
├── data/
│   ├── raw/                 # file gốc online_retail_II.xlsx
│   ├── interim/             # dữ liệu đã làm sạch
│   └── processed/           # bảng RFM, bảng survival, điểm số khách
├── src/
│   ├── data_prep.py         # Phase 1
│   ├── eda.py               # Phase 2
│   ├── features.py          # Phase 3: RFM calibration/holdout, bảng survival
│   ├── models_bgnbd.py      # Phase 4a
│   ├── models_gg.py         # Phase 4b
│   ├── models_cox.py        # Phase 4c
│   ├── validation.py        # Phase 5
│   ├── clv.py               # Phase 6
│   ├── segmentation.py      # Phase 7
│   ├── scenarios.py         # Phase 8
│   └── ab_test.py           # Phase 10
├── tests/                   # test với dữ liệu synthetic
├── reports/
│   ├── figures/
│   └── *.md                 # báo cáo từng phase
└── run_pipeline.py          # chạy toàn bộ pipeline theo thứ tự
```

---

## Phase 1: Nạp và làm sạch dữ liệu

### Dữ liệu
- **Online Retail II** (UCI Machine Learning Repository). Giao dịch của một cửa hàng online ở Anh, khoảng 12/2009 đến 12/2011.
- File Excel có 2 sheet (2009–2010 và 2010–2011). Gộp cả hai.
- Cột: `Invoice`, `StockCode`, `Description`, `Quantity`, `InvoiceDate`, `Price`, `Customer ID`, `Country`.
- Nếu file chưa có trong `data/raw/`, **hỏi người dùng**: tự đặt file vào, hoặc cho phép tải.

### Quy tắc làm sạch
1. Bỏ dòng thiếu `Customer ID`. Báo cáo tỉ lệ bị bỏ.
2. Bỏ hóa đơn hủy (`Invoice` bắt đầu bằng `"C"`). Báo cáo số lượng.
3. Bỏ dòng `Quantity <= 0` hoặc `Price <= 0`.
4. Bỏ các `StockCode` không phải sản phẩm (ví dụ `POST`, `DOT`, `M`, `BANK CHARGES`, `AMAZONFEE`, `ADJUST`…). Liệt kê các mã đã bỏ.
5. Bỏ dòng trùng lặp hoàn toàn.
6. Tạo `line_value = Quantity * Price`.
7. **Gộp về cấp hóa đơn**: `customer_id`, `invoice`, `invoice_date` (ngày, bỏ giờ), `invoice_value`, `n_items`, `n_distinct_products`, `country`.
8. Nhiều hóa đơn của cùng một khách trong **cùng một ngày** gộp thành một giao dịch (BG/NBD làm việc ở cấp ngày).
9. **Ngoại lai**: đánh dấu (không xóa) khách có giá trị giao dịch trên phân vị 99.9 hoặc nhiều dấu hiệu bán sỉ. Ghi lại để thử độ nhạy ở Phase 5.

### Đầu ra
- `data/interim/transactions.parquet` (cấp giao dịch-ngày)
- `reports/01_data_cleaning.md`: số dòng trước/sau từng bước, khoảng thời gian, số khách, số giao dịch.

### Test
- Hàm làm sạch chạy đúng trên một DataFrame synthetic nhỏ có đủ các trường hợp: hóa đơn hủy, số lượng âm, thiếu ID, mã không phải sản phẩm, trùng lặp, nhiều hóa đơn cùng ngày.

---

## Phase 2: Mô tả quá khứ (EDA và RFM)

Mục tiêu: hiểu tình trạng hiện tại trước khi mô hình hóa.

1. Doanh thu và số giao dịch theo tháng.
2. Phân phối: số lần mua mỗi khách, giá trị giao dịch, khoảng cách giữa các lần mua.
3. **Tỉ lệ khách chỉ mua một lần**.
4. **Cohort retention**: nhóm khách theo tháng mua đầu tiên, tỉ lệ còn mua ở các tháng sau (heatmap).
5. **RFM mô tả**: chấm điểm R, F, M theo ngũ phân vị (1–5), đặt tên segment cơ bản (ví dụ Champions, Loyal, At Risk, Hibernating, New).
6. So sánh theo `country` (UK và ngoài UK) và theo cohort.

### Đầu ra
- `reports/02_eda.md` kèm hình trong `reports/figures/`.
- Nêu 3–5 nhận xét chính (ví dụ: tỉ lệ churn cao ở cohort nào, segment nào giá trị đơn lớn).

---

## Phase 3: Chia thời gian và tạo đặc trưng

### Chia dữ liệu theo thời gian (không chia ngẫu nhiên theo khách)
```
|──── Calibration ────|──── Holdout ────|
 2009-12-01   2011-06-30  2011-07-01  2011-12-09
```
- Ngày cắt đặt trong `config.yaml`.
- Chỉ giữ khách có giao dịch đầu tiên **trong** giai đoạn calibration.

### Bảng RFM cho calibration (mỗi khách một dòng)
| Cột | Định nghĩa |
|---|---|
| `frequency` (x) | Số ngày có giao dịch **lặp lại** (không tính lần đầu) |
| `recency` (tₓ) | Số ngày từ lần mua đầu đến lần mua gần nhất |
| `T` | Số ngày từ lần mua đầu đến cuối calibration |
| `monetary_value` (m̄) | Trung bình giá trị các giao dịch **lặp lại** (không tính lần đầu). Bằng 0 nếu `frequency = 0` |

### Giá trị thực tế trong holdout
- `holdout_frequency`: số ngày có giao dịch trong holdout.
- `holdout_monetary`: trung bình giá trị giao dịch trong holdout.

### Bảng survival cho Cox (mỗi khoảng cách giữa hai lần mua là một dòng)
- `duration`: số ngày từ một lần mua đến lần mua tiếp theo.
- `event = 1` nếu có lần mua tiếp theo trước ngày cắt; `event = 0` (censored) nếu chưa, khi đó `duration` = số ngày từ lần mua cuối đến ngày cắt.
- Biến X (tính tại thời điểm của lần mua bắt đầu khoảng, **chỉ dùng thông tin quá khứ**, tránh rò rỉ dữ liệu tương lai):
  - `order_number` (lần mua thứ mấy)
  - `last_order_value` (log)
  - `last_n_distinct_products`
  - `avg_order_value_to_date` (log)
  - `tenure_days` (từ lần mua đầu)
  - `is_uk`
  - `month_of_purchase` hoặc mùa (nếu cần, dùng làm strata)
- Vì một khách có nhiều dòng, dùng **cluster robust standard error theo `customer_id`**.

### Đầu ra
- `data/processed/rfm_calibration.parquet`, `rfm_holdout.parquet`, `survival_calibration.parquet`
- Test: tính RFM đúng trên dữ liệu synthetic có kết quả biết trước.

---

## Phase 4: Mô hình

### 4a. BG/NBD (tần suất và churn)
- Fit trên `frequency`, `recency`, `T`.
- Báo cáo tham số (r, α, a, b) và diễn giải:
  - Phân phối Gamma(r, α) của tốc độ mua giữa các khách: trung bình r/α.
  - Phân phối Beta(a, b) của xác suất rời bỏ sau mỗi lần mua: trung bình a/(a+b).
- Hàm dự đoán: số giao dịch kỳ vọng trong t ngày tới, và `P(alive)` cho từng khách.
- So sánh nhanh với Pareto/NBD nếu thư viện hỗ trợ (tùy chọn).

### 4b. Gamma–Gamma (giá trị đơn)
- Chỉ fit trên khách có `frequency > 0`.
- **Kiểm tra giả định trước**: tương quan giữa `frequency` và `monetary_value`. Nếu |r| > 0.3, cảnh báo trong báo cáo.
- Báo cáo tham số (p, q, γ) và giá trị đơn kỳ vọng cho từng khách.
- Minh họa shrinkage: so `monetary_value` thô với giá trị dự đoán, tô màu theo `frequency`.

### 4c. Cox PH (thời gian đến lần mua tiếp theo)
- Fit `CoxPHFitter` trên bảng survival, robust SE theo khách.
- Báo cáo hazard ratio và khoảng tin cậy 95% cho từng biến, diễn giải bằng lời (ví dụ HR = 1.3 nghĩa là tốc độ mua lại cao hơn 30%).
- **Kiểm tra giả định PH** (Schoenfeld residuals). Nếu vi phạm: thử stratify hoặc thêm tương tác với thời gian, ghi lại lựa chọn.
- Vẽ đường Kaplan–Meier theo vài nhóm (ví dụ `order_number` = 1, 2–3, 4+).
- Hàm dự đoán cho khách hiện tại: xác suất mua lại trong s ngày tới, có điều kiện đã chờ r ngày:
  `P = 1 − S(r + s | X) / S(r | X)`
- Lưu ý trong báo cáo: hazard ratio là **liên hệ, không phải nhân quả**.

### Đầu ra
- Mô hình đã fit lưu trong `models/` (pickle hoặc định dạng của thư viện).
- `reports/04_models.md`

---

## Phase 5: Validation trên holdout

### BG/NBD
1. Dự đoán số giao dịch trong holdout cho từng khách, so với `holdout_frequency`: MAE, RMSE.
2. **Đường cộng dồn theo tuần**: tổng giao dịch dự đoán và thực tế (calibration + holdout) trên cùng một hình.
3. **Calibration theo frequency**: nhóm khách theo `frequency` trong calibration (0, 1, 2, …, 7+), so trung bình dự đoán và thực tế trong holdout.
4. **Baseline** để so sánh: tốc độ mua lịch sử × độ dài holdout. Mô hình phải tốt hơn baseline.

### Gamma–Gamma
- Với khách có mua trong holdout: so giá trị đơn dự đoán và thực tế (MAE, tương quan).
- Thử lại khi bỏ các khách ngoại lai đã đánh dấu ở Phase 1, báo cáo độ nhạy.

### Cox
- Concordance index trên holdout: dùng bảng survival dựng tại ngày cắt, sự kiện là có mua lại trong holdout.
- So xác suất mua lại dự đoán với tỉ lệ thực tế theo thập phân vị (calibration plot).

### Tiêu chí chấp nhận (ghi rõ đạt hay không)
- BG/NBD tốt hơn baseline về MAE.
- Tổng giao dịch dự đoán trong holdout lệch thực tế không quá ±15%.
- C-index của Cox ≥ 0.65.
- Nếu không đạt: đề xuất điều chỉnh (đổi ngày cắt, xử lý ngoại lai, đổi mô hình) và **hỏi trước khi làm**.

### Đầu ra
- `reports/05_validation.md` kèm hình.

---

## Phase 6: Tính CLV

1. **Fit lại** BG/NBD và Gamma–Gamma trên **toàn bộ dữ liệu** (calibration + holdout).
2. Tính cho từng khách, horizon 12 tháng:
   - Số giao dịch kỳ vọng, `P(alive)`, giá trị đơn kỳ vọng.
   - **CLV** = tổng theo tháng của (giao dịch kỳ vọng × giá trị đơn kỳ vọng × margin) / (1 + d)^t
   - `margin` và `d` (discount rate theo tháng) lấy từ `config.yaml`. Mặc định margin = 0.3, discount rate năm = 10%.
3. **Phân phối CLV** cho từng khách bằng mô phỏng Monte Carlo (mặc định 1.000 lần): rút số giao dịch từ BG/NBD, rút giá trị từng đơn từ Gamma–Gamma, cộng lại. Báo cáo trung bình và khoảng 5%–95%.
4. Gộp CLV theo `country`, cohort và segment RFM của Phase 2.

### Đầu ra
- `data/processed/customer_scores.parquet`: `customer_id`, `exp_purchases_12m`, `p_alive`, `exp_order_value`, `clv_mean`, `clv_p05`, `clv_p95`, `prob_repurchase_30d` (từ Cox).
- `reports/06_clv.md`

---

## Phase 7: Phân khúc

Ma trận **CLV × P(alive)**, ngưỡng theo phân vị (đặt trong `config.yaml`; mặc định CLV cao = top 20%, P(alive) cao ≥ 0.7):

| | P(alive) cao | P(alive) thấp |
|---|---|---|
| **CLV cao** | `VIP` | `High-value at risk` |
| **CLV thấp** | `Regular` | `Low-value lapsed` |

Thêm segment `New` cho khách mới mua lần đầu trong 60 ngày gần nhất.

Với mỗi segment báo cáo: số khách, tổng CLV, CLV trung bình, P(alive) trung bình, giá trị đơn trung bình, hazard mua lại trung bình (từ Cox), và đặc điểm nổi bật.

### Đầu ra
- `reports/07_segments.md`

---

## Phase 8: Kịch bản what-if

Mô phỏng CLV khi thay đổi một chỉ số cho từng segment:
1. Tốc độ mua tăng 10% và 20%.
2. Giá trị đơn trung bình tăng 10%.
3. Xác suất rời bỏ giảm 10%.

Báo cáo mức tăng CLV (tuyệt đối và %) cho từng kịch bản × segment, xếp hạng xem **cải thiện chỉ số nào ở segment nào có lợi nhất**.

Ghi rõ trong báo cáo: đây là **kịch bản giả định**, không phải tác động nhân quả của một chiến dịch. Tác động thật phải đo bằng A/B test ở Phase 10.

### Đầu ra
- `reports/08_scenarios.md`

---

## Phase 9: Đề xuất treatment

Dựa trên Phase 7 và Phase 8, đề xuất cho từng segment:

| Segment | Mục tiêu | Treatment gợi ý | KPI chính |
|---|---|---|---|
| VIP | Giữ chân | Chương trình khách thân thiết, ưu đãi độc quyền, không giảm giá đại trà | Retention, CLV |
| High-value at risk | Kéo lại | Email hoặc ưu đãi cá nhân hóa, gửi theo thời điểm hazard mua lại giảm mạnh (từ Cox) | Tỉ lệ mua lại trong 30–60 ngày |
| Regular | Tăng giá trị | Upsell, cross-sell, bundle | Giá trị đơn trung bình |
| New | Tạo lần mua thứ hai | Ưu đãi cho đơn thứ hai | Tỉ lệ mua lần 2 |
| Low-value lapsed | Tiết kiệm chi phí | Kênh chi phí thấp hoặc không tác động | Chi phí trên doanh thu |

- Ước tính chi phí treatment và mức tăng tối thiểu cần đạt để có lời (break-even), dùng CLV từ Phase 6.
- Chọn **1–2 treatment ưu tiên** để thử nghiệm ở Phase 10.

### Đầu ra
- `reports/09_treatments.md`

---

## Phase 10: Mô phỏng A/B test và ra quyết định

Dữ liệu không có thử nghiệm thật, nên mô phỏng trên giai đoạn holdout để luyện quy trình.

1. **Thiết kế**
   - Segment mục tiêu: ví dụ `High-value at risk`.
   - Chỉ số chính: tỉ lệ mua lại trong 60 ngày (hoặc doanh thu trên mỗi khách).
   - **Power analysis**: với mức tăng tối thiểu có ý nghĩa (MDE) từ Phase 9, α = 0.05, power = 0.8, cần bao nhiêu khách mỗi nhóm. Nếu segment không đủ khách, báo cáo và đề xuất kéo dài thời gian hoặc nới segment.
2. **Chia ngẫu nhiên** khách trong segment thành treatment / control (50/50, seed cố định). Kiểm tra cân bằng giữa hai nhóm (CLV, frequency, recency).
3. **Giả lập tác động**: nhóm treatment có thêm giao dịch tương ứng mức tăng tốc độ mua 10% (tham số trong `config.yaml`). Thử thêm kịch bản tác động bằng 0 để kiểm tra tỉ lệ dương tính giả.
4. **Phân tích**
   - Chênh lệch giữa hai nhóm, khoảng tin cậy 95% (z-test cho tỉ lệ, bootstrap cho doanh thu).
   - Uplift doanh thu và lợi nhuận ròng sau chi phí treatment.
5. **Quy tắc quyết định**
   - Triển khai rộng nếu: khoảng tin cậy của uplift lợi nhuận nằm hoàn toàn trên 0.
   - Dừng nếu: khoảng tin cậy nằm hoàn toàn dưới hoặc quanh 0 với mức tăng nhỏ hơn break-even.
   - Không kết luận được: đề xuất tăng cỡ mẫu.
6. Ghi lại: kết quả thử nghiệm thật sau này dùng để thay giả định what-if ở Phase 8.

### Đầu ra
- `reports/10_ab_test.md`

---

## Phase 11: Kế hoạch monitoring

Viết `reports/11_monitoring.md` gồm:
- Tần suất fit lại mô hình (mặc định hằng tháng).
- So sánh dự đoán và thực tế theo tuần (tổng giao dịch, tổng doanh thu). Cảnh báo khi lệch quá ±15% hai tuần liên tiếp.
- Theo dõi drift: phân phối frequency, recency, giá trị đơn so với lần fit trước.
- Theo dõi kích thước và di chuyển giữa các segment.
- Danh sách KPI theo dõi cho từng treatment đang chạy.

---

## Báo cáo tổng hợp

Sau khi xong tất cả phase, viết `reports/00_summary.md` (1–2 trang):
1. Tình trạng hiện tại (từ Phase 2).
2. Độ tin cậy của mô hình (từ Phase 5).
3. Phân bố giá trị khách hàng và segment (Phase 6–7).
4. Đòn bẩy cải thiện lớn nhất (Phase 8).
5. Treatment đề xuất và kết quả A/B test mô phỏng (Phase 9–10).
6. Hạn chế: dữ liệu bán sỉ, biến X ít, kết quả what-if không phải nhân quả, A/B test là mô phỏng.

---

## Cách bắt đầu

Prompt mẫu cho Claude Code:

> Đọc `CLV_PROJECT_PLAN.md`. Tạo cấu trúc project và `config.yaml`, liệt kê các package cần cài và hỏi tôi trước khi cài. Sau đó làm Phase 1 và dừng lại báo cáo.
