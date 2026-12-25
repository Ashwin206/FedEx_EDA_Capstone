# FedEx Logistics: Why Are Shipments Late? (SCMS Delivery EDA)

Video Link to Project : https://drive.google.com/file/d/1Uz8MWkyaPO_uMHHaluCAoOgwCaYo9nCB/view?usp=sharing

This is my third project in the course, after PhonePe and MediBuddy. FedEx gave us a delivery dataset and one simple question: **why do some shipments arrive late, and what can be done about it?**

I went through the data, cleaned it, made 27 charts, tested the client's questions properly, and wrote down what I would suggest to the client.

## The data

- SCMS Delivery History dataset, shared by the client
- 10,324 shipment line items, 33 columns
- 43 countries, 73 vendors, 2006 to 2015
- About USD 1.63 billion worth of goods

## What I did

**1. Cleaning the data**
- About 2,400 Weight and Freight cells had text like `See DN-304 (ID#:10589)` instead of a number. I found the row it points to and copied the value from there. This fixed around 95% of them.
- The file had two different date formats, so I parsed them separately.
- I did not fill in missing freight, weight or insurance values. Guessing them would have created relationships that aren't real.
- New columns I made: delay days, delivery status, lead time, freight per kg, insurance as % of value.

**2. Charts**
27 charts in total (univariate, bivariate and multivariate). Under each one I wrote why I chose it, what it shows, and what it means for the business.

**3. Testing the client's questions**
Chi-square, Fisher exact, Mann-Whitney U and Spearman tests, plus a logistic regression to see what matters after adjusting for other factors.

## What I found

- 61.3% of shipments arrived on time, 27.3% early and 11.5% late. Late ones were 21 days late on average.
- **The fulfilment route matters most.** Shipments from the regional distribution centre (RDC) were late 17.2% of the time, against 5.3% for direct drop. RDC causes 78% of all delays.
- **Truck is not really the problem.** It looks risky overall (16% late), but that is the RDC effect. Direct-drop trucking was late only 1.2% of the time.
- **Ocean is the one slow mode.** Its odds of delay are about 4x those of air, and when it is late it is a median of 31 days behind.
- DR Congo, Mozambique and Zambia are the worst countries, mostly because they rely on the RDC route.
- DDP contracts are late more often than FCA or CIP.
- Insurance is basically 0.15% of order value. Heavier shipments pay more only because they are worth more.
- Field offices look better, but there are only 59 of those shipments, so I wouldn't trust that result.

## What I would suggest to the client

1. Fix RDC replenishment and last-mile trucking first.
2. Add about 30 days of buffer for ocean, or move urgent orders to air.
3. Set delivery dates more carefully. 27% of shipments arrive early.
4. Prefer FCA or CIP over DDP, and keep a watch-list of vendors with high delay rates.
5. Budget insurance as a percentage of value.
6. Track delay rates monthly by country, route and mode.
7. Record weight, freight, shipment mode and PO dates properly.

## Files

| File | What it is |
|---|---|
| `FedEx_EDA_Capstone.ipynb` | The full notebook |
| `SCMS_Delivery_History_Dataset.csv` | The dataset (put it in the same folder) |

## How to run it

1. Clone the repo or download the files.
2. Put the CSV next to the notebook (on Google Colab it will ask you to upload it).
3. Install the libraries if you don't have them: `pip install pandas numpy matplotlib seaborn plotly scipy statsmodels`
4. Open the notebook and run all cells.

The treemap (Chart 25) is interactive, so it only shows up in Jupyter or Colab, not on GitHub's preview.

## Tools used

Python, pandas, NumPy, Matplotlib, Seaborn, Plotly, SciPy, statsmodels

## About me

I'm Ashwin Rathore. I work in IT staffing and business acquisition, and I'm learning business analytics on the side. If you have feedback on this project, I'd be happy to hear it.

[LinkedIn](add-your-link-here)
