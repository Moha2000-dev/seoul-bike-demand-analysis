# Hourly bike supply in Seoul

How many bikes should a public bike-sharing service keep available each hour, and when should it schedule maintenance? This project cleans one year of hourly rental and weather data, models demand, and turns the results into a plan.

## Run it

```bash
pip install -r requirements.txt
jupyter notebook seoul_bikes_analysis.ipynb
```

Choose *Run All*. The notebook starts from the raw file and recreates the clean data and every figure.

## Files

| Path | Contents |
|---|---|
| `seoul_bikes_analysis.ipynb` | Full analysis, with saved outputs |
| `data/SeoulBikeData.csv` | Original data, unchanged |
| `data/seoul_bikes_clean.csv` | Clean data made by the notebook |
| `data/data_dictionary.csv` | Variable names, types, units and meanings |
| `figures/` | Charts made by the notebook |

## Main results

- A typical winter hour has 203 rentals; a typical summer hour has 906. Demand peaks at 18:00.
- A gamma model describes single hours well, but simulated days vary only a third as much as real days.
- Two principal components explain 69% of the variation in the four weather variables.
- Setting bike levels by season and time of day covers 96% of hours with about 28% fewer bikes on average than one fixed level.

![Bikes needed to cover 95% of hours](figures/fig7_plan.png)

## Data source

Easwaramoorthy, S. (2020) *Seoul Bike Sharing Demand* [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5F62R. Licence: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

## Acknowledgement

Generative AI (Claude, Anthropic) was used to help write the code and text.
