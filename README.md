# Financial Clustering and Portfolio Analysis

This project performs a comparative analysis of cryptocurrency and S&P 500 stock market data using hierarchical clustering. It serves as a practical demonstration of **Modern Portfolio Theory** and **Unsupervised Machine Learning** in finance.

## Project Goal
The primary goal is to demonstrate the benefits of **diversification**. By using clustering algorithms, we identify groups of assets that behave similarly. We then show that constructing a portfolio by picking assets from *different* groups (clusters) yields better risk-adjusted returns than picking assets from the *same* group.

---

## Theoretical Concepts

### 1. Hierarchical Clustering
In financial markets, many assets move in tandem (e.g., Bitcoin and Ethereum often move together; Apple and Microsoft often move together).
- **Correlation**: We measure how much two assets move together. A correlation of 1 means they are identical; 0 means no relationship.
- **Distance**: We convert correlation into "distance". Highly correlated assets are "close" to each other.
- **Dendrogram**: A tree-like diagram that groups these assets. Cutting the tree at a certain height gives us "clusters" of assets that behave similarly.

### 2. The Sharpe Ratio
This is a metric used to evaluate the performance of an investment compared to its risk.
- **Formula**: $(Return - RiskFreeRate) / Volatility$
- **Interpretation**: A higher Sharpe Ratio is better. It means you are getting more return for every unit of risk you take.

---

## Detailed Code Walkthrough

The analysis in `script.rmd` is divided into three main sections:

### Part 1: Cryptocurrency Analysis
This section explores the structure of the crypto market.

1.  **Data Ingestion**:
    - Uses `crypto_list()` and `crypto_history()` from the `crypto2` package to fetch the top 100 cryptocurrencies by market cap.
2.  **Data Transformation**:
    - Converts timestamps to Date objects.
    - Calculates **Daily Returns**: The percentage change in price from one day to the next.
    - **Pivoting**: Reshapes the data so that each column represents a specific coin (e.g., BTC, ETH) and rows represent dates.
3.  **Clustering**:
    - Calculates a Correlation Matrix (`cor()`).
    - Converts it to a Distance Matrix (`dist()`).
    - Performs Hierarchical Clustering (`hclust()`).
4.  **Visualization**:
    - Plots a **Dendrogram** to visualize how crypto tokens are related. You will often see "Stablecoins" clustering tightly together, and "Meme coins" in another cluster.

### Part 2: S&P 500 Data Pipeline
This section repeats the process for the stock market, but requires more complex data gathering.

1.  **Web Scraping**:
    - Uses `rvest` to scrape the Wikipedia page for "List of S&P 500 companies" to get a current list of ticker symbols (e.g., AAPL, MSFT).
2.  **Batch Data Fetching**:
    - Uses `tidyquant::tq_get()` to download historical price data for all 500 companies from Yahoo Finance.
    - *Note*: The code handles formatting issues, such as replacing dots (`.`) with hyphens (`-`) in ticker symbols (e.g., `BRK.B` to `BRK-B`).
3.  **Clustering Stocks**:
    - Similar to the crypto section, it calculates daily returns for all 500 stocks and groups them into 5 distinct clusters based on their price movements.

### Part 3: Portfolio Simulation (The Experiment)
This is the core analysis where we test our hypothesis.

1.  **Strategy A: The Diversified Portfolio (Orange Line)**
    - The code cuts the dendrogram into 5 clusters.
    - It randomly selects **one stock from each of the 5 clusters**.
    - *Hypothesis*: Since these stocks are from different clusters, they are mathematically less correlated. When one goes down, another might go up.

2.  **Strategy B: The Concentrated Portfolio (Blue Line)**
    - The code selects a single cluster (e.g., Cluster 2).
    - It randomly selects **5 stocks from within this same cluster**.
    - *Hypothesis*: These stocks are highly correlated. If the sector crashes, the whole portfolio crashes.

3.  **Backtesting & Comparison**:
    - The code calculates the cumulative returns for both portfolios over time.
    - It computes the **Annualized Sharpe Ratio** for both.
    - **Result**: The final plot typically shows the Diversified Portfolio having a smoother ride (less volatility) and often a better risk-adjusted return than the Concentrated Portfolio.

---

## Dependencies

To run this code, you need the following R libraries:

```r
library(tidyverse)          # Data manipulation (dplyr, ggplot2)
library(crypto2)            # Fetching Crypto data
library(lubridate)          # Handling dates
library(rvest)              # Web scraping Wikipedia
library(stats)              # Statistical functions (hclust)
library(magrittr)           # Pipe operators (%>%)
library(quantmod)           # Financial modeling
library(tidyquant)          # Fetching Stock data
library(dendextend)         # Advanced dendrogram plotting
library(PortfolioAnalytics) # Calculating Sharpe Ratios and returns
library(janitor)            # Cleaning column names
```

## How to Run
1.  Open `script.rmd` in RStudio.
2.  Install the required packages if you haven't already:
    ```r
    install.packages(c("tidyverse", "crypto2", "lubridate", "rvest", "tidyquant", "dendextend", "PortfolioAnalytics", "janitor"))
    ```
3.  Run the code chunks sequentially.
4.  Observe the final plot comparing the "DiversifiedPortfolio" vs "SingleClusterPortfolio".
