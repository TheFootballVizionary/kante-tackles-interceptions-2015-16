# N'Golo Kanté — Tackles & Interceptions | 2015/16

## Project Overview

This study examines N'Golo Kanté's ball-winning contribution
to Leicester City's 2015/16 Premier League title-winning
campaign, focusing specifically on possession regains
initiated through tackles and interceptions.

The analysis assesses the spatial distribution of these actions
and quantifies Kanté's proportional contribution relative to
Leicester City's collective ball-winning activity.

## Methodology

- Extracted StatsBomb event data using statsbombpy.
- Identified tackles and interceptions through event classification.
- Filtered for successful open-play outcomes.
- Validated possession transitions and deduplicated overlapping
  defensive actions.
- Classified possession regains across defensive, middle and
  final thirds.
- Quantified Kanté's contribution within each pitch region.
- Visualised the spatial distribution using a composite pitch map.

## Visualisation

- X: Tackle
- Triangle: Interception
- Blue: N'Golo Kanté
- Grey: Other Leicester City players

The main vertical pitch represents Leicester City's collective
tackle- and interception-based possession regains, accompanied
by three individual pitch-third maps highlighting Kanté's
proportional contribution.

![Visualisation](Kante_Leicester_Tackles_Interceptions_2015_16.png)

## Methodological Considerations

The analysis measures unique, validated open-play possession
regains rather than conventional tackle and interception totals.

A five-second turnover matching window and earliest-action
attribution rule were applied to consolidate overlapping events.
These analytical assumptions may affect the number and attribution
of qualifying regains.

## Tools & Libraries

- Python
- statsbombpy
- pandas
- NumPy
- Matplotlib
- mplsoccer

## Data Source

[StatsBomb Open Data](https://github.com/statsbomb/open-data)

## Author

Hasan Ali Ahmad

Analysis & Visualisation — The Football Vizionary
