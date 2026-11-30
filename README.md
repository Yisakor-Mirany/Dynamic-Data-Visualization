# Dynamic Data Visualization

**AD450 Data Visualization – Gapminder Global Development Analysis**

## Project Overview
This project analyzes global health and economic development between **1952 and 2007** using the Gapminder dataset.
A single Jupyter Notebook profiles the dataset and builds four visualizations – a line chart, a bar chart, a correlation
heatmap, and a scatter plot – each followed by a written interpretation based on values calculated in the notebook.

## Dataset Source
- **Gapminder Global Development Dataset (five-year intervals)**
- Download URL: <https://raw.githubusercontent.com/plotly/datasets/master/gapminderDataFiveYear.csv>
- Original provider: [Gapminder Foundation](https://www.gapminder.org/data/)
- Saved unchanged in this repository as `gapminder.csv`: 1,704 rows × 6 columns, with 142 countries, 5 continents, 12 years and no missing values.

| Variable | Description | Units |
|---|---|---|
| `country` | Country name | – |
| `year` | Year of observation (1952–2007, every 5 years) | Calendar year |
| `pop` | Total population | People |
| `continent` | Africa, Americas, Asia, Europe, Oceania | – |
| `lifeExp` | Life expectancy at birth | Years |
| `gdpPercap` | GDP per capita (inflation-adjusted) | International dollars (PPP) |

## Learning Objectives
- Profile a dataset: dimensions, data types, missing values, and descriptive statistics.
- Choose the right chart for each question: a trend over time, a category comparison, correlation, and a relationship between two variables.
- Build clear, well-labeled charts with Pandas, Matplotlib, and Seaborn.
- Interpret visualizations accurately and tell correlation apart from causation.
- Manage a reproducible Python project with `uv`.

## Technologies Used
- **Python 3.12**
- **uv**: project and dependency management
- **pandas**: data loading and aggregation
- **Matplotlib**: line and bar charts
- **Seaborn**: heatmap and scatter plot
- **Jupyter Notebook / ipykernel**: running the analysis interactively

## Project Structure
```
Dynamic-Data-Visualization/
├── data_visualization_project.ipynb  # Main notebook (executed, outputs saved)
├── gapminder.csv                     # Original Gapminder dataset
├── pyproject.toml                    # Project metadata and dependencies
├── uv.lock                           # Locked dependency versions
├── .python-version                   # Python version pin (3.12)
├── .gitignore                        # Files excluded from Git
└── README.md                         # Project documentation
```

## Installation
1. Install `uv` if you don't already have it (see the [uv installation guide](https://docs.astral.sh/uv/getting-started/installation/)).
2. Clone the repository and move into it:
   ```bash
   git clone https://github.com/Yisakor-Mirany/Dynamic-Data-Visualization.git
   ```
   ```bash
   cd Dynamic-Data-Visualization
   ```
3. Create the virtual environment and install the exact locked dependencies:
   ```bash
   uv sync
   ```
   `uv` downloads Python 3.12 automatically if it isn't already installed.

## Opening and Running the Notebook
Start Jupyter Notebook from the project folder:
```bash
uv run jupyter notebook data_visualization_project.ipynb
```
Then choose **Kernel → Restart Kernel and Run All Cells**. The notebook loads `gapminder.csv` with a relative path, so it must be run from the project root.

To run every cell from the command line and save the outputs:
```bash
uv run jupyter nbconvert --to notebook --execute --inplace data_visualization_project.ipynb
```

## Visualizations
| # | Chart | Question | Tools |
|---|---|---|---|
| 1 | **Line chart** | How did the unweighted average life expectancy across countries change from 1952 to 2007? | Pandas + Matplotlib |
| 2 | **Bar chart** | How does average life expectancy compare across continents in 2007? (sorted, with value labels) | Matplotlib |
| 3 | **Correlation heatmap** | How strongly are `year`, `lifeExp`, `pop`, and `gdpPercap` correlated? (Pearson r, diverging palette centered at 0) | Seaborn |
| 4 | **Scatter plot** | How does GDP per capita relate to life expectancy in 2007, by continent? (log-scale x-axis) | Seaborn |

## Key Findings
- **Rising life expectancy:** Average life expectancy across countries rose from **49.06 years (1952)** to **67.01 years (2007)**, a gain of about 18 years. Gains averaged about 2.0 years per five-year period until 1987, then slowed to about 0.95 years.
- **Large continental gap:** In 2007 **Oceania (80.7 years)** had the highest average and **Africa (54.8 years)** the lowest, a gap of about 26 years. Oceania includes only two countries (Australia and New Zealand).
- **Correlations:** GDP per capita had the strongest correlation with life expectancy (**r = 0.58**). Year was moderately correlated with life expectancy (**r = 0.44**) and weakly with GDP (**r = 0.23**). Population was essentially uncorrelated with every other variable (|r| ≤ 0.08).
- **Wealth and health:** In 2007, life expectancy rose with GDP per capita following a logarithmic pattern: r = 0.68 on raw GDP and **r = 0.81 on log GDP**. Countries clustered clearly by continent. South Africa, Botswana, Gabon, and Equatorial Guinea were outliers, with relatively high GDP but low life expectancy.
- These are associations only. **Correlation does not imply causation.**

## Limitations
The averages are unweighted (each country counts equally). Continent groups are very different in size. The data stops at 2007 and is recorded only every five years. Only three numerical indicators are available. Early estimates may be modeled rather than measured. The notebook's conclusion discusses these limitations in more detail.
