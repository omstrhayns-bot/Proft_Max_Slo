
#Proft_Max_Fast_&_Slo
ECON 3015A | Programming for Economics and Analytics
Cal Poly | Fall 2026

## Project Overview
I want to investigate how a small fast-casual restaurant in San Luis Obispo can make monthly pricing ingredient purchasing decisions while maximizing its total cash. This is important because I think that multiple people, including myself, like to look at the prices on the menu before deciding to purchase only to notice that the prices have increased since the last time you ate there. The natural question then becomes “why.” I aim to see if the prices we are faced with today at restaurants are due to inflation or business raising prices under the guise of inflation. This will first be investigated by making up a firm and attempting to maximize its profits.

## Data and Methodology
My data consists of demand constraints like total demand and popular months; and financial constraints like maximum cash and the costs faced in the imaginary fast casual market. It then is allowed to decide what price and order quantity to choose when it is faced with these constraints in order to maximize the profit. The computational method of profit maximization in this program relies on three functions. The first function determines what the demand should be for a particular month by evaluating an equation that consists of the month, demand shock, and prices. The second function takes the month, cash, price, order, shock and returns sales, profit, and next cash for that particular month. The third function calculates what our restaurant's retained earnings are. The model uses these functions to backwardly induce pricing and order decisions in order to maximize profit.

## My Contribution

-I changed the base demand to 12000. It reflects how cal poly has a non-student populaiton at around 20K.  Local resturants typically condier 75-100% of people in a 5 mile riadus demograpic as in the parket so I did around 90% and only took 75% because I dont think all people go to retuarnts consistently the 18k base demand target with non-calpoly residents between asges (18-54).

-I expanded the amount of orders that can be ordered to the maximum demand that is allowed by the given constraints, because I want the orders to be anything from 0 to the max demand.

-I expanded the maximum cash to 200000 as it is less restrictive

-Since ingredient costs make up around 35% of price, I made the refrence price 20
reference_price = 20

## Results
The code finds that for a calendar year, given the conditions, the pricing and ordering behavior that seems to maximize the profit varies the price and order. It had the pricing behavior steadily increasing while increasing the order amount sharply in the 11th and 12th month. It ultimately yielded an ending cash balance of $201600 

## Conclusions and Limitations
 The main economic implications seems to imply that operating at an initial loss to later charge the maximum possible price, is the best strategy for a restaurant in the fast-casual market that faces predictable, swings in demand. I would be very wary of this conclusion because I think the algorithm was restricted in its maximization.
An important limitation to talk about is that there is no data that really represents the ingredient cost for restaurants in Slo. The functional form for them is also different because I imagine ingredient costs change with what is being served and how much. The prices are also restrictive as the algorithm seems to hit the upper threshold. The same thing actually happens with the maximum earning value, so the pricing behavior given the conditions are most likely different if it wasn't restricted by price and final balence maximums

For future analysis the code will benefit from a computer with increased computing power to allow for a larger cash maximum and pricing data that allows for more possible prices. More accurate ingredient data for the target population would also improve our understanding.

## Project Resources

- [Jupyter Notebook](http://localhost:8888/lab/tree/F_Omster%20Haynes%20ECON_3015A_Final_Project_Template.ipynb)

  
- [Original Project]([insert-original-project-URL](https://docs.google.com/document/d/1vzFnTrC6T81F11fWAc8MoxEzqkmmhOJ6/edit?usp=sharing&ouid=114940838867036214371&rtpof=true&sd=true))

  
- [Data Source](Cal Poly — Facts and Figures](https://www.calpoly.edu/about/facts-and-figures) | Reports **23,245 undergraduate and graduate students in fall 2025**. Provides the student-population figure used to describe the potential student market. Enrollment does not directly measure restaurant customers or students living within city limits. |
  
| [Tango Analytics — The Retailer’s Guide to Trade Area Analysis](https://tangoanalytics.com/blog/trade-area-analysis/) | Explains trade areas and provides illustrative **3-, 5-, and 7-minute driving zones**. Describes trade areas accounting for approximately **60%–75% of sales**, while emphasizing that boundaries vary by business and location. |
| [SegmentSpot — Trade Area Analysis](https://segmentspot.com/trade-area-analysis/) | Provides general customer-distribution guidelines: **55%–70% primary**, **15%–25% secondary**, and **10%–20% tertiary**. These inform geographic demand assumptions but are not measured customer shares for San Luis Obispo restaurants. |
| [PassBy — Trade Area Analysis Methods, Tools, and Step-by-Step Guide](https://passby.com/blog/trade-area-analysis-methods/) | Explains radius, drive-time, and customer-origin methods. Describes using customer data to identify areas generating **60%–80% of sales**. Provides background on estimating a restaurant’s geographic market. |
| [Geod — Trade Area Analysis for Retail Site Selection](https://www.geod.app/blog/trade-area-analysis) | Lists a **7–12 minute primary drive-time area** as an example for fast-casual restaurants. Provides background for choosing a travel-time boundary around a proposed location. |
| [U.S. Census Bureau — Population by Age, Table K200104](https://data.census.gov/table/ACSSE2025.K200104?g=1600000US0668154) | The population-by-age source referenced in the initial market research. Its age categories provide a framework for describing potential customer groups. The previously quoted local population counts were not independently verified. Age alone does not identify student status or fast-casual purchasing. |
| [Hoeck and Renkin (2024) — Demand Shocks and Prices: Micro Evidence and Macro Implications](https://www.christianphoeck.com/uploads/Hoeck_demand_shocks_and_prices.pdf) | Studies how demand shocks affect prices and output among Danish manufacturing firms. Provides economic background for investigating pricing responses to demand changes, rather than restaurant-specific estimates. |
| [Döpper et al. (2023) — Rising Markups and the Role of Consumer Preferences](https://www.hbs.edu/ris/Publication%20Files/22-025_bb01bb75-c0c9-4b73-8a2a-c351e4b01232.pdf) | Studies U.S. consumer products and connects consumer price sensitivity, costs, and markups. Provides background for investigating different price-sensitivity assumptions, rather than a specific estimate for San Luis Obispo restaurants. |)

*This project was completed as part of ECON 3015A at California Polytechnic State University.
