# Belgian Electricity Market Analysis

Real market data case study built for data science / market analyst applications, using actual day-ahead electricity price data from Belgium.

## What this is

Wanted to build something real instead of another Kaggle-style project. Pulled live day-ahead price data for Belgium from the ENTSO-E Transparency Platform (the official European electricity market data source), analyzed what actually drives price, built and compared a few forecasting models, and added a small LLM layer that turns market news headlines into structured signals.

Not trying to make this look perfect. Some things didn't work as planned (tried pulling real news headlines from RSS feeds, got blocked by bot protection on a couple of sites) and that's documented in the notebook instead of hidden.

## Data source

- **ENTSO-E Transparency Platform API**: free, official source for European electricity market data (prices, generation, load, flows across all EU bidding zones)
- Belgian day-ahead prices, Aug 1–8 2026, 15-minute resolution

## What's in here

1. **Data pull & cleaning**: real API call, timestamp handling, gap checking
2. **Exploratory analysis**: what actually drives price (hour of day vs weekday/weekend)
3. **Forecasting**: three models compared honestly:
   - Naive linear regression (hour as a number): R² ≈ 0.01
   - Linear regression (hour one-hot encoded): R² ≈ 0.75
   - Random Forest: R² ≈ 0.78, best result, no manual encoding needed
4. **LLM layer**: programmatic calls to Groq (Llama 3.3) that convert plain-text market news headlines into structured JSON signals (price direction, driving factor, reasoning)

## Key finding

Hour of day is by far the strongest driver of Belgian electricity prices, a swing of over €150/MWh across the day, versus only ~€11 between weekday and weekend. Prices crash around 1-2pm (solar oversupply) and peak around 9pm (demand still high, solar gone), the "duck curve" pattern common in solar-heavy grids.

## Tools

Python, pandas, scikit-learn, entsoe-py, Groq API, matplotlib

## If I had more time

- Pull live news via a proper news API instead of scraping RSS feeds directly
- Add weather/wind forecast data as a model feature
- Test forecasting further ahead than a single week's held-out data
