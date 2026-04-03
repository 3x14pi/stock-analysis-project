# Stock Analysis Project

This project analyzes the historical market performance and reported revenue trends of two well-known stocks: **Tesla (TSLA)** and **GameStop (GME)**.

The work is implemented in a single Jupyter notebook, [`AnalyzingFinalAssistment.ipynb`](./AnalyzingFinalAssistment.ipynb), and combines financial time series retrieval, web scraping, data cleaning, and visualization.

## Project Goal

The objective is to compare stock price evolution with company revenue over time in order to better understand how market behavior relates to business fundamentals.

The notebook focuses on:

- retrieving historical stock data with `yfinance`
- extracting revenue tables from HTML pages using `requests` and `pandas.read_html`
- cleaning and standardizing the revenue data
- visualizing stock price and revenue together for each company
- comparing the behavior of **Tesla** and **GameStop** through the same analysis pipeline

## Technologies Used

- Python
- Jupyter Notebook
- `yfinance`
- `pandas`
- `requests`
- `matplotlib`
- `BeautifulSoup` (imported in the notebook environment)

## Notebook Workflow

### 1. Library import and plotting function

The notebook starts by importing the required libraries and defining the core plotting function:

```python
make_graph(stock_data, revenue_data, stock)
```

This function:

- filters stock prices up to `2021-06-14`
- filters revenue data up to `2021-04-30`
- creates a two-row figure
- plots historical share price in the first chart
- plots historical revenue in the second chart
- labels both axes and titles the figure with the company name

This is the main visualization function used throughout the project.

### 2. Tesla analysis

The first company analyzed is **Tesla (TSLA)**.

The notebook:

- creates a `Ticker` object with `yf.Ticker("TSLA")`
- downloads the full historical price series with `.history(period="max")`
- resets the dataframe index for easier plotting
- loads Tesla revenue data from the provided HTML source
- renames the columns to `Date` and `Revenue`
- removes currency symbols and commas from the revenue column
- drops missing or empty values
- generates the final Tesla chart with:

```python
make_graph(tesla_data, tesla_revenue, "Tesla")
```

### 3. GameStop analysis

The second company analyzed is **GameStop (GME)**.

The notebook follows the same pipeline:

- creates a `Ticker` object with `yf.Ticker("GME")`
- downloads the full historical price series
- resets the dataframe index
- loads GameStop revenue data from the provided HTML source
- renames and cleans the revenue dataframe
- removes missing or empty values
- generates the final GameStop chart with:

```python
make_graph(gme_data, gme_revenue, "GameStop")
```

## Output

The notebook produces two final visual comparisons:

- **Tesla historical share price vs historical revenue**
- **GameStop historical share price vs historical revenue**

Each chart makes it easier to inspect the relationship between market price trends and company revenue over time.

## Repository Structure

- `AnalyzingFinalAssistment.ipynb`: main notebook containing the full analysis
- `README.md`: project overview and workflow explanation
- `.gitignore`: excludes notebook checkpoints and macOS system files

## How to Run

1. Open the notebook in Jupyter Notebook or JupyterLab.
2. Install the required packages if needed:

```bash
pip install yfinance pandas requests matplotlib beautifulsoup4
```

3. Run the notebook cells in order from top to bottom.

## Notes

This project is structured as an exploratory financial analysis notebook. It is designed to show a clear data workflow: acquisition, cleaning, transformation, and visualization.
