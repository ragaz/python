# CLAUDE.md - AI Assistant Guide

## Repository Overview

This is a **Streamlit-based educational application** that provides a comprehensive interactive guide to Yahoo Finance data using the `yfinance` library. The application is written in **Italian** and demonstrates all available financial data fields that can be accessed through Yahoo Finance's API.

**Primary Purpose**: Educational resource for financial analysts, developers, and traders to understand and utilize Yahoo Finance data.

**Tech Stack**:
- **Python 3.11**
- **Streamlit** - Web application framework
- **yfinance** - Yahoo Finance data fetcher
- **Pandas** - Data manipulation
- **NumPy** - Numerical operations
- **Plotly** - Data visualization (dependency)

---

## Repository Structure

```
/home/user/python/
├── .devcontainer/
│   └── devcontainer.json     # VS Code dev container configuration
├── .git/                      # Git repository metadata
├── guida.py                   # Main application file (49KB)
├── requirements.txt           # Python dependencies
└── CLAUDE.md                  # This file
```

### Key Files

#### `guida.py` (Main Application)
- **Size**: ~1,457 lines
- **Purpose**: Single-file Streamlit application
- **Language**: Italian (comments, UI, documentation)
- **Structure**: Modular functions for different sections
- **Entry Point**: `main()` function at line 10

#### `requirements.txt`
Dependencies with minimum versions:
- `streamlit>=1.28.0`
- `yfinance>=0.2.18`
- `pandas>=2.0.0`
- `numpy>=1.24.0`
- `plotly>=5.15.0`
- `datetime` (standard library)

#### `.devcontainer/devcontainer.json`
- **Image**: `mcr.microsoft.com/devcontainers/python:1-3.11-bullseye`
- **Auto-install**: Automatically installs requirements on container creation
- **Auto-start**: Launches Streamlit server on port 8501
- **Extensions**: Python, Pylance

---

## Application Architecture

### Navigation Structure

The application uses a **sidebar navigation** system with 12 main sections:

1. **📊 Informazioni Base** - Basic stock information
2. **💰 Ratios Finanziari** - Financial ratios (P/E, ROE, etc.)
3. **📈 Dati di Trading** - Trading data (volume, market cap, etc.)
4. **🏢 Informazioni Aziendali** - Company information
5. **📋 Dati Storici** - Historical data capabilities
6. **🎯 Opzioni** - Options data (calls/puts)
7. **💼 Bilanci** - Financial statements (income, balance sheet)
8. **📊 Flussi di Cassa** - Cash flow statements
9. **📈 Crescita e Dividendi** - Growth metrics and dividend data
10. **🔍 Analisi Tecnica** - Technical analysis indicators
11. **🌍 Dati ESG** - ESG (Environmental, Social, Governance) scores
12. **💡 Come Utilizzare** - Usage guide with code examples

### Function Organization

Each section has a dedicated function:

```python
show_basic_info()           # Lines 74-153
show_financial_ratios()     # Lines 155-297
show_trading_data()         # Lines 299-403
show_company_info()         # Lines 405-521
show_historical_data()      # Lines 523-633
show_options_data()         # Lines 635-757
show_financial_statements() # Lines 759-858
show_cash_flow()            # Lines 860-951
show_growth_dividends()     # Lines 953-1052
show_technical_analysis()   # Lines 1054-1149
show_esg_data()             # Lines 1151-1217
show_usage_guide()          # Lines 1219-1409
show_example_data(symbol)   # Lines 1411-1453 (Interactive test)
```

---

## Development Workflows

### Local Development

#### Option 1: Dev Container (Recommended)
```bash
# Open in VS Code with Dev Containers extension
# Container will automatically:
# 1. Install all requirements
# 2. Launch Streamlit on port 8501
# 3. Open preview automatically
```

#### Option 2: Manual Setup
```bash
# Install dependencies
pip install -r requirements.txt

# Run the application
streamlit run guida.py

# Application will be available at http://localhost:8501
```

#### Option 3: Custom Configuration
```bash
# Run with custom settings
streamlit run guida.py \
  --server.port 8080 \
  --server.enableCORS false \
  --server.enableXsrfProtection false
```

### Testing the Application

The app includes a **built-in test feature** in the sidebar:
- Input field for stock ticker symbols
- "🔍 Mostra Dati Esempio" button
- Live data retrieval from Yahoo Finance
- Data availability checker

**Test with common symbols**:
- `AAPL` - Apple Inc.
- `MSFT` - Microsoft
- `GOOGL` - Google/Alphabet
- `TSLA` - Tesla
- `^GSPC` - S&P 500 Index

---

## Code Conventions

### Language and Localization

- **Primary Language**: Italian
- **Variable Names**: English (following Python conventions)
- **Comments**: Italian
- **UI Text**: Italian
- **Code Examples**: English with Italian comments

**Important**: When modifying this codebase, maintain Italian for user-facing text and documentation, but use English for code elements.

