# Pressing Intensity (PPDA) vs. Open-Play Chance Creation (npxG/90)
**Premier League & Liga Portugal — 2024/25 Season**

Master's Thesis in Football Game Analysis — Universidade da Maia (UMAIA)  
Supervised by Prof. Dr. Diogo Coutinho

![PPDA vs npxG/90 across Premier League and Liga Portugal](images/research_graph.png)

## Overview
This study compares pressing intensity (**PPDA**) and open-play chance creation (**npxG/90**) across **38 clubs and 686 matches** in the Premier League and Liga Portugal during the 2024/25 season. All statistical analyses were conducted in **Jamovi**.

## Key Findings
* **Pressing correlates with chance creation:** More intense pressing (lower PPDA) tended to come with better open-play chances (npxG/90), showing a moderate negative correlation (*r* = −0.46, *p* = .004).
* **Similar pressing rates, different returns:** The two leagues did not differ significantly in pressing intensity (*p* = .084), but they did differ significantly in open-play chance creation (*p* = .027). Clubs pressing at the same intensity generated higher npxG/90 in the Premier League.
* **How to read the chart:**
  * **Left** = more intense pressing (lower PPDA)
  * **Up** = better open-play chance creation (higher npxG/90)
  * **Parallel trend lines** highlight the league gap across comparable pressing intensities
* **Notable data points:**
  * **Porto** recorded the lowest PPDA in the dataset (7.3) while creating 1.68 npxG/90.
  * **Manchester City** generated high-value open-play chances without pressing heavily.
  * **Liga Portugal split:** higher-budget sides sit top-left (aggressive and efficient), while lower-budget clubs cluster bottom-right (more passive blocks).
  * **Premier League spread:** clubs are more evenly distributed across tactical profiles.

## Practical Applications
* **Recruitment:** League and team context should be built into player screening from the start.
  * *Hidden value:* players with strong advanced defensive actions in passive teams may have their attacking output capped by the system rather than ability.
  * *System-ready players:* players operating in low-PPDA environments (e.g., Porto, Braga) may adapt faster to high-pressing teams.
* **Opponent Analysis:** High-pressing, low-creation teams can be baited with patient build-up to attack the space behind. Against efficient lower-pressing sides like Manchester City, a compact mid-block closing central lanes may be more effective than trying to out-press them.
* **Training:** Sustaining low PPDA carries heavy physical load. Teams that cannot press for 90 minutes can apply short 5–6 second counter-pressing windows after losing possession, then drop into shape if the ball is not regained.

## Limitations
* Single-season, team-level data reflects association rather than causation.
* **PPDA is time-independent:** it counts opponent passes per defensive action without accounting for *when* or *how long* possession lasts. A slow, unchallenged spell of possession and a sharp counter-press sequence are treated equally, and ball-carrying (e.g., dribbles without passes) does not register in the numerator. It also does not separate match states, minutes played, or late-game fatigue.
* League differences likely reflect budgets and squad quality alongside tactics.
* Practical applications are analytical proposals, not match-tested interventions.

## Repository Contents
* `images/research_graph.png` — Scatter plot visualization (PPDA vs. npxG/90)
* `data/club_summary_2425.csv` — Aggregated 38-club summary dataset
* `analysis/jamovi_results.pdf` — Exported Jamovi statistical outputs
* `analysis/pressing_analysis.omv` — Jamovi project file *(if included)*

## Next Steps
Expanding this framework to **player-level event data** with role-based comparisons to better isolate individual pressing ability from team tactical systems.
