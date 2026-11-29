# Đọc mã nguồn Mây Việt

Để hiểu cách app chạy, bắt đầu từ `app.py`. Phần trình duyệt bắt đầu ở `src/main.tsx`. Mỗi tệp ở các bảng dưới có mô tả ngắn về vai trò; phần "Giải thích theo tệp" ở cuối liệt kê từng đoạn code làm gì, theo thứ tự trong tệp.

## Chạy ứng dụng và cấu hình

| Tệp | Công dụng |
| --- | --- |
| [README.md](README.md) | Hướng dẫn mở app, cài thư viện và xem kết quả kiểm thử. |
| [GIAI_THICH_CODE.md](GIAI_THICH_CODE.md) | Tra công dụng của từng tệp và từng đoạn code. |
| [HUONG_DAN_MO_TREN_LAPTOP.txt](HUONG_DAN_MO_TREN_LAPTOP.txt) | Các bước mở bản đã giải nén bằng Python trên Windows. |
| [app.py](#tep-app-py) | Khởi động web cục bộ, phục vụ giao diện và xử lý các API mô hình. |
| [requirements.txt](#tep-requirements-txt) | Danh sách thư viện Python cho ba mô hình dự báo cơ bản. |
| [requirements-ai.txt](#tep-requirements-ai-txt) | Danh sách thư viện bổ sung cho Chronos và Qwen. |
| [.gitignore](#tep-gitignore) | Các đường dẫn Git bỏ qua, chẳng hạn môi trường ảo và bộ nhớ đệm. |
| [index.html](#tep-index-html) | Trang HTML đầu vào của Vite, đặt vị trí để React gắn giao diện. |
| [vite.config.ts](#tep-vite-config-ts) | Cấu hình React, đường dẫn `@/` và proxy đến máy chủ Python. |
| [tsconfig.json](#tep-tsconfig-json) | Các quy tắc để TypeScript kiểm tra mã nguồn. |
| [package.json](#tep-package-json) | Các lệnh phát triển, build, kiểm thử và thư viện phía giao diện. |
| [package-lock.json](#tep-package-lock-json) | Danh sách phiên bản phụ thuộc do npm khóa để các máy cài cùng một bộ. |

## Mô hình và dữ liệu

| Tệp | Công dụng |
| --- | --- |
| [weather_ml.py](#tep-weather-ml-py) | Đọc ERA5, tạo đặc trưng, chọn độ sâu cây bằng validation và dự báo bằng Random Forest. |
| [train_model.py](#tep-train-model-py) | Chạy huấn luyện Random Forest từ terminal, dùng ERA5 trên mạng hoặc CSV đã lưu. |
| [weather_series.py](#tep-weather-series-py) | Dự báo nhiệt độ bằng Holt–Winters cộng tính với chu kỳ 24 giờ. |
| [weather_boosting.py](#tep-weather-boosting-py) | Chọn số vòng lặp bằng validation, huấn luyện và dự báo bằng Histogram Gradient Boosting. |
| [weather_chronos.py](#tep-weather-chronos-py) | Nạp Chronos‑2 Small và dự báo trung vị cùng khoảng P10–P90. |
| [weather_assistant.py](#tep-weather-assistant-py) | Chọn số liệu phù hợp với câu hỏi và gọi Qwen chạy trên máy. |
| [time_series_service.py](#tep-time-series-service-py) | Điều phối huấn luyện, kiểm thử, lưu kết quả và gọi dự báo cho ba mô hình bổ sung. |
| [NGUON_API.txt](NGUON_API.txt) | Các dịch vụ cung cấp dữ liệu và cách kiểm tra lời gọi Open-Meteo. |
| [PHUONG_PHAP_RANDOM_FOREST.md](PHUONG_PHAP_RANDOM_FOREST.md) | Cách chuẩn bị dữ liệu, huấn luyện và đọc kết quả Random Forest. |
| [data/history/vn_10p78_106p70.csv](#tep-data-history-vn-10p78-106p70-csv) | Lịch sử ERA5 theo giờ ở khu vực TP.HCM. |
| [data/history/vn_10p78_106p70.source.json](#tep-data-history-vn-10p78-106p70-source-json) | Nguồn, tọa độ, đơn vị và dấu kiểm của CSV lịch sử. |
| [models/vn_10p78_106p70.metrics.json](#tep-models-vn-10p78-106p70-metrics-json) | Thông tin huấn luyện và điểm kiểm thử Random Forest. |
| [models/vn_10p78_106p70.joblib](models/vn_10p78_106p70.joblib) | Mô hình Random Forest đã huấn luyện, lưu ở dạng nhị phân. |
| [models/vn_10p78_106p70.time-series.json](#tep-models-vn-10p78-106p70-time-series-json) | Tham số san bằng và kết quả kiểm thử Holt–Winters. |
| [models/vn_10p78_106p70.gradient-boosting.json](#tep-models-vn-10p78-106p70-gradient-boosting-json) | Điểm kiểm thử, cấu hình và dấu kiểm mô hình Gradient Boosting. |
| [models/vn_10p78_106p70.gradient-boosting.joblib](models/vn_10p78_106p70.gradient-boosting.joblib) | Mô hình Gradient Boosting đã huấn luyện, lưu ở dạng nhị phân. |
| [models/vn_10p78_106p70.chronos.json](#tep-models-vn-10p78-106p70-chronos-json) | Phiên bản checkpoint, sai số và độ bao phủ của khoảng dự báo Chronos. |
| [reports/vn_10p78_106p70_holdout.csv](#tep-reports-vn-10p78-106p70-holdout-csv) | Kết quả từng giờ của Random Forest trên tập kiểm thử. |
| [evaluate_report.py](evaluate_report.py) | Tính lại các bảng, kiểm định Diebold–Mariano và hình từ dữ liệu và mô hình TP.HCM đi kèm. |
| [reports/validation_analysis/analysis.json](#tep-reports-validation-analysis-analysis-json) | Số liệu chính xác dùng để trình bày các bảng và hình trong báo cáo. |
| [reports/validation_analysis/holdout_predictions.csv](#tep-reports-validation-analysis-holdout-predictions-csv) | Dự báo đối chiếu trên 1.747 mốc test, với 72 mốc cuối của Chronos. |

## Giao diện và tài nguyên

| Tệp | Công dụng |
| --- | --- |
| [src/main.tsx](#tep-src-main-tsx) | Nạp kiểu giao diện và gắn cây React vào `#root`. |
| [src/components/weather-app.tsx](#tep-src-components-weather-app-tsx) | Trang chính, tìm địa điểm, cài đặt và các mục ở thanh điều hướng. |
| [src/components/hourly-forecast.tsx](#tep-src-components-hourly-forecast-tsx) | Biểu đồ cùng thẻ xem dự báo từng giờ. |
| [src/components/random-forest-panel.tsx](#tep-src-components-random-forest-panel-tsx) | Khung huấn luyện, dự báo và xem kết quả Random Forest. |
| [src/components/time-series-panel.tsx](#tep-src-components-time-series-panel-tsx) | Khung dùng chung cho Holt–Winters, Gradient Boosting và Chronos. |
| [src/components/weather-assistant-panel.tsx](#tep-src-components-weather-assistant-panel-tsx) | Khung chuẩn bị Qwen, gửi câu hỏi và hiển thị câu trả lời. |
| [src/lib/weather.ts](#tep-src-lib-weather-ts) | Kiểu dữ liệu, đổi đơn vị, mã thời tiết và ghép các mốc theo giờ. |
| [src/lib/weather-client.ts](#tep-src-lib-weather-client-ts) | Lấy dữ liệu Open-Meteo, lưu cache và chuẩn bị đầu vào dự báo. |
| [src/lib/ml-client.ts](#tep-src-lib-ml-client-ts) | Kiểu dữ liệu và hàm gửi yêu cầu đến API cục bộ của Python. |
| [src/index.css](#tep-src-index-css) | Bố cục, màu, kiểu chữ và các quy tắc giao diện chung. |
| [src/glass-update.css](#tep-src-glass-update-css) | Hiệu ứng nền kính mờ và một số điều chỉnh bố cục. |
| [src/random-forest.css](#tep-src-random-forest-css) | Kiểu hiển thị khung Random Forest và biểu đồ so sánh. |
| [src/time-series.css](#tep-src-time-series-css) | Kiểu hiển thị chung và màu riêng của ba khung dự báo bổ sung. |
| [src/weather-assistant.css](#tep-src-weather-assistant-css) | Bố cục ô nhập, nút thao tác và vùng câu trả lời Qwen. |
| [public/favicon.svg](#tep-public-favicon-svg) | Biểu tượng Mây Việt hiện trên tab trình duyệt. |
| [public/manifest.webmanifest](#tep-public-manifest-webmanifest) | Tên, màu và biểu tượng khi mở ứng dụng web từ màn hình chính. |
| [public/fonts/OFL.txt](public/fonts/OFL.txt) | Văn bản giấy phép font Manrope. |
| [public/fonts/manrope-latin.woff2](public/fonts/manrope-latin.woff2) | Tệp font Manrope nén cho nhóm ký tự Latin cơ bản. |
| [public/fonts/manrope-vietnamese.woff2](public/fonts/manrope-vietnamese.woff2) | Tệp font Manrope nén chứa nhóm ký tự tiếng Việt. |

## Kiểm thử

| Tệp | Công dụng |
| --- | --- |
| [tests/test_app.py](#tep-tests-test-app-py) | Kiểm tra HTTP, đường dẫn tĩnh, cách chọn cổng và khởi chạy Python. |
| [tests/test_weather_ml.py](#tep-tests-test-weather-ml-py) | Kiểm tra dữ liệu, mô hình Random Forest và các API dự báo cục bộ. |
| [tests/test_weather_series.py](#tep-tests-test-weather-series-py) | Kiểm tra Holt–Winters, các mốc so sánh và việc chỉ dùng dữ liệu quá khứ. |
| [tests/test_weather_boosting.py](#tep-tests-test-weather-boosting-py) | Kiểm tra Gradient Boosting trên cùng mốc đánh giá với Random Forest. |
| [tests/test_weather_chronos.py](#tep-tests-test-weather-chronos-py) | Kiểm tra đầu vào, phân vị và cách tách các cửa sổ dự báo Chronos. |
| [tests/test_weather_assistant.py](#tep-tests-test-weather-assistant-py) | Kiểm tra cách chọn mốc thời tiết, chuẩn bị Qwen và đối chiếu lời khuyên về mưa. |
| [tests/weather-client.test.mjs](#tep-tests-weather-client-test-mjs) | Kiểm tra các yêu cầu Open-Meteo, bộ nhớ đệm, tìm kiếm và giới hạn 429. |
| [tests/hourly-timeline.test.mjs](#tep-tests-hourly-timeline-test-mjs) | Kiểm tra mốc hiện tại, các giờ qua nửa đêm và giá trị bị thiếu. |
| [tests/ml-context.test.mjs](#tep-tests-ml-context-test-mjs) | Kiểm tra cửa sổ dữ liệu đưa vào dự báo và việc loại các giờ tương lai. |

## Tệp trong dist

`dist/` là bản Vite tạo để `app.py` phục vụ ngay. Khi muốn theo dõi một dòng giao diện, mở mã trong `src/`. Các tệp nhị phân và kết quả build được ghi công dụng ở đây để dễ tìm.

| Tệp | Công dụng |
| --- | --- |
| [dist/assets/index-BNWFZNt2.css](dist/assets/index-BNWFZNt2.css) | Các kiểu CSS đã gộp và tối ưu khi build. |
| [dist/assets/index-Ciq8br2b.js](dist/assets/index-Ciq8br2b.js) | Gói JavaScript và thư viện của trang đã build. |
| [dist/favicon.svg](dist/favicon.svg) | Bản sao của `public/favicon.svg` để trình duyệt tải trực tiếp. |
| [dist/fonts/manrope-latin.woff2](dist/fonts/manrope-latin.woff2) | Bản sao của `public/fonts/manrope-latin.woff2` để trình duyệt tải trực tiếp. |
| [dist/fonts/manrope-vietnamese.woff2](dist/fonts/manrope-vietnamese.woff2) | Bản sao của `public/fonts/manrope-vietnamese.woff2` để trình duyệt tải trực tiếp. |
| [dist/fonts/OFL.txt](dist/fonts/OFL.txt) | Bản sao của `public/fonts/OFL.txt` để trình duyệt tải trực tiếp. |
| [dist/index.html](dist/index.html) | Trang HTML mà `app.py` trả về, chứa đường dẫn tới JS và CSS sau build. |
| [dist/manifest.webmanifest](dist/manifest.webmanifest) | Bản sao của `public/manifest.webmanifest` để trình duyệt tải trực tiếp. |

## Giải thích theo tệp

<a id="tep-app-py"></a>
### [app.py](app.py)

Khởi động web cục bộ, phục vụ giao diện và xử lý các API mô hình.

Các đoạn code theo thứ tự trong tệp:

- File này mở Mây Việt trên localhost, phục vụ giao diện đã build và điều phối API mô hình.
- Để chú thích kiểu được xử lý muộn, thuận tiện khi hai lớp tham chiếu nhau.
- argparse đọc các tùy chọn như --port, --no-open và --verbose từ terminal.
- errno giúp nhận biết lỗi cổng đang được chương trình khác sử dụng.
- mimetypes tìm Content-Type cho những loại tài nguyên chưa có trong bảng riêng.
- socket cung cấp tùy chọn giữ cổng độc quyền trên Windows, tránh hai ứng dụng dùng nhầm cùng cổng.
- sys đọc phiên bản Python, in lỗi ra stderr và trả mã kết thúc chương trình.
- Timer mở trình duyệt ở luồng phụ để máy chủ không bị chặn khi mở ứng dụng.
- webbrowser gọi trình duyệt mặc định của Windows, macOS hoặc Linux.
- HTTPStatus đặt tên rõ ràng cho mã HTTP như 200, 400, 403, 404 và 405.
- Handler xử lý từng yêu cầu; ThreadingHTTPServer phục vụ nhiều file đồng thời.
- Path xử lý đường dẫn có dấu/khoảng trắng; PurePosixPath đọc đường dẫn trong URL.
- Tách phần đường dẫn khỏi query và giải mã các ký tự phần trăm trong URL.
- Lấy vị trí thật của app.py, không phụ thuộc thư mục đang đứng trong terminal.
- Tệp tĩnh chỉ được đọc trong dist. Các đường /api/ được chuyển đến dịch vụ riêng.
- Chỉ lắng nghe trên máy hiện tại; không mở máy chủ ra mạng LAN hoặc Internet.
- Giữ cổng cũ để yêu thích/cài đặt tại localhost:5173 tiếp tục được trình duyệt nhận.
- Nếu cổng bận, thử thêm 10 cổng tiếp theo thay vì đóng ứng dụng ngay.
- Giới hạn dung lượng JSON trước khi đọc thân yêu cầu để tránh giữ quá nhiều dữ liệu trong bộ nhớ.
- Mỗi đường dẫn cố định trỏ đến một phương thức HTTP, nhóm dịch vụ và thao tác được phép.
- Khai báo MIME rõ cho JS/CSS/font để tránh Windows nhận sai kiểu JavaScript.
- Bộ xử lý gửi giao diện và nhận yêu cầu mô hình. Trình duyệt vẫn gọi Open-Meteo để lấy dự báo thời tiết trực tiếp.
- Chú thích kiểu cho thuộc tính server có sẵn của lớp cha, giúp IDE gợi ý chính xác.
- Tên máy chủ dùng trong HTTP header; không thay đổi dữ liệu thời tiết.
- Mỗi kết nối có thời gian chờ để kết nối bỏ dở không giữ luồng quá lâu.
- Header chung cho cả phản hồi thành công và lỗi; gọi lớp cha để kết thúc header.
- Không cache file giao diện cũ: sau khi build lại, tải trang sẽ dùng file mới.
- Yêu cầu trình duyệt dùng đúng Content-Type, không tự đoán kiểu nội dung.
- GET đọc trạng thái mô hình, xuất CSV hoặc gửi tệp tĩnh theo đường dẫn.
- HEAD chỉ trả header, không gửi nội dung; hữu ích khi kiểm tra tài nguyên.
- POST nhận dữ liệu huấn luyện, dự báo, chuẩn bị Qwen hoặc câu hỏi thời tiết.
- Trả 405 khi phương thức HTTP không phù hợp, kèm danh sách phương thức có thể dùng.
- Dùng lại cùng một hàm cho những phương thức không hỗ trợ, tránh lặp code.
- Chỉ import và khởi tạo dịch vụ Random Forest khi được gọi lần đầu. Dùng khóa để các luồng dùng chung một bản.
- Tạo dịch vụ Holt–Winters với lịch sử và báo cáo Random Forest làm nguồn đối chiếu.
- Chọn dịch vụ theo nhóm trong bảng API và giữ lại đối tượng đã tạo để dùng cho lần gọi sau.
- Đặt mặc định tải Hugging Face trước khi các thư viện AI được nạp. Giữ giá trị người chạy đã cấu hình nếu có.
- Qwen có dịch vụ hỏi đáp riêng. Với hai mô hình còn lại, truyền hàm kiểm thử và hàm dự báo vào dịch vụ chung.
- Mã hóa phản hồi JSON thành UTF-8. Giữ nguyên tiếng Việt và từ chối xuất NaN hoặc vô cực.
- Kiểm tra kiểu nội dung, giới hạn kích thước và chỉ nhận đối tượng JSON cho các yêu cầu POST.
- Phân biệt đường dẫn API với tệp tĩnh. Sau khi kiểm tra phương thức, chuyển yêu cầu tới đúng dịch vụ.
- API chỉ chấp nhận tên máy cục bộ. Nếu trình duyệt gửi Origin, giá trị đó phải khớp trang đang chạy.
- POST đọc tham số từ JSON. GET đọc từ chuỗi truy vấn phía sau đường dẫn.
- Hỏi đáp nhận cả nội dung câu hỏi và dự báo nguồn. Các mô hình nhiệt độ làm việc theo tọa độ và giờ đầu vào.
- Trả CSV làm tệp tải về. Tên tệp được tạo bởi dịch vụ Random Forest.
- Trả mã HTTP theo loại lỗi để giao diện phân biệt dữ liệu sai, thư viện thiếu và lỗi xử lý.
- Đổi URL thành file hợp lệ dưới dist; trả None nếu đã gửi phản hồi lỗi.
- Query như ?v=1 không thuộc tên file; strict từ chối mã UTF-8 sai.
- Chặn ký tự NUL và dấu gạch chéo Windows để URL không bị hiểu thành đường dẫn khác.
- Không cho URL có .. đi ngược thư mục để đọc file bên ngoài dist.
- Bỏ dấu / đầu URL rồi ghép với thư mục giao diện; resolve xử lý cả liên kết tượng trưng.
- Kiểm tra lại sau resolve để chặn cả symlink/junction trỏ ra ngoài dist.
- URL thư mục như / dùng index.html; không hiển thị danh sách file.
- index.html cũng phải ở trong dist, kể cả khi là symlink.
- Chỉ chấp nhận file thật; thư mục không có index và URL lạ trả 404.
- URL/đường dẫn hỏng là lỗi yêu cầu; không làm dừng toàn bộ máy chủ.
- Hàm dùng chung cho GET/HEAD, giúp hai cách lấy file có header nhất quán.
- Nếu _requested_file đã trả lỗi thì dừng, tránh gửi thêm một phản hồi nữa.
- Đọc bytes để giữ nguyên font/ảnh/JavaScript; không giải mã nhầm file nhị phân.
- File có thể vừa bị xóa hoặc không đọc được sau bước kiểm tra; trả 404.
- Ưu tiên bảng MIME riêng, rồi thư viện Python; loại lạ dùng octet-stream.
- 200 nghĩa là tải thành công; Content-Length là số byte, không phải số ký tự.
- Dùng chung một đường gửi phản hồi cho HTML, tài nguyên và API. Với HEAD chỉ gửi tiêu đề.
- HEAD có cùng kích thước/header với GET nhưng không gửi thân phản hồi.
- Người dùng đóng tab hoặc hủy tải: bỏ qua kết nối đó, giữ ứng dụng hoạt động.
- Mặc định không in mỗi request; --verbose bật log để xem file nào lỗi khi gỡ rối.
- Mang theo mã HTTP và lời giải thích để bộ định tuyến trả đúng lỗi.
- ThreadingHTTPServer cho phép trình duyệt tải JS, CSS và font đồng thời.
- Luồng phục vụ không ngăn chương trình thoát sau khi người dùng bấm Ctrl+C.
- Trên Windows không bật SO_REUSEADDR vì ý nghĩa của nó khác Unix; cổng bận phải chuyển cổng.
- Nối handler với thư mục giao diện; địa chỉ luôn cố định là HOST cục bộ.
- Lưu dịch vụ mô hình dùng chung cho các yêu cầu. RLock cho phép tạo dịch vụ này từ dịch vụ khác đã giữ khóa.
- Windows đặt cờ độc quyền TRƯỚC bind; các hệ điều hành khác dùng cách bind của lớp cha.
- argparse gọi hàm này để kiểm tra --port trước khi khởi tạo máy chủ.
- Để lại 10 cổng phía sau cho cơ chế dự phòng; cổng TCP lớn nhất là 65535.
- Thử bind thật thay vì chỉ dò cổng, tránh khoảng trống giữa lúc dò và lúc mở server.
- Dừng sớm với hướng dẫn rõ nếu chỉ chép app.py mà thiếu giao diện đi kèm.
- Kiểm tra cả lời gọi trực tiếp từ Python, không chỉ tham số qua terminal.
- range dừng trước đầu mút nên +1 để thử cả cổng mặc định và 10 cổng tiếp theo.
- EADDRINUSE/10048 là cổng bận; Windows 10013 cũng có thể là cổng được giữ riêng/độc quyền.
- Thử hết khoảng cổng vẫn bận thì báo lỗi để chọn --port khác; không ghi đè chương trình đang chạy.
- Mở trình duyệt là tiện ích; nếu không mở tự động được, server vẫn chạy bình thường.
- Lỗi mở trình duyệt không phải lỗi API thời tiết; in URL để người dùng tự mở.
- Đóng gói thao tác khởi chạy trong main để import app trong test không tự bật server.
- Kiểm tra phiên bản Python tối thiểu trước khi khởi động.
- Giao diện dòng lệnh có --help để người dùng xem cách sử dụng mà không cần mở code.
- Lỗi thiếu giao diện, cổng hoặc quyền mở socket được báo ngắn gọn, không in traceback khó đọc.
- Dùng cổng đã bind thành công; có thể khác --port khi cổng được yêu cầu đang bận.
- Socket đã sẵn sàng; mở trình duyệt sau 0,4 giây trong lúc vòng phục vụ bắt đầu.
- Vòng lặp nhận yêu cầu cho đến Ctrl+C; khoảng poll ngắn giúp phản hồi dừng nhanh.
- Dọn timer và socket dù dừng bình thường hay có lỗi; không gọi shutdown từ chính luồng serve_forever.
- Chỉ chạy main khi gọi python app.py; SystemExit trả mã kết thúc cho terminal.

<a id="tep-requirements-txt"></a>
### [requirements.txt](requirements.txt)

Danh sách thư viện Python cho ba mô hình dự báo cơ bản.

Các đoạn code theo thứ tự trong tệp:

- Các thư viện cần để chạy Random Forest, Holt–Winters và Gradient Boosting.
- NumPy xử lý mảng số, SciPy hỗ trợ tối ưu và scikit-learn cung cấp mô hình cây. Các bản này khớp với mô hình TP.HCM đi kèm.
- Với Python 3.10 hoặc 3.11, pip chọn bản tương thích theo khoảng phiên bản này.
- Joblib lưu và nạp mô hình cây đã huấn luyện.

<a id="tep-requirements-ai-txt"></a>
### [requirements-ai.txt](requirements-ai.txt)

Danh sách thư viện bổ sung cho Chronos và Qwen.

Các đoạn code theo thứ tự trong tệp:

- Cài thêm các thư viện để chạy Chronos‑2 Small và Qwen trên Python 3.12 hoặc 3.13.
- Dùng chung các phiên bản thư viện của phần dự báo cơ bản.
- PyTorch thực hiện phép tính cho Chronos và Qwen.
- Thư viện Chronos nạp checkpoint và tạo các phân vị dự báo nhiệt độ.
- Transformers nạp tokenizer và mô hình Qwen để xử lý câu hỏi.

<a id="tep-gitignore"></a>
### [.gitignore](.gitignore)

Các đường dẫn Git bỏ qua, chẳng hạn môi trường ảo và bộ nhớ đệm.

Các đoạn code theo thứ tự trong tệp:

- Danh sách tệp và thư mục Git bỏ qua khi theo dõi dự án.
- Thư viện npm, kết quả build và dữ liệu tạm của TypeScript được tạo lại khi cần.
- Bỏ qua thiết lập riêng của máy và tệp log sinh ra khi dùng npm.
- Bỏ qua bytecode và môi trường ảo Python.
- Trọng số Chronos và Qwen tải về nằm trong cache cục bộ.

<a id="tep-index-html"></a>
### [index.html](index.html)

Trang HTML đầu vào của Vite, đặt vị trí để React gắn giao diện.

Các đoạn code theo thứ tự trong tệp:

- Vỏ HTML của ứng dụng; giao diện chính được React render từ src/main.tsx.
- Khai báo ngôn ngữ tiếng Việt cho trình đọc màn hình và trình duyệt.
- UTF-8 giúp tiếng Việt có dấu hiển thị đúng.
- Độ rộng theo màn hình thiết bị để CSS responsive hoạt động.
- Đặt màu thanh trình duyệt, mô tả ngắn của trang và tùy chọn mở từ màn hình chính trên iOS.
- Biểu tượng tab lấy từ public/favicon.svg; public được Vite chép vào dist.
- Mô tả tên/icon/cách mở của ứng dụng web; không tạo chế độ offline khi chưa có service worker.
- Tên xuất hiện trên tab trình duyệt; có thể sửa thương hiệu tại đây.
- React sẽ đưa toàn bộ giao diện vào phần tử này; phải khớp getElementById trong main.tsx.
- Vite xử lý TSX từ điểm vào này; mở bằng dev server, không nhấp đúp HTML dưới dạng file://.

<a id="tep-vite-config-ts"></a>
### [vite.config.ts](vite.config.ts)

Cấu hình React, đường dẫn `@/` và proxy đến máy chủ Python.

Các đoạn code theo thứ tự trong tệp:

- CẤU HÌNH CÔNG CỤ: Vite phục vụ code lúc phát triển và tạo bản dist khi build.
- defineConfig cung cấp kiểu và gợi ý thuộc tính cấu hình Vite.
- Plugin biên dịch JSX/TSX và cập nhật giao diện nhanh khi sửa code React.
- Đổi đường dẫn alias sang đường dẫn hệ điều hành.
- Đọc cổng của app.py để Vite gửi các yêu cầu mô hình về đúng máy chủ khi phát triển.
- Bật hỗ trợ React cho Vite.
- Cho phép import @/lib/weather thay cho các đường dẫn ../../lib/weather dài.
- Dev server dùng cổng cố định 5173 trên laptop; nếu bận thì báo lỗi để người dùng xử lý hoặc chọn --port khác.
- Chuyển tiếp /api khi có cổng Python và giữ Host gốc để máy chủ kiểm tra Origin.

<a id="tep-tsconfig-json"></a>
### [tsconfig.json](tsconfig.json)

Các quy tắc để TypeScript kiểm tra mã nguồn.

| Dòng | Nội dung |
| ---: | --- |
| 2 | `compilerOptions` — Nhóm các thiết lập cho trình kiểm tra TypeScript. |
| 3, 4 | `target`, `lib` — Chuẩn JavaScript và các API trình duyệt được khai báo. |
| 5, 6, 7 | `module`, `moduleResolution`, `jsx` — Cách tìm module và xử lý JSX khi build bằng Vite. |
| 8, 9, 10 | `strict`, `noEmit`, `isolatedModules` — Kiểm tra kiểu chặt, kiểm tra từng module và để Vite tạo bản build. |
| 11, 12, 13 | `esModuleInterop`, `skipLibCheck`, `resolveJsonModule` — Các tùy chọn tương thích module và nhập tệp JSON. |
| 14, 15, 16 | `types`, `baseUrl`, `paths` — Kiểu dữ liệu của Vite và Node, đường dẫn gốc và bí danh `@/`. |
| 18 | `include` — Giới hạn phạm vi kiểm tra ở `src` và cấu hình Vite. |

<a id="tep-package-json"></a>
### [package.json](package.json)

Các lệnh phát triển, build, kiểm thử và thư viện phía giao diện.

| Dòng | Nội dung |
| ---: | --- |
| 2, 3, 4, 5, 6 | `name`, `version`, `private`, `type`, `description` — Tên dự án, phiên bản, mô tả và chế độ ES module. `private` giữ gói ở phạm vi dự án. |
| 7 | `engines` — Phiên bản Node.js để dùng công cụ frontend. |
| 10 | `scripts` — Các lệnh mở Vite, build, xem thử, kiểm thử và khởi chạy Python. |
| 11, 13, 12, 14, 15 | `dev`, `preview`, `build`, `test`, `start` — Mở chế độ phát triển, xem thử bản build, tạo `dist/`, chạy kiểm thử JS và mở `app.py`. |
| 17, 23 | `dependencies`, `devDependencies` — Thư viện của giao diện và bộ công cụ để phát triển, kiểm tra kiểu, build. |

<a id="tep-package-lock-json"></a>
### [package-lock.json](package-lock.json)

Danh sách phiên bản phụ thuộc do npm khóa để các máy cài cùng một bộ.

| Dòng | Nội dung |
| ---: | --- |
| 2–6 | Thông tin dự án và phiên bản định dạng lockfile. |
| 7–27 | Mục gốc liệt kê thư viện trực tiếp của dự án. |
| 28–1419 | Các mục `node_modules/...` ghi phiên bản cài, nguồn tải, dấu kiểm và phụ thuộc của từng thư viện. |

<a id="tep-weather-ml-py"></a>
### [weather_ml.py](weather_ml.py)

Đọc ERA5, tạo đặc trưng, chọn độ sâu cây bằng validation và dự báo bằng Random Forest.

Các đoạn code theo thứ tự trong tệp:

- File này lấy lịch sử ERA5, tạo đặc trưng, huấn luyện Random Forest và cung cấp các hàm dùng chung cho mô hình nhiệt độ.
- Các thư viện ML được cài qua requirements.txt. app.py chỉ import module này khi gọi một API dùng mô hình.
- Thứ tự tên phải khớp tuyệt đối với vector trong _features_at; không đưa nhiệt độ tương lai vào đầu vào.
- Tọa độ được kiểm tra và làm tròn 2 chữ số (~1 km); mỗi khu vực có mô hình riêng, không dùng model TP.HCM cho Hà Nội.
- Chuỗi API đang dùng giờ Việt Nam; chuyển về datetime không tz nhưng luôn hiểu là GMT+7.
- Xuất mốc giờ theo định dạng có phút, thống nhất với dữ liệu và biểu đồ phía giao diện.
- Thiếu/NaN/vô cực/ngoài giới hạn thì giữ None; không thay bằng số 0 hoặc nội suy bằng dữ liệu tương lai.
- Kiểm tra các mảng cùng chiều dài, thời gian tăng đều và không trùng. Khoảng thiếu giờ được giữ để loại cửa sổ liên quan.
- Một mẫu dùng 25 mốc từ t-24 đến t. Tra bằng timestamp để khoảng trống không bị hiểu nhầm là trễ đúng một giờ.
- Giờ/ngày của mốc cần dự đoán là lịch đã biết, không phải dữ liệu thời tiết tương lai.
- X chỉ dùng quá khứ/hiện tại; y_delta = T(t+1)-T(t). Dự báo cuối cùng cộng delta trở lại T(t).
- Đánh giá trên nhiệt độ °C, không phải delta; R² không có ý nghĩa khi nhãn gần như không đổi nên trả None.
- Giữ seed cố định và tối đa bốn luồng CPU. Tập validation chọn độ sâu của cây.
- Bỏ một mẫu ở biên để nhãn cuối của train có trước giờ neo đầu của validation.
- Khi MAE bằng nhau, ưu tiên cấu hình xuất hiện trước trong danh sách.
- Giữ nguyên 20% cuối làm test. Chọn tham số trong 80% đầu, rồi huấn luyện lại trước biên test.
- Mô hình đánh giá học lại trên toàn bộ dữ liệu trước test, trừ một mẫu ở biên test.
- Sau khi chốt kết quả holdout, fit model triển khai trên toàn bộ lịch sử. Không tính lại điểm bằng model đã học holdout.
- Ghi vào tệp tạm rồi thay tệp đích bằng thao tác nguyên tử để người đọc không thấy nội dung đang được ghi.
- Đổi dữ liệu báo cáo thành JSON UTF-8 trước khi ghi tệp nguyên tử.
- CSV có UTF-8 BOM để tên tiếng Việt đọc được bằng Excel; các số liệu gốc vẫn giữ đơn vị °C/kmh/hPa.
- Dịch vụ giữ trạng thái tác vụ và cache các tệp Random Forest theo tọa độ.
- Chỉ dùng các đường dẫn tự dựng theo tọa độ. RAM giữ tối đa 4 model; các model khác còn trên đĩa.
- Tạo đường dẫn CSV lịch sử, metadata nguồn, mô hình joblib, báo cáo và CSV kiểm thử của một địa điểm.
- Lịch sử lưu cục bộ có thể dùng để huấn luyện offline; không đọc pickle từ URL hoặc file người ngoài cung cấp.
- Ghi dữ liệu lịch sử cùng mã kiểm tra SHA-256 và số dòng để phát hiện tệp đã bị thay đổi.
- API cố định ERA5, 365 ngày, kết thúc trước hiện tại 7 ngày để tránh vùng lịch sử chưa hoàn tất.
- Đọc thời điểm được phép gọi lại nguồn lịch sử. Lưu giới hạn vào đĩa để lần chạy sau vẫn biết phải chờ.
- Tôn trọng Retry-After dạng giây hoặc HTTP-date, không tự gửi lại liên tục.
- Artifact chứa model thật và kết quả đánh giá; metrics JSON/holdout CSV là bản đọc được cho báo cáo.
- Xóa bản giữ trong RAM sau khi ghi mô hình mới để yêu cầu sau dùng đúng tệp hiện tại.
- Không nạp artifact khác phiên bản sklearn/NumPy/joblib: refit CSV để tránh pickle không tương thích.
- Dấu thời gian sửa tệp cho biết có thể dùng bản trong RAM hay phải đọc lại từ đĩa.
- Đối chiếu mã kiểm tra với báo cáo trước khi mở joblib, rồi xác nhận đúng loại mô hình.
- API trạng thái đọc kết quả đã có. Chỉ yêu cầu huấn luyện mới khởi động tác vụ và lấy lịch sử nếu cần.
- Khóa ngăn hai lượt train cùng lúc. Tác vụ chạy nền nên trang và dự báo API vẫn sử dụng được.
- Chạy huấn luyện nền. Có thể ưu tiên lịch sử cục bộ khi cần bộ kiểm thử cho các mô hình so sánh.
- Nếu nguồn trực tuyến lỗi, dùng lịch sử thật đã lưu.
- Tạo mô hình, lưu kết quả và trả trạng thái sẵn sàng. Nhánh xử lý lỗi bên dưới giữ thông báo để người dùng đọc.
- Chỉ giữ dữ liệu <= as_of trước khi tạo đặc trưng. Thay giá trị tương lai trong request không đổi kết quả RF.
- Xuất CSV đúng model đang chọn; endpoint không nhận tên đường dẫn từ trình duyệt.

<a id="tep-train-model-py"></a>
### [train_model.py](train_model.py)

Chạy huấn luyện Random Forest từ terminal, dùng ERA5 trên mạng hoặc CSV đã lưu.

Các đoạn code theo thứ tự trong tệp:

- File này chạy huấn luyện Random Forest bằng dòng lệnh. Dùng cờ offline để đọc lịch sử ERA5 đã lưu.
- Chỉ import ML sau khi đọc tham số, để --help vẫn hoạt động nếu chưa cài thư viện.
- Mặc định dùng tọa độ TP.HCM. Người chạy có thể chọn tọa độ khác bằng tham số dòng lệnh.
- Lấy đường dẫn lưu dữ liệu và mô hình theo thư mục chứa mã nguồn dù terminal đang mở ở chỗ khác.
- Dùng pipeline của giao diện: chọn tham số bằng validation, chấm trên test và lưu mô hình triển khai.
- In cấu hình được chọn, số liệu validation/test và vị trí mô hình để kiểm tra nhanh.
- Trả mã lỗi 1 nếu thiếu thư viện hoặc không huấn luyện được. Mã 0 ở trên báo lệnh hoàn tất.
- Chỉ bắt đầu huấn luyện khi chạy file trực tiếp. Import file sẽ không khởi động tác vụ.

<a id="tep-weather-series-py"></a>
### [weather_series.py](weather_series.py)

Dự báo nhiệt độ bằng Holt–Winters cộng tính với chu kỳ 24 giờ.

Các đoạn code theo thứ tự trong tệp:

- File này cài đặt Holt–Winters cộng tính cho mục Time Series và so sánh kết quả với Random Forest.
- Chu kỳ nhiệt độ tính theo ngày. Cần ít nhất ba ngày liên tiếp và dùng tối đa bảy ngày.
- Lùi từng giờ từ mốc đầu vào, dừng nếu thiếu dữ liệu rồi đảo danh sách sang thứ tự thời gian tăng dần.
- Chạy công thức Holt–Winters trên nhiều cửa sổ cùng độ dài. Alpha, beta và gamma là hệ số của mức, xu hướng và chu kỳ.
- Hai ngày đầu dùng để ước lượng mức nhiệt, xu hướng theo giờ và độ chênh của từng giờ trong ngày.
- Mỗi số đo mới cập nhật mức và xu hướng, sau đó cập nhật đúng vị trí giờ trong chu kỳ 24 giờ.
- Dự báo giờ kế tiếp bằng mức hiện tại cộng xu hướng một giờ và thành phần chu kỳ của giờ đích.
- Gom các mốc dự báo có cùng số giờ đầu vào để đưa vào một mảng NumPy. Mỗi cửa sổ kết thúc trước giờ đích.
- Chỉ lấy nhãn tới mốc cho phép khi tối ưu tham số. Ưu tiên cửa sổ đủ bảy ngày nếu có.
- Tổng bình phương sai số là mục tiêu tối ưu. Hàm tối ưu giới hạn mỗi hệ số trong khoảng 0 đến 1.
- Giữ bộ tham số ban đầu nếu thuật toán tối ưu không cho kết quả hữu hạn hoặc làm sai số tăng.
- Kiểm lại các mốc ERA5 của Random Forest rồi so sánh trên những mốc đủ đầu vào cho cả hai mô hình.
- Dùng dữ liệu huấn luyện để chọn tham số chấm điểm. Tham số dự báo trực tiếp được chọn lại từ toàn bộ dữ liệu đã có.
- Mỗi dòng đối chiếu gồm nhiệt độ thực và ba dự báo. Tính điểm trên toàn bộ phần giao, chỉ giữ 72 dòng cuối cho biểu đồ.
- Kiểm tra dữ liệu giờ từ giao diện trước khi áp dụng bộ tham số đã lưu để dự báo giờ tiếp theo.
- Hai mảng giờ và nhiệt độ phải khớp độ dài. Các mốc giờ phải tăng dần và không trùng.
- Chỉ dùng nhiệt độ tới mốc đầu vào và giữ giờ thiếu dữ liệu như một khoảng đứt trong chuỗi.
- Trả cả nhiệt độ, mức thay đổi và số giờ đầu vào. Cờ stale báo dữ liệu quá hai giờ.

<a id="tep-weather-boosting-py"></a>
### [weather_boosting.py](weather_boosting.py)

Chọn số vòng lặp bằng validation, huấn luyện và dự báo bằng Histogram Gradient Boosting.

Các đoạn code theo thứ tự trong tệp:

- File này dùng lại dữ liệu của Random Forest để huấn luyện và đánh giá Gradient Boosting, rồi dự báo trên dữ liệu mới.
- Dùng sai số tuyệt đối để huấn luyện. Ba tham số tiếp theo giới hạn tốc độ học, số vòng lặp và độ lớn của từng cây.
- Huấn luyện đủ số vòng đã chọn. Kết quả kiểm thử theo thời gian được tính riêng bên dưới.
- Tạo báo cáo kiểm thử và trả về mô hình đã học để dịch vụ lưu cho lần dự báo sau.
- Tái sử dụng cùng 25 đặc trưng. Nhãn học là mức chênh nhiệt độ, còn nhiệt độ gốc dùng để đổi kết quả về °C.
- Đối chiếu cả giờ, nhiệt độ thực và mốc đối chứng để chắc rằng hai mô hình được chấm trên đúng cùng dữ liệu.
- Chọn số vòng bằng validation, rồi fit lại trên toàn bộ dữ liệu trước test trừ mẫu ở biên.
- Cộng dự báo mức chênh vào nhiệt độ gốc trước khi tính sai số.
- Ghép từng dự báo với nhiệt độ thực, Random Forest và cách lấy nhiệt độ hiện tại cho giờ sau.
- Báo cáo lưu điểm trên toàn bộ tập kiểm thử cùng tối đa 72 mốc cuối cho biểu đồ.
- Nhận dữ liệu Open-Meteo theo giờ và dùng mô hình đã lưu để dự báo giờ kế tiếp.
- Xác thực các mảng theo giờ rồi lấy 25 giờ liên tiếp kết thúc tại mốc đầu vào.
- Chuyển dự báo chênh lệch về nhiệt độ tuyệt đối và đánh dấu dữ liệu đầu vào quá hai giờ.

<a id="tep-weather-chronos-py"></a>
### [weather_chronos.py](weather_chronos.py)

Nạp Chronos‑2 Small và dự báo trung vị cùng khoảng P10–P90.

Các đoạn code theo thứ tự trong tệp:

- File này nạp Chronos-2 Small đã huấn luyện sẵn, kiểm thử theo mốc Random Forest và dự báo nhiệt độ giờ tới trên CPU.
- Cố định phiên bản checkpoint và dùng chung thư mục ai-cache để lần chạy sau có thể đọc lại trọng số.
- Mỗi mốc dự báo dùng từ 25 đến 168 giờ liên tiếp. Dự báo trả ba phân vị P10, P50 và P90.
- Kiểm tra thư viện đã cài mà chưa cần nạp PyTorch hay tải dữ liệu mô hình.
- Chỉ báo có cache khi đúng snapshot đã có cả cấu hình lẫn trọng số.
- Dùng một bản mô hình đã nạp cho thư mục cache hiện tại. Khóa ngăn hai yêu cầu tải cùng lúc.
- Tải các tệp cần thiết từ đúng phiên bản checkpoint khi được phép. Nếu có đủ cache, mở bản cục bộ.
- Giới hạn tối đa 4 luồng và nạp trọng số safetensors từ đĩa vào CPU.
- Lấy các giờ liên tiếp đến mốc đầu vào. Nhiệt độ là chuỗi cần dự báo, các chỉ số khác là đầu vào quá khứ.
- Đảo thứ tự về cũ đến mới rồi đưa các chuỗi về mảng float32 theo định dạng Chronos.
- Dự báo một bước theo lô. Tắt cross-learning để mỗi mốc kiểm thử chỉ dùng cửa sổ quá khứ của chính nó.
- Lấy ba phân vị cho giờ kế tiếp rồi kiểm tra kích thước và tính hữu hạn của kết quả.
- Giữ dự báo trung vị và sắp hai biên để khoảng dự báo luôn chứa trung vị.
- Dùng checkpoint nguyên gốc trên các mốc kiểm thử Random Forest. Bước này không huấn luyện thêm Chronos.
- Đối chiếu nhiệt độ thực và nhiệt độ giờ trước để tránh chấm trên phiên bản dữ liệu ERA5 khác.
- Chia nhỏ bộ kiểm thử. Mỗi cửa sổ dừng trước giờ đích và thời gian đo chỉ tính phần gọi dự báo.
- Tính sai số của dự báo trung vị, tỷ lệ nhiệt độ thực rơi vào khoảng P10–P90 và độ rộng trung bình.
- Chỉ dự báo sau khi báo cáo đúng phiên bản checkpoint và mốc đầu vào không nằm ở tương lai.
- Trả nhiệt độ giờ tới, hai biên dự báo, độ trễ dữ liệu và thời gian suy luận để giao diện hiển thị.

<a id="tep-weather-assistant-py"></a>
### [weather_assistant.py](weather_assistant.py)

Chọn số liệu phù hợp với câu hỏi và gọi Qwen chạy trên máy.

Các đoạn code theo thứ tự trong tệp:

- File này chọn dữ liệu Open-Meteo theo câu hỏi, nạp Qwen trên CPU và trả lời bằng tiếng Việt.
- Cố định tên và phiên bản Qwen. Danh sách bên dưới giới hạn những tệp cần cho mô hình và tokenizer.
- Đặt cách trả lời, ngôn ngữ và quy tắc dùng đúng số liệu, đơn vị, địa điểm và khung giờ.
- Giữ xác suất mưa cao nhất và giờ tương ứng để so với lời khuyên do Qwen tạo.
- Tạo lời khuyên trực tiếp từ dữ liệu. Từ 50% trở lên gợi ý mang ô, dưới mức đó cho người dùng cân nhắc.
- Kiểm tra lời khuyên, xác suất và giờ. Nếu ghi ngày thì ngày phải đúng. Dưới 50% cần khớp nguyên câu tham chiếu.
- Gom câu hỏi, các số liệu gửi vào Qwen, giờ dữ liệu và lời khuyên đối chứng nếu có.
- Giới hạn độ dài văn bản, bỏ dấu điều khiển dạng token và thu gọn khoảng trắng.
- Viết thường và bỏ dấu tiếng Việt để nhận ra các cụm giờ và từ khóa dù kiểu gõ khác nhau.
- Chuyển mốc ngày giờ từ Open-Meteo thành datetime. Trả None nếu định dạng hoặc giá trị không hợp lệ.
- Chuyển riêng mốc theo ngày sang date để lọc dự báo ngày.
- Giữ số hữu hạn trong khoảng hợp lệ của từng chỉ số. Giá trị thiếu hoặc sai sẽ không đi vào câu trả lời.
- Đổi °C sang °F nếu giao diện yêu cầu và ghép đơn vị vào số liệu đã làm tròn.
- Đọc chỉ số tại đúng vị trí trong mảng theo giờ hoặc theo ngày, sau đó áp dụng kiểm tra số.
- Nhận dạng ngày cụ thể, hôm nay, ngày mai và ngày kia dựa trên mốc Open-Meteo.
- Giờ viết rõ được ưu tiên. Nếu chỉ hỏi một buổi, chọn phạm vi giờ của buổi đó.
- Ghép tên vào chỉ số có dữ liệu. Trường thiếu sẽ được bỏ khi nối thành câu.
- Đọc dữ liệu thời tiết gửi từ giao diện, kiểm tra múi giờ Việt Nam và chỉ giữ thông tin liên quan để tạo ngữ cảnh.
- Nhận ra câu hỏi về hiện tại để mô hình không lẫn chỉ số tại mốc hiện tại với các giờ dự báo.
- Thêm các chỉ số hiện tại khi câu hỏi không chỉ định ngày hoặc hỏi về hôm nay.
- Lọc mốc đã qua và giờ ngoài yêu cầu. Với câu hỏi không chỉ định ngày, dùng tối đa 30 giờ tiếp theo.
- Chọn giờ có xác suất mưa cao nhất trong phần đã lọc để tạo lời khuyên có số liệu đối chiếu.
- Thêm phần dự báo theo ngày cho câu hỏi so sánh. Xác suất mưa tại đây là mức cao nhất của cả ngày.
- Quản lý trạng thái tải mô hình và trả lời qua API. Khóa tải và khóa sinh câu trả lời được dùng riêng.
- Kiểm tra tên thư viện AI mà chưa import Torch để nút trạng thái phản hồi nhanh.
- Trả trạng thái mô hình và hướng dẫn cài nếu thiếu phụ thuộc.
- Bắt đầu chuẩn bị Qwen trong luồng nền khi người dùng yêu cầu hoặc thử lại sau lỗi.
- Ưu tiên dùng snapshot đúng phiên bản đã lưu. Tải các tệp thiếu khi chưa mở được bản cục bộ.
- Giới hạn CPU, mở tokenizer và trọng số safetensors có sẵn rồi đưa mô hình sang chế độ suy luận.
- Cập nhật trạng thái sau khi tải mô hình. Phân biệt thiếu thư viện với lỗi khi lấy hoặc nạp trọng số.
- Chuẩn bị ngữ cảnh đã lọc rồi sinh câu trả lời. Mỗi thời điểm chỉ xử lý một yêu cầu sinh văn bản.
- Nếu lời khuyên mang ô không khớp số liệu, dùng câu tham chiếu và trả mode để giao diện ghi rõ nguồn.
- Dùng mẫu hội thoại của Qwen để đổi hướng dẫn và số liệu thành token, rồi giới hạn chiều dài và thời gian sinh.
- Chỉ giải mã phần Qwen vừa sinh, bỏ phần đầu vào và các token điều khiển.

<a id="tep-time-series-service-py"></a>
### [time_series_service.py](time_series_service.py)

Điều phối huấn luyện, kiểm thử, lưu kết quả và gọi dự báo cho ba mô hình bổ sung.

Các đoạn code theo thứ tự trong tệp:

- File này quản lý tác vụ và kết quả cho Time Series, Gradient Boosting và Chronos. Cả ba đối chiếu với cùng bộ kiểm thử Random Forest.
- Dịch vụ dùng chung nhận hàm tạo báo cáo và hàm dự báo riêng của từng mô hình. Holt–Winters là lựa chọn mặc định.
- Khóa đọc và ghi trạng thái giữa các yêu cầu HTTP với luồng huấn luyện. RLock cho phép gọi status khi luồng hiện tại đã giữ khóa.
- Tạo đường dẫn báo cáo theo tọa độ và tên phương pháp. Gradient Boosting còn có tệp joblib tương ứng.
- Đọc thông tin bản Random Forest dùng làm mốc kiểm thử và dấu vân tay của tệp mô hình.
- Chỉ dùng lại báo cáo khớp phiên bản định dạng và bản Random Forest hiện tại.
- Nếu phương pháp lưu mô hình sklearn, kiểm tra phiên bản thư viện, tệp joblib và thông tin mã kiểm tra.
- Trả tiến độ, lỗi hoặc báo cáo theo địa điểm để giao diện biết khi nào có thể dự báo.
- Kiểm tra phụ thuộc của mô hình trước khi báo sẵn sàng. Chronos cần bộ thư viện AI riêng.
- Bắt đầu một tác vụ nền cho phương pháp này. Nếu tác vụ tại cùng địa điểm đang chạy, trả lại trạng thái hiện có.
- Luồng nền cho phép API trả về ngay trong lúc dữ liệu đang được chuẩn bị.
- Dùng kết quả Random Forest có sẵn hoặc khởi tạo tác vụ lấy mốc so sánh từ lịch sử cục bộ nếu có.
- Chờ tối đa ba phút cho tác vụ Random Forest. Thời gian chờ tính bằng đồng hồ đơn điệu.
- Chạy hàm riêng của từng mô hình sau khi lấy báo cáo gốc và dữ liệu ERA5 cùng phiên bản.
- Kiểm tra mốc huấn luyện và mã kiểm tra CSV trước khi chấm điểm để không trộn dữ liệu của hai lần chạy.
- Kiểm lại kết quả Random Forest ngay trước khi lưu vì nó có thể đã được cập nhật trong lúc kiểm thử.
- Giải phóng chỗ chạy tác vụ kể cả khi có lỗi, để người dùng có thể thử lại.
- Cập nhật thông báo tiến độ mà giao diện đọc qua API trạng thái.
- Lưu báo cáo bằng cách thay tệp nguyên vẹn. Nếu có mô hình sklearn, lưu cả tệp nén và mã kiểm tra SHA-256.
- Dùng lại mô hình trong RAM nếu còn đúng. Khi đọc từ đĩa, kiểm tra SHA-256 trước khi nạp joblib.
- Kiểm tra dữ liệu đã lưu rồi chuyển yêu cầu sang hàm dự báo của phương pháp tương ứng.

<a id="tep-data-history-vn-10p78-106p70-csv"></a>
### [data/history/vn_10p78_106p70.csv](data/history/vn_10p78_106p70.csv)

Lịch sử ERA5 theo giờ ở khu vực TP.HCM.

| Dòng | Nội dung |
| ---: | --- |
| 1 | Tiêu đề cột gồm `time`, `temperature_2m`, `relative_humidity_2m`, `surface_pressure`, `wind_speed_10m`, `cloud_cover`. |
| 2–8761 | Mỗi dòng tương ứng một giờ theo cấu trúc của tiêu đề. |

<a id="tep-data-history-vn-10p78-106p70-source-json"></a>
### [data/history/vn_10p78_106p70.source.json](data/history/vn_10p78_106p70.source.json)

Nguồn, tọa độ, đơn vị và dấu kiểm của CSV lịch sử.

| Dòng | Nội dung |
| ---: | --- |
| 2, 3, 4, 5 | `provider`, `kind`, `url`, `downloaded_at` — Nhà cung cấp, loại dữ liệu, URL lấy ERA5 và thời điểm tải. |
| 6, 7 | `start_date`, `end_date` — Giai đoạn có số liệu. |
| 8, 9, 10, 11, 12 | `latitude`, `longitude`, `grid_latitude`, `grid_longitude`, `grid_elevation` — Tọa độ yêu cầu, ô lưới ERA5 trả về và cao độ của ô lưới. |
| 13, 21, 22 | `hourly_units`, `timezone`, `license` — Đơn vị các cột theo giờ, múi giờ và thông tin ghi nguồn. |
| 23, 24 | `csv_sha256`, `rows` — Dấu kiểm SHA-256 và số dòng để đối chiếu CSV đi kèm. |

<a id="tep-models-vn-10p78-106p70-metrics-json"></a>
### [models/vn_10p78_106p70.metrics.json](models/vn_10p78_106p70.metrics.json)

Thông tin huấn luyện và điểm kiểm thử Random Forest.

| Dòng | Nội dung |
| ---: | --- |
| 2 | `schema` — Phiên bản định dạng tệp mô hình. |
| 3, 4, 5, 6, 7 | `method`, `target`, `trained_at`, `latitude`, `longitude` — Tên phương pháp, biến cần dự báo, thời điểm huấn luyện và tọa độ nếu có. |
| 8, 9, 10, 11, 12 | `history_start`, `history_end`, `raw_rows`, `supervised_samples`, `features` — Phạm vi lịch sử và số dòng, số mẫu hoặc số đặc trưng sau khi chuẩn bị. |
| 13, 16, 17, 15 | `train_samples`, `train_start`, `train_end_target`, `gap_samples` — Phạm vi huấn luyện và khoảng đệm ở ranh giới chia tập. |
| 167 | `validation` — Mốc và số mẫu chọn tham số, MAE mỗi cấu hình trên validation và cấu hình được chọn. |
| 18, 19, 20, 14 | `test_start_anchor`, `test_start_target`, `test_end_target`, `test_samples` — Các mốc và số mẫu dùng để so sánh trên tập kiểm thử. |
| 21, 26 | `metrics`, `baseline` — MAE, RMSE và R² của mô hình, Random Forest đối chiếu hoặc Persistence. |
| 31, 32, 33 | `mae_improvement_percent`, `absolute_error_p90`, `feature_importance` — Mức cải thiện MAE so với đối chứng, phân vị 90 của sai số tuyệt đối và mức quan trọng của đặc trưng. |
| 160, 217 | `parameters`, `training_seconds` — Tham số mô hình và thời gian đo các bước nếu có. |
| 135, 218, 219, 220, 222, 221 | `source`, `sklearn_version`, `numpy_version`, `joblib_version`, `artifact_sha256`, `note` — Nguồn dữ liệu, phiên bản thư viện và dấu kiểm dùng khi nạp lại mô hình Random Forest. |

<a id="tep-models-vn-10p78-106p70-time-series-json"></a>
### [models/vn_10p78_106p70.time-series.json](models/vn_10p78_106p70.time-series.json)

Tham số san bằng và kết quả kiểm thử Holt–Winters.

| Dòng | Nội dung |
| ---: | --- |
| 2, 3, 4 | `schema`, `rf_artifact_sha256`, `report` — Phiên bản định dạng, dấu kiểm của mô hình Random Forest dùng để đối chiếu và khối kết quả. |
| 5 | `method` — Tên phương pháp, biến cần dự báo, thời điểm huấn luyện và tọa độ nếu có. |
| 8, 7, 6 | `window_hours`, `min_hours`, `period_hours` — Số giờ làm đầu vào và độ dài chu kỳ nếu mô hình có dùng chu kỳ. |
| 9, 10 | `history_start`, `history_end` — Phạm vi lịch sử và số dòng, số mẫu hoặc số đặc trưng sau khi chuẩn bị. |
| 11 | `train_end_target` — Phạm vi huấn luyện và khoảng đệm ở ranh giới chia tập. |
| 12, 13, 14, 15 | `test_start_target`, `test_end_target`, `test_samples`, `rf_test_samples` — Các mốc và số mẫu dùng để so sánh trên tập kiểm thử. |
| 16, 21, 26 | `metrics`, `random_forest`, `baseline` — MAE, RMSE và R² của mô hình, Random Forest đối chiếu hoặc Persistence. |
| 31 | `parameters` — Tham số mô hình và thời gian đo các bước nếu có. |
| 36 | `backtest` — Các mốc cuối để vẽ biểu đồ. Mỗi mốc chứa thời gian, nhiệt độ ERA5, dự báo và đối chứng. |

<a id="tep-models-vn-10p78-106p70-gradient-boosting-json"></a>
### [models/vn_10p78_106p70.gradient-boosting.json](models/vn_10p78_106p70.gradient-boosting.json)

Điểm kiểm thử, cấu hình và dấu kiểm mô hình Gradient Boosting.

| Dòng | Nội dung |
| ---: | --- |
| 2, 3, 4 | `schema`, `rf_artifact_sha256`, `report` — Phiên bản định dạng, dấu kiểm của mô hình Random Forest dùng để đối chiếu và khối kết quả. |
| 5 | `method` — Tên phương pháp, biến cần dự báo, thời điểm huấn luyện và tọa độ nếu có. |
| 6, 7 | `history_start`, `history_end` — Phạm vi lịch sử và số dòng, số mẫu hoặc số đặc trưng sau khi chuẩn bị. |
| 8 | `train_end_target` — Phạm vi huấn luyện và khoảng đệm ở ranh giới chia tập. |
| 36 | `validation` — Mốc và số mẫu chọn tham số, MAE mỗi cấu hình trên validation và cấu hình được chọn. |
| 9, 10, 11, 12 | `test_start_anchor`, `test_start_target`, `test_end_target`, `test_samples` — Các mốc và số mẫu dùng để so sánh trên tập kiểm thử. |
| 13, 18, 23 | `metrics`, `random_forest`, `baseline` — MAE, RMSE và R² của mô hình, Random Forest đối chiếu hoặc Persistence. |
| 28, 90, 91 | `parameters`, `training_seconds`, `evaluation_seconds` — Tham số mô hình và thời gian đo các bước nếu có. |
| 92 | `backtest` — Các mốc cuối để vẽ biểu đồ. Mỗi mốc chứa thời gian, nhiệt độ ERA5, dự báo và đối chứng. |
| 599, 600 | `estimator_sha256`, `sklearn_version` — Dấu kiểm của mô hình Gradient Boosting và phiên bản scikit-learn đã dùng. |

<a id="tep-models-vn-10p78-106p70-chronos-json"></a>
### [models/vn_10p78_106p70.chronos.json](models/vn_10p78_106p70.chronos.json)

Phiên bản checkpoint, sai số và độ bao phủ của khoảng dự báo Chronos.

| Dòng | Nội dung |
| ---: | --- |
| 2, 3, 4 | `schema`, `rf_artifact_sha256`, `report` — Phiên bản định dạng, dấu kiểm của mô hình Random Forest dùng để đối chiếu và khối kết quả. |
| 5 | `method` — Tên phương pháp, biến cần dự báo, thời điểm huấn luyện và tọa độ nếu có. |
| 6, 7 | `checkpoint`, `checkpoint_revision` — Tên và phiên bản checkpoint Chronos được dùng. |
| 8, 9 | `window_hours`, `min_hours` — Số giờ làm đầu vào và độ dài chu kỳ nếu mô hình có dùng chu kỳ. |
| 10, 11 | `history_start`, `history_end` — Phạm vi lịch sử và số dòng, số mẫu hoặc số đặc trưng sau khi chuẩn bị. |
| 12 | `train_end_target` — Phạm vi huấn luyện và khoảng đệm ở ranh giới chia tập. |
| 13, 14, 15, 16 | `test_start_target`, `test_end_target`, `test_samples`, `rf_test_samples` — Các mốc và số mẫu dùng để so sánh trên tập kiểm thử. |
| 17, 22, 27 | `metrics`, `random_forest`, `baseline` — MAE, RMSE và R² của mô hình, Random Forest đối chiếu hoặc Persistence. |
| 32 | `inference_seconds` — Tham số mô hình và thời gian đo các bước nếu có. |
| 33, 34 | `interval_coverage`, `interval_mean_width` — Tỷ lệ điểm nằm trong khoảng dự báo và độ rộng trung bình của khoảng đó. |
| 35 | `backtest` — Các mốc cuối để vẽ biểu đồ. Mỗi mốc chứa thời gian, nhiệt độ ERA5, dự báo và đối chứng. |

<a id="tep-reports-vn-10p78-106p70-holdout-csv"></a>
### [reports/vn_10p78_106p70_holdout.csv](reports/vn_10p78_106p70_holdout.csv)

Kết quả từng giờ của Random Forest trên tập kiểm thử.

| Dòng | Nội dung |
| ---: | --- |
| 1 | Tiêu đề cột gồm `time`, `actual`, `predicted`, `baseline`, `absolute_error`. |
| 2–1748 | Mỗi dòng tương ứng một giờ theo cấu trúc của tiêu đề. |

<a id="tep-reports-validation-analysis-analysis-json"></a>
### [reports/validation_analysis/analysis.json](reports/validation_analysis/analysis.json)

Số liệu chính xác dùng để trình bày các bảng và hình trong báo cáo.

| Dòng | Nội dung |
| ---: | --- |
| 2, 15, 121 | `split`, `validation`, `parameters` — Các mốc chia tập, điểm validation và tham số được chọn. |
| 148, 180, 210, 244 | `benchmark`, `distributions`, `monthly`, `hourly` — Sai số tổng hợp, phân bố sai số, và sai số theo tháng hoặc giờ. |
| 350, 387, 431 | `dm`, `ablations`, `importance` — Kiểm định Diebold–Mariano, thí nghiệm thay đổi cấu hình và độ quan trọng đặc trưng. |
| 533, 551, 573, 579 | `examples`, `largest_recent`, `chronos`, `timings` — Mốc minh họa, sai số lớn nhất trong 72 giờ cuối, kết quả Chronos và thời gian đo. |

<a id="tep-reports-validation-analysis-holdout-predictions-csv"></a>
### [reports/validation_analysis/holdout_predictions.csv](reports/validation_analysis/holdout_predictions.csv)

Dự báo đối chiếu trên 1.747 mốc test, với 72 mốc cuối của Chronos.

| Dòng | Nội dung |
| ---: | --- |
| 1 | Tiêu đề cột gồm `time`, `era5`, `rf`, `gb`, `hw`, `persistence`, `chronos`, `chronos_lower`, `chronos_upper`. |
| 2–1748 | Mỗi dòng tương ứng một giờ theo cấu trúc của tiêu đề. |

<a id="tep-src-main-tsx"></a>
### [src/main.tsx](src/main.tsx)

Nạp kiểu giao diện và gắn cây React vào `#root`.

Các đoạn code theo thứ tự trong tệp:

- ĐIỂM KHỞI ĐỘNG: gắn ứng dụng React vào HTML. Đọc README.md trước khi chạy.
- StrictMode giúp phát hiện tác dụng phụ chưa được dọn dẹp trong lúc phát triển; có thể chạy effect thêm một lượt ở chế độ dev.
- createRoot tạo nơi React quản lý giao diện bên trong thẻ HTML #root.
- Nạp component màn hình chính; đây là nơi phối hợp trạng thái và các phần giao diện.
- Nạp CSS nền tảng trước: màu sắc, bố cục, biểu tượng, responsive.
- Nạp sau index.css để ghi đè giao diện kính mờ và bố cục từng giờ. Thứ tự này có ý nghĩa.
- Nạp kiểu trình bày riêng của khung Random Forest sau hai lớp CSS dùng chung.
- Tìm #root trong index.html rồi render WeatherApp. Dấu ! là cam kết kiểu TypeScript rằng phần tử tồn tại, không phải kiểm tra lúc chạy.

<a id="tep-src-components-weather-app-tsx"></a>
### [src/components/weather-app.tsx](src/components/weather-app.tsx)

Trang chính, tìm địa điểm, cài đặt và các mục ở thanh điều hướng.

Các đoạn code theo thứ tự trong tệp:

- MÀN HÌNH CHÍNH: trạng thái, vòng đời tải dữ liệu, thao tác người dùng và bố cục. Chú thích JSX nằm trong {/* ... */}.
- Các hook React: useState giữ trạng thái, useEffect làm việc bên ngoài render, useMemo ghi nhớ kết quả, useRef giữ phần tử, useCallback giữ hàm.
- Hai kiểu này mô tả nội dung React có thể hiển thị và sự kiện bàn phím của ô tìm kiếm.
- Bộ icon SVG cho nút và chỉ số. Icon chỉ minh họa; số liệu vẫn đến từ API.
- Các kiểu và hàm xử lý thuần được dùng chung với component theo giờ và các bài kiểm tra.
- Các kiểu và hàm xử lý thuần được dùng chung với component theo giờ và các bài kiểm tra.
- Tầng dữ liệu gọi Open-Meteo trực tiếp từ trình duyệt; component không tự dựng logic fetch/cache.
- Tách biểu đồ và các thẻ từng giờ thành component riêng để dễ đọc và bảo trì.
- Nạp các khung gọi mô hình Python. TimeSeriesPanel được dùng cho ba mô hình khác nhau.
- Chỉ cho phép C hoặc F làm đơn vị hiển thị; dữ liệu gốc vẫn dùng °C.
- Bảng ánh xạ WeatherKind sang component icon; tra bảng tránh viết nhiều nhánh JSX giống nhau.
- Tên khóa cài đặt và yêu thích trong localStorage của trình duyệt hiện tại.
- Đọc và giải mã JSON; nếu storage hỏng hoặc bị chặn thì trả null, tránh làm sập giao diện.
- Lưu đối tượng bằng JSON.stringify. Bắt lỗi vì storage có thể đầy hoặc không khả dụng.
- Chọn icon từ mã WMO; tham số mặc định giúp component vẫn render khi chưa có dữ liệu.
- Logo bằng icon và chữ; small thu gọn cách hiển thị ở màn hình hẹp.
- Minh họa mây, nắng, mưa bằng các phần tử CSS. Đây là trang trí dựa trên mã WMO, không phải ảnh radar.
- Khung chỉ số dùng lại cho UV, gió, độ ẩm... children là phần nội dung chi tiết truyền từ bên ngoài.
- Component cha phối hợp dữ liệu và các thao tác. Mỗi lần setState, React tính lại giao diện cần cập nhật.
- Địa điểm đang chọn; mặc định Hồ Chí Minh. setPlace đổi địa điểm và kích hoạt effect tải dự báo.
- Gắn dự báo với placeId để khi đổi địa điểm không hiển thị nhầm dữ liệu của nơi cũ.
- Cờ đang tải, dùng để hiện trạng thái chờ và vô hiệu hóa thao tác phù hợp.
- Thông báo lỗi tải dự báo chính; chuỗi rỗng nghĩa là không có lỗi.
- Cờ cho biết lần cập nhật thất bại; dữ liệu đang giữ có thể đã cũ.
- Chờ khôi phục cài đặt từ localStorage trước khi tải và ghi lại tùy chọn.
- Đơn vị nhiệt độ đang hiển thị, C hoặc F; đổi đơn vị không cần gọi lại API.
- Giao diện sáng/tối; effect gắn vào data-theme của thẻ html để CSS đổi màu.
- Danh sách địa điểm đã lưu trên trình duyệt này, không phải tài khoản trên máy chủ.
- Bộ đếm làm mới thủ công. Tăng số để effect chạy lại; tầng API vẫn giữ khoảng chờ tối thiểu 30 giây.
- Dữ liệu rút gọn của 4 thẻ thành phố ở phần khám phá.
- Theo dõi lỗi riêng cho thẻ thành phố, không thay thế lỗi dự báo chính.
- Nội dung ô tìm kiếm; thay đổi sẽ kích hoạt effect debounce.
- Cho biết danh sách gợi ý tìm kiếm có đang mở hay không.
- Các địa danh do Geocoding API trả về, được kết hợp với danh sách PLACES.
- Cờ đang đợi tìm kiếm, dùng để hiện biểu tượng tải.
- Cờ lỗi nguồn tìm kiếm để vẫn có thể dùng địa điểm mẫu.
- Chỉ số kết quả đang được chọn bằng bàn phím; -1 nghĩa là chưa chọn.
- Chỉ số ngày đang chọn trong dự báo 7 ngày; 0 là hôm nay.
- Màn hình đang xem: tổng quan hoặc địa điểm đã lưu.
- Điều khiển thanh điều hướng dạng trượt ở màn hình nhỏ.
- Đóng/mở bảng cài đặt đơn vị và chủ đề.
- Đóng/mở hộp giải thích nguồn dữ liệu và quyền riêng tư.
- Thông báo ngắn sau thao tác lưu/bỏ lưu/định vị; tự ẩn sau 3,8 giây.
- Cờ đang chờ trình duyệt trả vị trí GPS/Wi-Fi/IP.
- Đồng hồ để hiển thị ngày hiện tại; cập nhật mỗi phút, không gọi API thời tiết mỗi phút.
- Tham chiếu khung tìm kiếm để nhận biết thao tác bấm ra ngoài.
- Tham chiếu khung cài đặt để đóng khi bấm ra ngoài.
- Tham chiếu input, dùng focus/blur sau thao tác bàn phím hoặc nút tìm kiếm.
- Chỉ nhận dữ liệu nếu bundle thuộc đúng địa điểm đang chọn.
- Kiểm tra địa điểm hiện tại có trong favorites để tô nút ngôi sao.
- Khởi tạo một lần: đọc cài đặt/yêu thích hợp lệ, tạo đồng hồ mỗi 60 giây; cleanup xóa timer khi component được tháo.
- Khôi phục dữ liệu lưu, sau đó vẫn kiểm tra từng giá trị thay vì tin hoàn toàn nội dung localStorage.
- Khi unit/place/theme đổi và đã ready: cập nhật data-theme và lưu tùy chọn. Mảng phụ thuộc kiểm soát lúc effect chạy lại.
- Lưu favorites sau khi khôi phục xong, tránh ghi đè danh sách cũ bằng mảng rỗng lúc khởi động.
- Đăng ký bấm ngoài và phím Esc để đóng các bảng. Cleanup gỡ listener để tránh rò rỉ và xử lý trùng.
- Toast có nội dung thì hẹn 3.800 ms để ẩn; thay toast hoặc rời component sẽ hủy timer cũ.
- Vòng đời dự báo chính: đọc bản thành công gần nhất (<3 giờ), tải API, kiểm tra mỗi 15 phút khi tab hiển thị và khi quay lại tab.
- Khóa lưu bản dự báo thành công gần nhất theo tọa độ; dùng khi mở lại hoặc gặp lỗi mạng.
- Bản dự báo đã lưu ở giao diện; khác cache URL trong weather-client.ts.
- Mốc thành công gần nhất quyết định có cần tải lại sau 15 phút hay không; khác đồng hồ now của giao diện.
- Cờ cục bộ ngăn hai lần load trong cùng vòng đời effect chạy chồng nhau.
- Tải dự báo chính: chặn tải trùng, kiểm tra tuổi cache, cập nhật trạng thái và giữ dữ liệu cũ khi lỗi.
- Controller trong component chỉ ngăn kết quả cũ ghi vào giao diện sau khi đổi nơi. fetch chia sẻ có controller/timeout riêng ở weather-client.ts.
- Lần đầu dùng cache thường; sau thao tác làm mới, force=true nhưng không vượt quy tắc 30 giây của tầng API.
- Lần kiểm tra theo timer chỉ chạy khi tab hiển thị để giảm công việc khi người dùng ở tab khác.
- Cleanup đánh dấu vòng đời cũ đã kết thúc; đồng thời xóa timer và listener phía dưới.
- Vòng đời thẻ thành phố: lấy 4 nơi bằng batch, kiểm tra mỗi 15 phút; timer này chưa được chặn theo visibility như dự báo chính.
- Tải tóm tắt 4 địa điểm mẫu bằng một request, thay vì gọi riêng từng thành phố.
- Debounce tìm kiếm 350 ms: chỉ gửi khi dừng gõ; đổi từ khóa sẽ hủy timer và bỏ qua kết quả cũ.
- Khoảng chờ 350 ms là debounce, không phải khoảng dự báo thời tiết.
- useMemo kết hợp tìm kiếm tên không dấu/tên tắt với kết quả API; bỏ kết quả gần trùng tọa độ và giữ tối đa 8 mục.
- Hàm chọn địa điểm dùng lại ở tìm kiếm, GPS và thẻ thành phố; đồng thời đặt lại ngày, ô tìm kiếm và menu.
- Thêm/bỏ một địa điểm, tối đa 30 mục. Cập nhật bằng prev để dùng danh sách mới nhất.
- Giới hạn số địa điểm lưu để danh sách gọn và tránh tăng dữ liệu localStorage quá nhiều.
- Đóng menu trên điện thoại và chọn trang. Các mục dự báo cuộn đến thẻ tương ứng trên trang tổng quan.
- Chờ React hiện trang tổng quan rồi mới tìm thẻ đích để cuộn vào.
- Hỗ trợ bàn phím trong tìm kiếm: ↑/↓ chọn kết quả, Enter mở địa điểm.
- Xin vị trí qua Geolocation của trình duyệt; chỉ chạy khi người dùng nhấn nút định vị.
- API định vị của trình duyệt, không phải API thời tiết. Trình duyệt sẽ quản lý quyền vị trí.
- Ưu tiên tiết kiệm tài nguyên; chờ tối đa 12 giây và chấp nhận vị trí đã có tối đa 5 phút.
- Rút ngắn đường dẫn đến nhóm dữ liệu hiện tại; ?. cho phép data chưa tải xong.
- Nhóm dự báo tổng hợp theo ngày, dùng cho nhiệt độ cao/thấp và mặt trời mọc/lặn.
- Tên tiếng Việt và nhóm minh họa được suy ra từ mã WMO và cờ ngày/đêm.
- Tìm giờ đang chứa current.time trong mảng hourly; dùng để lấy UV và 24 giờ cần xem.
- Chỉ số UV của giờ tương ứng; giữ giá trị thiếu để giao diện không báo UV = 0 sai lệch.
- Chuyển giá trị UV thành mức diễn giải: thấp, trung bình, cao, rất cao, cực cao.
- Chọn lớp màu theo UV; nhãn ở trên vẫn phân biệt khi thiếu dữ liệu.
- Trong 24 giờ tới, lấy những giờ có khả năng mưa từ 60% để tạo lời nhắc mang ô.
- Lời nhắc theo quy tắc if/else: ưu tiên mưa, rồi nóng cảm nhận ≥35°C, cuối cùng là gợi ý chung. Không phải AI tự học.
- Định dạng ngày theo tiếng Việt và múi giờ Việt Nam dù laptop dùng múi giờ khác.
- Chuẩn hóa tiến trình từ bình minh đến hoàng hôn về khoảng 0..1 để đặt biểu tượng trên cung minh họa.
- Các nút dự báo và hỏi đáp dùng tên trùng với id của khung để cuộn đến mục tương ứng.
- Vùng nội dung chính; id main là đích đến của liên kết hỗ trợ bàn phím.
- Tiêu đề, tìm kiếm, định vị và cài đặt; input được điều khiển bằng state query.
- Khối combobox: kết quả mẫu xuất hiện ngay, kết quả API bổ sung sau debounce.
- Bảng chọn °C/°F và sáng/tối; đổi state rồi CSS/formatter tự cập nhật.
- Tab địa điểm và trạng thái lần tải gần nhất; nút làm mới tăng revision.
- Bố cục hai cột: thời tiết hiện tại/theo giờ/chỉ số và dự báo ngày/mặt trời/gợi ý.
- Tên địa điểm và nút yêu thích; nút gọi toggleFavorite, không gửi dữ liệu tài khoản.
- Tóm tắt độ ẩm, gió, khả năng mưa; mỗi chỉ số có đơn vị riêng.
- Truyền dữ liệu và ngày đã chọn xuống component từng giờ; onSource mở hộp nguồn dữ liệu.
- Các chỉ số nổi bật dùng MetricCard để tái sử dụng bố cục.
- Danh sách 7 ngày; chọn một hàng cập nhật selectedDay cho cả chi tiết và biểu đồ từng giờ.
- Hiển thị giờ bình minh/hoàng hôn từ API; cung mặt trời chỉ là minh họa.
- Cung SVG dùng sunProgress; không phải mô phỏng thiên văn chính xác.
- Lời nhắc được tạo từ biến tip theo quy tắc đã giải thích ở trên.
- Khóa React gắn với tọa độ. Khi đổi địa điểm, mỗi khung khởi tạo lại trạng thái và dọn lượt chờ cũ.
- Trợ lý lấy lại bản dự báo của trang chính và biết khi dữ liệu đang xem là bản lưu cũ.
- Bốn thẻ thành phố dùng dữ liệu batch; bấm thẻ gọi selectPlace.
- Ghi nguồn dữ liệu, giấy phép và thời điểm nhận để người xem kiểm tra độ mới.
- Hộp giới thiệu nguồn/API/quyền riêng tư; đóng bằng nút hoặc Esc.
- Công khai endpoint và liên kết JSON thật cho tọa độ đang chọn.

<a id="tep-src-components-hourly-forecast-tsx"></a>
### [src/components/hourly-forecast.tsx](src/components/hourly-forecast.tsx)

Biểu đồ cùng thẻ xem dự báo từng giờ.

Các đoạn code theo thứ tự trong tệp:

- DỰ BÁO TỪNG GIỜ: cùng một danh sách dữ liệu cấp cho biểu đồ, thẻ giờ và bảng chi tiết; cuộn chung để không lệch mốc.
- Các hook quản lý tab chỉ số, giờ đang chọn, vị trí cuộn và dữ liệu đã chuẩn hóa.
- Thư viện vẽ biểu đồ React. AreaChart dựng biểu đồ, XAxis/YAxis là trục, Tooltip hiển thị giá trị khi rê chuột.
- Icon minh họa thời tiết, điều hướng và các chỉ số.
- getHourlyTimeline giữ đủ các giờ liên tiếp; formatter và kiểu dữ liệu được dùng chung với màn hình chính.
- getHourlyTimeline giữ đủ các giờ liên tiếp; formatter và kiểu dữ liệu được dùng chung với màn hình chính.
- Dùng cùng hàm forecastUrl để liên kết dữ liệu gốc khớp đúng địa điểm trên giao diện.
- Chỉ số của biểu đồ: nhiệt độ, xác suất mưa hoặc tốc độ gió.
- Đơn vị nhiệt độ hiển thị, C hoặc F.
- Bảng chọn icon theo nhóm thời tiết được weatherInfo trả về.
- Mỗi mốc chiếm 72 px: dùng chung cho độ rộng biểu đồ, thẻ và quãng cuộn mỗi lần bấm mũi tên.
- Chọn icon cho một giờ từ mã WMO và cờ ban ngày/ban đêm.
- Nội dung tooltip tùy chỉnh: giờ thực, ngày, GMT+7, giá trị và đúng đơn vị của chỉ số.
- Tooltip chưa hoạt động hoặc chưa có dữ liệu thì không render; tránh truy cập phần tử không tồn tại.
- Nhận dữ liệu từ component cha qua props; quản lý riêng chỉ số biểu đồ và mốc chi tiết đang chọn.
- Tab chỉ số đang chọn; đổi state chỉ tính lại dữ liệu vẽ, không gọi API mới.
- Khóa mốc được bấm để hiển thị chi tiết; null sẽ chọn mốc đầu danh sách.
- Cờ đang ở đầu/cuối vùng cuộn để tắt mũi tên không còn tác dụng.
- Tham chiếu vùng cuộn chung của biểu đồ và hàng thẻ theo giờ.
- useMemo chỉ tạo lại danh sách giờ khi data hoặc selectedDay đổi, không lặp lại khi chỉ đóng/mở giao diện khác.
- Tìm mốc được chọn; nếu khóa không còn trong ngày hiện tại thì dùng phần tử đầu.
- Màu nhất quán theo chỉ số: vàng nhiệt độ, xanh dương mưa, xanh ngọc gió.
- Chuyển danh sách giờ thành cấu trúc Recharts; time là nhãn, actualTime/date dành cho tooltip, value là chỉ số đang chọn.
- Đo scrollLeft/clientWidth/scrollWidth để biết còn giờ ở bên trái/phải; dung sai 3 px tránh sai số làm tròn.
- Đổi địa điểm hoặc ngày: bỏ chọn mốc cũ, đưa vùng cuộn về đầu và đo lại trạng thái mũi tên.
- ResizeObserver đo lại khi khung thay kích thước; disconnect trong cleanup để tránh giữ observer thừa.
- Bỏ qua cơ chế quan sát nếu trình duyệt không có API này, tránh lỗi runtime.
- Cuộn đúng một bước STEP về trái/phải. direction nhận -1 hoặc 1 từ nút và bàn phím.
- Tôn trọng tùy chọn giảm chuyển động của hệ điều hành: dùng cuộn tức thì thay vì smooth.
- Ba tab chọn chỉ số và hai nút dịch từng giờ; mỗi nút chỉ thay state hoặc vị trí cuộn.
- role tablist và aria-selected hỗ trợ người dùng bàn phím/trình đọc màn hình.
- disabled phụ thuộc edges và danh sách giờ để không cuộn vượt đầu/cuối.
- Hiển thị số mốc thực sự có; không khẳng định đủ 24 nếu API cung cấp ít hơn.
- Biểu đồ và thẻ nằm chung một phần tử cuộn; phím ←/→ cũng dùng được khi vùng này có focus.
- Độ rộng = số giờ ×72 +32 px cho trục Y. Nhờ đó mỗi thẻ khớp đúng điểm trên biểu đồ.
- Cho biểu đồ dùng kích thước của khung cha; CSS đặt chiều cao riêng.
- Nguồn data là chart đã chuẩn hóa; không lấy mẫu cách 3 giờ.
- Các đường ngang nét đứt hỗ trợ đọc giá trị, không tạo số liệu.
- interval=0 giữ mọi nhãn giờ; padding mỗi bên STEP/2 đặt điểm ở giữa thẻ tương ứng.
- Trục Y rộng 32 px; xác suất mưa cố định 0..100, các chỉ số khác dùng miền phù hợp.
- Tooltip dùng HourTooltip để giữ ngày và giờ Việt Nam khi rê chuột qua nửa đêm.
- monotone chỉ làm mượt nét vẽ. connectNulls=false để dữ liệu thiếu tạo khoảng trống, không nối thành số liệu giả.
- Một cột cho mỗi mốc; map không dùng bước nhảy nên giữ cả 00:00, 01:00, 02:00...
- Nhiệt độ, xác suất mưa, gió và độ ẩm của mốc đã chọn; null hiển thị —.
- Nút nguồn và liên kết JSON dùng đúng tọa độ của place, giúp tự kiểm tra dữ liệu thật.

<a id="tep-src-components-random-forest-panel-tsx"></a>
### [src/components/random-forest-panel.tsx](src/components/random-forest-panel.tsx)

Khung huấn luyện, dự báo và xem kết quả Random Forest.

Các đoạn code theo thứ tự trong tệp:

- Khung Random Forest hiển thị dự báo giờ kế tiếp, kết quả kiểm thử ERA5 và CSV tải từ Python.
- Component cha đặt key theo địa điểm: đổi nơi sẽ tháo toàn bộ state/requests của panel cũ.
- Sai số là chênh lệch nhiệt độ: đổi sang °F chỉ nhân 1,8, không cộng 32.
- Poll chỉ khi đang train. GET status không tự download dữ liệu hay tạo model.
- Hủy việc chờ phản hồi huấn luyện ở trình duyệt khi đổi địa điểm.
- Chỉ suy luận khi đã có model. Context lấy trực tiếp từ browser có cache; dữ liệu t+1 không gửi cho RF.
- Chỉ đặt số liệu Open-Meteo cạnh dự báo RF khi cả hai cùng giờ mục tiêu.
- POST train trả về ngay; tác vụ fit và tải lịch sử nằm ở luồng nền Python, có khóa chống trùng.
- Chỉ đổi đơn vị trên bản sao cho biểu đồ; CSV/đánh giá gốc luôn là °C.
- Hiện lỗi kết nối hoặc lỗi huấn luyện theo phản hồi mới nhất và cho phép đọc lại trạng thái.
- Khi chưa có mô hình, hiện lựa chọn huấn luyện và báo địa điểm đã có CSV lịch sử hay chưa.
- Ba thẻ lần lượt hiện nhiệt độ RF dự báo, nhiệt độ Open-Meteo cùng giờ và mức thay đổi so với đầu vào.
- Nút đọc lại tăng predictionRevision để yêu cầu dữ liệu mới và tính lại dự báo.
- MAE/RMSE là sai số trên holdout 20% theo thời gian. Không gọi đây là phần trăm chính xác.
- Phần mở rộng gom biểu đồ theo giờ, CSV kiểm thử, bảng sai số và thông tin học của mô hình.
- Lấy năm đặc trưng có điểm cao nhất từ báo cáo và đổi tỷ trọng thành phần trăm để vẽ thanh.

<a id="tep-src-components-time-series-panel-tsx"></a>
### [src/components/time-series-panel.tsx](src/components/time-series-panel.tsx)

Khung dùng chung cho Holt–Winters, Gradient Boosting và Chronos.

Các đoạn code theo thứ tự trong tệp:

- Một khung React dùng chung cho Holt–Winters, Gradient Boosting và Chronos‑2 Small.
- Báo cáo lịch sử gồm các điểm dùng để vẽ biểu đồ và sai số trên cả tập kiểm thử.
- Trạng thái mô hình quyết định khi nào hiện nút huấn luyện, dự báo hoặc thông báo thiếu thư viện.
- as_of là giờ dữ liệu đầu vào cuối cùng, target_time là giờ cần dự báo. Hai cận chỉ có khi API trả khoảng dự báo.
- variant chọn tiêu đề, biểu tượng và hàm lấy đúng các cột thời tiết mà mô hình cần.
- Tên variant cũng là tên route Python. Chronos được chờ lâu hơn khi dự báo lần đầu vì có thể cần tải trọng số.
- Dùng một kiểu hiển thị ngày giờ cho nhãn biểu đồ, mốc đầu vào và mốc dự báo.
- Ưu tiên thông báo từ lỗi mạng hoặc Python. Giá trị lỗi khác dùng câu mặc định của thao tác.
- Phần kiểm thử vẽ ERA5, Random Forest và mô hình đang xem trên cùng các mốc lịch sử.
- Giá trị nhiệt độ đổi C/F khi vẽ. Sai số là độ chênh nên sang °F chỉ nhân 1,8.
- Bảng sai số có thêm Persistence làm mốc so sánh theo quy tắc giờ sau bằng giờ trước.
- Khi báo cáo có số đo thời gian và độ bao phủ P10–P90, hiển thị chúng cạnh số giờ kiểm thử.
- Nhận vị trí, đơn vị và tên mô hình từ trang chính. Mặc định là khung Holt–Winters.
- Chronos chỉ dự báo sau khi bấm nút để tránh phải tải mô hình ngay khi mở trang.
- Đọc trạng thái theo tọa độ. Trong lúc huấn luyện, hỏi lại sau 1,5 giây và dọn lượt hỏi khi đổi khung.
- Dừng chờ phản hồi yêu cầu huấn luyện ở trình duyệt khi khung cũ bị tháo.
- Khi đủ điều kiện dự báo, lấy dữ liệu đến giờ hiện tại từ Open-Meteo rồi chuyển cho Python tính giờ kế tiếp.
- Khóa lần khởi động trùng. Nếu Python còn xử lý, tăng statusRevision để tiếp tục theo dõi.
- Mỗi khung có nhãn xử lý phù hợp. Chronos đang kiểm thử mô hình có sẵn thay vì huấn luyện mới.
- Báo lỗi mạng, thiếu thư viện hoặc tiến độ. Nút kiểm tra lại yêu cầu đọc trạng thái mới.
- Kết quả giờ tới có thể chưa sẵn sàng trong khi báo cáo kiểm thử lịch sử vẫn xem được.
- Chỉ hiện khoảng P10–P90 khi dự báo có đủ cận dưới và cận trên.

<a id="tep-src-components-weather-assistant-panel-tsx"></a>
### [src/components/weather-assistant-panel.tsx](src/components/weather-assistant-panel.tsx)

Khung chuẩn bị Qwen, gửi câu hỏi và hiển thị câu trả lời.

Các đoạn code theo thứ tự trong tệp:

- Khung hỏi đáp gọi Qwen qua máy chủ Python và gửi kèm bản dự báo của địa điểm đang xem.
- Phản hồi trạng thái cho biết có thể mở ô hỏi đáp hay cần chuẩn bị mô hình trước.
- Kết quả trả kèm nguồn, thời điểm dữ liệu và cách tạo câu trả lời để giao diện ghi nhãn.
- Các nút gợi ý điền câu hỏi vào ô nhập để người dùng có thể sửa trước khi gửi.
- Đọc trạng thái bằng GET. Chuẩn bị mô hình và gửi câu hỏi dùng POST với nội dung JSON.
- Hợp nhất tín hiệu hủy khi đổi giao diện với giới hạn chờ. Câu hỏi được chờ lâu hơn vì Qwen chạy trên máy.
- Trang HTML trả về thay JSON thường là dấu hiệu route trợ lý chưa đi qua app.py.
- Phân biệt hết thời gian chờ với thao tác hủy của giao diện để báo đúng lỗi.
- Nhận dự báo, địa điểm và đơn vị từ màn hình chính để phần hỏi đáp dùng đúng ngữ cảnh đang xem.
- Tách trạng thái tải mô hình với lần gửi câu hỏi để hai thao tác có thông báo riêng.
- Hỏi lại trạng thái mỗi 2 giây trong lúc máy chủ đang chuẩn bị Qwen.
- Hủy yêu cầu đang chờ khi rời khung để câu trả lời cũ không xuất hiện ở địa điểm mới.
- Khởi động việc chuẩn bị mô hình theo yêu cầu và bật lại lượt kiểm tra nếu máy chủ còn tải.
- Chỉ gửi khi mô hình sẵn sàng, có dự báo và chưa có câu hỏi khác đang chờ.
- Kèm dữ liệu hiện tại, theo giờ, theo ngày và múi giờ để Python lọc theo nội dung câu hỏi.
- Hiện lỗi kết nối hoặc nút chuẩn bị theo trạng thái mà máy chủ trả về.
- Chỉ mở ô hỏi đáp sau khi Qwen sẵn sàng. Dữ liệu lưu cũ được thông báo ngay trong khung.
- Ghi nguồn và mốc giờ dưới câu trả lời. Gợi ý theo dữ liệu có nhãn riêng với câu do Qwen sinh.

<a id="tep-src-lib-weather-ts"></a>
### [src/lib/weather.ts](src/lib/weather.ts)

Kiểu dữ liệu, đổi đơn vị, mã thời tiết và ghép các mốc theo giờ.

Các đoạn code theo thứ tự trong tệp:

- KIỂU DỮ LIỆU VÀ HÀM THUẦN: không gọi API và không vẽ giao diện. Các hàm nhận dữ liệu, xử lý rồi trả kết quả.
- Một địa điểm. Dấu ? là trường không bắt buộc; aliases chứa tên gõ thay thế như sai gon, hcm.
- Mã nhận diện ổn định của địa điểm.
- Tên hiển thị.
- Vĩ độ (độ).
- Kinh độ (độ).
- Tên vùng hoặc tỉnh/thành để phân biệt kết quả.
- Các cách gọi/tên viết tắt hỗ trợ tìm kiếm không dấu.
- 18 địa điểm mẫu giúp tìm nhanh mà không cần chờ Geocoding. Đây là tọa độ, không phải số liệu thời tiết giả.
- Dữ liệu hiện tại từ API. number \| null cho phép biểu diễn giá trị bị thiếu mà không biến thành số 0.
- Chuỗi thời gian ISO địa phương; mảng time là trục đối chiếu cho các mảng số liệu.
- Nhiệt độ không khí ở cao độ 2 m, °C.
- Độ ẩm tương đối ở 2 m, %. Không phải khả năng mưa.
- Nhiệt độ cảm nhận, °C.
- 1 là ban ngày, 0 là ban đêm; dùng để chọn mặt trời/mặt trăng.
- Lượng giáng thủy, mm; khác với xác suất có mưa.
- Mã trạng thái thời tiết WMO; weatherInfo đổi sang nhãn và icon.
- Tỉ lệ mây che phủ, %.
- Áp suất tại bề mặt, hPa.
- Tốc độ gió ở độ cao 10 m, mặc định km/h.
- Hướng gió THỔI TỪ, tính bằng độ; 0/360 là Bắc.
- Tốc độ gió giật ở 10 m, km/h.
- Dự báo từng giờ: mọi mảng dùng chung chỉ số i với time[i]. Ví dụ temperature_2m[i] thuộc giờ time[i].
- Chuỗi thời gian ISO địa phương; mảng time là trục đối chiếu cho các mảng số liệu.
- Nhiệt độ không khí ở cao độ 2 m, °C.
- Độ ẩm tương đối ở 2 m, %. Không phải khả năng mưa.
- Khả năng có giáng thủy theo giờ, %. Không diễn giải là lượng mưa.
- Lượng giáng thủy, mm; khác với xác suất có mưa.
- Mã trạng thái thời tiết WMO; weatherInfo đổi sang nhãn và icon.
- Tầm nhìn, m; giao diện đổi sang km khi cần.
- Tốc độ gió ở độ cao 10 m, mặc định km/h.
- Chỉ số UV theo giờ.
- 1 là ban ngày, 0 là ban đêm; dùng để chọn mặt trời/mặt trăng.
- Tổng hợp từng ngày: mọi mảng dùng chung chỉ số ngày, dùng để vẽ dự báo 7 ngày.
- Chuỗi thời gian ISO địa phương; mảng time là trục đối chiếu cho các mảng số liệu.
- Mã trạng thái thời tiết WMO; weatherInfo đổi sang nhãn và icon.
- Nhiệt độ cao nhất ngày, °C.
- Nhiệt độ thấp nhất ngày, °C.
- Giờ mặt trời mọc từng ngày, GMT+7.
- Giờ mặt trời lặn từng ngày, GMT+7.
- Chỉ số UV lớn nhất ngày.
- Tổng giáng thủy trong ngày, mm.
- Khả năng giáng thủy lớn nhất trong ngày, %.
- Tốc độ gió lớn nhất ngày, km/h.
- Gói dữ liệu ứng dụng dùng: current + hourly + daily + tọa độ + thời điểm nhận fetchedAt.
- Múi giờ phản hồi, yêu cầu là Asia/Ho_Chi_Minh.
- Vĩ độ (độ).
- Kinh độ (độ).
- Thời điểm ứng dụng nhận gói dữ liệu; khác thời điểm dự báo current.time.
- Dữ liệu rút gọn cho thẻ thành phố, không cần toàn bộ dự báo 7 ngày.
- Mã nhận diện ổn định của địa điểm.
- Nhiệt độ °C hoặc null; chỉ đổi sang °F khi hiển thị.
- Mã WMO hoặc null.
- Cờ ban ngày sau khi đổi từ số 1/0 thành boolean.
- Union type: chỉ cho phép các tên nhóm thời tiết đã định nghĩa, dùng để chọn icon và màu.
- Ánh xạ mã WMO thành mô tả tiếng Việt và nhóm icon; phân biệt trời quang ban ngày với ban đêm.
- Kiểm tra null/undefined trước để không gán nhầm dữ liệu thiếu thành trời quang (mã 0).
- Chuẩn hóa tiếng Việt: tách dấu Unicode, bỏ dấu, đổi đ thành d, viết thường và bỏ khoảng trắng ở hai đầu.
- NFD tách chữ và dấu; biểu thức Unicode ở dòng sau mới xóa được phần dấu.
- Đổi °C sang °F bằng C × 9/5 + 32; giữ null nếu thiếu số liệu.
- Định dạng nhiệt độ làm tròn kèm ký hiệu °; thiếu số liệu thì hiển thị dấu —.
- Định dạng số theo vi-VN và giới hạn số chữ số lẻ; không biến null thành số 0.
- Hôm nay/Ngày mai cho hai ngày đầu; các ngày sau định dạng thứ trong tuần theo giờ Việt Nam.
- Lấy ngày/tháng từ chuỗi ISO. Cắt chuỗi giữ đúng ngày GMT+7 do API trả về.
- Lấy phần HH:mm từ chuỗi ISO; ?. và \|\| giúp trả — khi chưa có chuỗi.
- Chia vòng tròn thành 8 hướng, làm tròn mỗi 45°. Kết quả mô tả hướng gió thổi từ.
- Type guard kiểm tra dữ liệu đọc từ storage/tìm kiếm. Hộp tọa độ 7..24, 101..118 chỉ là vùng giới hạn rộng, không phải đường biên Việt Nam.
- Chuẩn hóa một mốc cho giao diện: tách khóa ổn định key, thời gian thực, dấu Bây giờ và các chỉ số.
- Khóa của giờ gốc, giúp React nhận diện phần tử dù nhãn Bây giờ đổi.
- Chuỗi thời gian ISO địa phương; mảng time là trục đối chiếu cho các mảng số liệu.
- true chỉ cho mốc đầu của hôm nay; các mốc tiếp theo là dự báo từng giờ.
- Nhiệt độ °C hoặc null; chỉ đổi sang °F khi hiển thị.
- Mã WMO hoặc null.
- Cờ ban ngày sau khi đổi từ số 1/0 thành boolean.
- Xác suất giáng thủy của giờ tương ứng, %.
- Tốc độ gió, km/h.
- Độ ẩm tương đối, %.
- Tạo danh sách từng giờ cho component: Bây giờ → giờ tròn kế tiếp → các giờ sau; ngày khác có 00:00..23:00 nếu API cung cấp đủ.
- Tìm chỉ số giờ chứa thời điểm current bằng cách so sánh đến YYYY-MM-DDTHH. Không bỏ qua mốc 00:00 khi qua ngày.
- Không tìm thấy giờ hiện tại trong dữ liệu thì trả danh sách rỗng, không tự bịa mốc dự báo.
- Hôm nay: lấy tối đa 24 mốc liên tiếp từ giờ hiện tại. Ngày tương lai: lấy mọi giờ có cùng tiền tố ngày.
- Chỉ mốc đầu của hôm nay dùng dữ liệu current; các mốc còn lại dùng mảng hourly.
- Khóa vẫn là giờ gốc để nhận diện phần tử; nhãn thời gian có thể hiển thị phút hiện tại.
- Ví dụ current là 23:45: mốc đầu ghi Bây giờ (23:45), mốc kế tiếp là 00:00 ngày mai.
- API không có xác suất mưa trong nhóm current đã chọn; mốc Bây giờ dùng xác suất của giờ tương ứng. ?? giữ số 0 hợp lệ.

<a id="tep-src-lib-weather-client-ts"></a>
### [src/lib/weather-client.ts](src/lib/weather-client.ts)

Lấy dữ liệu Open-Meteo, lưu cache và chuẩn bị đầu vào dự báo.

Các đoạn code theo thứ tự trong tệp:

- TẦNG GỌI API: dựng URL, dùng cache, gộp yêu cầu trùng và chuyển lỗi mạng thành thông báo dễ hiểu. Không chứa giao diện.
- Chỉ nhập kiểu dữ liệu để TypeScript kiểm tra đầu vào/đầu ra; import type không tạo mã JavaScript khi build.
- TTL dự báo = 15 phút. 60_000 là 60.000 ms; dấu gạch dưới chỉ giúp đọc số.
- Làm mới thủ công vẫn dùng cache nếu dữ liệu mới nhận chưa đủ 30 giây, tránh bấm liên tục gọi API.
- Tiền tố cho khóa localStorage của tầng API, giúp phân biệt với cài đặt và yêu thích.
- Cache là cặp giá trị + thời điểm nhận (mili giây). T là kiểu tổng quát: dùng được cho dự báo, thành phố và tìm kiếm.
- Map cache trong RAM của tab hiện tại: tra cứu theo toàn bộ URL, nhanh hơn đọc/giải mã localStorage.
- Map các Promise đang chạy. Hai nơi cùng hỏi một URL sẽ chờ chung một yêu cầu mạng.
- Lưu thời điểm được phép gọi lại theo hostname khi nhà cung cấp trả HTTP 429.
- Đọc JSON từ localStorage. try/catch xử lý dữ liệu hỏng hoặc trình duyệt chặn storage; khi đó trả undefined.
- Ghi JSON vào localStorage. Nếu hết dung lượng hoặc bị chặn, phần cache RAM vẫn dùng được.
- Lỗi riêng có mã status để phân biệt lỗi HTTP với lỗi mạng; message được đưa lên giao diện.
- Tính số giây còn phải đợi, làm tròn lên và tạo thông báo HTTP 429 bằng tiếng Việt.
- Retry-After có thể là số giây hoặc ngày HTTP. Nếu thiếu/không hợp lệ, chờ mặc định 60 giây.
- Hàm gọi JSON dùng chung: cache → kiểm tra giới hạn → gộp yêu cầu → fetch → validate → lưu cache. force không bỏ qua giới hạn 30 giây.
- Ưu tiên cache RAM; nếu chưa có thì đọc cache bền hơn trong localStorage.
- Chỉ dùng cache khi dữ liệu hợp lệ và tuổi cache nhỏ hơn TTL; làm mới thủ công dùng mốc 30 giây.
- Tách hostname để áp dụng thời gian chờ cho mọi địa điểm dùng chung nguồn API.
- Kết hợp thời gian chờ trong RAM và localStorage; tải lại trang cũng không bỏ qua Retry-After.
- Đang trong thời gian chờ thì báo lỗi ngay, không gửi request mới đến nguồn.
- Nếu URL này đang tải, tái sử dụng Promise thay vì tạo thêm fetch.
- Trả cùng Promise cho các lời gọi đồng thời của cùng URL.
- Tạo tác vụ bất đồng bộ dùng chung; IIFE async chạy ngay và trả về một Promise.
- Bộ điều khiển cho yêu cầu mạng thực sự; timeout bên dưới gọi abort để ngắt fetch.
- Hủy fetch sau 18 giây để ứng dụng không chờ vô hạn khi đường truyền gặp lỗi.
- fetch gửi HTTP GET trực tiếp từ trình duyệt. credentials omit không gửi cookie đến nhà cung cấp.
- 429 nghĩa là quá nhiều yêu cầu: ghi hạn chờ theo nguồn, rồi dừng để người dùng thử lại sau.
- Đọc Retry-After, chuyển thành thời điểm được thử lại rồi dùng cho thông báo và cache giới hạn.
- Các HTTP lỗi khác không được coi là dữ liệu thời tiết hợp lệ.
- Giải mã JSON; ép kiểu T chỉ giúp kiểm tra khi viết code, nên vẫn cần validate ở bước kế tiếp.
- Chặn JSON thiếu các trường chính trước khi lưu cache; tránh giữ lại phản hồi không sử dụng được.
- Ghi thời điểm nhận mới đúng một lần; đọc cache không làm dữ liệu cũ trở thành dữ liệu mới.
- Giới hạn cache RAM khoảng 60 URL bằng cách bỏ khóa được chèn sớm nhất; đây không phải thuật toán LRU đầy đủ.
- finally luôn dọn bộ hẹn giờ, kể cả khi fetch thành công, thất bại hoặc bị hủy.
- Đăng ký tác vụ ngay để các nơi gọi tiếp theo có thể dùng chung.
- Xóa dấu đang tải sau khi hoàn thành để lần cần cập nhật sau có thể gọi lại.
- Dựng URL dự báo từ tọa độ. URLSearchParams mã hóa tham số; timezone cố định GMT+7, lấy 7 ngày.
- Nhóm giá trị hiện tại: nhiệt độ, độ ẩm, cảm nhận, ngày/đêm, mưa, mây, áp suất và gió.
- Nhóm mảng theo từng giờ, dùng cho biểu đồ và thông tin từng mốc thời gian.
- Nhóm tổng hợp theo ngày, dùng cho danh sách 7 ngày và giờ mặt trời mọc/lặn.
- Lấy dự báo của một địa điểm, kiểm tra ba nhóm dữ liệu chính và bổ sung fetchedAt (lúc ứng dụng nhận dữ liệu).
- Dữ liệu đầu vào mô hình gồm một trục giờ và một mảng số liệu cho mỗi cột được yêu cầu.
- Random Forest, Gradient Boosting và Chronos lấy cùng năm chỉ số thời tiết theo giờ.
- Lấy dữ liệu riêng cho mô hình từ Open-Meteo và kiểm tra các cột có đủ phần tử tương ứng với trục giờ.
- Làm tròn mốc thời gian hiện tại xuống đầu giờ Việt Nam và tìm điểm cắt trong mảng giờ.
- Lấy ba ngày trước cho Random Forest và Gradient Boosting. Phần tương lai được cắt trước khi gửi Python.
- Chronos lấy lịch sử dài hơn và chỉ dùng gói dữ liệu đến mốc hiện tại.
- Cắt đồng thời các cột đến cùng một mốc. Nhiệt độ giờ sau lấy từ API chỉ để đối chiếu trên giao diện.
- Holt–Winters chỉ cần một chuỗi nhiệt độ. Cắt bỏ các giờ sau mốc hiện tại.
- Mô tả phần JSON tối thiểu cần đọc khi lấy tóm tắt nhiều thành phố cùng lúc.
- Gộp các tọa độ vào một request. Thứ tự phản hồi tương ứng thứ tự places, nên phải kiểm tra số phần tử.
- Nối các vĩ độ bằng dấu phẩy; kinh độ bên dưới phải giữ đúng cùng thứ tự địa điểm.
- Cấu trúc một kết quả địa danh do Geocoding API trả về, trước khi đổi sang kiểu Place của ứng dụng.
- Tìm địa danh Việt Nam bằng Open-Meteo Geocoding; cache từ khóa 1 giờ và đổi kết quả về kiểu Place.
- Xóa khoảng trắng thừa và giới hạn từ khóa 80 ký tự trước khi đưa vào URL.
- Không gọi tìm kiếm cho từ khóa quá ngắn để giảm request và kết quả nhiễu.
- Giới hạn tìm kiếm ở Việt Nam ngay trong tham số API.
- Kiểm tra lại mã quốc gia trên phản hồi trước khi hiển thị.

<a id="tep-src-lib-ml-client-ts"></a>
### [src/lib/ml-client.ts](src/lib/ml-client.ts)

Kiểu dữ liệu và hàm gửi yêu cầu đến API cục bộ của Python.

Các đoạn code theo thứ tự trong tệp:

- Định nghĩa phản hồi của API mô hình trong app.py và cung cấp hàm gọi API cho các khung dự báo.
- Báo cáo Random Forest ghi mốc chia tập, sai số, độ quan trọng đặc trưng và các điểm để vẽ biểu đồ.
- Trạng thái cho biết có thể huấn luyện, dự báo hay cần xử lý lỗi trước.
- Kết quả dự báo lưu cả nhiệt độ đầu vào, mức thay đổi và giờ mục tiêu để hiển thị rõ ba giá trị.
- Mặc định chờ tối đa 15 giây. Khung dự báo có thể đổi giới hạn này và hủy yêu cầu khi bị tháo.
- Nếu route trả về một trang HTML, nhắc người dùng mở qua Python hoặc cấu hình Vite proxy.
- Giữ lỗi thiếu thư viện ở dạng trạng thái để khung có thể hiện hướng dẫn cài đặt.
- Ghép tọa độ vào URL để lấy trạng thái hoặc tải CSV của đúng địa điểm.
- Gửi tọa độ và dữ liệu đầu vào dưới dạng JSON cho thao tác huấn luyện hoặc dự báo Random Forest.

<a id="tep-src-index-css"></a>
### [src/index.css](src/index.css)

Bố cục, màu, kiểu chữ và các quy tắc giao diện chung.

Các đoạn code theo thứ tự trong tệp:

- Kiểu nền cho toàn ứng dụng, gồm bố cục, màu, icon thời tiết và các kích thước màn hình.
- Nạp font Manrope từ file trong public/fonts; không phải tải từ Google Fonts khi mở trang.
- Biến thiết kế dùng chung: nền, thẻ, chữ, đường viền, màu nhấn và bo góc. glass-update.css sẽ ghi đè một số biến.
- Bộ màu tối; được bật khi React đặt data-theme="dark" trên thẻ html.
- Tính kích thước gồm cả padding/border, giúp grid và responsive dễ kiểm soát.
- Thiết lập cuộn mượt và khoảng chừa khi cuộn đến mục dự báo.
- Thiết lập font, cỡ chữ và màu nền/chữ toàn trang.
- Viền focus hỗ trợ điều khiển bàn phím, áp dụng cho nút và liên kết.
- Khung bao toàn ứng dụng; các vùng con tạo bố cục chi tiết.
- Liên kết Đến nội dung chính chỉ hiện khi focus để bỏ qua thanh điều hướng.
- Thanh điều hướng bên trái; các media query phía cuối đổi thành menu cho màn hình nhỏ.
- Cho thanh bên cuộn riêng khi các mục điều hướng dài hơn chiều cao màn hình.
- Sắp xếp biểu tượng và chữ thương hiệu.
- Bố cục các nút điều hướng chính.
- Kiểu nút điều hướng; .active và :hover đổi màu theo trạng thái.
- Danh sách địa điểm đã lưu ở thanh bên.
- Thẻ trang trí nhỏ cuối thanh điều hướng.
- Vùng nội dung bên phải thanh điều hướng.
- Hàng tiêu đề và các thao tác tìm kiếm/cài đặt.
- Khung định vị danh sách kết quả tìm kiếm so với input.
- Bề mặt và bố cục ô tìm kiếm; input nhận dữ liệu từ React state.
- Nút chỉ có icon; aria-label được khai báo ở JSX để mô tả chức năng.
- Bảng nổi chọn đơn vị và giao diện, dùng z-index để nằm trên nội dung.
- Danh sách gợi ý nổi bên dưới ô tìm kiếm.
- Tab địa điểm và trạng thái cập nhật dữ liệu.
- Khung thông báo lỗi mạng/nguồn dữ liệu với nút thử lại.
- Grid bố cục chính hai cột trên laptop rộng; responsive ở cuối file thay đổi theo màn hình.
- Kiểu thẻ chung. File glass-update.css thay nền/viền/bóng để có độ trong nhẹ.
- Thẻ thời tiết hiện tại với nền chuyển màu; phiên bản ban đêm dùng .current-night.
- Kiểu chữ số nhiệt độ lớn; đơn vị có kiểu nhỏ riêng.
- Các chỉ số tóm tắt bên dưới nhiệt độ.
- Khung minh họa CSS; các lớp scene-sun/cloud/rain tạo hình bằng màu, bóng và phần tử giả.
- Hình mặt trời bằng CSS, không cần tải ảnh bên ngoài.
- Hình mặt trăng bằng CSS.
- Hình mây; ::before/::after và các lớp trước/sau thêm các khối tròn.
- Những nét mưa trang trí chỉ xuất hiện khi mã thời tiết thuộc nhóm mưa.
- Bảng màu thẻ hiện tại khi API cho is_day = 0.
- Khung chờ có chuyển động nhẹ trong lúc dữ liệu đang tải; không chứa số liệu giả.
- Trạng thái chưa có dữ liệu và nút tải lại.
- Khung dự báo theo giờ; phần bố cục cuộn mới được ghi đè trong glass-update.css.
- Ba nút chuyển biểu đồ nhiệt độ/mưa/gió.
- Khung nổi hiển thị giá trị khi rê chuột trên biểu đồ.
- Kiểu hàng thẻ giờ nền tảng; glass-update.css đổi sang số cột động để giữ đủ từng giờ.
- Màu mặc định của icon; các lớp weather-rain/moon/... đổi theo nhóm thời tiết.
- Grid các chỉ số nổi bật: UV, gió, độ ẩm, tầm nhìn, mây và áp suất.
- Thanh màu UV; vị trí con trỏ do dữ liệu trong JSX quyết định.
- La bàn gió trang trí; hướng chữ và phép quay nằm trong JSX.
- Thanh tỉ lệ độ ẩm; độ rộng được truyền từ dữ liệu %.
- Khung dự báo 7 ngày bên phải.
- Mỗi hàng là một ngày; lớp selected đánh dấu ngày đang xem chi tiết.
- Mưa và gió của ngày đang chọn.
- Khung giờ bình minh và hoàng hôn.
- Thẻ lời nhắc hằng ngày, nội dung được tạo bằng quy tắc trong weather-app.tsx.
- Grid các thành phố gợi ý; số liệu đến từ request batch.
- Hình trang trí từng thành phố bằng CSS, không phải bản đồ hoặc ảnh đo đạc.
- Chân trang ghi nguồn và thời điểm dữ liệu.
- Grid địa điểm đã lưu; thay đổi số cột theo màn hình.
- Nội dung hướng dẫn khi người dùng chưa lưu địa điểm nào.
- Thông báo ngắn, nổi trên nội dung; timer trong React tự ẩn sau 3,8 giây.
- Lớp phủ phía sau hộp thông tin nguồn dữ liệu.
- Khung thông tin về ứng dụng và nhà cung cấp API.
- Định nghĩa chuyển động nền cho skeleton tải dữ liệu.
- Định nghĩa chuyển động quay cho biểu tượng đang tải.
- Hiệu ứng xuất hiện của toast.
- Màn hình lớn: tăng không gian và kích thước đọc; không thay đổi dữ liệu.
- Điều chỉnh riêng cho màn hình rất rộng.
- Laptop hẹp: thu gọn kích thước và khoảng cách của bố cục.
- Màn hình vừa: điều chỉnh các cột/thẻ để tránh tràn ngang toàn trang.
- Tablet: sắp xếp lại vùng điều hướng và nội dung.
- Điện thoại: hiển thị menu thu gọn và bố cục ưu tiên chiều dọc.
- Điện thoại nhỏ: tiếp tục giảm khoảng cách và kích thước điều khiển phù hợp.
- Thông báo khi chưa tải được dự báo ngày, tách khỏi trạng thái skeleton.
- Giảm chuyển động theo tùy chọn trợ năng của hệ điều hành/trình duyệt.

<a id="tep-src-glass-update-css"></a>
### [src/glass-update.css](src/glass-update.css)

Hiệu ứng nền kính mờ và một số điều chỉnh bố cục.

Các đoạn code theo thứ tự trong tệp:

- Nạp sau kiểu nền để áp dụng bảng màu kính mờ và bố cục cuộn theo giờ.
- Ghi đè biến thiết kế sáng: nền pastel, thẻ bán trong suốt, viền sáng và bóng nhẹ.
- Alpha 0.76 nghĩa là nền thẻ có độ đục 76%; giảm số cuối để nhìn xuyên nhiều hơn. Không làm mờ chữ bên trong.
- Độ đục riêng cho thanh bên, độc lập với thẻ nội dung.
- Bảng nổi gần đặc hơn để chữ vẫn dễ đọc trên nội dung phía sau.
- Ba lớp radial-gradient tạo vùng sáng mềm thay vì một nền phẳng.
- Các biến kính mờ tương ứng cho giao diện tối, tránh dùng màu trắng trong suốt quá sáng.
- Lớp màu nền cố định; pointer-events none cho phép bấm xuyên qua lớp trang trí.
- Bo góc, viền và bóng chung giúp bề mặt thẻ mềm hơn.
- Làm mờ và tăng nhẹ độ bão hòa của NỀN SAU bề mặt, không làm nhòe chữ. Dòng -webkit- hỗ trợ trình duyệt tương ứng.
- Thanh bên dùng biến nền bán trong suốt riêng.
- Gradient RGBA cho thẻ hiện tại; alpha chỉ áp dụng nền, không dùng opacity toàn thẻ.
- Thẻ ban đêm dùng gradient đậm để giữ tương phản.
- Thẻ thành phố dùng nền và blur riêng; các lớp city-1/2/3 đổi sắc thái.
- Thẻ gợi ý dùng màu xanh dịu, bán trong suốt.
- Cho khung theo giờ được co trong grid (min-width 0), nội dung dài cuộn ở vùng con.
- Đặt tab chỉ số và nút mũi tên trên cùng một hàng.
- Nhóm mũi tên không bị co khi khung hẹp.
- Nút ở đầu/cuối vùng cuộn được giảm độ nổi bật và không còn tác dụng.
- Dòng hướng dẫn cuộn và số mốc dữ liệu thật.
- Chỉ vùng biểu đồ/thẻ cuộn ngang; chặn tràn sang toàn trang.
- Bật thanh cuộn ngang khi 24 mốc rộng hơn vùng hiển thị.
- Khung bên trong có độ rộng do React tính theo số giờ ×72 +32.
- Giữ chiều cao biểu đồ ổn định, trong khi độ rộng theo toàn bộ danh sách giờ.
- Lưới có số cột do JSX truyền; padding trái dành cho trục Y rộng 32 px.
- Mỗi nút giờ chứa thời gian, ngày, icon, nhiệt độ và xác suất mưa.
- Đánh dấu mốc được chọn để đọc chi tiết bên dưới.
- Khung chi tiết giữ vị trí ngoài vùng cuộn ngang.
- Sắp xếp bốn chỉ số nhiệt độ, mưa, gió và độ ẩm.
- Hàng nút nguồn và liên kết dữ liệu gốc phía cuối thẻ.
- Khối công khai API trong hộp thông tin; URL dài được phép xuống dòng.
- Fallback nền đặc khi trình duyệt không hỗ trợ backdrop-filter, giữ chữ dễ đọc.
- Thu gọn các điều khiển theo giờ trên màn hình vừa.
- Điều chỉnh độ lớn nút/chữ cho điện thoại.
- Tối ưu khoảng cách trên màn hình nhỏ; vẫn giữ STEP 72 px để không lệch mốc.

<a id="tep-src-random-forest-css"></a>
### [src/random-forest.css](src/random-forest.css)

Kiểu hiển thị khung Random Forest và biểu đồ so sánh.

Các đoạn code theo thứ tự trong tệp:

- Kiểu riêng cho khung Random Forest, từ dự báo hiện tại đến biểu đồ và bảng kiểm thử.
- Nhãn ở đầu thẻ đổi màu khi mô hình sẵn sàng hoặc đang huấn luyện.
- Ba ô so sánh RF/API/thay đổi nhiệt độ; giá trị thiếu hiển thị — thay vì số mẫu giả.
- Đặt thông tin lần chạy bên trái và nút thao tác bên phải.
- Các ô số liệu kiểm thử và ghi chú kết quả so với cách giữ nguyên nhiệt độ.
- Details giúp giao diện chính gọn, vẫn mở được biểu đồ và số liệu để làm báo cáo C3/C4.
- Giữ bảng chỉ số trong khung cuộn ngang khi các cột cần thêm chỗ.
- Mỗi thanh có độ dài do giao diện truyền vào theo mức đóng góp của đặc trưng.
- Trạng thái chờ/lỗi có lời giải thích và nút thao tác, không sinh nhiệt độ/sai số giả.
- Thanh chạy qua lại báo tác vụ còn đang chạy, không biểu diễn phần trăm hoàn thành.
- Các cột chuyển thành bố cục nhỏ hơn trên điện thoại; không thay dữ liệu hoặc đơn vị.
- Hiển thị thanh chờ tĩnh khi người dùng bật chế độ giảm chuyển động.

<a id="tep-src-time-series-css"></a>
### [src/time-series.css](src/time-series.css)

Kiểu hiển thị chung và màu riêng của ba khung dự báo bổ sung.

Các đoạn code theo thứ tự trong tệp:

- Kiểu chung cho khung Time Series, Gradient Boosting và Chronos.
- Đổi màu chữ và các đường biểu đồ cho nền tối.
- Gradient Boosting và Chronos có màu nhấn riêng qua thuộc tính data-variant.
- Đặt biểu tượng, tên mô hình và trạng thái trên cùng một hàng.
- Giữ nhãn trạng thái đủ rộng và đổi màu khi mô hình sẵn sàng.
- Thông báo và kết quả có thể xuống dòng để nút vẫn vừa khi thẻ hẹp.
- Kiểu nút huấn luyện và dự báo, chỉ đổi viền khi nút còn dùng được.
- Nhấn mạnh số nhiệt độ, phần đơn vị dùng cỡ chữ nhỏ hơn.
- Chú giải dùng đúng màu của từng đường, với nét đứt cho Random Forest.
- Giữ biểu đồ trong chiều rộng thẻ và giới hạn chiều cao theo màn hình.
- Bảng sai số canh phải các số và cho tên dài xuống dòng ở cột đầu.
- Trên điện thoại, nhãn trạng thái chuyển xuống dưới tên mô hình.

<a id="tep-src-weather-assistant-css"></a>
### [src/weather-assistant.css](src/weather-assistant.css)

Bố cục ô nhập, nút thao tác và vùng câu trả lời Qwen.

Các đoạn code theo thứ tự trong tệp:

- Kiểu khung Hỏi đáp thời tiết, gồm trạng thái Qwen, ô hỏi và câu trả lời.
- Dùng cặp màu nhấn sáng hơn để giữ tương phản trong giao diện tối.
- Xếp biểu tượng, tiêu đề và nhãn trạng thái theo hàng ngang.
- Tô màu nhãn riêng khi mô hình đã nạp và có thể nhận câu hỏi.
- Dùng chung khoảng cách cho thông báo chuẩn bị mô hình và khung câu trả lời.
- Ô nhập chiếm chiều ngang của thẻ và có thể kéo cao thêm.
- Các câu hỏi gợi ý và nút gửi xuống dòng khi hàng ngang hết chỗ.
- Nút gửi và nút gợi ý dùng cùng bộ màu. Câu hỏi gợi ý có hình dạng gọn hơn.
- Thêm viền rõ khi người dùng dùng bàn phím để chuyển giữa các điều khiển.
- Giữ các xuống dòng trong câu trả lời và ngắt từ quá dài để thẻ không tràn ngang.
- Trên điện thoại, đưa nhãn trạng thái xuống hàng và đặt nút gửi về bên phải.

<a id="tep-public-favicon-svg"></a>
### [public/favicon.svg](public/favicon.svg)

Biểu tượng Mây Việt hiện trên tab trình duyệt.

| Dòng | Nội dung |
| ---: | --- |
| 1 | `viewBox` đặt hệ tọa độ 64 × 64. `rect` vẽ nền xanh, `circle` vẽ mặt trời và `path` vẽ đám mây. |

<a id="tep-public-manifest-webmanifest"></a>
### [public/manifest.webmanifest](public/manifest.webmanifest)

Tên, màu và biểu tượng khi mở ứng dụng web từ màn hình chính.

| Dòng | Nội dung |
| ---: | --- |
| 2, 3, 4, 5 | `name`, `short_name`, `description`, `lang` — Thông tin hiển thị và ngôn ngữ của ứng dụng web. |
| 6, 7 | `start_url`, `display` — Đường dẫn mở và kiểu cửa sổ khi mở từ màn hình chính. |
| 8, 9, 10 | `background_color`, `theme_color`, `icons` — Màu giao diện và biểu tượng được trình duyệt dùng khi mở. |

<a id="tep-tests-test-app-py"></a>
### [tests/test_app.py](tests/test_app.py)

Kiểm tra HTTP, đường dẫn tĩnh, cách chọn cổng và khởi chạy Python.

Các đoạn code theo thứ tự trong tệp:

- Kiểm tra đường dẫn, phản hồi HTTP và cách app.py khởi động máy chủ trên máy người dùng.
- Xin hệ điều hành một cổng trống; make_server vẫn tự bind/thử lại để tránh cổng bị chiếm sau đó.
- Gửi một request thật và đọc hết phản hồi; always close để bài kiểm tra không giữ kết nối.
- Mỗi bài có thư mục tạm riêng; dữ liệu kiểm tra không được dùng làm thời tiết của app.
- Cổng 0 chỉ dùng nội bộ test để hệ điều hành cấp cổng, không phải tùy chọn CLI của người dùng.
- Luôn dừng máy chủ trước khi xóa thư mục tạm; không để lại tiến trình/cổng sau test.
- Trang chủ phải tải đúng bytes UTF-8 và có header ngăn cache giao diện cũ.
- JS/CSS/font/manifest phải có MIME đúng, kể cả trên Windows có registry MIME khác.
- HEAD phải có kích thước thật nhưng không gửi body.
- Query cập nhật cache không được trở thành một phần tên file.
- URL có tiếng Việt và khoảng trắng mã hóa vẫn đọc đúng file.
- File thiếu trả 404, không gửi index.html giả thành JavaScript.
- Không mở danh sách file khi yêu cầu thư mục không có index.html.
- Phương thức ghi bị từ chối và phản hồi nêu rõ chỉ hỗ trợ GET/HEAD.
- Chặn cả .. bình thường và dạng mã hóa, không làm lộ file nằm ngoài dist.
- UTF-8 sai, NUL và đường dẫn dùng gạch chéo Windows đều trả 400.
- Symlink không được dùng để đi vòng qua kiểm tra thư mục gốc; Windows có thể cần quyền tạo symlink.
- Kiểm tra riêng index.html là symlink, không chỉ file được yêu cầu trực tiếp.
- Nhiều tài nguyên tải đồng thời đều nhận đúng dữ liệu, không xung đột trạng thái giữa các request.
- Nhóm sau kiểm tra cách chạy app khi đổi cổng, thư mục hoặc trình duyệt.
- Chiếm một cổng thật rồi kiểm tra ứng dụng tự chuyển sang cổng lân cận, vẫn chỉ bind localhost.
- Đầu vào CLI sai phải báo lỗi và thoát, không bắt đầu server hay mở trình duyệt.
- Nếu chỉ chép app.py thiếu dist, hiển thị hướng dẫn giải nén thay vì lỗi traceback.
- Không có trình duyệt mặc định không làm crash ứng dụng; người dùng vẫn nhận URL để mở tay.
- Chạy CLI thật trong thư mục có dấu/khoảng trắng, từ CWD khác; tải bản dist thật và mọi tài nguyên chính.
- Font nằm trong CSS nên kiểm tra thêm mọi URL font cục bộ.
- Trên POSIX, gửi SIGINT tương đương Ctrl+C và xác nhận dọn dẹp/thoát bình thường.
- Windows dùng terminate để dọn tiến trình test; tránh gửi Ctrl+C vào terminal của người dùng.
- Cho phép chạy trực tiếp python tests/test_app.py khi thư mục gốc có trong PYTHONPATH; ưu tiên lệnh discover ở đầu file.

<a id="tep-tests-test-weather-ml-py"></a>
### [tests/test_weather_ml.py](tests/test_weather_ml.py)

Kiểm tra dữ liệu, mô hình Random Forest và các API dự báo cục bộ.

Các đoạn code theo thứ tự trong tệp:

- Kiểm tra tính năng Random Forest, dữ liệu lịch sử và các API mô hình trên localhost.
- Chuỗi 60 ngày giả lập có chu kỳ giờ để kiểm tra thuật toán; không download mạng khi chạy test.
- Chuyển các hàng theo giờ thành mảng theo trường, giống yêu cầu gửi từ giao diện.
- Huấn luyện một lần trên dữ liệu mẫu, rồi lưu bản riêng trong thư mục tạm cho từng bài.
- Mô hình đúng lớp RandomForestRegressor, không phải lấy API hoặc Persistence đổi nhãn thành RF.
- Thay nhiệt độ tương lai không đổi vector đặc trưng tại t; nhãn y phải thay đổi đúng.
- Khoảng thiếu giờ không được biến thành lag 1h nhờ việc đánh lại chỉ số.
- Train kết thúc trước anchor của test; số dòng báo cáo cộng với gap phải khớp số mẫu thực.
- Tự tính lại MAE/RMSE từ holdout xuất CSV; baseline đúng là nhiệt độ giờ trước.
- Predict cũng loại dữ liệu tương lai, không chỉ pipeline train.
- Thiếu cửa sổ 25 giờ thì yêu cầu bị từ chối.
- Chọn địa điểm khác không được nhận model/metrics của TP.HCM.
- Từ chối tọa độ không hữu hạn, sai kiểu hoặc nằm ngoài khoảng cho phép.
- Bộ dữ liệu quá ít phải báo lỗi trước khi huấn luyện.
- Metadata khác phiên bản sklearn không được nạp; CSV lịch sử vẫn có thể dùng để refit.
- Sửa CSV đã lưu và kiểm tra mã băm phát hiện nội dung thay đổi.
- Tải lại artifact giữ nguyên dự đoán; CSV holdout đủ dòng và có BOM cho Excel.
- HTTP 429 giữ cooldown dùng chung cho địa điểm khác; không gọi URL nguồn lần thứ hai.
- Hai lần bấm train cùng lúc không tạo hai tác vụ; status trả ngay và chuyển ready sau khi lưu.
- Chạy máy chủ trên một cổng tạm với dữ liệu riêng của bài kiểm tra.
- Gửi yêu cầu HTTP thật, lấy mã trạng thái, tiêu đề và nội dung phản hồi.
- Kiểm tra HTTP thật nối vào model thật đã fit trong fixture, không mock kết quả predict.
- Huấn luyện Holt–Winters qua API, chờ sẵn sàng rồi kiểm tra dự báo sau khi nạp lại.
- Kiểm tra mã lỗi khi tham số sai, phương thức sai hoặc đường dẫn không tồn tại.
- Trang ngoài localhost không kích hoạt train được và body không phải JSON bị từ chối.
- CSV xuất cho đúng tọa độ và có dấu UTF-8 BOM để mở bằng Excel.
- Thiếu thư viện ML chỉ trả 503 có hướng dẫn; server HTML vẫn hoạt động.

<a id="tep-tests-test-weather-series-py"></a>
### [tests/test_weather_series.py](tests/test_weather_series.py)

Kiểm tra Holt–Winters, các mốc so sánh và việc chỉ dùng dữ liệu quá khứ.

Các đoạn code theo thứ tự trong tệp:

- Kiểm tra dự báo theo chu kỳ ngày, giờ bị thiếu và cách đối chiếu với Random Forest.
- Tạo chuỗi nhiệt độ có chu kỳ 24 giờ và xu hướng tăng chậm để dự báo có thể kiểm tra lại.
- Dựng báo cáo đối chứng với sai số cố định và bỏ các cặp giờ thiếu nhiệt độ.
- Đóng gói giờ và nhiệt độ theo đúng định dạng mà điểm dự báo nhận.
- Dùng chung báo cáo ban đầu để mỗi bài so được kết quả trước và sau khi sửa chuỗi.
- Hai mô hình được chấm cùng khung giờ. Chu kỳ của chuỗi mẫu phải được học gần đúng.
- Thay nhiệt độ thật của giờ đầu trong tập kiểm thử mà dự đoán cho giờ đó vẫn giữ nguyên.
- Khi chuỗi đứt quãng, chỉ tính sai số ở những giờ đủ dữ liệu cho cả hai mô hình.
- Từ chối tính báo cáo nếu giá trị thật của Random Forest không khớp lịch sử đang dùng.
- Sửa các nhiệt độ sau mốc đầu vào để kiểm tra chúng bị loại trước khi dự báo.
- Xóa một nhiệt độ giữa cửa sổ để kiểm tra yêu cầu số giờ hợp lệ liên tiếp.

<a id="tep-tests-test-weather-boosting-py"></a>
### [tests/test_weather_boosting.py](tests/test_weather_boosting.py)

Kiểm tra Gradient Boosting trên cùng mốc đánh giá với Random Forest.

Các đoạn code theo thứ tự trong tệp:

- Huấn luyện thử trên dữ liệu giả lập để kiểm tra tập đánh giá và đầu vào dự báo.
- Hai mô hình dùng chung dữ liệu và được huấn luyện một lần cho cả nhóm bài kiểm tra.
- So sánh cùng số đặc trưng, cùng mốc kiểm thử và cùng số liệu đối chứng.
- Đổi nhiệt độ và độ ẩm ở các giờ sau mốc dự báo để chắc chúng không ảnh hưởng kết quả.
- Nếu giá trị thực ở tập đối chiếu lệch với lịch sử đang dùng, dừng lập báo cáo.

<a id="tep-tests-test-weather-chronos-py"></a>
### [tests/test_weather_chronos.py](tests/test_weather_chronos.py)

Kiểm tra đầu vào, phân vị và cách tách các cửa sổ dự báo Chronos.

Các đoạn code theo thứ tự trong tệp:

- Dùng mô hình thay thế để kiểm tra các tham số gửi sang Chronos và cách đọc kết quả.
- Tạo 210 giờ có đủ nhiệt độ và các yếu tố thời tiết đi kèm.
- Chuẩn bị tập đối chiếu mẫu. Mỗi dự báo giữ nguyên lấy nhiệt độ của giờ trước đó.
- Đưa các hàng dữ liệu về dạng mảng theo trường, giống dữ liệu gửi từ giao diện.
- Ghi lại từng lần dự báo và tạo ba phân vị quanh giá trị cuối của cửa sổ mẫu.
- Thay bộ nạp trong từng bài để chạy ngoại tuyến và tự gỡ thay thế khi kết thúc.
- Kiểm tra tập đối chiếu, cỡ lô và dữ liệu quá khứ đi vào từng cửa sổ dự báo.
- Giá trị ở giờ tương lai không đổi ba phân vị. Lần dự báo này chỉ dùng bộ nhớ đệm.
- Cửa sổ bị thiếu nhiệt độ phải báo lỗi trước khi nạp mô hình.
- Thay nhiệt độ thực trong lịch sử để kiểm tra việc từ chối tập đối chiếu lệch nguồn.

<a id="tep-tests-test-weather-assistant-py"></a>
### [tests/test_weather_assistant.py](tests/test_weather_assistant.py)

Kiểm tra cách chọn mốc thời tiết, chuẩn bị Qwen và đối chiếu lời khuyên về mưa.

Các đoạn code theo thứ tự trong tệp:

- Kiểm tra chọn dữ liệu cho câu hỏi thời tiết và vòng chuẩn bị Qwen bằng mô hình thay thế.
- Dữ liệu mẫu có cả giờ đã qua, giờ cùng ngày và giờ hôm sau để kiểm tra chọn mốc.
- Câu hỏi chiều nay chỉ lấy các giờ chiều của hôm nay và bỏ chỉ số thiếu.
- Khi người dùng chỉ rõ giờ, ngày và đơn vị °F, phần dữ liệu gửi sang dùng đúng các lựa chọn đó.
- Bỏ ký hiệu điều khiển và giá trị sai kiểu, vẫn giữ lượng mưa bằng 0 là hợp lệ.
- Báo lỗi khi ngày được hỏi nằm ngoài dữ liệu hoặc thời điểm hiện tại không đọc được.
- Kiểm tra trạng thái thiếu thư viện, quá trình nạp và nguồn ghi trên câu trả lời.
- Dùng tín hiệu Event để chờ luồng nạp giả hoàn tất, không cần tải Qwen.
- Khi câu trả lời trái với ngưỡng xác suất mưa, giao diện nhận gợi ý theo dữ liệu.

<a id="tep-tests-weather-client-test-mjs"></a>
### [tests/weather-client.test.mjs](tests/weather-client.test.mjs)

Kiểm tra các yêu cầu Open-Meteo, bộ nhớ đệm, tìm kiếm và giới hạn 429.

Các đoạn code theo thứ tự trong tệp:

- Kiểm tra cách tầng dữ liệu gọi API, lưu cache và xử lý giới hạn số lượt gọi.
- Sau mỗi bài, khôi phục fetch và đồng hồ thật để bài kế tiếp chạy độc lập.
- Tọa độ sai phải bị chặn trước khi gọi mạng; URL hợp lệ luôn yêu cầu múi giờ Việt Nam.
- Năm lời gọi đồng thời cùng địa điểm chỉ tạo một fetch; làm mới ngay không gọi thêm và không sửa fetchedAt.
- Phản hồi thiếu hourly/daily không được lưu cache; lần tiếp theo vẫn phải gọi lại được.
- Hai địa điểm dùng một request batch; thứ tự địa điểm và giá trị null được giữ đúng.
- URL mã hóa đúng tiếng Việt, có countryCode=VN và lọc bỏ kết quả quốc gia khác.
- HTTP 429 áp dụng thời gian chờ cho cả địa điểm khác cùng nguồn; chỉ gọi lại sau mốc Retry-After.

<a id="tep-tests-hourly-timeline-test-mjs"></a>
### [tests/hourly-timeline.test.mjs](tests/hourly-timeline.test.mjs)

Kiểm tra mốc hiện tại, các giờ qua nửa đêm và giá trị bị thiếu.

Các đoạn code theo thứ tự trong tệp:

- Kiểm tra chuỗi giờ trên biểu đồ, gồm mốc hiện tại, lúc qua nửa đêm và các giờ bị thiếu.
- Từ 23:45 phải có Bây giờ, 00:00, 01:00, 02:00...; xác nhận khoảng cách khóa giờ đúng 3.600.000 ms và ngày đổi ở nửa đêm.
- Mốc Bây giờ phải dùng số đo mô hình current (27,8), không thay bằng giá trị hourly của giờ tròn (25).
- Chọn ngày mai phải lấy đủ 00:00..23:00 của đúng ngày, không có mốc Bây giờ.
- Cuối phạm vi API thì chỉ dùng số giờ thực có; ngày/chỉ số không hợp lệ trả mảng rỗng.
- Giá trị null vẫn là thiếu dữ liệu; không được coi là 0°C hoặc xác suất mưa 0%.

<a id="tep-tests-ml-context-test-mjs"></a>
### [tests/ml-context.test.mjs](tests/ml-context.test.mjs)

Kiểm tra cửa sổ dữ liệu đưa vào dự báo và việc loại các giờ tương lai.

Các đoạn code theo thứ tự trong tệp:

- Kiểm tra dữ liệu theo giờ mà giao diện gửi sang các mô hình dự báo.
- Chuỗi giả chỉ dùng để kiểm tra cắt mốc thời gian, không phải dataset của ứng dụng.
- Dữ liệu đầu vào dừng ở 23:00, còn dự báo đối chiếu của API có thể ở 00:00 ngày hôm sau.
- Giữ null ở trường áp suất để mã phía mô hình tự xử lý dữ liệu thiếu.
- Yêu cầu dữ liệu cho Random Forest là yêu cầu riêng, gửi lại sớm thì dùng cache.
- Holt–Winters chỉ cần nhiệt độ. Mảng gửi đi kết thúc đúng giờ dùng làm mốc dự báo.
