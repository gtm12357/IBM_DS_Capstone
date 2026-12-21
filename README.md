# Neighborhood Relocation Recommender (2019)

Clustering Foursquare venue profiles of 160 neighborhoods in five U.S. cities, then filtering by ZIP-level demographics, to find the places that feel most like four locations we already love.

[![Python 3.7 (2019) · 3.12 (2026)](https://img.shields.io/badge/python-3.7%20(2019)%20%C2%B7%203.12%20(2026)-3776AB?logo=python&logoColor=white)](requirements.txt)
[![Jupyter](https://img.shields.io/badge/Jupyter-notebook-F37626?logo=jupyter&logoColor=white)](notebooks/neighborhood_relocation_recommendation.ipynb)
[![IBM Data Science Professional Certificate — Capstone (2019)](https://img.shields.io/badge/IBM%20Data%20Science%20Professional%20Certificate-Capstone%20(2019)-052FAD)](https://www.coursera.org/account/accomplishments/professional-cert/4CL2VPBJEYXZ)

## The problem

My fiancée, an Internal Medicine resident, and I were planning a move at the end of her residency, while I changed careers into software engineering. We had shortlisted five cities: Dallas, Austin, Chicago, Jacksonville and San Diego. The question was which neighborhoods in those cities most resemble the places we already liked (West Palm Beach FL, La Jolla CA, Portland ME and downtown Chicago) in their mix of restaurants, shops and amenities, and which of those also fit us demographically.

This was the capstone for the IBM Data Science Professional Certificate on Coursera, completed in September 2019.

## Approach

1. **Scrape neighborhood lists**: four cities from Wikipedia with `pd.read_html` and BeautifulSoup, and Jacksonville from Conservapedia.
2. **Geocode**: latitude, longitude and ZIP code for each neighborhood from the Google Geocoding API.
3. **Demographics**: median income, cost-of-living index and 15 other ZIP-level fields scraped from ZipWho.com. Neighborhoods with no data were dropped, leaving 160.
4. **Venues**: Foursquare `venues/explore`, up to 120 venues per neighborhood. The search radius was 1,000 m for San Diego, Austin and Dallas, 750 m for Chicago, 6,000 m for Jacksonville, and 750 m around the four reference locations.
5. **Features**: one-hot encoding of venue categories, then the mean per neighborhood (158 neighborhoods × 411 categories).
6. **Clustering**: K-Means run 108 times over a grid of `n_clusters` (10, 15, 20), `max_iter` (50, 100, 300), `init` (random, k-means++), `random_state` (None, 10) and `n_init` (5, 10, 20).
7. **Matching**: the averaged venue profile of the four reference locations is assigned to a cluster in each run. A neighborhood is kept if it shares that cluster in more than 85% of the runs.
8. **Demographic filter**: keep cost-of-living index < 400 and median income > $40,000, sorted by income.
9. **Evaluation**: mean squared error between each candidate's venue profile and the reference profile.
10. **Mapping**: Folium maps of the clusters and of the final matches.

```mermaid
flowchart LR
    A[Wikipedia /<br/>Conservapedia] --> B[Google<br/>geocoding]
    B --> C[ZipWho<br/>demographics]
    C --> D[Foursquare<br/>venues]
    D --> E[One-hot +<br/>mean per<br/>neighborhood]
    E --> F[K-Means ×108<br/>hyperparameter grid]
    R[4 reference<br/>locations] --> F
    F --> G[Matched in<br/>&gt;85% of runs]
    G --> H[Income and<br/>cost-of-living filter]
    H --> I[MSE vs<br/>reference profile]
    I --> J[Folium maps]
```

## Results

All figures below are quoted from the saved outputs of the 2019 run in [the notebook](notebooks/neighborhood_relocation_recommendation.ipynb).

**Cluster stability.** 28 neighborhoods shared the reference profile's cluster in more than 85% of the 108 runs. Only one matched in every run: Greektown, Chicago (108/108). It was followed by Hyde Park, Chicago (107) and four Chicago neighborhoods at 106: Andersonville, Cabrini–Green, East Hyde Park and Lincoln Park.

![Share of the 108 K-Means runs in which each neighborhood matched the reference profile](figures/mse_plot.png)

**Final recommendations.** These 14 neighborhoods passed the demographic filter. They are listed by median income, as the notebook sorts them; MSE is the distance from the reference venue profile.

| # | Neighborhood | ZIP | Median income | Cost-of-living index | MSE |
|--:|---|---|--:|--:|--:|
| 1 | Lincoln Park, Chicago, IL | 60614 | 68,324 | 383.3 | 0.000069 |
| 2 | Oakmont Heights, Austin, TX | 78731 | 62,404 | 275.7 | 0.000083 |
| 3 | Edgebrook, Chicago, IL | 60646 | 58,232 | 268.6 | 0.000132 |
| 4 | Central Station, Chicago, IL | 60605 | 56,151 | 243.7 | 0.000105 |
| 5 | Boystown, Chicago, IL | 60657 | 55,647 | 306.2 | 0.000073 |
| 6 | Greektown, Chicago, IL | 60661 | 54,698 | 253.6 | 0.000059 |
| 7 | Bryker Woods, Austin, TX | 78703 | 54,591 | 326.0 | 0.000085 |
| 8 | Cabrini–Green, Chicago, IL | 60610 | 51,294 | 278.0 | 0.000082 |
| 9 | Buena Park, Chicago, IL | 60613 | 48,381 | 232.3 | 0.000070 |
| 10 | Mission Beach, San Diego, CA | 92109 | 45,202 | 373.7 | 0.000194 |
| 11 | Kearny Mesa, San Diego, CA | 92111 | 42,774 | 213.7 | 0.000093 |
| 12 | Ocean Beach, San Diego, CA | 92107 | 42,660 | 356.2 | 0.000078 |
| 13 | Little Italy, Chicago, IL | 60607 | 40,972 | 264.5 | 0.000064 |
| 14 | Morena, San Diego, CA | 92110 | 40,642 | 272.6 | 0.000077 |

The mean MSE of the 14 is 9.03 × 10⁻⁵.

The top pick per city, by income:
- **Chicago:** Lincoln Park
- **Austin:** Oakmont Heights
- **San Diego:** Mission Beach

No Dallas or Jacksonville neighborhood passed both the cluster and the demographic filters. Greektown, Chicago had both the lowest MSE and the only 108/108 cluster match.

| Clusters in Chicago (Folium) | MSE distribution (2019 run) |
|---|---|
| ![Chicago neighborhoods colored by K-Means cluster](figures/chicago_cluster_screenshot.jpg) | ![Kernel density of MSE values](figures/mse_dist.png) |

**The reference profile.** These are the top 10 venue categories of the four reference locations:

![Top 10 venue categories of the four reference locations](figures/ideal_venues_top.png)

## Report

The 10-page write-up is in [reports/Data_Analysis_Relocation_Project.pdf](reports/Data_Analysis_Relocation_Project.pdf).

## Repository structure

```
notebooks/
  neighborhood_relocation_recommendation.ipynb   main analysis (2019 outputs kept)
  archive/moving_challenge.ipynb                 earlier draft, kept to show the iteration
data/
  raw/          zip_code_database.csv, us_census_average_commute_times.csv (not used by the notebook)
  processed/    <city>_filtered.csv, venues_concat.csv, venues_merged.csv, ideal_venues_grouped.csv
reports/        Data_Analysis_Relocation_Project.pdf
figures/        screenshots and plots used in the report
docs/           introduction_business_problem.txt, data_description.txt
```

## How to run

```bash
python -m venv .venv && source .venv/bin/activate   # or: uv venv && source .venv/bin/activate
pip install -r requirements.txt                     # or: uv pip install -r requirements.txt
jupyter notebook notebooks/neighborhood_relocation_recommendation.ipynb
```

By default `USE_CACHED_DATA = True`, set in the first code cell, so the notebook runs offline with no API keys.
- The 66 cells that scrape the web or call Google, ZipWho or Foursquare are marked `%%live_only`. They are skipped in this mode and keep their 2019 outputs.
- The analysis then runs on the cached CSVs in `data/processed/`.
- Generated maps are written to `outputs/maps/`.

What to expect from a cached run:
- All 149 code cells complete under the pinned versions; 66 of them are the skipped `%%live_only` cells.
- The results are close to the 2019 run but not identical:
  - The cached venue data (`venues_concat.csv`) is an August 2019 Foursquare pull, slightly earlier than the one the final run used: 157 neighborhoods and 372 categories, against 158 and 411.
  - Most K-Means runs in the grid have no fixed seed.
- In the run on 2026-12-21, 6 of the 14 final 2019 neighborhoods reappeared in the final list: Lincoln Park, Boystown, Buena Park, Mission Beach, Ocean Beach and Morena.

To rerun the original data collection, copy `.env.example` to `.env`, add Foursquare and Google keys, and set `USE_CACHED_DATA = False`. Several sources have changed since 2019, so expect breakage:
- Foursquare has since moved to its Places API (`places-api.foursquare.com`, with service-key authentication). I have not verified whether the v2 `venues/explore` endpoint used here still answers.
- The Wikipedia and Conservapedia pages have been edited since 2019, and the scraping cells may no longer parse them.
- ZipWho.com may no longer serve the same pages.

## Data sources and attribution

- **Neighborhood lists:**
  - Wikipedia: the San Diego, Austin, Dallas and Chicago neighborhood lists. Text is available under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/).
  - [Conservapedia](https://www.conservapedia.com/Neighborhoods_of_Jacksonville,_Florida): Jacksonville.
  - Only the neighborhood names are reused.
- **Geocoding:**
  - Google Geocoding API: neighborhood coordinates and ZIP codes.
  - OpenStreetMap Nominatim via geopy: city centers for the maps.
- **Venues:** [Foursquare](https://foursquare.com/) Places data, collected through the v2 API in August and September 2019.
- **Demographics:** ZipWho.com. The `data/processed/*_filtered.csv` files hold the ZIP-level fields as scraped in 2019.
- **Map tiles in the screenshots:** © [OpenStreetMap](https://www.openstreetmap.org/copyright) contributors, rendered with Leaflet via Folium.
- **`data/raw/`** holds two files from the 2019 exploration that the final notebook does not use:
  - `zip_code_database.csv`: its columns match the free ZIP code database from unitedstateszipcodes.org.
  - `us_census_average_commute_times.csv`: ZCTA-level mean commute times derived from U.S. Census American Community Survey data. The exact source table is not recorded.

Third-party data stays under its providers' terms; the MIT license covers the code only.

## Limitations

- **A 2019 snapshot.** Venues, demographics and neighborhood boundaries have all changed since.
- **A small reference set.** Four locations were averaged into one profile, which blurs their differences.
- **K-Means sensitivity.** Results depend on `k` and initialization. The 108-run grid with an 85% agreement threshold mitigates this but doesn't remove it.
- **An approximate fit measure.** MSE on sparse one-hot means rewards neighborhoods that have few venues as much as ones that resemble the reference.
- **Uneven venue counts.** The search radius differed by city, so venue density per neighborhood isn't comparable across cities.
- **Geocoding errors.** One example: "La L'aceate, Dallas, TX" was geocoded to downtown Los Angeles (ZIP 90012) and still reached the 85% list.
- **Drift in APIs and pages**, described under [How to run](#how-to-run).

## What I'd do today

- Pull venues from the Foursquare Places API or OpenStreetMap (Overpass), with one fixed radius.
- Choose `k` with silhouette scores and check cluster stability across seeds, instead of a fixed agreement threshold.
- Represent neighborhoods with embeddings of their venue mix, such as TF-IDF or learned category embeddings, and rank by cosine similarity.
- Wrap the result in a small Streamlit app where you pick your own reference places.

## License

The code is under the [MIT](LICENSE) license. The data remains under its sources' terms, as listed above.