### Code Style

1. **Function Naming**: Snake_case with descriptive names
   ```python
   show_basic_info()
   show_financial_ratios()
   ```

2. **Data Structures**: Pandas DataFrames for tabular display
   ```python
   data_fields = [{"campo": "...", "descrizione": "...", ...}]
   df = pd.DataFrame(data_fields)
   st.dataframe(df, use_container_width=True)
   ```

3. **Streamlit Components**:
   - `st.header()` for section titles
   - `st.subheader()` for subsections
   - `st.dataframe()` for tables (always with `use_container_width=True`)
   - `st.code()` for code examples
   - `st.info()` / `st.warning()` for notes

4. **Error Handling**: Try-except blocks with user-friendly messages
   ```python
   try:
       # yfinance operations
   except Exception as e:
       st.error(f"❌ Errore: {e}")
   ```

### Data Field Structure

Each section presents data in a consistent format:
```python
[
    {
        "campo": "fieldName",           # Yahoo Finance API field
        "descrizione": "Description",   # User-friendly description
        "esempio": "Example value",     # Example data
        "tipo": "data type"            # Data type (str, float, etc.)
    }
]
```

---

## Git Workflow

### Current Branch
- **Active**: `claude/claude-md-mi1hovyum10xd4mv-014JUrzmKhUSH35b969oWQSu`
- **Main Branch**: Not specified (appears to be a personal/demo repo)

### Commit History Pattern
Recent commits show a simple workflow:
```
501975f Add files via upload
8a9fef5 Delete requirements_txt.txt
f30b5dd Add files via upload
7b5a0ad Added Dev Container Folder
ecb417e Add files via upload
```

### Recommended Git Practices for AI Assistants

1. **Commit Messages**: Use clear, descriptive messages in English
   ```bash
   git commit -m "Add new financial ratio section"
   git commit -m "Fix dividend data display bug"
   git commit -m "Update dependencies to latest versions"
   ```

2. **Before Committing**: Always test the Streamlit app
   ```bash
   streamlit run guida.py
   # Verify all sections load correctly
   # Test with multiple ticker symbols
   ```

3. **Dependency Changes**: Update requirements.txt if adding new packages
   ```bash
   pip freeze | grep package_name >> requirements.txt
   ```

---

## Key Technical Considerations

### Yahoo Finance API Limitations

⚠️ **Important constraints** (documented in `show_usage_guide()`):

1. **Rate Limiting**: Avoid excessive simultaneous requests
2. **Data Delay**: 15-20 minute delay for free tier
3. **Data Availability**: Not all fields available for all stocks
4. **Accuracy**: Always verify critical data with official sources
5. **Delisted Stocks**: Limited data for removed securities

### Error Handling Patterns

The codebase demonstrates proper error handling:

```python
def safe_get_info(ticker_symbol, field):
    try:
        ticker = yf.Ticker(ticker_symbol)
        info = ticker.info
        return info.get(field, None)
    except Exception as e:
        print(f"Errore per {ticker_symbol}: {e}")
        return None
```

**Best Practices**:
- Always use `.get(field, default)` for dictionary access
- Implement try-except for yfinance operations
- Provide user feedback for missing data
- Check for None/empty values before display

### Data Validation

Example from `show_example_data()`:
```python
if not info or info.get('longName') == 'N/A':
    st.error(f"❌ Simbolo '{symbol}' non trovato")
    return
```

---

## Common Modification Patterns

### Adding a New Section

1. **Create the function**:
   ```python
   def show_new_section():
       st.header("🆕 New Section Title")
       # Section content
   ```

2. **Add to navigation list** (around line 23):
   ```python
   sections = [
       # ... existing sections ...
       "🆕 New Section"
   ]
   ```

3. **Add routing logic** (around line 70):
   ```python
   elif selected_section == "🆕 New Section":
       show_new_section()
   ```

### Adding New Data Fields

Follow the existing pattern:
```python
new_fields = [
    {
        "campo": "apiFieldName",
        "descrizione": "Italian description",
        "esempio": "Example value",
        "tipo": "float"
    }
]
df = pd.DataFrame(new_fields)
st.dataframe(df, use_container_width=True)
```

### Adding Interactive Examples

Use the `show_example_data()` pattern:
```python
ticker = yf.Ticker(symbol)
info = ticker.info

# Always check for data availability
if info.get('fieldName'):
    st.write(f"Field: {info['fieldName']}")
else:
    st.write("Data not available")
```

---

## Troubleshooting

### Common Issues

1. **Module Not Found**
   ```bash
   pip install -r requirements.txt
   # Or for specific module:
   pip install streamlit yfinance pandas numpy plotly
   ```

2. **Port Already in Use**
   ```bash
   # Use different port
   streamlit run guida.py --server.port 8502
   ```

3. **yfinance Data Not Loading**
   - Check internet connection
   - Verify ticker symbol is correct
   - Check Yahoo Finance rate limits
   - Try different ticker symbol

