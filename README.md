# Seattle Airbnb: Short-Term and Long-Term Rental Analysis (2021-2023)
Exploratory and spatial analysis of short-term and long-term Airbnb rental markets in Seattle (2021–2023) using R and ArcGIS.


### Why This Project 
Seattle was the first city I arrived in when I came to the United States for school. I also lived in Bellevue for two months in an apartment booked through Airbnb, where the entire unit was managed by Zeus, a professional property management company. During that stay, I noticed that the monthly rate was only about $300 higher than comparable units available for lease in the same building. When booking the accommodation, I also compared the unit with similar long-term listings offered by individual residential hosts and found that those residential options were often priced even higher.

Given that Seattle is both a major tourism destination and a hub for large corporations, demand for both short-term and long-term rentals is likely to be strong. This inspired me to explore Airbnb rental patterns in Seattle for my second project.

## Data
The dataset **Listings** was downloaded from Kaggle: [Inside AirBnB - USA](https://www.kaggle.com/datasets/konradb/inside-airbnb-usa) (originally sourced from Inside Airbnb Seattle) in January 2026. The dataset is no longer available directly from Inside Airbnb due to its seasonal data updates.

The dataset originally contained 5,113 listings and 19 variables describing listing characteristics, including price, location, neighborhood, host information, and reviews. After removing hotel rooms, inactive listings, and records with missing or zero values, and filtering listings by last review date to the three-year period from 2021 to 2023, 4,891 observations remained for exploration and analysis. To examine differences between short-term and long-term rentals, a new variable `stay_type` was created based on minimum-night requirements. Listings with a minimum stay of fewer than 30 nights were classified as short-term rentals, while those requiring 30 nights or more were classified as long-term rentals.

The **Short-Term** dataset focused on Seattle's short-term rental regulations, which require hosts to obtain a short-term rental (STR) license to operate. A host may operate up to two units under one license, and one of the two units must be the host's primary residence. For more details, please refer to [Seattle Short-Term Rentals](https://www.seattle.gov/business-regulations/short-term-rentals#strdefinition).

To capture this, I created a variable `compliance` to flag licenses associated with more than two units as "violation", those with two or fewer listings as "legal", and listings with no license as "no_license".

The **Long-Term** dataset also examined operators, but from a different perspective. Unlike short-term rentals, long-term rentals are not subject to the same operator licensing and two-unit restrictions in Seattle. However, the market includes many professional management companies operating corporate and furnished rental properties. Therefore, I created a variable `host_type` to classify units managed by professional companies as "corporate" and units managed by individual hosts as "residential".


## Exploratory Data Analysis (EDA)

The primary goal of the EDA is to understand how operator types across different stay types are associated with median rental prices in the Seattle Airbnb market. The first part takes a glance at the overall composition of the Seattle Airbnb market. The second and third parts specifically analyze the long-term and short-term markets, focusing on entire home/apartment listings only. The fourth part of the EDA explores whether longer stays are associated with lower prices by comparing monthly rates across short-term and long-term entire home/apartment stays.


### At a Glance

With 78.9% of listings classified as short-term and 87.2% listed as Entire Home/Apt, these plots show that entire home/apartment short-term rentals dominate the Seattle Airbnb market. In particular, the Entire Home/Apt room type accounts for the majority of both long-term and short-term listings, at 86.2% and 87.5%, respectively. This indicates that entire home/apartment accommodations represent the dominant listing type across both rental markets, suggesting a strong presence of private accommodations in Seattle's Airbnb supply.


<img width="495" alt="stay_type_distribution" src="https://github.com/user-attachments/assets/4b15795b-31b2-4544-b396-b28f476355d3" />


<img width="503" alt="room_type_distribution" src="https://github.com/user-attachments/assets/9d03f2e7-332e-40f8-a6f4-47eff7274164" />


Interestingly, the top neighborhoods for Airbnb listings, both overall and across stay types, are concentrated in ***Other Neighborhoods***, ***Capitol Hill***, ***Downtown***, and ***Central Area***. Among these, ***Downtown***, ***Capitol Hill***, and ***Central Area*** together account for around 30% of total listings and are located in Seattle’s urban core, which functions as the city’s primary tourism and business hub. By contrast, ***Other Neighborhoods*** accounts for approximately 21% of total listings and consists of numerous residential districts located farther from Seattle’s urban core, representing a segment focused on local accommodation.

Apart from these top neighborhoods, ***West Seattle*** accounts for approximately 8.1% of listings among the top five short-term neighborhoods, whereas the ***University District*** accounts for 7% of listings among the top five long-term neighborhoods. These two neighborhoods represent different market segments: ***West Seattle*** functions as an alternative to the urban core with a more suburban character, while the concentration of student populations in the ***University District*** may help explain its higher share of long-term listings.


<img width="480" alt="top_5_neighborhood" src="https://github.com/user-attachments/assets/1ed867e9-735f-4ca1-8686-c1695d424a71" />


<img width="520" alt="lt st_top_5_neighborhood" src="https://github.com/user-attachments/assets/a02bfedd-59b6-41f1-8f74-299728fe6cbd" />



### Short-Term


With 86% of short-term entire home/apartment listings classified as legal, the majority fall within Seattle's licensing limit of no more than two listings per license. Indeed, the distribution of the top five short-term neighborhoods with the highest share of legal listings is identical to that of the overall top five short-term neighborhoods, largely because legal listings make up the majority of the short-term market. Similarly, the top neighborhoods with the largest share of violation listings also closely mirror the overall short-term distribution, suggesting that violation listings are not concentrated in a single part of Seattle but are distributed across neighborhoods. One exception is ***Queen Anne***, which appears among the top five neighborhoods for violation listings but not among the top five for legal listings.

<img width="500" alt="st_compliance_distribution" src="https://github.com/user-attachments/assets/5197dede-d710-4037-896a-090fed324ca2" />


<img width="500" alt="top5_nb_compliance_type" src="https://github.com/user-attachments/assets/1a9ecd27-d69e-4d14-85ac-20000c129cc3" />



In terms of nightly pricing, violation listings have a slightly lower median rate than legal listings ($134 vs. $141), but a noticeably higher mean rate ($192 vs. $170). This larger difference between the mean and median ($58.2 vs. $29.1) reflects stronger right-skewness among violation listings.


As shown in the boxplot, both groups have very similar central distributions, with comparable medians, interquartile ranges (IQRs), and upper whiskers. The main difference appears in the upper tail. While legal listings show a dense cluster of high-price outliers, violation listings display more extreme and unevenly spaced high-price outliers. Overall, both groups price their typical units similarly, but violation listings include a subset of exceptionally high-priced properties that pull their average rate upward.



<img width="350" alt="st_cr" src="https://github.com/user-attachments/assets/24a25c36-a0b0-4dfd-a3c2-a3d570b19053" />


<img width="700" alt="boxplot_compliance_type" src="https://github.com/user-attachments/assets/4eba5ce5-dab1-4a01-b9a3-a3c7a5ddc6a6" />


Comparing pricing across the top five short-term entire home/apartment neighborhoods, median nightly rates in ***Other Neighborhoods***, ***West Seattle***, ***Capitol Hill***, and ***Central Area*** are closely clustered between $129 and $136. ***Downtown*** has the highest median rate at $157, along with the smallest mean–median gap (+$19). By contrast, ***Other Neighborhoods*** has the lowest median rate at $129 and the strongest right-skewness, reflected in the largest mean–median gap (+$40), followed by ***West Seattle*** (+$32), ***Capitol Hill*** (+$31), and ***Central Area*** (+$22).


Overall, the boxplots show that all five neighborhoods have similar central price distributions, IQRs, and whisker lengths. While ***Downtown*** sits at a slightly higher price point, the main differences lie in the outlier tails. ***Central Area*** and ***West Seattle*** have relatively fewer high-price outliers, although some listings extend beyond $400 per night. ***Downtown*** and ***Capitol Hill*** share similar patterns, each showing a single extreme outlier above $500 per night with sparse points below that mark. Meanwhile, ***Other Neighborhoods*** shows the densest cluster of premium outliers, with several properties extending well beyond $500 per night.


<img width="350" alt="st_nb_cr" src="https://github.com/user-attachments/assets/871803d2-8edf-4622-9d4a-ad1331ee1c1a" />


<img width="700" alt="st_boxplot_top5_nb" src="https://github.com/user-attachments/assets/86209cff-6c54-48bf-b9ad-ff4bfdca1aad" />




### Long-Term

With 76.2% of total long-term listings operated by residential hosts and 23.8% managed by professional companies such as Blueground, Seattle’s long-term entire home/apartment Airbnb market is dominated by residential host listings. Interestingly, listings operated by professional management companies are concentrated in and around Seattle’s urban core, including ***Downtown***, ***Capitol Hill***, ***Cascade***, ***Interbay***, and ***Central Area***. In contrast, listings operated by residential hosts are more concentrated in residential districts, such as ***Other Neighborhoods***, ***University District***, and ***West Seattle***, while also appearing in urban areas, including ***Capitol Hill***, ***Downtown***, and ***Queen Anne***.


<img width="500" alt="prop_lt_host_type" src="https://github.com/user-attachments/assets/5b32a8e1-605b-4d33-a761-4357da7f8ae3" />


<img width="500" alt="top5_nb_host_type" src="https://github.com/user-attachments/assets/08df23ad-0efe-4711-b2a4-82b6e0d1149b" />

In terms of monthly pricing, corporate listings managed by professional companies have higher average and median rates than residential listings. However, residential listings show greater right-skewness (+$852 vs. +$630), indicating a larger gap between typical monthly prices and the average due to high-priced outliers.


The boxplot clearly reflects this pattern. Both groups have very similar interquartile ranges (IQRs), although corporate listings sit at a slightly higher median rate. The main difference lies in the upper tail. Corporate listings occasionally exceed $7,500 per month but rarely cross $10,000. In contrast, residential listings show a much denser cluster of extreme outliers, with multiple properties extending beyond both $7,500 and $10,000 per month.



<img width="350" alt="lt_cr" src="https://github.com/user-attachments/assets/6b80fed0-5dc9-4bf1-8a13-a75420868deb" />


<img width="700" alt="lt_boxplot_host_type" src="https://github.com/user-attachments/assets/b947a01c-91f8-473b-94fd-a48c2c1ae233" />


Among the top long-term stay neighborhoods, ***University District*** has the lowest median and mean monthly rates, with the smallest mean–median gap (+$404). By contrast, ***Central Area*** records the highest median and mean monthly rates and the strongest right-skewness, reflected in the largest mean–median gap (+$1,377), followed by ***Capitol Hill*** (+$1,262), ***Other Neighborhoods*** (+$928), and ***Downtown*** (+$631). 

Compared to the short-term market, where boxplots are fairly uniform across neighborhoods, long-term boxplots show much greater variation in their spreads, whisker lengths, and outlier patterns.

First, ***Capitol Hill***, ***Downtown***, and the ***University District*** show relatively few extreme outliers, despite differences in their medians and IQRs, indicating fewer exceptionally high-priced listings

Second, while ***Central Area*** appeared relatively stable in the short-term market, it displays a different pattern in the long-term market. It not only has the highest median monthly rate and the widest IQR, but its upper whisker also extends all the way to the $10,000 chart limit.

Finally, while ***Other Neighborhoods*** showed a dense cluster of premium outliers in the short-term market, its long-term market displays only a modest cluster of outliers below $10,000 per month.


<img width="350" alt="lt_nb_cr" src="https://github.com/user-attachments/assets/9390aed8-8945-4141-83b6-b44dec94087c" />


<img width="700" alt="lt_boxplot_top5_nb" src="https://github.com/user-attachments/assets/f67b3329-6e2b-498f-aaf7-5eb656fa39ea" />




### Monthly Rate Comparison: Short-Term vs. Long-Term


The final part of the EDA provides a straightforward and practical comparison between short-term and long-term monthly rates for entire home/apartment listings. As shown in the grouped bar chart, the estimated monthly cost of staying in a short-term listing is higher than that of a long-term listing across all four neighborhoods. However, this gap may not be as large in practice as the chart suggests, because short-term hosts often offer discounts for longer stays, especially for bookings around two to four weeks. Based on hosts' own discussions and reported experiences, discounts of around 10% to 30% are not uncommon when guests negotiate directly with hosts for longer stays.

I would still not conclude that staying longer in a short-term listing will necessarily become cheaper than renting a long-term unit, since the final price depends on booking timing, the host's decision, and the specific discount offered. Even so, the chart suggests that the difference between short-term and long-term monthly pricing may be smaller than expected in some neighborhoods. This is especially true in ***Central Area***, where the two monthly rates are nearly identical. Under these conditions, guests who are able to negotiate longer-stay discounts may secure relatively lower prices for extended stays in short-term accommodations.




<img width="600" alt="monthly_rate_ltst_comparison" src="https://github.com/user-attachments/assets/c2c6077f-d25c-4235-961e-98102386dc3d" />




### Summary


Overall, pricing patterns differ substantially between long-term and short-term entire home/apartment listings, especially across neighborhoods. For **long-term** listings, the logic of “location, location, location” does not appear to be strongly associated with pricing patterns. Specifically, ***Downtown***, Seattle’s urban core and primary destination for both tourism and business travel, presents a more stable pricing structure than both nearby urban neighborhoods and more suburban districts, which tend to show more outliers. In addition, while corporate listings managed by professional companies have higher monthly rates than those operated by local residential hosts, they also exhibit fewer outliers and weaker right-skewness. This suggests that prime location alone may not be the central driver of long-term pricing, while amenities, listing characteristics, and the local living environment may also contribute to pricing differences.


For **short-term** listings, the logic of “location, location, location” appears to apply more clearly than it does in the long-term market. Unlike long-term pricing, where ***Downtown*** shows a more stable structure than surrounding neighborhoods, higher-priced short-term listings can be found in both the urban core and suburban residential districts. This suggests that short-term pricing may reflect at least two different groups of customers. One group likely prioritizes prime location and especially values proximity to business districts, tourist destinations, and transit to maximize convenience during a brief stay. Another group may place greater value on amenities, neighborhood character, and local experience, particularly if they are staying slightly longer or traveling by car. Under this pattern, higher short-term prices are not driven by location alone, but also by the appeal of distinctive neighborhood settings and host-specific amenities. Additionally, the high share of legal listings and similar median prices across legal and violation groups suggest that Seattle's licensing regulations have helped maintain a largely compliant short-term rental market with relatively stable pricing.



## Modeling


### Objective

In the previous section, the EDA explored how neighborhoods and host types are associated with pricing patterns and market structure across short-term and long-term listings. In the modeling section, the analysis shifts toward estimated turnover rates, which serve as an indicator of booking frequency, to examine which factors may be associated with listing activity. Given the limited listing-specific information available in the dataset, particularly details on rooms and amenities, price prediction models are likely to have limited explanatory power. Therefore, multiple linear regression is applied to examine the relationship between turnover rates and potential explanatory factors, providing further insight into the market structure explored in the EDA.


### Methodology 


According to Inside Airbnb's "San Francisco Model", a 50% review rate is used to convert monthly reviews into estimated bookings. This assumption was selected as an approximate midpoint between the 72% review rate referenced in San Francisco policy analysis and the 30.5% rate used by the Budget and Legislative Analyst's Office, which also referenced the New York Attorney General's report ([Inside AirBnB - Data Assumptions](https://insideairbnb.com/data-assumptions/)). For long-term listings, a lower assumed review rate of 35% is applied as my own modeling choice, reflecting the possibility that long-term guests are less likely to leave reviews. Separate variables are created for short-term and long-term listings to calculate their respective estimated monthly turnover rates.

Additionally, to examine how host professionalization is associated with estimated turnover rates, a new variable is created to classify hosts with only one listing as "casual", hosts with two to three listings as "typical", and hosts with more than three listings as "professional". Since 87.2% of listings are classified as Entire Home/Apt, the modeling focuses exclusively on this room type.


- **Dependent Variables:**
  - **Short-Term Listings (50% assumed review rate):** `est_tvr`

    > Estimated Bookings = `reviews_per_month / 0.50`

  - **Long-Term Listings (35% assumed review rate):** `est_tvr_con`

    > Estimated Bookings = `reviews_per_month / 0.35`




- **Independent Variables:**

  - **short-term:** `compliance`, `price`, `neighbourhood_group`, `host_level`, `number_of_reviews`, `availability_365`, `year`, `minimum_nights`, `number_of_reviews_ltm`

  - **long-term:** `host_type`, `price`, `neighbourhood_group`, `host_level`, `number_of_reviews`, `availability_365`, `year`, `number_of_reviews_ltm`


**1. Multiple Linear Regression**


The first step was to estimate two multiple linear regression models using the prepared datasets for short-term and long-term listings, respectively. With estimated turnover rate as the dependent variable, the models examine whether and how the selected independent variables are statistically associated with estimated turnover rates, as well as the overall explanatory power of each model.


**2. Variance Inflation Factor (VIF)**


The second step was to assess multicollinearity using the Variance Inflation Factor (VIF), as more than five independent variables were selected and potential correlations among them could affect the stability and interpretation of coefficient estimates.


**3. Robust Standard Errors (Robust SE)**


The final step was to test for heteroskedasticity and apply robust standard errors to improve the reliability of coefficient inference under potential non-constant error variance.


### Results


**1. Multiple Linear Regression**


***Short-Term***



<img width="600" alt="ST_MODELING" src="https://github.com/user-attachments/assets/2cdc5d16-ac14-465e-bb16-d38bd766add7" />


This multiple linear regression model explains a substantial share of the variation in estimated turnover rate, with an R² of 0.722. Among the selected predictors, **price** is negatively associated with estimated turnover rate, suggesting that higher-priced listings tend to have fewer estimated monthly bookings. Meanwhile, higher **minimum-night** requirements and greater **availability** are also associated with lower estimated turnover. By contrast, both **number of reviews** and **number of reviews in the last 12 months** are strongly and positively associated with estimated turnover rate, reflecting the close relationship between review activity and the estimated booking measure. The positive coefficient on **year** also suggests that estimated turnover increased over the study period from 2021 to 2023. Neither **compliance status** nor **host professional level** shows a statistically significant association at the 5% level, although both have marginal associations at the 10% level. In terms of **neighborhood group**, only a limited number of neighborhoods show statistically significant differences relative to the reference neighborhood, and all these effects are negative. Overall, the model suggests that estimated turnover is more closely associated with listing-level activity measures and characteristics than with compliance status or broad neighborhood location.



***Long-Term***



<img width="600" alt="LT_MODELING" src="https://github.com/user-attachments/assets/11e212ad-6c6e-4a28-be3c-496fb4c5054b" />


This multiple linear regression model explains a substantial share of the variation in estimated turnover rate, with an R² of 0.829. Compared with corporate hosts, **residential hosts** show a strong and statistically significant positive association with turnover rate, indicating that locally operated long-term listings may turn over more frequently than corporate-managed ones. In contrast to the short-term model, **price** shows no statistically significant association with turnover rate, even though pricing is a key factor in the short-term market. Similarly, **availability** and **year** show no statistically significant associations in the long-term model. However, both **number of reviews** and **number of reviews in the last 12 months** remain strongly and positively associated with turnover rate, highlighting the close relationship between review activity and listing turnover in both short-term and long-term listings. In terms of **neighborhood group**, only the University District shows a statistically significant difference, with a negative association, suggesting that neighborhood location may play a more limited role in the long-term market once other listing characteristics are taken into account. Finally, while host **professional level** plays only a limited role in the short-term model, **professional hosts** show a positive and statistically significant association with estimated turnover rate in the long-term model.


**2. Variance Inflation Factor (VIF)**


***Short-Term***


<img width="1000" alt="ST_VIF" src="https://github.com/user-attachments/assets/5da249d0-9b20-434b-88d6-9a671d7b761c" />




***Long-Term***


<img width="1000" alt="LT_VIF" src="https://github.com/user-attachments/assets/f6b3638b-96c9-409f-9259-79c723e34972" />



The VIF test indicates that neither the short-term nor long-term model has serious multicollinearity issues, as all values remain below 5. Specifically, VIF values range from 1.04 to 3.28 in the short-term model and from 1.13 to 4.30 in the long-term model, suggesting that multicollinearity is unlikely to substantially inflate the variance of coefficient estimates.



**3. Robust Standard Errors (Robust SE)**


***Short-Term***


<img width="600" alt="ST_ROBUST" src="https://github.com/user-attachments/assets/64803d68-d80c-495b-b8b2-93a03c249439" />



***Long-Term***


<img width="600" alt="LT_ROBUST" src="https://github.com/user-attachments/assets/7a51d153-6fa8-49aa-a336-cabaf192e496" />


Comparing the robust standard error results with the original regression models shows slight changes in standard errors and some significance levels, which are expected when robust standard errors are applied. The coefficient estimates remain unchanged, and the main findings are largely consistent across both short-term and long-term models. This suggests that adjusting for potential heteroskedasticity does not substantially alter the overall conclusions, and the main relationships identified in both models remain broadly stable.


### Summary 


Overall, the two multiple linear regression models indicate that review activity is strongly associated with estimated turnover rate in both rental markets. In the short-term model, **compliance status** shows no statistically significant association with turnover, consistent with the EDA finding that legal and violation listings have similar central pricing patterns. In addition, **price** and **minimum nights** are negatively associated with turnover, while **year** shows a strong positive association, suggesting that short-term booking activity increased over the 2021–2023 study period. In contrast, **price** and **year**, which show stronger associations with short-term turnover, have no statistically significant associations in the long-term model. Similarly, **availability** plays no significant role, suggesting that estimated booking activity in the long-term market is less associated with these listing characteristics. What appears to matter more is who operates the accommodation. In particular, **residential host type** shows a strong positive association with estimated turnover, indicating that locally operated long-term listings may turn over more frequently than corporate-managed ones. Interestingly, the turnover results differ from the pricing patterns observed in the EDA: corporate listings show more stable pricing but lower estimated turnover, while residential listings display greater price variation and higher estimated turnover.


## Spatial Analysis (ArcGIS)

The spatial analysis was conducted in ArcGIS Online, exploring how short-term and long-term listings are distributed across Seattle’s neighborhoods through compliance status among short-term listings, host types among long-term listings, and separate pricing heatmaps for the two rental markets.


**Distribution of Short-Term and Long-Term Listings**


<img width="1000" alt="st_lt_overall_com" src="https://github.com/user-attachments/assets/ba9f7972-6c38-470d-98e4-ad9fa53f76ac" />


As shown in the map, the red dots representing short-term listings are visibly denser and more widely distributed across Seattle’s neighborhoods. In particular, they are more heavily concentrated in northern Seattle, both within and around the urban core and in nearby neighborhoods beyond it. The yellow dots representing long-term listings display a broadly similar distribution, with a stronger concentration in the urban core and northern neighborhoods, but noticeably lower overall density.


### Short-Term 


**Distribution of Compliance Status**

<img width="1000" alt="st_compliance _com" src="https://github.com/user-attachments/assets/1d650880-eaf8-48da-ae78-a23e4146b356" />


This compliance-status map highlights the spatial distribution of "violation" and "no_license" listings. The red dots representing "violation" listings are most heavily concentrated in the northern part of the Other Neighborhoods group adjacent to the urban core, as well as in central Seattle, including Downtown, Capitol Hill, and Central Area. However, these listings are also widely distributed across Seattle’s neighborhoods rather than being limited to those areas. Very few "no_license" listings, represented by black dots, are visible on the map, although a small cluster can be observed in Downtown, with a few additional points appearing around the edges of the mapped area. Meanwhile, legal listings, represented by yellow dots, make up the majority and are widely distributed across Seattle’s neighborhoods, consistent with the EDA findings.


**Distribution of Pricing**


<img width="1000" alt="st_heatmap" src="https://github.com/user-attachments/assets/cc2b6429-b666-4fdd-bc5b-3c79a1f9bf02" />



The pricing heatmap shows that the highest nightly rates are most heavily concentrated in Downtown, although high-priced listings can also be found around Seattle’s urban core, including Capitol Hill, Central Area, Queen Anne, Interbay, and the northern part of the Other Neighborhoods group.


### Long-Term 



**Distribution of Host Type**



<img width="1000" alt="lt_host_type_com" src="https://github.com/user-attachments/assets/9bb994d5-568d-47f2-ad67-cfa922762ff5" />



The map highlights the distribution of corporate listings managed by professional companies, represented by red house markers. These listings are heavily concentrated in Seattle’s urban core, including Downtown, Capitol Hill, and Central Area, as well as in the northern part of the Other Neighborhoods group adjacent to the urban core. Meanwhile, residential listings, represented by yellow dots, are more broadly distributed across Seattle’s neighborhoods, although small clusters can also be observed in the University District and Capitol Hill.


**Distribution of Pricing**

<img width="1000" alt="lt_heatmap" src="https://github.com/user-attachments/assets/501e3927-b91d-421b-aaca-201f09b7d277" />


This heatmap presents a very different spatial distribution of pricing from the short-term market, with the highest monthly rates concentrated across central Seattle and its urban-core neighborhoods, as well as in the University District and the northern part of the Other Neighborhoods group near the urban core. High monthly rates are not limited to northern Seattle, but also appear in several clusters in southern neighborhoods, including West Seattle and Beacon Hill.



## Summary

While this analysis is subject to data limitations regarding listing-specific amenities and unit details, the findings offer valuable regulatory and market insights. From a regulatory perspective, the findings suggest that Seattle’s short-term operating license system functions relatively well, as most short-term listings appear to be properly licensed, and typical pricing patterns are relatively similar across legal and violation listings.

In the long-term market, contrary to initial expectations that corporate listings would exhibit more outliers and stronger right-skewness, the results show that corporate operators maintain more stable pricing patterns than residential hosts, even though residential listings show higher estimated turnover. Overall, the analysis suggests that Seattle’s Airbnb market is highly segmented, with short-term and long-term listings following different regulatory requirements, pricing patterns, estimated turnover dynamics, and spatial distributions.
