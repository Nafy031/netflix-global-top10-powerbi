# Netflix Global Top 10 — Interactive Power BI Dashboard

An interactive, 3-page dark-mode Power BI dashboard analyzing Netflix Global Top 10 telemetry—focused on what actually holds audience attention versus what spikes for a single week.

> **Download the Report:** Grab the full `.pbix` file from the [**Releases (`v1.0`)**](https://github.com/Nafy031/netflix-global-top10-powerbi/releases) tab to explore the dashboard locally in Power BI Desktop.

---

## Dashboard Overview (2024 Snapshot)

- **819** Total Titles
- **10bn** Total Views
- **128** #1 Global Hits
- **69.0%** Repeat Hit Rate

---

## Pages & Features

### 1. Global Pulse
High-level overview tracking total titles, views, repeat hit rate, and #1 global hits alongside monthly watch-time trends and the Top 10 most-watched titles (*Bridgerton* leading the 2024 lineup). Includes synced `Release Year` and `Format` button slicers.

![Global Pulse](Global-Pulse.png)

### 2. Binge-O-Meter
Compares staying power across **Film** vs. **TV Show** using custom retention tiers (`1-Week Debut`, `Multi-Week`, `Sustained Hit`, `Mega-Hit`) paired with a runtime-versus-views scatter plot for Top 50 titles.

![Binge-O-Meter](Binge-O-Meter.png)

### 3. Hall of Fame & Title Finder
Ranks #1 global winners by total weeks in the Top 10 (*Bridgerton* at **22 weeks / 201.4M views**, *Carry-On* at **132.0M views**) alongside a live text search bar so users can look up any title's peak rank, streak, and views instantly.

![Hall of Fame](Hall-of-Fame.png)

---

## Under the Hood

- **Data Prep:** Cleaned official Netflix Global Top 10 telemetry (`all-weeks-global`) in Google Sheets, engineering calculated columns including `Release_Year`, `Format_Type`, `Language_Group`, `Retention_Tier`, and `Hit #1`.
- **DAX Modeling:** Built custom measures for `Total Hours Watched`, `Total Titles`, `Total Views`, `Repeat Hit Rate`, `Multi-Week Hits`, `#1 Global Hits`, and `Longest Top 10 Streak`.
- **UI/UX Design:** Custom dark-mode theme (`#141414` background, `#1F1F1F` elevated cards, `#E50914` Netflix Red accents) with synced slicers, custom navigation buttons, and interactive filtering.

---

## How to Explore
1. Download the `.pbix` file from the **Releases** section.
2. Open it in **Power BI Desktop**.
3. Use the top-right navigation bar (`Ctrl + Click` in Desktop edit mode) to switch between pages.
