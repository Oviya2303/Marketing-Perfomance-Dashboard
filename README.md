# Marketing Performance Dashboard (Home Retail)

An interactive dashboard that helps a retail marketing team see which channels and campaigns bring in revenue, orders, and new customers, and how well each one converts.

Live Dashboard: https://oviya2303.github.io/Marketing-Perfomance-Dashboard/

---

## Business Questions

- Which channels and campaigns generate the most revenue and orders?
- Which channels convert visitors into buyers most effectively?
- Where do new customers come from, and which channels mainly serve existing customers?
- How did performance change from 2024 to 2025?

## Dataset

- **Type:** Simulated marketing data created for portfolio practice (not real company data)
- **Size:** 5,117 daily rows, 8 columns
- **Period:** Jan 2024 to Dec 2025
- **Coverage:** 7 channels, 8 campaigns, UAE market, amounts in AED
- **Columns:** Date, Channel, Campaign, Impressions, Clicks, Orders, Revenue, New Customers

**Channels:** Google Search, Meta (FB/IG), TikTok, Influencers, Display, Email, WhatsApp/SMS
**Campaigns:** Always On, Ramadan Sale, Eid Offers, Summer Sale, Back to Home, New Collection, White Friday, Shopping Festival

## Tools Used

| Purpose | Tool |
|---|---|
| Data preparation | [SQL / Power Query / Big Query Export] |
| Data model and measures | [Power BI (DAX)] |
| Visualization | [Power BI] |
| Version control | Git, GitHub |

## KPIs

| KPI | Definition |
|---|---|
| Attributed Revenue | Sum of Revenue |
| Orders | Sum of Orders |
| Average Order Value (AOV) | Revenue / Orders |
| New Customers | Sum of New Customers |
| Click-Through Rate (CTR) | Clicks / Impressions |
| Conversion Rate (CVR) | Orders / Clicks |
| New Customer Share | New Customers / Orders |

## Key Findings

**Overall:** AED 25.48M in revenue from 68,154 orders over two years, with an average order value of AED 374 and 27,881 new customers (40.9% of orders).

1. **Growth is strong.** 2025 revenue reached AED 13.75M, up 17.3% on 2024, and orders grew 19.0%. Average order value dipped 1.5% (AED 376.86 to AED 371.30), so growth came from volume, not bigger baskets.
2. **Google Search leads.** It brings in 27.5% of revenue, followed by Email (20.1%), WhatsApp/SMS (18.8%), and Meta (15.8%). Email and WhatsApp/SMS together generate 38.9% of revenue.
3. **Some channels convert far better than others.** Google Search (3.65%), Influencers (3.48%), and WhatsApp/SMS (3.24%) convert best. TikTok (1.12%) and Display (1.17%) convert worst, against an overall rate of 2.27%.
4. **Paid social finds new customers, owned channels serve existing ones.** TikTok (70.2% of orders from new customers), Influencers (64.7%), and Meta (60.3%) acquire. Email (15.0%) and WhatsApp/SMS (12.1%) mostly drive repeat purchases.
5. **TikTok is the fastest-growing channel.** Its revenue grew 90.7% year over year, ahead of WhatsApp/SMS (+28.7%) and Influencers (+18.4%). Display fell 25.6%.
6. **White Friday converts best.** Its conversion rate is 2.75% compared with 2.27% overall. Always On drives 31.2% of revenue and Summer Sale 22.5%, though campaigns run for different lengths, so conversion rate is the fairer comparison.

## Recommendations

- Protect and grow the high-converting channels (Google Search, Influencers, WhatsApp/SMS).
- Keep using TikTok and Meta to bring in new customers, then move those customers into Email and WhatsApp/SMS for repeat sales.
- Review Display: it has the lowest revenue share, a low conversion rate, and a declining trend.
- Use White Friday's approach (offers and creative) as a template for other campaigns.
- Look for ways to lift average order value, for example bundles and minimum-spend offers.

## Dashboard Features

- 6 KPI cards with year-over-year change
- Revenue share by channel
- Conversion rate by channel (below-average channels highlighted)
- New customer share of orders
- Auto-generated insights that update with the filters
- Channel scorecard and campaign leaderboard
- Filters: year, channel, campaign

## Repository Structure

```
├── data/            # marketing_data_sample.csv
├── dashboard/       # index.html
├── images/          # dashboard screenshots
└── README.md
```

## Limitations

- The data is simulated, so findings illustrate the analysis method, not real business results.
- Revenue is attributed by channel without a full multi-touch attribution model.

## Author

Oviya T

Data Analyst

linkedin.com/in/oviya-t | oviyat001@gmail.com
