# Economic Calendar Data Fetcher

A Python tool for fetching economic calendar data from Investing.com with Chinese language support and HTML parsing capabilities.

## Features

- 🌐 Fetch real-time economic event data
- 🇨🇳 Complete Chinese interface and data display
- 📊 Structured data parsing and formatted output
- ⭐ Visual importance level indicators
- 🏛️ Support for multiple countries (US, EU, Japan, Australia, etc.)
- 📈 Compare actual, forecast, and previous values

## Installation

### Using uv (Recommended)

```bash
# Initialize project
uv init

# Install dependencies
uv add beautifulsoup4 requests

# Run the script
uv run python request.py
```

### Using pip

```bash
# Install dependencies
pip install beautifulsoup4 requests

# Run the script
python request.py
```

## Usage

Execute the main script directly:

```bash
uv run python request.py
```

## Sample Output

```
經濟日曆數據獲取工具
==============================
正在獲取經濟日曆數據...
成功獲取數據！

解析經濟事件數據:
================================================================================
找到 77 個經濟事件:

 1. 生產者物價指數(PPI) (同比)  (7月)
    時間: 00:00
    國家: 俄羅斯
    重要性: ☆☆☆ (0/3)
    實際值: -0.3%
    預測值: 
    前值: 0.1%
------------------------------------------------------------
 2. FOMC會議紀要
    時間: 02:00
    國家: 美國
    重要性: ★★☆ (2/3)
    實際值: 
    預測值: 
    前值: 
------------------------------------------------------------

日期信息:
  2025年8月21日  星期四
```

## Data Source

- **Source**: Investing.com Economic Calendar
- **Update Frequency**: Real-time
- **Coverage**: Major global economies
- **Data Types**: PMI indices, CPI data, employment reports, central bank meetings, etc.

## Supported Economic Indicators

### 🇺🇸 United States
- FOMC Meeting Minutes
- Initial Jobless Claims
- Philadelphia Fed Manufacturing Index
- Existing Home Sales
- Leading Index

### 🇪🇺 European Union
- Manufacturing/Services PMI
- Consumer Confidence Index
- Construction Output

### 🇯🇵 Japan
- Manufacturing/Services PMI
- Foreign Investment Holdings Data

### 🇦🇺 Australia
- Manufacturing/Services PMI
- Consumer Inflation Expectations
- Reserve Assets Total

### 🇬🇧 United Kingdom
- Public Sector Net Borrowing
- Manufacturing/Services PMI
- CBI Industrial Trends Order Index

## Project Structure

```
finance_calender/
├── README.md           # Project documentation
├── request.py          # Main script
├── request.sh          # Original curl script
├── pyproject.toml      # uv project configuration
└── .venv/             # Virtual environment (created by uv)
```

## Technical Details

### Dependencies
- `requests`: HTTP request handling
- `beautifulsoup4`: HTML parsing
- `json`: JSON data processing
- `re`: Regular expression matching

### Data Processing Flow
1. Send HTTP request to Investing.com API
2. Parse JSON response to extract HTML content
3. Use BeautifulSoup to parse HTML tables
4. Extract event details (time, country, importance, etc.)
5. Format and output results in Chinese

### Importance Level Legend
- ★★★ (3/3): High importance events
- ★★☆ (2/3): Medium importance events  
- ★☆☆ (1/3): Low importance events
- ☆☆☆ (0/3): General events

## Disclaimer

- This tool is for educational and research purposes only
- Please comply with Investing.com's terms of service
- Data is for reference only; please evaluate investment decisions carefully
- Recommend appropriate request frequency control to avoid server overload

## License

MIT License

## Contributing

Issues and Pull Requests are welcome to improve this project!

## Changelog

### v1.0.0 (2025-08-21)
- ✨ Initial release
- 🌐 Chinese language interface support
- 📊 Complete economic event data parsing
- ⭐ Visual importance level indicators