# Position Size Calculator

An interactive Jupyter Notebook calculator for risk-managed position sizing and trade setup analysis across Long and Short trades.

## Features

- **Interactive Input Validation:** Prompts for Trading Account Size, Entry Price, Stop-Loss Price, and Maximum Risk %, re-prompting on invalid numeric input.
- **Long & Short Position Sizing:** Calculates risk amount and exact unit/coin quantity based on trade direction:
  - **Risk Amount:** `Account Size * (Max Risk % / 100)`
  - **Long Position Size:** `Risk Amount / (Entry Price - Stop-Loss Price)`
  - **Short Position Size:** `Risk Amount / (Stop-Loss Price - Entry Price)`
- **Structured Trade Summary:** Displays entry price, stop-loss price, max risk percentage, dollar risk amount, and units to buy in a clean `pandas` summary output.

## Tech Stack

- **Language:** Python 3
- **Environment:** Jupyter Notebook / Google Colab
- **Libraries:** `pandas`

## Setup Instructions

### Option 1: Run Locally

1. Clone the repository:
   ```bash
   git clone https://github.com/kunokun12/position-size-calculator.git
   cd position-size-calculator
   ```
2. Install dependencies:
   ```bash
   pip install pandas jupyter
   ```
3. Launch Jupyter Notebook and open `position size.ipynb`:
   ```bash
   jupyter notebook
   ```
4. Run all cells and enter your account size, entry price, stop-loss price, maximum risk percentage, and trade direction (`Long` or `Short`).

### Option 2: Run in Google Colab

1. Open [position size.ipynb](position%20size.ipynb) in Google Colab (or upload it directly to [colab.research.google.com](https://colab.research.google.com/)).
2. Press `Ctrl + F9` (`Runtime` → `Run all`) and fill in the prompts.

## Roadmap

- Integrated trading journal
- Profit and Loss (PnL) calculator
- Live crypto and equity ticker lookup
