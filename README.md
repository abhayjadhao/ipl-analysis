# 🏏 IPL Data Analysis (2008–2022)

A comprehensive exploratory data analysis of Indian Premier League matches using Python, Pandas, and Matplotlib/Seaborn.


## 📌 Objective

To uncover patterns and insights from 15 seasons of IPL data — covering team performance, player statistics, toss impact,
venue trends, and season-wise scoring patterns.

---

## 📂 Dataset

- Source:[Kaggle — IPL Complete Dataset](https://www.kaggle.com/datasets/patrickb1912/ipl-complete-dataset-20082020)
- Files used
  - matches.csv — one row per match (result, toss, venue, season)
  - deliveries.csv — one row per ball (batsman, bowler, runs, dismissal)
  - Coverage: 2008 to 2024 | 900+ matches | 200,000+ deliveries

---

## 🔍 Key Questions Answered

1. Which teams have won the most matches in IPL history?
2. Does winning the toss give a real advantage?
3. Who are the top run-scorers and highest strike-rate batsmen?
4. Which bowlers have taken the most wickets with the best economy?
5. Which venues favour batting vs bowling?
6. How has total run-scoring evolved across seasons?

---

## 💡 Key Findings

- Mumbai Indians lead all-time wins with 130+, followed by Chennai Super Kings
- Toss winners win the match only ~51% of the time — toss impact is overstated
- Teams choosing to field first** win slightly more often (~52%) than those batting first
- Virat Kohli is the all-time leading run-scorer, Yuzvendra Chahal leads in wickets
- Wankhede Stadium (Mumbai)** has the highest average first-innings score (~175)
- Total runs per season have increased steadily, peaking in the 2019 season

---

## 🛠 Tech Stack

   Tool             Purpose 

 Python 3.10      | Core language 
 Pandas           | Data manipulation & aggregation 
 NumPy            | Numerical computations 
 Matplotlib       | Base plotting 
 Seaborn          | Statistical visualizations 
 Jupyter Notebook | Analysis environment 

---

## 📊 Analyses & Visualizations

1. Team Win Count
Bar chart showing all-time wins per franchise, with name normalization for rebranded teams.

2. Toss Impact Analysis
Compares toss winner vs match winner across all seasons. Breakdown by toss decision (bat/field).

3. Top 10 Batsmen
Total runs + strike rate for the leading run-scorers in IPL history.

4. Top 10 Bowlers
Wicket tally + economy rate, excluding run-outs from bowler credit.

5. Venue Analysis
Average first-innings score per venue — identifies batting-friendly vs bowling-friendly grounds.

6. Season-wise Scoring Trend
Line chart showing total runs per season from 2008 to 2022.

---

## 🚀 How to Run

1. Clone the repository
   git clone https://github.com/yourusername/ipl-analysis.git 
   cd ipl-analysis

2. Install dependencies
   pip install -r requirements.txt

3. Download the dataset from Kaggle and place CSVs in the `data/` folder

4. Launch Jupyter
   jupyter notebook notebooks/ipl_analysis.ipynb


## 📁 Project Structure
ipl-analysis/
├── data/
│   ├── matches.csv
│   └── deliveries.csv
├── notebooks/
│   └── ipl_analysis.ipynb
├── outputs/
│   ├── team_wins.png
│   ├── top_batsmen.png
│   ├── top_bowlers.png
│   ├── venue_avg_score.png
│   └── season_runs.png
├── requirements.txt
└── README.md

## 📦 Requirements
pandas
numpy
matplotlib
seaborn
jupyter


## 🙋 About

Made by Abhay Jadhao — aspiring ML/Data Science engineer.
Part of a self-directed learning journey into data analysis and machine learning.

📧 abhayjadhao197@gmail.com
🔗 [LinkedIn](https://linkedin.com/in/abhayjadhao)
🐙 [GitHub](https://github.com/abhayjadhao)