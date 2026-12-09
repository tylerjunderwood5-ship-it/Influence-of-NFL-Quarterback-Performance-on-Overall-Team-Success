# Influence of NFL Quarterback Performance on Overall Team Success

Tyler Underwood
This is a capstone project for DS150

- **Source:** Collection of .csv files with all starting quarterback season statistics and team playoff results (years 2002-2024) from nflverse, merged into one single .csv file
- **File:** `nfl_qb_team_starters_2002_2024_with_team_playoff_results.csv`
- **Rows:** 753
- **Key columns:** player_name, td_int, completion_percentage, passer_rating, reg_szn_wins, reg_szn_losses, team_season_result

# Introduction

The position of quarterback is widely considered the most important position on the field. 
They receive the largest contracts and are often the face of their team. This project aims to 
determine the correlation between a quarterback’s performance and their overall team 
success.

# Problem Statement

Are NFL teams with higher-performing quarterbacks more successful? If so, which specific quarterback statistics are most strongly associated with team success? 

# Data Source

- **File:** `nfl_qb_team_starters_2002_2024_with_team_playoff_results.csv`
- **Rows:** 753

This project uses a collection of .csv files obtained from nflverse. These files include all NFL players and their statistics from the years 2002-2024, as well as their team's playoff results (Missed Playoffs, Wild Card, Divisional Round, Conference Championship, Super Bowl Runner-Up, Super Bowl Champion). These files were merged together and cleaned with the assistance of Artificial Intelligence agents Microsoft Copilot and ChatGPT to show only quarterbacks who played the most games for their team in each season (considered "starters") and their quarterback-specific statistics. These statistics include season, games played, passing attempts, passing yards, passing touchdowns, td/int, passer rating, rushing statistics, wins as a starter, losses as a starter, etc. A piece of the resulting file is displayed below.

<p align="center">
<img src="Visualization_Files/Dataset.png" />

# Approach

## This project will utilize the following Python concepts and libraries covered during class:
• Pandas for data cleaning, filtering, and analysis

• NumPy for calculations and statistical measures

• Matplotlib for visualizations

• Data merging and grouping techniques such as .groupby

• Functions and loops to automate repeated analysis tasks

The data collected will be cleaned before being analyzed. Then, calculations of 
correlations between quarterback statistics and team success will be completed and 
visualized. 

