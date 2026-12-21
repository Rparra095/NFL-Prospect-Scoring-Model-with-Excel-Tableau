# Malachi Toney | Wide Receiver Prospect Analysis

**How did Malachi Toney’s freshman season compare with the college production of three first-round NFL wide receivers?**

I used Excel and Tableau to evaluate Toney as a potential 2028 draft target in a scouting case study for the Baltimore Ravens. I compared him with Zay Flowers, Jaylen Waddle, and Jaxon Smith-Njigba.

**My recommendation was to prioritize Toney for continued scouting.** He led the group in four of six receiving metrics. The biggest question for my next evaluation would be whether he can gain more yards per catch while maintaining his high catch rate.

## Tableau dashboard

[![Tableau dashboard showing the prospect rankings, radar chart, freshman receiving yards per game, and metric scores](visualizations/dashboard.png)](visualizations/dashboard.png)

[Download the Tableau workbook](tableau/WR-Prospect-Comparison.twbx) · [View the full-size dashboard](visualizations/dashboard.png)

## Key findings

I looked at the data two ways. The Prospect Impact Score compares each player’s available college career. The freshman comparison puts all four players at the same stage of development.

| Receiver | College seasons in sample | Prospect Impact Score | Freshman receiving yards per game |
| --- | ---: | ---: | ---: |
| Malachi Toney | 1 | **68.3** | **75.7** |
| Jaxon Smith-Njigba | 3 | 61.7 | 7.0 |
| Jaylen Waddle | 3 | 52.1 | 56.5 |
| Zay Flowers | 4 | 31.5 | 26.2 |

- **Early production.** Toney caught 109 passes for 1,211 yards in 16 games. He averaged 19.2 more receiving yards per game than Waddle, the next-highest freshman.
- **Volume and reliability.** Toney led the career comparison in receiving yards per game (75.7), catch rate (85.8%), receptions per game (6.8), and receiving touchdowns per game (0.63).
- **Yards per catch.** Toney averaged 11.1 yards per reception, the lowest in the group. Waddle led at 18.9. I would review film to see how route depth and yards after the catch contributed to that gap.

## How I built the analysis

I collected college statistics from [Sports Reference College Football](https://www.sports-reference.com/cfb/) and organized them into three Excel tables covering career totals, freshman seasons, and best seasons. I calculated receiving rates so I could compare players who had played different numbers of games.

### Prospect Impact Score

I created a weighted score in Excel using six career receiving metrics. I used min-max normalization to put each metric on a 0–100 scale, then multiplied each score by its weight and added the results.

| Metric | Weight |
| --- | ---: |
| Receiving yards per game | 25% |
| Yards per target | 20% |
| Catch rate | 15% |
| Yards per reception | 15% |
| Receiving touchdowns per game | 15% |
| Receptions per game | 10% |

A score of 100 on an individual metric means the player led this group. The rankings depend on the players I selected and the weights I assigned.

### Tableau data preparation

I related the three tables by player and pivoted the six score columns into two fields, **Metric** and **Metric Score**, for the radar chart and dot plot. The pivot repeated each player’s overall score across six rows. I used AVG or MIN to keep one score per player and avoid double-counting.

## Scouting limitations

The analysis covers one season for Toney and three or four for each comparison player. The freshman view helps address that difference, but three first-round receivers are a small benchmark. Before making a draft recommendation, I would add more receivers, track Toney across additional seasons, and review route running, separation, and strength of competition.

## Project files

| File | Contents |
| --- | --- |
| [Excel workbook](data/WR-College-Stats.xlsx) | Player statistics, formulas, and weighted scores |
| [Tableau workbook](tableau/WR-Prospect-Comparison.twbx) | Interactive dashboard and four worksheets |
| [Dashboard preview](visualizations/dashboard.png) | Full-size image for viewing without Tableau |
| [Written report](reports/Scouting-Report.docx) | Methodology, findings, and limitations |
| [Presentation](reports/Scouting-Presentation.pptx) | Six-slide scouting summary |
