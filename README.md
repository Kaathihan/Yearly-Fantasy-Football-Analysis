# Yearly Fantasy Football Analysis

[![notebook](https://github.com/Kaathihan/Yearly-Fantasy-Football-Analysis/actions/workflows/notebook.yml/badge.svg)](https://github.com/Kaathihan/Yearly-Fantasy-Football-Analysis/actions/workflows/notebook.yml)

## Description
This project involves an in-depth analysis of Fantasy Football data from 2015 to 2019. The analysis focuses on understanding key factors that influence player performance in Fantasy Football, such as volume, volatility, and workload. The project utilizes data science techniques to provide insights that can help users improve their Fantasy Football strategies.

## Table of Contents
- [Introduction](#introduction)
- [Research Questions](#research-questions)
- [Dataset](#dataset)
- [Installation](#installation)
- [Usage](#usage)
- [Analysis](#analysis)
- [Technologies Used](#technologies-used)
- [Contributors](#contributors)
- [Contributing](#contributing)

## Introduction
Fantasy Football is a multi-billion dollar industry with millions of users. By leveraging advanced NFL statistics, this project aims to provide users with an edge in Fantasy Football by analyzing player performance metrics and trends.

## Research Questions
1. How much does volume matter in Fantasy Football?
2. How volatile are top-end wide receivers (WRs)?
3. How volatile are top-end quarterbacks (QBs)?
4. What are some underlying features of top-tier WRs?
5. Does a heavy workload for running backs (RBs) account for injuries in the season or following seasons?

## Dataset
The dataset used in this project was created by FantasyPros, a reputable company specializing in fantasy sports statistics. It includes snap-count and yearly player data; the notebook loads the 2015 to 2020 seasons. The dataset can be accessed through the [FantasyPros GitHub repository](https://github.com/fantasydatapros/data).

## Installation

### Prerequisites
- Python (version 3.x)
- Jupyter Notebook
- Packages in `requirements.txt` (pandas 3, numpy 2, matplotlib)

### Steps
1. **Clone the repository:**
   ```bash
   git clone https://github.com/Kaathihan/Yearly-Fantasy-Football-Analysis.git
   cd Yearly-Fantasy-Football-Analysis
   ```
2. **Install the packages** (Python 3.12+). Every package is pinned and hash-verified:
   ```bash
   pip install --require-hashes -r requirements.txt
   ```
3. **Open the notebook:**
   ```bash
   jupyter notebook NFL_Fantasy_Jupyter.ipynb
   ```

### Usage
Run the cells top to bottom. The notebook downloads the FantasyPros yearly and snap-count CSVs (2015 to 2020) from GitHub, pinned to a fixed upstream commit so the inputs can't change, so you need an internet connection but no local data files. Pre-rendered charts are in `Graphs/`.

### Analysis
- Volume Analysis: Examines the correlation between snap percentage and fantasy points for different positions.
- Volatility Analysis: Assesses the consistency of top-tier WRs and QBs over multiple seasons.
- Workload and Injury Analysis: Investigates the relationship between heavy workloads and injury rates for RBs.
- Statistical Insights: Provides insights into player performance metrics such as targets, receptions, and touchdowns.

### Keeping it runnable
The 2021 notebook stopped working on pandas 2 and 3: `DataFrame.append` was removed, and `groupby().sum()` no longer silently drops text columns. Fourteen cells errored. Seven cells now use `pd.concat` and `numeric_only=True`, which reproduce the original behaviour. The re-run results match the 2021 outputs, with one exception: the 21st to 30th-ranked QB averages shift slightly (e.g. 2,731.88 vs 2,732.58 passing yards), because two 2020 quarterbacks tie at 135.0 points exactly at the rank-30 cutoff and pandas versions order ties differently. A GitHub Action runs every cell on each push and once a month, so data or library drift gets caught.

### Technologies Used
- Programming Language: Python
- Libraries: pandas, numpy, matplotlib
- CI: GitHub Actions (nbclient)
- Tools: Jupyter Notebook

### Contributors
- Kaathihan Luxmachandran
- Conor Bradley
- Pratham Patel
- Tristan Ro

### Contributing
Contributions are welcome:

1. Fork the repository.
2. Create a branch: `git checkout -b feature/YourFeature`
3. Commit your changes: `git commit -m "Add some feature"`
4. Push the branch: `git push origin feature/YourFeature`
5. Open a pull request.

## Security

How this project is secured, its known limits, and how to report a vulnerability privately: [SECURITY.md](SECURITY.md).
