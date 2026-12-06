# Mobile App Review Sentiment (Indonesian App Store + Google Play)

Scraping and analysing user reviews of an Indonesian mobile app to see what users praise and complain about over time. The app name and IDs are removed from the scraper cells.

## Data
- App Store reviews via `app_store_scraper` and Google Play reviews via `google-play-scraper`
- Google Play reviews sliced by period (2019 H2 to 2022)
- 763 reviews after merging

## Pipeline
1. Translate Indonesian reviews to English (`googletrans`) so VADER can score them
2. Clean text, VADER compound score, label Positive (>= 0.05), Negative (<= -0.05), Neutral otherwise
3. Tokenise, stem and lemmatise (English and Indonesian versions kept side by side)
4. EDA: sentiment counts, top words, words unique to each sentiment, sentiment over time, split by user-journey group (Acquisition vs Activation)

## Findings
- 70.0% positive, 23.5% negative, 6.6% neutral (534 / 179 / 50)
- 61% of reviews are about Activation, 39% about Acquisition
- Top words unique to positive reviews: good, easy, friendly, simple, nice

## Limitations
- Sentiment labels come from VADER on machine-translated text, not human labels, so slang and mixed Indonesian/English are scored imperfectly (e.g. "ribet" shows up under positive)
- No supervised model; this is descriptive analysis

## Stack
Python, pandas, app_store_scraper, google-play-scraper, googletrans, vaderSentiment, NLTK, Sastrawi, wordcloud, seaborn, plotly
