# Russell 3000 Rule of 40 Screener

A Python-based stock screening tool that applies the "Rule of 40" metric to Russell 3000 companies. The Rule of 40 combines revenue growth and profitability to identify high-performing growth companies.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

## Overview

This screener implements the Rule of 40 as defined by Alex Karp (Palantir):

**Rule of 40 = YoY Revenue Growth + Adjusted Operating Margin**

Companies scoring ≥ 40 are generally considered high-performing, balancing growth with profitability.

### Key Features

- **Russell 3000 Universe**: Screens all Russell 3000 companies using iShares Russell 3000 ETF (IWV) holdings as proxy
- **Adjusted Operating Margin**: Approximates company-specific adjustments by adding back stock-based compensation (SBC)
- **TTM Calculations**: Uses trailing twelve-month (TTM) data for current metrics
- **Multiple Output Formats**: Generates CSV and formatted Excel files
- **Filtered Results**: Automatically creates a screened list of companies meeting Rule of 40 threshold
- **Concurrent Processing**: Multi-threaded API calls for faster data retrieval

## Installation

### Prerequisites

- Python 3.8 or higher
- pip package manager

### Setup

1. **Clone the repository**
   ```bash
   git clone https://github.com/YOUR_USERNAME/russell3000-screener.git
   cd russell3000-screener
   ```

2. **Create virtual environment** (recommended)
   ```bash
   python -m venv .venv
   source .venv/bin/activate  # On Windows: .venv\Scripts\activate
   ```

3. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

4. **Set up API key**

   Get a free API key from [Financial Modeling Prep](https://site.financialmodelingprep.com/developer/docs)

   ```bash
   cp .env.example .env
   # Edit .env and add your FMP_API_KEY
   ```

## Usage

### Basic Usage

```bash
python src/r40_russell3000_screener.py
```

### Advanced Options

```bash
python src/r40_russell3000_screener.py \
    --period quarterly \
    --universe iwv \
    --min-score 40 \
    --threads 4 \
    --api-key YOUR_API_KEY
```

### Command Line Arguments

- `--period` : Data period (`annual` or `quarterly`, default: `quarterly`)
- `--universe` : Data source for Russell 3000 tickers
  - `iwv` : iShares Russell 3000 ETF holdings (default)
  - Custom CSV file path with `Ticker,Name` columns
- `--min-score` : Minimum Rule of 40 score for screened output (default: `40`)
- `--threads` : Number of concurrent API requests (default: `4`)
- `--api-key` : FMP API key (can also use `FMP_API_KEY` environment variable)
- `--help` : Show all options

### Example Workflow

```bash
# Activate virtual environment
source .venv/bin/activate

# Set API key (or use .env file)
export FMP_API_KEY="your-api-key-here"

# Run screener with custom parameters
python src/r40_russell3000_screener.py --min-score 50 --threads 8

# Review results
ls *.csv *.xlsx
```

## Output Files

The screener generates three output files:

### 1. r3000_rule_of_40.csv
Complete results for all screened companies with columns:
- `Ticker`: Stock symbol
- `Company`: Company name
- `Revenue_Growth_YoY_%`: Year-over-year revenue growth percentage
- `Adj_Op_Margin_%`: Adjusted operating margin percentage
- `Rule_of_40`: Combined score
- `Revenue_TTM`: Trailing twelve-month revenue
- `Operating_Income_TTM`: Operating income
- `SBC_TTM`: Stock-based compensation (if available)

### 2. r3000_rule_of_40.xlsx
Formatted Excel spreadsheet with:
- Color-coded columns
- Number formatting for percentages and currency
- Sorted by Rule of 40 score (descending)

### 3. r3000_rule_of_40_ge40.csv
Filtered list containing only companies with Rule of 40 ≥ threshold (default 40)

## How It Works

### Revenue Growth Calculation

```
revenue_growth_yoy = (revenue_TTM / revenue_TTM_prior) - 1
```

### Adjusted Operating Margin

The script approximates adjusted operating margin by adding back stock-based compensation:

```
adjusted_op_margin = (operating_income_TTM + SBC_TTM) / revenue_TTM * 100
```

If SBC data is unavailable, falls back to GAAP operating margin:

```
operating_margin = operating_income_TTM / revenue_TTM * 100
```

### Rule of 40 Score

```
rule_of_40 = revenue_growth_yoy + adjusted_op_margin
```

## Data Source

This screener uses the [Financial Modeling Prep (FMP)](https://site.financialmodelingprep.com/) API for fundamental data:

- **Free Tier**: 250 API calls/day
- **Paid Tiers**: Higher rate limits available
- **Data Coverage**: Income statements, balance sheets, cash flow statements

### API Endpoints Used

- `/api/v3/symbol/available-indexes` - Get Russell 3000 constituents
- `/api/v3/income-statement/{ticker}` - Income statement data
- `/api/v3/financial-growth/{ticker}` - Growth metrics

## Performance

- **Single-threaded**: ~15-20 minutes for full Russell 3000 (3000 tickers)
- **Multi-threaded (8 threads)**: ~5-7 minutes
- **API Rate Limits**: Respects FMP rate limits with retry logic

## Important Notes

### Adjusted Operating Margin Approximation

The "adjusted" operating margin in this script is a simplified approximation:

- **Adds back**: Stock-based compensation (SBC)
- **Does NOT include**:
  - Employer payroll tax on SBC
  - Company-specific non-GAAP adjustments
  - One-time charges or restructuring costs
  - Other company-reported adjustments

For precise non-GAAP metrics, refer to individual company earnings reports.

### Data Freshness

- Data is pulled from FMP API which updates regularly
- Russell 3000 reconstitution typically occurs annually in June
- Use `--period quarterly` for most current data

### Known Limitations

- SBC data may be incomplete for some companies
- Smaller cap stocks may have limited data availability
- Historical data lookback depends on FMP API coverage

## Contributing

Contributions are welcome! Please:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Acknowledgments

- **Rule of 40 Concept**: Originated in the SaaS industry, popularized by Brad Feld
- **Alex Karp (Palantir)**: Definition using adjusted operating margin
- **Financial Modeling Prep**: API data provider
- **iShares/BlackRock**: Russell 3000 ETF (IWV) constituent data

## Disclaimer

This tool is for educational and research purposes only. It does not constitute financial advice. Always conduct thorough due diligence and consult with licensed financial professionals before making investment decisions.

The Rule of 40 is one metric among many and should not be the sole basis for investment decisions. Past performance does not guarantee future results.

## Support

For issues, questions, or suggestions:

- Open an issue on GitHub
- Refer to the [documentation](docs/)
- Check [Financial Modeling Prep API docs](https://site.financialmodelingprep.com/developer/docs)

---

**Built with Python** | **Data by Financial Modeling Prep** | **Inspired by Palantir's Rule of 40 framework**