4. **Streamlit Cache Issues**
   ```bash
   # Clear Streamlit cache
   streamlit cache clear
   ```

### Development Container Issues

If dev container fails to start:
1. Check Docker is running
2. Rebuild container: `CMD/Ctrl + Shift + P` → "Rebuild Container"
3. Check `.devcontainer/devcontainer.json` syntax
4. Verify Python image is accessible

---

## Performance Considerations

### Data Loading

- **yfinance calls are slow**: Each `ticker.info` call takes 1-3 seconds
- **Cache recommendations**: Not currently implemented, but could add:
  ```python
  @st.cache_data(ttl=3600)  # Cache for 1 hour
  def get_ticker_info(symbol):
      return yf.Ticker(symbol).info
  ```

### UI Responsiveness

- All dataframes use `use_container_width=True` for responsive design
- Sidebar navigation prevents full page reloads
- Consider adding loading spinners for slow operations:
  ```python
  with st.spinner("Caricamento dati..."):
      ticker_data = yf.Ticker(symbol).info
  ```

---

## Security Notes

### Data Privacy
- No user data is stored
- All API calls go directly to Yahoo Finance
- No authentication required
- No database connections

### Input Validation
- Stock symbols are passed directly to yfinance
- No SQL injection risk (no database)
- XSS protection handled by Streamlit framework
- CORS disabled in dev container (development only)

⚠️ **Production Deployment**: Re-enable CORS and XSRF protection:
```bash
streamlit run guida.py \
  --server.enableCORS true \
  --server.enableXsrfProtection true
```

---

## Future Enhancement Ideas

### Potential Improvements

1. **Caching System**: Add Streamlit caching for faster repeated queries
2. **Data Export**: CSV/Excel download functionality
3. **Comparison Tool**: Side-by-side stock comparison
4. **Charts**: Interactive price charts using Plotly
5. **Watchlist**: Save favorite symbols
6. **English Version**: Internationalization support
7. **Real-time Updates**: Auto-refresh capabilities
8. **Technical Indicators**: Calculate RSI, MACD, etc. live
9. **Screening Tool**: Filter stocks by criteria
10. **News Integration**: Add related news feeds

### Technical Debt

- No unit tests currently
- No CI/CD pipeline
- Single file becoming large (1,457 lines)
- Could benefit from modularization
- No logging implementation
- Limited error handling in some sections

---

## Quick Reference

### File Paths
- Main app: `/home/user/python/guida.py`
- Dependencies: `/home/user/python/requirements.txt`
- Dev container: `/home/user/python/.devcontainer/devcontainer.json`

### Commands
```bash
# Run app
streamlit run guida.py

# Run with custom port
streamlit run guida.py --server.port 8080

# Install dependencies
pip install -r requirements.txt

# Clear cache
streamlit cache clear

# Git operations
git status
git add .
git commit -m "message"
git push -u origin <branch-name>
```

### Important Line Numbers
- `main()`: Line 10
- Navigation sections: Lines 23-36
- Section routing: Lines 49-72
- Example data function: Lines 1411-1453

### External Resources
- [Streamlit Documentation](https://docs.streamlit.io)
- [yfinance Documentation](https://github.com/ranaroussi/yfinance)
- [Yahoo Finance](https://finance.yahoo.com)
- [Python Dev Container](https://github.com/microsoft/vscode-dev-containers/tree/main/containers/python-3)

---

## Working with this Codebase as an AI Assistant

### Do's ✅

1. **Maintain Italian** for all user-facing text and documentation
2. **Test thoroughly** with multiple ticker symbols before committing
3. **Follow existing patterns** for new sections and features
4. **Use consistent emoji** in section titles (matches existing style)
5. **Keep single-file structure** unless major refactoring is needed
6. **Update requirements.txt** if adding dependencies
7. **Provide code examples** in Italian comments for new features
8. **Check data availability** before displaying (use `.get()` method)

### Don'ts ❌

1. **Don't change UI language** to English without explicit request
2. **Don't introduce complex dependencies** without justification
3. **Don't break the single-file structure** unnecessarily
4. **Don't remove emoji** from existing sections
5. **Don't hardcode API keys** or sensitive data
6. **Don't bypass error handling** in yfinance calls
7. **Don't modify devcontainer** settings without testing

### When Modifying Code

Always consider:
- Is this change consistent with the educational purpose?
- Will this work in the dev container environment?
- Is error handling adequate for Yahoo Finance API variability?
- Are Italian descriptions clear and accurate?
- Does this maintain the app's simplicity?

---

## Version Information

- **Python Version**: 3.11 (Bullseye)
- **Streamlit**: >=1.28.0
- **yfinance**: >=0.2.18
- **Last Major Update**: See git log
- **Documentation Version**: 1.0 (Initial CLAUDE.md)

---

**Document Maintained By**: AI Assistants working with this repository
**Last Updated**: 2025-11-16
**Status**: Active Development
