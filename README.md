# Hi, I'm Michael Mungai

I use data to answer practical questions about health, food prices and sales, and I turn the results into small web apps anyone can try.

**MSc in Data Analytics, KCA University** · [LinkedIn](https://www.linkedin.com/in/michael-mungai-8429451bb/)

I'm interested in data science roles in industry and academia, and in PhD opportunities.

## Projects

### [Forecasting food prices in Kenya](https://github.com/MungaMich/kenya-food-price-forecasting)

Can a model forecast market prices better than assuming they stay the same? One month ahead, yes, by a little: 7.9% average error against 8.2%. At three and six months, no method clearly could. Most of the markets are around the Kakuma and Dadaab refugee camps, so the results may not hold for all of Kenya.

The app is set up to update every month and score its past forecasts against real prices.

**[Open the app](https://kenya-food-prices.streamlit.app/)** · Python, scikit-learn, GitHub Actions

### [Does weather improve malaria forecasts in Malawi?](https://github.com/MungaMich/malawi-malaria-forecasting)

Not in this test, which covered 27 districts from 2019 to 2023. Recent cases and the time of year cut the error three months ahead by 22% compared with repeating last year's figure, but adding rainfall, temperature and soil moisture gave no clear gain. I also planted weather effects of known size to see what the method could detect, and it could still miss a modest one. The errors are too large for setting medicine stocks on their own.

**[Open the dashboard](https://malawi-malaria-forecasts.streamlit.app/)** · Python, scikit-learn, time series

### [Who is likely to report heart disease?](https://github.com/MungaMich/heart-disease-risk)

Using 17 survey answers, a model finds about three in four people who report heart disease, with about 30% fewer invitations to a check than a rule based on age and sex. I also tested it on US surveys from 2022 and 2025. It kept most of that advantage, but it finds fewer of the cases in women than in men. It is not a medical tool.

**[Open the app](https://heart-check-invitations.streamlit.app/)** · Python, scikit-learn, model evaluation

### [What drives sales at an online store?](https://github.com/MungaMich/electronics-sales)

I cleaned 186,850 rows of sales records and used SQL to answer five business questions. Revenue follows the number of orders, not the size of each order. This is practice data that appears to be simulated, so it shows my method, not a real store.

**[Open the dashboard](https://electronics-sales-dashboard.streamlit.app/)** · SQL, Python, Streamlit

## Tools

Python (pandas, scikit-learn, Matplotlib, Plotly) · SQL · Streamlit · Jupyter · pytest · GitHub Actions
