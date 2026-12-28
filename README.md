# Olympic Insights Using Data Analytics

Six navigable Power BI pages covering Olympic medals, athletes, sports, hosts and demographics. The report uses the supplied Olympic Games snapshot from Athens 1896 through Beijing 2022.

## Open the dashboard

| File | How to open it |
| --- | --- |
| [Editable Power BI Project](Olympic_Insights_Power_BI.zip) | Download and extract the ZIP. On Windows, open `Olympic Insights.pbip` in Power BI Desktop. Keep the report and semantic-model folders next to it and select **Home > Refresh** to load the embedded data. |
| [Interactive browser preview](Olympic_Insights_Preview.html) | Download the HTML file using GitHub's download button, then open it locally in a browser. It works offline and includes all six pages. |
| [Source and analytical data](Olympic_Insights_Source.zip) | Download the scripts, curated model tables, quality checks and forecast outputs. Extract alongside the Power BI Project ZIP to rebuild the analysis. |
| [DAX measures](metrics.dax) | Read the definitions for medals, athletes, age, events, hosting and rankings. |

The report contains six page buttons on every page. In Power BI Desktop edit mode, use Ctrl-click to follow a page button. The report definition passed Microsoft's authoring validator, and its field bindings and navigation targets were checked. The browser preview was tested independently. Native rendering in Power BI Desktop remains unverified on the Mac used to build the project. [Power BI Projects documentation](https://learn.microsoft.com/power-bi/developer/projects/projects-overview)

## Dashboard pages

| Page | What it answers |
| --- | --- |
| Global Medal Overview | Total tally medals and participating delegations, top ten delegations, medal trends and events held by year |
| Country Insights | Athletes, medals, medal efficiency, medal colours, yearly results and strongest sports for the selected delegation |
| Athlete Spotlight | Unique athletes, medal winners, top athlete medal credits, most Games appearances, ages at medal wins and the recorded sex of medal winners |
| Sport & Event Analysis | Sports and event counts, first observed events, sport medal rankings, delegation dominance, participation and medal trends |
| Host Country Analysis | Primary hosts, their edition counts and event programmes, home and away medals and home-medal trends |
| Gender & Demographics | Athlete counts and individual medal credits by recorded sex, known age extremes, average age and age-group participation |

## What the snapshot shows

- **53 Games, 230 historical delegation codes, 151,245 unique result-listed athletes and 6,657 medal-programme events** are in the model.
- The **20,430 official tally medals** consist of 6,679 gold, 6,649 silver and 7,102 bronze. The United States leads with 2,985 across the editions in scope.
- **Michael Phelps** leads the athlete-credit ranking with 28 medals. Athlete credits include one credit for each member of a medal-winning team.
- **5,539 of 11,579 result-listed athletes** at Tokyo 2020 were recorded female, or 47.84% of athletes with recorded sex.
- The verified age extremes among medal recipients with known birth and edition dates are **Dimitrios Loundras, 10**, and **John Copley, 73**. Copley's result is from the historical art competitions.

## Definitions that affect the results

- **Medal totals and efficiency** use the supplied NOC medal tally, with efficiency calculated as official medals per 100 unique result-listed athletes under the chosen filters. Delegations are historical Olympic codes, so former nations and independent teams retain their source labels.
- **Athlete medals** count individual credits. **Sport and event awards** use the athlete results, counting one medal per individual and collapsing team rows using event, representing NOC, medal colour and shared placement. The event-derived award total is 20,436. The programme and tally are recorded separately in the source and can differ.
- The **medal programme** includes events with a medal recorded in the athlete results. Debut means a label's first observed edition for the same sport and season. Historical renaming and gaps in the source can affect that result. Result-listed athletes include registered non-starters.
- The model excludes the **1906 Intercalated Games** and combines the **1956 Stockholm equestrian programme** with the 1956 Summer edition. Host figures use the primary host, Australia for that edition. Home and away totals reflect different numbers of editions.
- **Age** uses complete birth dates and the source edition opening date, with the first competition date as a fallback. Tokyo uses its actual 2021 dates. Ages with unusable dates stay unknown. Average age gives each known-age athlete-edition one vote. Historical art competitions are included.
- The course snapshot has **no Paris 2024 results**. The report uses observed result coverage to exclude later schedules and cancellations.

## Illustrative Summer 2028 baseline

The optional forecast compares repeating the last observed Summer tally with averaging the last three. It tests both at a two-edition horizon against the 2008, 2012, 2016 and 2020 Summer Games, among delegations with medals in the preceding three available editions. Repeating the last known result gave the lower mean absolute error. The estimates omit Paris 2024 data, and they do not establish future participation for any historical delegation.

[Forecast CSV](summer_2028_baseline.csv) · [Backtest CSV](forecast_backtest.csv)

## Rebuild with the original course files

The two ZIPs extract into the same `olympic-insights` directory. The derived tables and model exclude the original biography fields, including birth dates, body measurements, and notes. Keep the six original CSVs in your local `Olympic Games` directory.

```bash
python -m pip install -r requirements.txt
python build_data.py --source "/path/to/Olympic Games"
python build_model.py
python build_preview_data.py
```

The source archive includes `data/quality.json` for row counts and historical exceptions. The Power BI model embeds the curated data, so it can refresh without an absolute path to the course files.
