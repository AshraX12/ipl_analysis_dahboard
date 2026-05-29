# 🏏 IPL Analysis Dashboard (2008–2025)

An interactive **Power BI** dashboard that provides comprehensive analysis of the Indian Premier League (IPL) spanning **18 seasons** — from its inaugural edition in 2008 through the 2025 season.

---

## 📊 Overview

This project delivers rich, visual insights into IPL cricket through an interactive Power BI report built on top of curated datasets covering matches, ball-by-ball deliveries, player profiles, and team metadata.

### Key Highlights

| Metric | Value |
|---|---|
| Seasons Covered | 2008 – 2025 |
| Total Matches | 1,169 |
| Players Tracked | 772 |
| Teams (All-Time) | 16 |
| Deliveries Recorded | ~2.4 M ball-by-ball rows |

---

## 🗂️ Project Structure

```
ipl_analysis_dahboard/
├── README.md
└── ipl_analysis_dashboard_powerbi/
    ├── IPL Analysis 2008-2025.pbix   # Power BI report file
    ├── IPL Data/                      # Source datasets (CSV)
    │   ├── ball_by_ball_data.csv      # Ball-by-ball delivery records (~54 MB)
    │   ├── ipl_matches_data.csv       # Match-level summary data
    │   ├── players-data-updated.csv   # Player profiles & metadata
    │   └── teams_data.csv             # Team names, abbreviations & logos
    └── Images Used/                   # Visual assets used in the dashboard
        ├── Orange Cap.png
        ├── Purple Cap.png
        ├── Trophy.png
        ├── tata_ipl-logo_brandlogos.net_k2ryd (1).png
        └── ... (social media icons, branding, etc.)
```

---

## 📁 Data Dictionary

### `ipl_matches_data.csv` — Match Summary

Each row represents a single IPL match.

| Column | Description |
|---|---|
| `match_id` | Unique match identifier |
| `season_id` | Season year identifier |
| `balls_per_over` | Balls per over (always 6) |
| `city` | Host city |
| `match_date` | Date of the match |
| `event_name` | Tournament name (Indian Premier League) |
| `match_number` | Match number within the season |
| `gender` | Gender category (male) |
| `match_type` / `format` | Match format (T20) |
| `overs` | Overs per innings (20) |
| `season` | Season year |
| `team_type` | Team type (club) |
| `venue` | Stadium / ground name |
| `toss_winner` | Team that won the toss |
| `team1` / `team2` | Competing teams |
| `toss_decision` | Bat or field decision |
| `match_winner` | Winning team |
| `win_by_runs` / `win_by_wickets` | Margin of victory |
| `player_of_match` | Player of the Match (ID) |
| `result` | Result type (win, tie, no result, etc.) |
| `stage` | Tournament stage (group / playoff) |

---

### `ball_by_ball_data.csv` — Delivery-Level Data

Each row represents a single delivery (ball) bowled in a match.

| Column | Description |
|---|---|
| `season_id` | Season year |
| `match_id` | Match identifier (FK → matches) |
| `batter` / `bowler` / `non_striker` | Player names involved |
| `team_batting` / `team_bowling` | Teams on each side |
| `over_number` / `ball_number` | Over and ball index |
| `batter_runs` | Runs scored by the batter |
| `extras` / `total_runs` | Extras and total runs off the delivery |
| `batsman_type` / `bowler_type` | Playing style descriptors |
| `player_out` | Dismissed batter (if applicable) |
| `fielders_involved` | Fielder(s) credited |
| `is_wicket` | Whether a wicket fell |
| `is_wide_ball` / `is_no_ball` / `is_leg_bye` / `is_bye` / `is_penalty` | Extra-type flags |
| `wide_ball_runs` / `no_ball_runs` / `leg_bye_runs` / `bye_runs` / `penalty_runs` | Runs from each extra type |
| `wicket_kind` | Dismissal type (bowled, caught, run out, etc.) |
| `is_super_over` | Whether the delivery was in a Super Over |
| `innings` | Innings number (1 or 2) |

---

### `players-data-updated.csv` — Player Profiles

| Column | Description |
|---|---|
| `player_id` | Unique player identifier |
| `player_name` | Short name |
| `bat_style` | Batting hand/style |
| `bowl_style` | Bowling style |
| `field_pos` | Fielding position |
| `player_full_name` | Full name |
| `player_name2` | Display name |
| `player_image` | URL to player headshot |

---

### `teams_data.csv` — Team Reference

| Column | Description |
|---|---|
| `team_id` | Unique team identifier |
| `team_name` | Full team name |
| `team_name_short` | Abbreviation (e.g., CSK, MI, RCB) |
| `image_url` | URL to team logo |

---

## 🎯 Dashboard Features

The Power BI report (`.pbix`) is expected to include analysis on:

- **Season-wise Overview** — Total matches, runs, wickets, and sixes per season
- **Team Performance** — Win/loss records, head-to-head comparisons, toss impact analysis
- **Batting Analysis** — Top run-scorers, strike rates, Orange Cap contenders, boundary statistics (fours & sixes)
- **Bowling Analysis** — Top wicket-takers, economy rates, Purple Cap contenders, dismissal types
- **Player Profiles** — Individual career stats across IPL seasons
- **Venue Insights** — Ground-level performance trends
- **Toss Analysis** — Impact of winning the toss on match outcomes

---

## 🚀 Getting Started

### Prerequisites

- [**Microsoft Power BI Desktop**](https://powerbi.microsoft.com/desktop/) (free download)

### Setup

1. **Clone the repository**
   ```bash
   git clone https://github.com/<your-username>/ipl_analysis_dahboard.git
   cd ipl_analysis_dahboard
   ```

2. **Open the dashboard**
   - Launch Power BI Desktop
   - Open `ipl_analysis_dashboard_powerbi/IPL Analysis 2008-2025.pbix`

3. **Refresh data** *(optional)*
   - If you update the CSV files in `IPL Data/`, click **Home → Refresh** in Power BI to reload.

---

## 🛠️ Tech Stack

| Component | Technology |
|---|---|
| Visualization | Microsoft Power BI |
| Data Format | CSV (Comma-Separated Values) |
| Data Source | ESPN Cricinfo / IPL Official Stats |

---

## 📄 License

This project is intended for **educational and analytical purposes only**. IPL data and logos are the property of their respective owners (BCCI, IPL, franchise teams).

---

## 🤝 Contributing

Contributions are welcome! If you'd like to improve the dashboard or add new analyses:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/new-analysis`)
3. Commit your changes (`git commit -m "Add new analysis page"`)
4. Push to the branch (`git push origin feature/new-analysis`)
5. Open a Pull Request

---

<p align="center">
  Made with ❤️ for cricket analytics
</p>
