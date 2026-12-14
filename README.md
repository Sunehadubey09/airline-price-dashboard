# Airline Ticket Price Analysis: Tableau Dashboard

An interactive Tableau dashboard showing how Indian domestic flight prices vary by airline, booking window, departure and arrival time, route and travel class, built for a marketing manager comparing prices.

**[View the live dashboard on Tableau Public](https://public.tableau.com/app/profile/suneha.dubey4450/viz/AirlineTicketPriceAnalysis_17972343472670/AirlineTicketPriceAnalysis)**

## Data
300,153 flights between 6 Indian metro cities: airline, source and destination, departure and arrival time slot, stops, class, duration, days left before departure, and price (₹). [Source: Kaggle, Flight Price Prediction](https://www.kaggle.com/datasets/shubhambathwal/flight-price-prediction)

## Questions answered
| Question | Finding |
|---|---|
| a) Does price vary with airline? | **Yes.** In Economy, AirAsia is cheapest (₹4,091 average) and Vistara most expensive (₹7,807). Only Vistara and Air India sell Business class. |
| b) Effect of booking 1–2 days before departure? | **Economy fares about triple:** ₹14,613 one day before vs ₹4,919 for 30+ days ahead. Prices climb steeply inside about 15 days. |
| c) Departure and arrival time? | A moderate effect. Late-night departures are cheapest (₹4,785) and morning departures most expensive (₹7,119). |
| d) Source and destination? | Flights from or to **Kolkata** are the most expensive. Kolkata → Chennai is the priciest route (₹8,012) and Mumbai → Hyderabad the cheapest (₹5,775). |
| e) Economy vs Business? | Business costs about **8× more** (₹52,540 vs ₹6,572 average). |

## Design choices
- **Average, not sum,** of price everywhere. Sums only reflect flight counts.
- **Classes kept apart.** Business is only sold by 2 airlines, so mixing classes would make those airlines look expensive. The time and route heat maps use Economy fares only.
- **Days left as a continuous axis,** to show the price curve as departure approaches.

**Tools:** Tableau Public (web authoring), Python (pandas) for checking the figures
