# 🏏 Cricket Analysis Dashboard

## 📌 Project Overview

The Cricket Match Performance Analysis Dashboard is an interactive Power BI project designed to transform raw cricket match data into meaningful insights. The dashboard analyzes match-level statistics such as runs scored, wickets taken, match winners, venues, attendance, and match formats (ODI, T20, and Test).

The objective of this project is to help users understand team performance, scoring trends, winning patterns, and venue-based insights through dynamic and interactive visualizations.

---

## 🎯 Problem Statement

Cricket generates a large volume of structured data; however, extracting actionable insights from raw datasets can be challenging.

Without proper analysis:

* Team consistency is difficult to evaluate.
* Winning patterns remain hidden.
* Venue influence on match outcomes is unclear.
* Performance comparison across formats becomes time-consuming.

This project addresses these challenges by providing an interactive analytical dashboard built in Power BI.

---

## 🚀 Objectives

* Analyze team performance across different cricket formats.
* Identify scoring trends in ODI, T20, and Test matches.
* Compare chasing and defending success rates.
* Evaluate venue-wise match performance.
* Enable users to explore data through dynamic filters and slicers.

---

## 🛠 Tools & Technologies Used

* Power BI
* Power Query
* DAX (Data Analysis Expressions)
* Data Modeling
* Microsoft Excel / CSV Dataset

---

## 📂 Data Modeling

A Star Schema data model was implemented for efficient analysis.

### Fact Table

* Fact_Matches

### Dimension Tables

* Dim_Teams
* Dim_Date
* Dim_Venue
* Dim_Format

This structure improves performance and simplifies report development.

---

## 📊 DAX Measures Created

Key measures developed during the project include:

* Total Runs
* Total Wickets
* Wins by Team
* Win Percentage
* Average Runs per Format
* Chasing Win Percentage
* Match Count
* Run Difference Analysis

---

## 📈 Dashboard Pages

### 1. Overview Dashboard

Provides a high-level summary of:

* Total Matches
* Total Runs
* Total Wickets
* Match Format Distribution
* Overall Match Outcomes

### 2. Team Performance Dashboard

Analyzes:

* Team-wise Wins
* Win Percentage
* Format-wise Performance
* Team Comparison Metrics

### 3. Venue & Match Insights Dashboard

Highlights:

* Venue-wise Match Statistics
* High-Scoring Venues
* Match Intensity Analysis
* Winning Trends by Venue

---

## 🔍 Key Insights

The analysis revealed several interesting patterns:

* ODI matches generally produce higher average scores than T20 and Test matches.
* Teams chasing targets show a slightly higher win percentage compared to defending teams.
* Certain venues consistently host high-scoring matches.
* Match competitiveness varies significantly based on run difference.
* Some teams demonstrate stronger performance in specific formats.

---

## 💡 Solution

The Power BI dashboard converts raw cricket data into actionable insights through interactive visualizations.

Users can:

* Compare team performance across formats.
* Analyze scoring trends.
* Explore venue-wise statistics.
* Understand winning patterns.
* Filter and drill down into specific match scenarios.

This enables faster and more informed decision-making without manual analysis.

---

## 📚 Skills Demonstrated

* Data Cleaning & Transformation
* Data Modeling
* DAX Calculations
* Business Intelligence
* Data Visualization
* Dashboard Design
* Analytical Thinking
* Sports Data Analytics

---

## 🏆 Project Outcome

This project demonstrates how raw sports data can be transformed into actionable insights using Power BI, enabling users to better understand team performance, scoring behavior, and match trends through interactive analytics.

