<div align="center">

<img src="public/favicon.svg" alt="Mây Việt" width="84" />

# Mây Việt

**Dự báo thời tiết cho các địa điểm ở Việt Nam, kèm phần thực nghiệm so sánh 4 mô hình dự báo nhiệt độ trước 1 giờ.**

![Python](https://img.shields.io/badge/Python-3.12%20%7C%203.13-3776AB?logo=python&logoColor=white)
![Node](https://img.shields.io/badge/Node.js-%E2%89%A5%2022.13-5FA04E?logo=nodedotjs&logoColor=white)
![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black)
![Vite](https://img.shields.io/badge/Vite-8-646CFF?logo=vite&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-5.9-3178C6?logo=typescript&logoColor=white)
![Data](https://img.shields.io/badge/Data-Open--Meteo%20%7C%20CC%20BY%204.0-orange)

[Chạy thử](#-chạy-nhanh) ·
[Chức năng](#-chức-năng) ·
[Kết quả](#-kết-quả-ở-tphcm) ·
[Cấu trúc](#-cấu-trúc-dự-án) ·
[Nguồn API](#-nguồn-dữ-liệu-và-api) ·
[Phát triển](#-phát-triển-giao-diện) ·
[Gặp lỗi?](#-khi-chạy-gặp-lỗi)

</div>

---

## ✨ Chức năng

Trang chính lấy dữ liệu từ [Open-Meteo](https://open-meteo.com/): **thời tiết hiện tại**, **dự báo theo giờ** và **dự báo 7 ngày**, có tìm địa điểm, định vị GPS và lưu địa điểm yêu thích. Thanh bên có thêm 4 phương pháp dự báo nhiệt độ giờ kế tiếp và một mục hỏi đáp bằng tiếng Việt.

| Mục ở thanh bên | Cách hoạt động |
| --- | --- |
| 🌤️ **Tổng quan** · **Dự báo 7 ngày** | Thời tiết hiện tại, biểu đồ từng giờ (liên tục kể cả qua nửa đêm) và 7 ngày tới. |
| 🌲 **Random Forest** | 25 đặc trưng từ các giờ trước, các chỉ số thời tiết và chu kỳ thời gian, dự báo **mức thay đổi** nhiệt độ sau 1 giờ. |
| 📈 **Time Series** | Holt–Winters cộng tính, chu kỳ 24 giờ. Mỗi lần dự báo dùng 72–168 giờ nhiệt độ liên tiếp. |
| 🚀 **Gradient Boosting** | `HistGradientBoostingRegressor`, cùng 25 đặc trưng đầu vào như Random Forest. |
| 🤖 **Chronos‑2 Small** | Mô hình huấn luyện sẵn, hiển thị trung vị và khoảng **P10–P90**. |
| 💬 **Hỏi đáp thời tiết** | Qwen2.5‑0.5B‑Instruct trả lời tiếng Việt từ dữ liệu địa điểm đang chọn. Với câu hỏi mang ô, app đối chiếu lời khuyên với xác suất mưa theo giờ. |
| ⭐ **Địa điểm đã lưu** | Danh sách yêu thích, lưu ngay trong trình duyệt. |

<details>
<summary><b>🔍 Xem 25 đặc trưng của Random Forest và Gradient Boosting</b></summary>

<br>

| Nhóm | Đặc trưng |
| --- | --- |
| Nhiệt độ (13) | Giờ hiện tại · trễ 1, 2, 3, 6, 12, 24 giờ · trung bình 3, 6, 24 giờ · độ lệch chuẩn 6 giờ · biến thiên 1 và 3 giờ |
| Thời tiết (8) | Độ ẩm, áp suất, tốc độ gió, mây che phủ: mỗi biến gồm giá trị hiện tại và biến thiên 3 giờ |
| Lịch (4) | Chu kỳ giờ (sin, cos) · chu kỳ năm (sin, cos) |

Công thức: `T_dự_đoán(t+1) = T(t) + mô_hình(X(t))`. Mô hình học **delta**, không phải nhiệt độ tuyệt đối. Chi tiết xem [PHUONG_PHAP_RANDOM_FOREST.md](PHUONG_PHAP_RANDOM_FOREST.md).

</details>

---

## 🚀 Chạy nhanh

> [!TIP]
> Dùng **Python 3.12 hoặc 3.13** để nạp được các mô hình TP.HCM đi kèm.

**Chuẩn bị:** giải nén toàn bộ gói, mở terminal trong thư mục dự án. Thư mục `dist/` phải nằm cạnh `app.py`, đừng chạy ngay trong file ZIP và đừng chỉ chép riêng `app.py`.

<details open>
<summary><b>🪟 Windows (PowerShell)</b></summary>

```powershell
python -m pip install -r requirements.txt
python app.py
```

Nếu Windows dùng lệnh `py`, thay `python` bằng `py`.

</details>

<details>
<summary><b>🍎 macOS / 🐧 Linux</b></summary>

```bash
python3 -m pip install -r requirements.txt
python3 app.py
```

</details>

Trình duyệt tự mở ở `http://localhost:5173`. Nếu cổng bận, app thử thêm 10 cổng kế tiếp, hãy mở đúng địa chỉ được in trong terminal. Giữ cửa sổ terminal mở khi dùng, nhấn **Ctrl+C** để dừng.

<details>
<summary><b>⚙️ Tùy chọn dòng lệnh của <code>app.py</code></b></summary>

| Lệnh | Tác dụng |
| --- | --- |
| `python app.py --port 5175` | Chọn cổng bắt đầu (1024–65525, mặc định 5173) |
| `python app.py --no-open` | Không tự mở trình duyệt |
| `python app.py --verbose` | In các yêu cầu HTTP để gỡ lỗi |
| `python app.py --help` | Xem toàn bộ tùy chọn |

</details>

### 🧠 Chạy full chức năng (Chronos + Hỏi đáp)

Cài thêm PyTorch bản CPU và thư viện AI trong **cùng** môi trường Python, rồi khởi động lại app.

```powershell
python -m pip install --index-url https://download.pytorch.org/whl/cpu torch==2.8.0
python -m pip install -r requirements-ai.txt
python app.py
```

Sau đó trong app:

- [ ] Khung **Chronos‑2 Small** → bấm **Chạy dự báo**. Nếu địa điểm chưa có kết quả, bấm **Tải mô hình và kiểm thử**.
- [ ] Khung **Hỏi đáp thời tiết** → bấm **Chuẩn bị Qwen**, rồi nhập câu hỏi.

> [!NOTE]
> Lần đầu cần Internet để tải trọng số Chronos (~112 MB) và Qwen (~988 MB). App lưu vào `models/ai-cache/` để dùng lại. Cả hai chạy ngay trên máy, **không cần API key**.

Khi chuyển sang địa điểm mới, bấm **Huấn luyện** trong khung dự báo tương ứng nếu app báo chưa có mô hình. Lịch sử ERA5 được lưu theo địa điểm. Mô hình chỉ hỗ trợ tọa độ trong vùng Việt Nam.

<details>
<summary><b>🔁 Huấn luyện lại Random Forest bằng dòng lệnh</b></summary>

Dùng CSV TP.HCM đi kèm, chạy trên Python 3.10 hoặc 3.11:

```powershell
python train_model.py --latitude 10.78 --longitude 106.70 --offline
```

Bỏ `--offline` để tải lại lịch sử từ Open-Meteo.

</details>

---

## 📊 Kết quả ở TP.HCM

Bốn mô hình được kiểm thử trên cùng **1.747 mốc giờ** của dữ liệu ERA5. Ở mỗi mốc, mô hình dự báo trước 1 giờ và chỉ dùng dữ liệu đã có lúc dự báo. **Persistence** (lấy nhiệt độ giờ hiện tại làm dự báo giờ sau) là cách đối chứng.

| Phương pháp | MAE (°C) | RMSE (°C) |
| --- | ---: | ---: |
| 🌲 Random Forest | **0,347** | **0,513** |
| 🚀 Gradient Boosting | **0,347** | 0,520 |
| 🤖 Chronos‑2 Small | 0,381 | 0,533 |
| 📈 Holt–Winters | 0,436 | 0,609 |
| ⚖️ Persistence | 0,546 | 0,762 |

```mermaid
xychart-beta
    title "MAE trên 1.747 mốc kiểm thử (°C, thấp hơn là tốt hơn)"
    x-axis ["Random Forest", "Gradient Boosting", "Chronos-2", "Holt-Winters", "Persistence"]
    y-axis "MAE (°C)" 0 --> 0.6
    bar [0.347, 0.347, 0.381, 0.436, 0.546]
```

Random Forest giảm MAE khoảng **36,5%** so với Persistence.

<details>
<summary><b>🧪 Cách chia dữ liệu và chọn tham số</b></summary>

<br>

```mermaid
flowchart LR
    A["8.760 giờ ERA5<br/>05/11/2025 → 04/11/2026"] --> B["8.735 mẫu có nhãn"]
    B --> C["Huấn luyện chọn tham số<br/>6.113 mẫu"]
    B --> D["Validation<br/>873 mẫu"]
    C & D --> E["Huấn luyện lại<br/>6.987 mẫu"]
    E --> F["Kiểm thử<br/>1.747 mốc cuối"]
```

- Random Forest và Gradient Boosting chọn cấu hình theo **MAE** trên 873 mẫu validation sau 6.113 mẫu huấn luyện.
- Sau khi chọn tham số, hai mô hình được huấn luyện lại trên 6.987 mẫu trước tập test.
- Tập test gồm 1.747 mốc cuối. Trình tự và các mốc này được lưu trong báo cáo JSON của từng mô hình.
- Bảng trên tính trên **toàn bộ** tập kiểm thử. Biểu đồ trong app chỉ hiển thị tối đa 72 mốc cuối.
- Số liệu tổng hợp nằm trong `models/`, CSV kết quả từng giờ của Random Forest nằm trong `reports/`.

</details>

<details>
<summary><b>♻️ Tái lập số liệu trong báo cáo</b></summary>

<br>

Chạy với dữ liệu và mô hình TP.HCM đi kèm để tính lại các bảng:

```powershell
python evaluate_report.py
```

Kết quả: `reports/validation_analysis/analysis.json` và `reports/validation_analysis/holdout_predictions.csv`. Cột dự báo Chronos trong CSV có 72 mốc cuối, còn MAE và RMSE được tính trên toàn bộ tập test từ lần chạy Chronos đã lưu.

Tạo lại các hình kết quả (cần Matplotlib):

```powershell
python -m pip install matplotlib==3.11.2
python evaluate_report.py --figures-dir reports/validation_analysis/figures
```

Có thể đổi địa điểm bằng `--latitude`, `--longitude` và thư mục xuất bằng `--output-dir`.

</details>

---

## 🧩 Cấu trúc dự án

```mermaid
flowchart LR
    U["🌐 Trình duyệt<br/>React + Vite"] -->|"dự báo, tìm địa điểm"| OM[("Open-Meteo")]
    U -->|"/api/*"| PY["🐍 app.py<br/>máy chủ Python"]
    PY --> RF["weather_ml.py<br/>Random Forest"]
    PY --> TS["weather_series.py<br/>Holt–Winters"]
    PY --> GB["weather_boosting.py<br/>Gradient Boosting"]
    PY --> CH["weather_chronos.py<br/>Chronos‑2 Small"]
    PY --> QA["weather_assistant.py<br/>Qwen2.5‑0.5B"]
    RF & TS & GB & CH --> D[("data/history<br/>ERA5 CSV")]
```

`app.py` phục vụ giao diện từ `dist/` và chạy API dự báo, hỏi đáp trên máy. Dữ liệu huấn luyện và kiểm thử lấy từ ERA5 qua Open-Meteo Historical Weather API.

<details>
<summary><b>📁 Các file chính</b></summary>

<br>

| File / thư mục | Vai trò |
| --- | --- |
| `app.py` | Máy chủ Python: phục vụ `dist/` và các route `/api/...` |
| `weather_ml.py` · `weather_series.py` · `weather_boosting.py` · `weather_chronos.py` | Bốn cách dự báo |
| `time_series_service.py` | Dịch vụ dùng chung (huấn luyện, trạng thái, dự báo) cho Time Series, Gradient Boosting và Chronos |
| `weather_assistant.py` | Hỏi đáp thời tiết bằng Qwen |
| `train_model.py` · `evaluate_report.py` | Huấn luyện lại Random Forest · tái lập số liệu báo cáo |
| `src/components/weather-app.tsx` | Trang chính và thanh điều hướng |
| `src/lib/weather-client.ts` | Gọi API, cache, gộp yêu cầu trùng, xử lý giới hạn 429 |
| `src/lib/weather.ts` | Chọn các mốc giờ để biểu đồ liên tục, kể cả qua nửa đêm |
| `src/index.css` · `src/glass-update.css` | Phần chính của giao diện sáng và tối |
| `data/history/` | CSV lịch sử ERA5 theo địa điểm |
| `models/` | Mô hình đã huấn luyện và báo cáo JSON (`models/ai-cache/` chứa trọng số AI tải về) |
| `reports/` | CSV và phân tích kiểm thử |
| `tests/` | Kiểm thử Node (`*.test.mjs`) và Python (`test_*.py`) |

</details>

<details>
<summary><b>🔌 Các route API của <code>app.py</code></b></summary>

<br>

| Mục | Route (đều bắt đầu bằng `/api/`) |
| --- | --- |
| Random Forest | `ml/status` · `ml/train` · `ml/predict` · `ml/export` |
| Time Series | `time-series/status` · `time-series/train` · `time-series/predict` |
| Gradient Boosting | `gradient-boosting/status` · `gradient-boosting/train` · `gradient-boosting/predict` |
| Chronos | `chronos/status` · `chronos/train` · `chronos/predict` |
| Hỏi đáp | `weather-assistant/status` · `weather-assistant/prepare` · `weather-assistant/ask` |

`status` và `export` dùng GET, các route còn lại dùng POST.

</details>

Xem thêm: [nguồn dữ liệu và API](#-nguồn-dữ-liệu-và-api) (bản đầy đủ: [NGUON_API.txt](NGUON_API.txt)) · [cách huấn luyện Random Forest](PHUONG_PHAP_RANDOM_FOREST.md) · [hướng dẫn mở trên laptop](HUONG_DAN_MO_TREN_LAPTOP.txt)

---

## 🔗 Nguồn dữ liệu và API

Ứng dụng lấy dữ liệu thời tiết từ [Open-Meteo](https://open-meteo.com/). **Trình duyệt gọi trực tiếp** các API bên dưới. `app.py` không chuyển yêu cầu Open-Meteo qua proxy Python, mà chỉ phục vụ giao diện và chạy các mô hình thực nghiệm.

| Dịch vụ | Địa chỉ API | Dùng để | Tài liệu |
| --- | --- | --- | --- |
| **Forecast** | `https://api.open-meteo.com/v1/forecast` | Thời tiết hiện tại, dự báo từng giờ và 7 ngày | [open-meteo.com/en/docs](https://open-meteo.com/en/docs) |
| **Geocoding** | `https://geocoding-api.open-meteo.com/v1/search` | Tìm địa điểm theo tên (dữ liệu địa danh từ GeoNames) | [open-meteo.com/en/docs/geocoding-api](https://open-meteo.com/en/docs/geocoding-api) |
| **Historical Weather** (ERA5) | `https://archive-api.open-meteo.com/v1/archive` | Lịch sử theo giờ để huấn luyện và kiểm thử mô hình | [open-meteo.com/en/docs/historical-weather-api](https://open-meteo.com/en/docs/historical-weather-api) |

**Nơi gọi trong mã nguồn** (`src/lib/weather-client.ts`):

| Hàm | Vai trò |
| --- | --- |
| `forecastUrl()` | Tạo URL lấy dự báo cho tọa độ đã chọn |
| `fetchForecast()` | Tải dữ liệu hiện tại, từng giờ và 7 ngày |
| `fetchCities()` | Lấy thông tin nhiều địa điểm trong một yêu cầu |
| `searchPlaces()` | Gửi tên địa điểm, ngôn ngữ `vi` và mã nước `VN` tới Geocoding |

<details>
<summary><b>⚙️ Các tham số chính của Forecast API</b></summary>

<br>

| Tham số | Ý nghĩa |
| --- | --- |
| `latitude`, `longitude` | Vĩ độ và kinh độ của địa điểm |
| `timezone=Asia/Ho_Chi_Minh` | Dùng giờ Việt Nam |
| `current` | Nhiệt độ, độ ẩm, cảm nhận, gió, mã thời tiết hiện tại |
| `hourly` | Nhiệt độ, khả năng mưa, gió… theo từng giờ |
| `daily` | Nhiệt độ cao/thấp, bình minh/hoàng hôn… theo từng ngày |
| `forecast_days=7` | Lấy 7 ngày dự báo |

Ví dụ rút gọn để tự xem JSON tại TP.HCM:

```text
https://api.open-meteo.com/v1/forecast?latitude=10.7769&longitude=106.7009&current=temperature_2m,weather_code&hourly=temperature_2m,precipitation_probability,wind_speed_10m&daily=temperature_2m_max,temperature_2m_min&timezone=Asia%2FHo_Chi_Minh&forecast_days=7
```

URL đầy đủ mà ứng dụng đang dùng nằm ở nút **Xem dữ liệu gốc** ngay dưới phần dự báo từng giờ.

</details>

<details>
<summary><b>🔎 Cách tự kiểm tra dữ liệu trên trình duyệt</b></summary>

<br>

- [ ] Mở ứng dụng và chọn một địa điểm.
- [ ] Nhấn **Xem dữ liệu gốc** dưới phần **24 giờ tới** để xem JSON từ API.
- [ ] Hoặc nhấn **F12 → Network**, chọn **Fetch/XHR** rồi tải lại trang.
- [ ] Tìm yêu cầu tới `api.open-meteo.com`, chọn **Response** để xem dữ liệu.

> [!NOTE]
> Nếu đang dùng dữ liệu đã lưu, có thể chưa phát sinh yêu cầu mới.

Mảng `hourly.time` chứa các giờ liên tiếp (23:00, 00:00, 01:00, 02:00…). Mảng `hourly.temperature_2m` cùng chỉ số chứa nhiệt độ của giờ tương ứng. Bản cập nhật hiển thị **mọi giờ** thay vì bỏ qua hai giờ như bản cũ. Chọn một giờ để xem nhiệt độ, khả năng mưa, gió và độ ẩm.

</details>

<details>
<summary><b>🕒 Giấy phép và độ mới của dữ liệu</b></summary>

<br>

- Dữ liệu theo [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) và được ghi nguồn trong ứng dụng.
- Gói API miễn phí dành cho **mục đích phi thương mại** và có giới hạn lượt sử dụng. Xem [điều khoản](https://open-meteo.com/en/terms).
- Thời tiết hiện tại là **ước tính từ mô hình**, không phải số đo cảm biến tại vị trí của bạn.
- Kiểm tra mỗi 15 phút không đồng nghĩa nguồn phát hành mô hình mới mỗi 15 phút.
- Hiển thị từng giờ dùng dữ liệu có sẵn trong **cùng một phản hồi** API, không gọi API riêng cho mỗi giờ.
- Dự báo thời tiết chính (hiện tại, từng giờ, 7 ngày) lấy từ Open-Meteo, không dùng dữ liệu ngẫu nhiên hay CSV thay API. Bốn mô hình thực nghiệm chỉ dự báo nhiệt độ giờ kế tiếp và không thay thế dữ liệu này.

</details>

---

## 🛠️ Phát triển giao diện

Chỉ cần khi sửa React hoặc CSS. Dùng **Node.js ≥ 22.13**. Chạy `python app.py` ở cổng 5173 trong một cửa sổ PowerShell để Vite gọi được API mô hình, rồi mở cửa sổ thứ hai:

```powershell
npm.cmd ci
$env:MAYVIET_API_PORT = '5173'
npm.cmd run dev -- --port 5174
```

Nếu Python in ra cổng khác, đặt `MAYVIET_API_PORT` theo cổng đó. Trên macOS/Linux dùng `npm` thay `npm.cmd` và `export MAYVIET_API_PORT=5173`.

Sau khi sửa, chạy kiểm thử rồi build lại `dist/`. App Python sẽ phục vụ bản build mới khi tải lại trang.

```powershell
npm.cmd test
npm.cmd run build
python -X utf8 -m unittest discover -s tests -p "test_*.py" -v
```

---

## 🩺 Khi chạy gặp lỗi

<details>
<summary><b>Báo thiếu <code>app.py</code> hoặc <code>dist/index.html</code></b></summary>

Kiểm tra đã giải nén hết và mở terminal đúng thư mục dự án, nơi `app.py` và `dist/` nằm cạnh nhau.

</details>

<details>
<summary><b>Vừa sửa code nhưng không thấy thay đổi</b></summary>

Sửa `app.py` thì dừng server (Ctrl+C) rồi chạy lại. Sửa giao diện thì chạy `npm.cmd run build` rồi tải lại trang.

</details>

<details>
<summary><b>Không tải được dự báo hoặc báo lỗi 429</b></summary>

Kiểm tra Internet, hoặc mở **Xem dữ liệu gốc** trên app để xem phản hồi của Open-Meteo. Khi API báo 429, chờ hết thời gian được thông báo rồi thử lại.

</details>

<details>
<summary><b>Chronos hoặc Hỏi đáp báo thiếu thư viện</b></summary>

Cần Python 3.12/3.13 và đã cài PyTorch CPU cùng `requirements-ai.txt` trong **cùng** môi trường Python với lệnh chạy `app.py`. Xem phần [Chạy full chức năng](#-chạy-full-chức-năng-chronos--hỏi-đáp).

</details>

---

## 📜 Dữ liệu và giấy phép

- Dữ liệu thời tiết do [Open-Meteo](https://open-meteo.com/) cung cấp theo [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
- Dữ liệu địa danh đến từ GeoNames qua Open-Meteo Geocoding.
- Giấy phép font Manrope: [public/fonts/OFL.txt](public/fonts/OFL.txt).
- Dữ liệu ERA5 là tái phân tích theo lưới, không phải số đo trạm tại đúng tọa độ. Kết quả kiểm thử chỉ phản ánh ERA5.
