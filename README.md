# Analyzing Cold Care for Students on a Budget
**Course:** STA 141B Data & Web Technologies for Data Analysis

**Institution:** University of California, Davis

## Project Overview
Getting sick in college is a logistical and financial burden. This project utilizes Python automation to solve the "sick day" dilemma for students on a budget. We built a pipeline that:

1. **Price Compares:** Scrapes real-time pricing from major grocery retailers (Target vs. Raley’s) to find the cheapest "recovery basket" (medicine + soup).
2. **Recommends Entertainment:** Queries the TMDb API to curate top-rated, "comfort" movies and "bingeable" TV shows based on custom engagement metrics.

Full final report could be found in the [here.](STA_141B_Final_Project_Doherty_Trinh_Mueller_Raygoza.pdf)
## Key Features & Tech
- **Grocery Scraper:** Compares real-time prices at Target vs. Raley’s using Selenium & BeautifulSoup.
- **Entertainment Engine:** Fetches movies/TV via TMDb API and ranks them by "Bingeability" and "Comfort".
- **Data Analysis:** Uses Pandas for data cleaning and Matplotlib for visualization.

## Methodology Highlight
- **Grocery Logic:** Utilized `headless` Chrome drivers to handle Target's dynamic DOM. Implemented a custom search string (`+up+and+up`) to bypass sponsored ads and force generic store-brand results.
- Bingeability Algorithm: We engineered a 0-10 "Binge Score" for TV shows based on two custom metrics:
  1. **Audience Continuation Index (ACI):** Viewer retention from Season 1 to Finale.
  2. **Stream Index:** $$0.5 \cdot \sqrt{Votes} + 0.3 \cdot Pop + 0.2 \cdot \sqrt{FinalePop}$$ to balance hype vs. engagement.

## Results at Glance
- **Savings:** Target is **~57%** cheaper than Raley's for cold medicine.
- **Basket Cost:** A full recovery basket cost **$18.87** at Target vs. **$32.85** at Raley's.
- **Top Pick:** _Stranger Things_ ranked #1 for bingeability due to high audience retention.

## Usage
1. Install Dependencies

``` 
pip install selenium beautifulsoup4 requests pandas matplotlib numpy
```
2. Run Scrapers

[Grocery.ipynb](Grocery.ipynb)

[Movies.ipynb](Movies.ipynb)

[TV_shows.ipynb](TV_shows.ipynb)

## Contributors
- **Alli Doherty:** Grocery data scraping (Target), report synthesis.
- **Quynh Trinh:** Entertainment data (TMDB API), report synthesis, logic constraints.
- **Taige Mueller:** Entertainment data (TV Bingeability Ranking System), TV report sections.
- **Julia Raygoza:** Grocery data scraping (Raley's), abstract & report editing.


