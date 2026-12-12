# CVaR Model — Risk Measurement in Quantitative Finance

### Project overview
This project is part of a three-member graduation thesis on quantitative portfolio risk measurement. It studies portfolio construction and compares Value at Risk (VaR) and Conditional Value at Risk (CVaR) estimation methods using a portfolio of ten large-cap S&P 500 stocks.

### My contribution: CVaR analysis
I focused primarily on the CVaR component. The analysis compares four estimation methods:

- Historical Simulation
- Variance–Covariance (Normal)
- Parametric Student-t
- Correlated Monte Carlo Simulation

The methods are evaluated at the 95% and 99% confidence levels using a rolling out-of-sample backtesting framework. The CVaR evaluation includes coverage and Expected Shortfall backtests, scoring-based comparisons, and model comparison procedures.

### Data and setup
- Assets: NVDA, AAPL, MSFT, GOOGL, AMZN, META, AVGO, TSLA, ORCL, and BRK-B
- Portfolio: Equal-weighted
- Market proxy: SPY
- Risk-free rate: 13-week U.S. Treasury bill
- Sample period: 2014–2026
- Training period: 2014–2021
- Out-of-sample period: 2022–2026
- Rolling window: 500 trading days

### Repository contents
- `Code_Final.Rmd` — R Markdown source code
- `Code_Final.html` — rendered analysis output
- `DATN-bản-check-mới-nhất.pdf` — thesis report

### Team contributions
The graduation thesis was completed by three students. The work covers portfolio optimization and CAPM, VaR estimation, and CVaR estimation. This repository mainly documents the CVaR analysis.

---
### Tổng quan dự án
Đây là một phần trong đồ án tốt nghiệp của nhóm ba sinh viên về đo lường rủi ro danh mục trong tài chính định lượng. Đồ án nghiên cứu xây dựng danh mục và so sánh các phương pháp ước lượng Value at Risk (VaR) và Conditional Value at Risk (CVaR) trên danh mục gồm mười cổ phiếu vốn hóa lớn thuộc S&P 500.

### Phần tôi phụ trách: phân tích CVaR
Tập trung chủ yếu vào phần CVaR. Nghiên cứu so sánh bốn phương pháp ước lượng:

- Mô phỏng lịch sử (Historical Simulation)
- Phương sai–hiệp phương sai với giả định phân phối Chuẩn (Variance–Covariance)
- Mô hình Student-t tham số (Parametric Student-t)
- Mô phỏng Monte Carlo có xét tương quan (Correlated Monte Carlo Simulation)

Các phương pháp được đánh giá ở mức tin cậy 95% và 99% bằng khuôn khổ backtesting cuốn chiếu ngoài mẫu. Phần đánh giá CVaR sử dụng các kiểm định về mức độ bao phủ và Expected Shortfall, các thước đo dựa trên hàm mất mát, cùng một số thủ tục so sánh mô hình.

### Dữ liệu và thiết lập
- Tài sản: NVDA, AAPL, MSFT, GOOGL, AMZN, META, AVGO, TSLA, ORCL và BRK-B
- Danh mục: Tỷ trọng bằng nhau
- Đại diện thị trường: SPY
- Lãi suất phi rủi ro: Tín phiếu Kho bạc Hoa Kỳ kỳ hạn 13 tuần
- Giai đoạn dữ liệu: 2014–2026
- Giai đoạn huấn luyện: 2014–2021
- Giai đoạn kiểm tra ngoài mẫu: 2022–2026
- Cửa sổ cuốn chiếu: 500 phiên giao dịch

### Các tệp trong repository
- `Code_Final.Rmd` — mã nguồn R Markdown
- `Code_Final.html` — kết quả phân tích đã xuất
- `DATN-bản-check-mới-nhất.pdf` — báo cáo đồ án

### Phân công trong nhóm
Đồ án do ba sinh viên thực hiện, gồm các nội dung xây dựng danh mục tối ưu và CAPM, ước lượng VaR, và ước lượng CVaR. Repository này tập trung chủ yếu vào phần phân tích CVaR.
