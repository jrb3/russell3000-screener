# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This repository contains a Python-based financial screening tool that implements the "Rule of 40" metric for Russell 3000 companies. The Rule of 40 combines revenue growth and profitability to identify high-performing growth companies using the formula defined by Alex Karp (Palantir):

**Rule of 40 = YoY Revenue Growth + Adjusted Operating Margin**

The screener pulls data from the Financial Modeling Prep (FMP) API and generates CSV and Excel reports of companies that meet the Rule of 40 threshold (default ≥ 40).

## Architecture

**Project Structure**:
- **src/r40_russell3000_screener.py**: Main application with CLI interface
- **src/__init__.py**: Package initialization
- **docs/**: Documentation directory
- **tests/**: Test suite directory
- **.env.example**: Template for API key configuration

**Key Components**:
- Universe fetching from iShares Russell 3000 ETF (IWV) holdings
- Concurrent API calls with threading for performance
- TTM (trailing twelve-month) financial calculations
- Multiple output formats (CSV and formatted Excel)
- Automatic filtering for companies meeting threshold

**Data Flow**:
1. Fetch Russell 3000 constituent tickers from IWV ETF holdings
2. Concurrent API calls to FMP for financial data (income statements, growth metrics)
3. Calculate TTM metrics: revenue growth YoY, adjusted operating margin
4. Compute Rule of 40 score
5. Generate outputs: full results CSV/XLSX, filtered CSV (score ≥ threshold)

## Key Calculations

**Revenue Growth YoY**:
```python
revenue_growth_yoy = (revenue_TTM / revenue_TTM_prior) - 1
```

**Adjusted Operating Margin** (approximation):
```python
adjusted_op_margin = (operating_income_TTM + SBC_TTM) / revenue_TTM * 100
# Falls back to GAAP if SBC unavailable:
operating_margin = operating_income_TTM / revenue_TTM * 100
```

**Rule of 40 Score**:
```python
rule_of_40 = revenue_growth_yoy + adjusted_op_margin
```

## Development

**Python Version**: Requires Python 3.8 or higher

**Virtual Environment Setup**:
```bash
python -m venv .venv
source .venv/bin/activate  # On Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

**API Key Setup**:
1. Get free API key from [Financial Modeling Prep](https://site.financialmodelingprep.com/developer/docs)
2. Copy `.env.example` to `.env`
3. Add your API key: `FMP_API_KEY=your-key-here`

**Running the Screener**:
```bash
# Basic usage
python src/r40_russell3000_screener.py

# With options
python src/r40_russell3000_screener.py \
    --period quarterly \
    --min-score 40 \
    --threads 8 \
    --api-key YOUR_API_KEY
```

**Command Line Arguments**:
- `--period`: Data period (`annual` or `quarterly`, default: `quarterly`)
- `--universe`: Data source (`iwv` for ETF holdings or custom CSV path)
- `--min-score`: Minimum Rule of 40 score for filtered output (default: `40`)
- `--threads`: Number of concurrent API requests (default: `4`)
- `--api-key`: FMP API key (can also use `FMP_API_KEY` env var)

## Output Files

The screener generates three files:
1. **r3000_rule_of_40.csv** - Complete results for all companies
2. **r3000_rule_of_40.xlsx** - Formatted Excel with color-coding and sorting
3. **r3000_rule_of_40_ge40.csv** - Filtered results (score ≥ threshold)

## Common Development Tasks

**Add new financial metric**:
1. Identify FMP API endpoint in API docs
2. Update data fetching logic in `get_json()` or add new function
3. Modify calculation logic in main processing loop
4. Update output columns in CSV/Excel generation
5. Document the new metric in README.md

**Modify Rule of 40 calculation**:
1. Locate calculation logic in `r40_russell3000_screener.py` (around line 150+)
2. Update the formula while preserving TTM period handling
3. Test with known ticker symbols to verify accuracy
4. Update documentation in docstring and README.md

**Change data source universe**:
1. Add new universe fetching function (similar to `fetch_iwv_universe()`)
2. Ensure output DataFrame has `Ticker` and `Name` columns
3. Add command-line argument option for new universe
4. Test with small sample before full run

**Optimize API performance**:
1. Adjust `--threads` parameter (be careful with API rate limits)
2. Implement caching for repeated API calls
3. Add retry logic with exponential backoff in `get_json()`
4. Consider batching requests if FMP API supports it

**Debug calculation issues**:
1. Add print statements to track intermediate values
2. Test with single known ticker: `--universe custom.csv` with 1 row
3. Verify TTM period alignment (check API response dates)
4. Compare against company's official earnings report

## Data Sources

**Financial Modeling Prep (FMP) API**:
- Free tier: 250 API calls/day
- Endpoints used:
  - `/api/v3/income-statement/{ticker}` - Income statement data
  - `/api/v3/financial-growth/{ticker}` - Growth metrics
- Documentation: https://site.financialmodelingprep.com/developer/docs

**iShares Russell 3000 ETF (IWV)**:
- Holdings CSV URL (may change): https://www.ishares.com/us/products/239714/ishares-russell-3000-etf/
- Provides ~3000 ticker symbols as Russell 3000 proxy
- Reconstituted annually (typically June)

## Performance Notes

- **Single-threaded**: ~15-20 minutes for full Russell 3000
- **Multi-threaded (8 threads)**: ~5-7 minutes
- **API rate limits**: FMP free tier may throttle requests
- **Retry logic**: Built-in with exponential backoff

## Important Caveats

**Adjusted Operating Margin Approximation**:
This script only adds back stock-based compensation (SBC). It does NOT include:
- Employer payroll tax on SBC
- Company-specific non-GAAP adjustments
- One-time charges or restructuring costs
- Other company-reported non-GAAP items

For precise non-GAAP metrics, refer to individual company earnings reports.

**Data Limitations**:
- SBC data may be incomplete for some companies
- Smaller cap stocks may have limited data coverage
- Historical lookback depends on FMP API availability
- TTM periods may not align perfectly across all companies

## Testing

**Run tests** (when implemented):
```bash
pytest tests/
```

**Manual verification**:
1. Run screener with single well-known ticker (e.g., AAPL, MSFT)
2. Compare output against company's latest 10-Q/10-K
3. Verify TTM calculations match reported values
4. Check that Rule of 40 score makes sense

## Dependencies

Key Python packages (see `requirements.txt` for full list):
- **requests**: HTTP API calls
- **pandas**: Data manipulation and DataFrame operations
- **openpyxl**: Excel file generation
- **xlsxwriter**: Excel formatting
- **concurrent.futures**: Threading for parallel API calls

## Contributing

When contributing to this project:
1. Follow PEP 8 style guidelines
2. Add docstrings to new functions
3. Update README.md if adding features or changing behavior
4. Test with small sample before full Russell 3000 run
5. Verify API key is not committed to repository

## Security Notes

- **Never commit API keys**: Always use `.env` file (in `.gitignore`)
- **Rate limiting**: Respect FMP API rate limits to avoid being blocked
- **Data validation**: Verify API response structure before processing
- **Error handling**: Handle missing/malformed data gracefully

## Troubleshooting

**"API key required" error**:
- Ensure `.env` file exists with `FMP_API_KEY=your-key`
- Or pass `--api-key YOUR_KEY` on command line

**"Rate limit exceeded" error**:
- Reduce `--threads` parameter (try 1-2 threads)
- Wait and retry (free tier resets daily)
- Consider upgrading FMP API plan

**Missing SBC data**:
- Script falls back to GAAP operating margin
- SBC coverage varies by company and data provider
- Check FMP API response for availability

**Empty output files**:
- Verify API key is valid and has remaining calls
- Check internet connectivity
- Try with single ticker to isolate issue
- Review console output for error messages

## File Locations

- Main script: `src/r40_russell3000_screener.py`
- Output files: Generated in current working directory
- Configuration: `.env` file (must be created from `.env.example`)
- Documentation: `README.md`, `docs/`
- Tests: `tests/` directory

## References

- **Rule of 40 Origin**: Brad Feld (SaaS industry metric)
- **Alex Karp Definition**: YoY Revenue Growth + Adjusted Operating Margin
- **Palantir 10-K**: Example of adjusted operating margin disclosure
- **FMP API Docs**: https://site.financialmodelingprep.com/developer/docs
- **iShares IWV**: https://www.ishares.com/us/products/239714/

---

**Note for Claude Code**: This is a financial analysis tool for educational and research purposes only. It does not constitute investment advice. Always verify calculations against official company filings and consult licensed financial professionals for investment decisions.
