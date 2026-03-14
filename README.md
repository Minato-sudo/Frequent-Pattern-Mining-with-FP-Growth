# Frequent Pattern Mining with FP-Growth

This repository contains the implementation of the **FP-Growth (Frequent Pattern Growth)** algorithm from scratch in standard Python. This project was developed as part of Homework 4 for the Data Mining course.

## Overview

The objective of this project is to perform frequent pattern mining using a pure Python implementation of the FP-Growth algorithm and analyze customer purchase behavior across different shopping time segments. 

Unlike Apriori-style algorithms that repeatedly generate and scan candidate itemsets, FP-Growth compresses the dataset into an **FP-Tree** and mines patterns directly, making it significantly more efficient for dense datasets.

### Key Features implemented:
1. **Transaction Processing:** Loads dataset and converts the `Items` column into standard transaction lists.
2. **Time-Segmented Baskets:** Splits data based on `TimeOfDay` (Morning, Afternoon, Evening, Night) to analyze patterns separately.
3. **One-Hot Encoding:** Encodes the transaction lists utilizing `TransactionEncoder` from `mlxtend.preprocessing`.
4. **Custom FP-Tree Data Structure:** 
    * Computes item support globally.
    * Filters infrequent items based on `Minimum Support = 0.2`.
    * Implements `TreeNode` construction, linking parent-child hierarchical nodes.
    * Builds customized Header Tables and maps identical nodes via node links.
5. **Recursive FP-Growth Mining algorithm:**
    * Ascends the FP-Tree to generate conditional pattern bases.
    * Recursively mines frequent itemsets for the segmented baskets.
6. **Association Rule Generation:** 
    * Computes Confidence (minimum `0.6`) and Lift (minimum `1.0`).
    * Discovers logical conditional sequences between items (e.g., `Pen -> Notebook`).

## Built With

* **Python 3.12+**
* **Pandas** - For data manipulation and metric formatting.
* **MLxtend** - Solely for the `TransactionEncoder` during preprocessing.

> **Note:** The actual FP-Growth algorithm in this repository is implemented 100% from scratch without employing built-in mining libraries such as `mlxtend.frequent_patterns.fpgrowth` or `apriori`.

## Repository Structure

- `i232548_HW4.ipynb`: The main Jupyter Notebook containing the full implementation of the FP-Growth algorithm, outputs, and rule tables.
- `campus_store_transactions.csv`: The provided raw dataset containing transaction IDs, TimeOfDay demarcations, and pipe-separated `|` item registers.

## Setup and Usage

1. **Clone the repository:**
   ```bash
   git clone <your-github-repo-url>
   cd <your-repo-name>
   ```

2. **Install the required dependencies:**
   Make sure you have Jupyter Notebook, pandas, and mlxtend installed.
   ```bash
   pip install pandas mlxtend jupyter
   ```

3. **Run the Jupyter Notebook:**
   ```bash
   jupyter notebook i232548_HW4.ipynb
   ```
   *Alternatively, you can view the fully executed output cells directly on GitHub by clicking on the `.ipynb` file!*

## Results Highlights

The recursive algorithm analyzed different shopping periods and found:
- **Morning Shoppers:** Bought heavy stationary combinations (`Notebook` & `Pen` combos leading to 10 distinct association rules).
- **Afternoon Shoppers:** Tended towards food combinations (`Coffee` & `Sandwich` associations).
- **Evening/Night Shoppers:** Heavily correlated energy-focused items (`Energy Drink` & `Chips`).

## Author
* **Roll Number:** i232548
