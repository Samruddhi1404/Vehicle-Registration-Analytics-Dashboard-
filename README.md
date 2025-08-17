# Vehicle Registration Analytics Dashboard

Investor-focused Streamlit dashboard to analyze vehicle registrations: growth (YoY/QoQ), market share, trends, top performers, and CSV export.

## 📁 GitHub Repository
- **Repository**: [Vehicle Registration Analytics Dashboard](https://github.com/yourusername/vehicle-registration-dashboard)
- **Code Files**: All source code is available in the `src/` directory
- **Data**: Sample data provided in `data/vehicle_registrations_raw.csv`

## Project Structure

```
steamlit/
├── src/
│   ├── dashboard/
│   │   └── dashboard.py        # Main Streamlit app (UI, charts, styling)
│   ├── data_processing/
│   │   ├── data_processor.py   # Load/filter data, growth & market share
│   │   └── data_fetcher.py     # (Optional) data fetching helpers
│   └── utils/
│       └── data_generator.py   # Sample data generator (dev)
├── data/
│   └── vehicle_registrations_raw.csv
├── scripts/
│   └── run_dashboard.py        # Installer + runner (Windows-friendly)
├── docs/
│   └── PROJECT_SUMMARY.md      # Detailed feature summary
├── README.md
└── requirements.txt
```

## Quick Start (Windows PowerShell)

Prerequisites: Python 3.10+ and pip

1) Install dependencies
```pwsh
pip install -r requirements.txt
```

2) Run the app
```pwsh
python -m streamlit run src/dashboard/dashboard.py
```

Alternative (installs deps then launches):
```pwsh
python .\scripts\run_dashboard.py
```

Open: http://localhost:8501

## Features

- Clean, responsive UI with investor-style metrics
- Filters in sidebar:
   - Date range (auto-bounded by dataset)
   - Manufacturers (multiselect + Select all / Clear all)
   - Vehicle types (multiselect + Select all / Clear all)
   - Years (multiselect + Select all / Clear all)
- KPIs: total registrations, active brands, average monthly volume, YoY
- Charts: monthly trends, seasonal patterns, market share evolution
- Growth analytics: YoY and QoQ calculations and rankings
- Top performers by volume and growth
- Data export: download filtered data and growth outputs as CSV

## Data

- Input CSV: `data/vehicle_registrations_raw.csv`
   - Expected columns (lowercase): `date, year, quarter, month, manufacturer, vehicle_category, registrations`
   - `date` is parsed as datetime; `year`/`quarter` derived if present
- Loading/processing: `src/data_processing/data_processor.py`
   - Cached load for performance
   - Filtering by date range, manufacturer, category, year
   - Growth metrics: YoY and QoQ
   - Market share calculations

## How It Works

- Entry points
   - `main.py` launches `streamlit run src/dashboard/dashboard.py`
   - Or run `python -m streamlit run src/dashboard/dashboard.py`
- UI/Charts in `dashboard.py`
   - Sidebar controls for filters (multiselects)
   - Plotly for interactive charts
   - Extensive CSS for a light theme and readable dropdowns
- Processing in `data_processor.py`
   - `VehicleDataProcessor.load_data()` loads and normalizes columns
   - `filter_data()` applies the selected filters
   - `calculate_yoy_growth()` and `calculate_qoq_growth()` for analytics
   - `get_market_share()` and aggregations for views

## 📋 Setup Instructions

### Prerequisites
- Python 3.10+ and pip
- Windows PowerShell (recommended) or any terminal

### Installation Steps
1. **Clone the repository**
   ```bash
   git clone https://github.com/yourusername/vehicle-registration-dashboard.git
   cd vehicle-registration-dashboard
   ```

2. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

3. **Run the dashboard**
   ```bash
   python main.py
   ```
   Or alternatively:
   ```bash
   streamlit run src/dashboard/dashboard.py
   ```

4. **Access the dashboard**
   - Open your browser and go to: http://localhost:8501
   - The dashboard will automatically load with empty filters (no default selections)

## 📊 Data Assumptions

### Input Data Format
The dashboard expects a CSV file with the following columns:
- `date`: Date in YYYY-MM-DD format (will be parsed as datetime)
- `manufacturer`: Vehicle manufacturer name (string)
- `vehicle_category`: Type of vehicle (string)
- `registrations`: Number of registrations (numeric)

### Optional Columns
- `year`: Year value (if not provided, derived from date)
- `quarter`: Quarter value (if not provided, derived from date)
- `month`: Month value (if not provided, derived from date)

### Data Processing
- Missing registration values are automatically filtered out
- Date parsing handles various formats
- All text columns are case-insensitive for filtering
- Growth calculations require at least 2 years of data for YoY analysis

## 🚀 Feature Roadmap

### Current Features ✅
- Interactive filtering by date range, manufacturers, vehicle types, and years
- Key Performance Indicators (KPIs) dashboard
- Year-over-Year (YoY) and Quarter-over-Quarter (QoQ) growth analysis
- Market share analysis and visualization
- Volume trends and seasonal patterns
- Top performers identification
- Data export functionality (CSV download)
- Responsive design with modern UI

### Planned Enhancements 🔄
- **Advanced Analytics**
  - Predictive modeling for registration trends
  - Seasonal decomposition analysis
  - Market penetration metrics
  - Competitive analysis tools

- **Enhanced Visualizations**
  - Interactive heatmaps for geographic data
  - Sankey diagrams for manufacturer transitions
  - 3D visualizations for multi-dimensional analysis
  - Custom chart themes and branding options

- **Data Integration**
  - Real-time data feeds from external APIs
  - Database connectivity (PostgreSQL, MySQL)
  - Automated data refresh capabilities
  - Data validation and quality checks

- **User Experience**
  - User authentication and role-based access
  - Customizable dashboard layouts
  - Saved filter presets
  - Email report scheduling
  - Mobile-responsive design improvements

- **Performance Optimizations**
  - Caching strategies for large datasets
  - Lazy loading for better performance
  - Database indexing for faster queries
  - API rate limiting and optimization

## Requirements

See `requirements.txt`. Core libraries:

- streamlit, pandas, numpy, plotly
- seaborn, matplotlib, altair (optional visual choices)
- requests, beautifulsoup4, lxml (optional for data fetching)
- statsmodels (for trendline analysis)

Install:
```pwsh
pip install -r requirements.txt
```

## Troubleshooting

- Data file not found
   - Ensure `data/vehicle_registrations_raw.csv` exists and matches the expected columns
- Import/module errors
   - Verify you installed requirements in the project root and are running from the root
- Port already in use
   - Use another port:
      ```pwsh
      python -m streamlit run src/dashboard/dashboard.py --server.port 8502
      ```
- Styles not updating
   - Hard refresh the browser (Ctrl+F5) or stop and relaunch Streamlit

## Development Notes

- Main app: `src/dashboard/dashboard.py`
- Data logic: `src/data_processing/data_processor.py`
- Add new visualizations near relevant sections/tabs in `dashboard.py`
- Keep filter keys unique; prefer multiselects for large lists

## License

Add your license text here.
