# ⚽ European Football League Data Analysis

## 📌 Project Overview

This project analyzes European football league data from the 2023–2024 season. The dataset contains information about leagues, seasons, matches, scores, players, and coaches from the top five European leagues.

The objective is to perform data cleaning, data modeling, SQL analysis, and create interactive Power BI dashboards to generate meaningful football insights.

---

## 🎯 Business Objectives

- Analyze match outcomes across major European leagues.
- Compare league competitiveness.
- Evaluate home vs away team performance.
- Identify scoring patterns.
- Analyze player and coach distributions.
- Build interactive dashboards for stakeholders.

---

## 📂 Dataset Structure

### 1. Leagues Table
Contains league information.

| Column |
|----------|
| league_id |
| name |
| country |
| country_id |
| icon_url |
| cl_spot |
| uel_spot |
| relegation_spot |

---

### 2. Seasons Table

| Column |
|----------|
| season_id |
| league_id |
| year |

---

### 3. Matches Table

| Column |
|----------|
| match_id |
| season_id |
| league_id |
| matchday |
| home_team_id |
| away_team_id |
| winner |
| utc_date |

---

### 4. Scores Table

| Column |
|----------|
| score_id |
| match_id |
| full_time_home |
| full_time_away |
| half_time_home |
| half_time_away |

---

### 5. Players Table

| Column |
|----------|
| player_id |
| team_id |
| name |
| position |
| date_of_birth |
| nationality |

---

### 6. Coaches Table

| Column |
|----------|
| coach_id |
| name |
| team_id |
| nationality |

---

## 📊 Data Model

### Relationships

Leagues (1) → Seasons (Many)

Seasons (1) → Matches (Many)

Matches (1) → Scores (1)

Teams (1) → Players (Many)

Teams (1) → Coaches (1)

---

## 🔍 Key Analysis Questions

### League Analysis
- Which league has the highest average goals?
- Which league produces the most draws?
- League-wise match distribution.

### Match Analysis
- Home wins vs Away wins.
- Total goals scored.
- Highest-scoring matches.
- Matchday performance trends.

### Player Analysis
- Position distribution.
- Nationality distribution.
- Squad size by team.

### Coach Analysis
- Coaches by nationality.
- Team-coach relationships.

---

## 📈 Power BI Dashboard Pages

### Dashboard 1 – Executive Overview
KPIs:
- Total Matches
- Total Goals
- Home Wins
- Away Wins
- Draws

Visuals:
- KPI Cards
- League Filter
- Season Filter

---

### Dashboard 2 – League Performance

Visuals:
- League-wise Matches
- Average Goals per League
- Win Distribution
- Relegation Comparison

---

### Dashboard 3 – Match Analysis

Visuals:
- Goals Trend
- Matchday Analysis
- Top Scoring Matches
- Home vs Away Comparison

---

### Dashboard 4 – Player & Coach Insights

Visuals:
- Position Distribution
- Nationality Breakdown
- Coach Nationality Analysis
- Team Squad Analysis

---

## 🛠 Tools Used

- Excel
- SQL
- Python (Pandas)
- Power BI
- DAX

---

## 📋 Data Cleaning Process

- Removed duplicate records.
- Standardized column names.
- Validated relationships.
- Created merged datasets.
- Handled missing values.
- Optimized data model.

---

## 📌 Key Findings

- Premier League contains highly competitive matches.
- Home teams generally have a higher win rate.
- Goal-scoring patterns vary significantly by league.
- Player nationality diversity differs across leagues.
- League structures impact relegation and qualification spots.

---

## 🚀 Future Enhancements

- Add team-level statistics.
- Include player performance metrics.
- Integrate live football API data.
- Predict match outcomes using Machine Learning.
- Create advanced Power BI drill-through reports.

---

## 👨‍💻 Author

Teja V

### Skills Demonstrated
- Data Cleaning
- Data Modeling
- SQL Analysis
- Power BI Development
- Dashboard Design
- Data Visualization
- Sports Analytics

---

## ⭐ Portfolio Project

This project demonstrates end-to-end Data Analytics workflow:

Excel → SQL → Python → Power BI → Business Insights
