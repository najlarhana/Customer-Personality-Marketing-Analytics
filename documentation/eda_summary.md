## Exploratory Data Analysis (EDA) Summary

#### 1. Overview 
Exploratory Data Analysis (EDA) was conducted to understand customer characteristics, spending behavior, purchasing patterns, and marketing campaign responses in the Customer Personality Analysis dataset.

The analysis was divided into three stages:
1. **Univariate Analysis**: Examining individual variables to understand their distributions and overall characteristics.
2. **Bivariate Analysis**: Exploring relationships between two variables to identify patterns and differences in customer behavior.
3. **Multivariate Analysis**: Combining multiple variables to identify more complex customer segments and behavioral patterns.

A total of **15 analyses** were conducted using Microsoft Excel, PivotTables, PivotCharts, descriptive statistics, and correlation analysis.

#### 2. Univariate Analysis
Univariate analysis was performed to examine the distribution and characteristics of individual variables.

##### 2.1 Customer Demographic 
**Objective**: Understand the demographic composition of the customer base based on age group, education, marital status, and income group.

**Key Findings**:
1. Adult customers represented the largest age group, with 943 customers (42.10%), followed by Middle-aged customers with 757 (33.79%).
2. Adult and Middle-aged customers collectively accounted for approximately 75.89% of the customer base.
3. Graduation was the most common education category, representing 50.31% of customers (1,127 records).
4. Married customers represented the largest marital status category, accounting for 38.57% (864 customers).
5. Income groups were distributed almost equally because the segmentation was constructed using quartile-based thresholds. The Review category contained 25 records requiring further consideration.

**Analytical Interpretation**:
The customer base is primarily composed of Adult and Middle-aged customers, with Graduation as the dominant education category. These demographic characteristics provide an initial overview of the customer population. However, income group distribution should be interpreted carefully because the groups were created through quartile segmentation rather than naturally occurring customer categories.

##### 2.2 Customer Spending Distribution
**Objective**: Examine overall customer spending and identify the product categories contributing most to total spending.

**Key Findings**:
1. Total customer spending reached 1,356,988.
2. Average customer spending was 605.80, while median spending was 396.
3. Minimum spending was 5, and maximum spending was 2,525.
4. Wines contributed 680,816 (50.17%) of total spending.
5. Meat Products contributed 373,968 (27.56%).
6. Wines and Meat Products collectively accounted for 77.73% of total spending.

**Analytical Interpretation**:
Customer spending was heavily concentrated in Wines and Meat Products. The average spending being higher than the median also suggests a right-skewed distribution, indicating that relatively high-spending customers pull the average upward.

##### 2.3 Purchase Channel Distribution
**Objective**: Understand customer purchasing activity across web, catalog, and physical store channels.

**Key Findings**:
1. Store purchases accounted for 12,970 purchases (46.18%).
2. Web purchases accounted for 9,150 purchases (32.58%).
3. Catalog purchases accounted for 5,963 purchases (21.23%).
4. Total purchases across the three channels were 28,083.
5. Store purchases were approximately 1.42 times the number of web purchases.
6. Average monthly website visits were approximately 5.32 per customer.

**Analytical Interpretation**:
Physical stores represented the dominant purchasing channel, followed by web and catalog purchases. Website visits measure customer activity rather than completed purchases, so they should be analyzed separately from purchasing channel metrics.

##### 2.4 Marketing Campaign Response
**Objective**: Examine customer responses to the latest marketing campaign and previous campaign acceptance behavior.

**Key Findings**:
1. 334 customers responded positively to the latest campaign, representing 14.91% of the customer base.
2. 1,906 customers did not respond, representing 85.09%.
3. A total of 21 customer complaints were recorded.
4. 79.33% of customers (1,777) had zero previous campaign acceptances.
5. The highest number of previous campaign acceptances recorded for an individual customer was four; no customer had accepted all five campaigns.

**Analytical Interpretation**:
The latest campaign response rate was relatively low, with most customers not responding. The majority also had no previous campaign acceptance history, suggesting an opportunity to investigate customer engagement patterns and identify segments that may be more responsive to future campaigns.

#### 3. Bivariate Analysis
Bivariate analysis was conducted to explore relationships between pairs of variables and identify differences in customer spending and purchasing behavior.

##### 3.1 Income vs. Total Spending
**Objective**: Examine whether customer income is associated with differences in total spending.

**Key Findings**:
1. Average spending increased across income groups, from 81.59 in the Low group to 1,359.99 in the Very High group.
2. The Very High Income group contributed the largest total spending, reaching 752,077 or approximately 55.42% of overall spending.
3. The Pearson correlation between income and total spending was 0.6676 when the suspected anomalous income value of 666,666 was included.
4. After excluding the suspected anomalous value and records with missing income, the correlation increased to 0.7927.

**Analytical Interpretation**:
Income showed a strong positive linear association with customer spending after excluding the suspected anomalous value. Higher-income customers generally exhibited higher spending in this dataset. However, the relationship should not be interpreted as evidence that income directly causes higher spending.

##### 3.2 Age Group vs. Total Spending
**Objective**: Compare average and total spending across customer age groups.

**Key Findings**:
1. Senior customers recorded the highest average spending at 747.17.
2. Adult customers contributed the highest total spending, reaching 495,215.
3. Adult customers also represented the largest customer segment, with 943 records.
4. Middle-aged customers recorded average spending of 645.21, while Young Adult customers recorded 609.15.
5. Two records were classified as Unclassified due to the age calculation validation rule.

**Analytical Interpretation**:
Senior customers had the highest average spending per customer, while Adult customers generated the largest aggregate spending because of their larger customer base. This highlights the importance of distinguishing average spending from total spending when evaluating customer segments.

##### 3.3 Education vs. Total Spending
**Objective**: Examine differences in customer spending across education categories.

**Key Findings**:
1. PhD customers recorded the highest average spending at 672.41.
2. Graduation customers contributed the largest total spending, reaching 698,626.
3. Graduation was also the largest education category, with 1,127 customers.
4. Basic customers recorded the lowest average spending at 81.80, with 54 customers.

**Analytical Interpretation**:
Average spending varied across education categories. PhD customers had the highest average spending, whereas Graduation customers contributed the largest total spending because they represented a substantially larger customer group. Customer counts should therefore be considered when interpreting aggregate spending.

##### 3.4 Marital Status vs. Total Spending
**Objective**: Compare customer spending across marital status categories.

**Key Findings**:
1. Married customers contributed the highest total spending, reaching 510,453.
2. Widow customers recorded an average spending of 738.82 among the more sufficiently represented categories.
3. Absurd recorded the highest numerical average spending at 1,192.50, but this category contained only two customers.
4. Married customers had an average spending of 590.80, rather than the highest average.

**Analytical Interpretation**:
Married customers generated the largest total spending because they represented the largest marital status group. However, their average spending was not the highest. Rare categories such as Absurd, YOLO, and Alone should not be used as the primary basis for customer segmentation because of their very small sample sizes.

##### 3.5 Household Composition vs. Total Spending
**Objective**: Examine spending differences between customers with and without children.

**Key Findings**:
1. Customers without children recorded average spending of 1,106.03.
2. Customers with children recorded average spending of 406.58.
3. Customers without children spent approximately 2.72 times more on average than customers with children.
4. Customers without children contributed 705,647 in total spending, compared with 651,341 among customers with children.
5. Average spending generally decreased as the number of children increased, although the three-child group showed a slight increase compared with the two-child group.

**Analytical Interpretation**:
Household composition showed a notable association with customer spending. Customers without children recorded substantially higher average spending. However, household size should be considered alongside other customer characteristics rather than treated as an independent explanation of spending behavior.

##### 3.6 Web Visits vs. Web Purchases
**Objective**: Investigate whether more frequent website visits are associated with higher web purchasing activity.

**Key Findings**:
1. The Pearson correlation between monthly website visits and web purchases was -0.0558.
2. The scatter plot showed a relatively flat trendline.
3. The correlation indicated a negligible linear relationship between website visits and web purchases.

**Analytical Interpretation**:
Website traffic volume alone does not provide a meaningful indication of web purchasing activity in this dataset. Increasing website visits should not automatically be assumed to result in more purchases. Further investigation into customer engagement, product discovery, and conversion behavior would be needed.

##### 3.7 Previous Campaign Acceptance vs. Latest Campaign Response
**Objective**: Examine whether previous campaign acceptance is associated with customer responses to the latest campaign.

**Key Findings**:
1. Customers with zero previous campaign acceptances recorded an 8.22% response rate.
2. Customers with one previous acceptance recorded a 31.08% response rate.
3. Customers with two previous acceptances recorded a 50.60% response rate.
4. Customers with three previous acceptances recorded a 79.55% response rate.
5. Customers with four previous acceptances recorded a 90.91% response rate, based on only 11 customers.

**Analytical Interpretation**:
A higher number of previous campaign acceptances was associated with a higher response rate to the latest campaign. However, the group with four previous acceptances was very small, so its response rate should be interpreted cautiously rather than generalized to the wider customer population.

#### 4. Multivariate Analysis
Multivariate analysis combined multiple customer characteristics to identify more complex patterns across spending, product preferences, marketing campaign responses, and purchasing channels.

##### 4.1 Customer Segment Performance
**Variables Analyzed**: Age Group, Income Group, Household Composition, and Total Spending.

**Key Findings**:
1. Customers without children recorded higher average spending than customers with children across all age groups.
2. Among Adult customers, the average spending was 1,192.77 for customers without children, compared with 349.98 for customers with children.
3. The same general pattern was observed among Young Adult, Middle-aged, and Senior customers.
4. Customers in the Very High Income group without children recorded the highest average spending at 1,453.64.
5. Customers in the Very High Income group with children recorded average spending of 1,145.40.

**Analytical Interpretation**:
Income and household composition jointly provide useful dimensions for distinguishing customer spending behavior. Customers with higher income and no children generally recorded higher average spending. These characteristics can support more differentiated customer segmentation.

##### 4.2 Product Preferences by Customer Segment
**Variables Analyzed**: Age Group and Average Spending by Product Category.

**Key Findings**:
1. Wines recorded the highest average spending across all age groups.
2. Senior customers recorded the highest average spending on Wines (395.20), Fish Products (44.62), and Gold Products (51.76).
3. Young Adult customers recorded the highest average spending on Fruits (30.68), Meat Products (205.60), and Sweet Products (31.41).
4. Product spending patterns varied across age groups, despite Wines remaining the leading category.

**Analytical Interpretation**:
Although overall spending was concentrated in Wines and Meat Products, product preferences were not identical across age segments. These differences suggest opportunities to test age-oriented product recommendations and promotional bundles.

##### 4.3 Marketing Campaign Performance by Customer Segment
**Variables Analyzed**: Age Group, Income Group, Household Composition, and Latest Campaign Response.

**Key Findings**:
1. Campaign response rates across age groups were relatively similar, ranging from 12.95% to 16.29%.
2. The Very High Income group recorded the highest response rate at 26.94%.
3. Customers without children recorded a response rate of 26.49%, compared with 10.30% among customers with children.
4. The response rate among customers without children was approximately 2.57 times that of customers with children.

**Analytical Interpretation**:
Income group and household composition showed clearer differences in campaign response rates than age group in this dataset. These variables may be useful for identifying customer segments to prioritize in future campaign testing.

##### 4.4 Purchasing Channels by Spending Level
**Variables Analyzed**: Spending Level, Web Purchases, Catalog Purchases, and Store Purchases.

**Key Findings**:
1. Store purchases recorded the highest average purchase count across all spending levels.
2. Very High Spending customers recorded the highest average Store Purchases at 8.48.
3. Among Very High Spending customers, average Catalog Purchases reached 5.91, slightly exceeding Web Purchases at 5.61.
4. Customers in higher spending groups generally recorded more purchases across all three channels.

**Analytical Interpretation**:
Physical stores remained the most frequently used purchasing channel across spending segments. Higher-spending customers also tended to show greater purchasing activity across multiple channels. However, this is a descriptive association and does not establish that a particular channel causes higher spending.

#### 5. Overall EDA Summary
The EDA results revealed several recurring patterns:
1. **Income and household composition**: Higher income and having no children were associated with higher average customer spending.
2. **Product spending concentration**: Wines and Meat Products accounted for 77.73% of total customer spending.
3. **Marketing campaign engagement**: Previous campaign acceptance, income group, and household composition showed useful associations with the latest campaign response.
4. **Purchasing channel behavior**: Store purchases dominated overall purchasing activity, while website visits showed a negligible linear relationship with web purchases.
5. **Customer demographics**: Age and education categories showed differences in average and total spending, but customer segment size influenced aggregate contributions.

These findings were used to develop four prioritized business insights and recommendations.

#### 6. Analytical Limitations
The findings should be interpreted within the limitations of the dataset and analytical methods:
1. The dataset contains customer-level summarized information rather than individual transaction records.
2. Product spending values represent spending during the recorded period and do not support monthly sales trend analysis.
3. Missing and anomalous income values may affect income-related analysis.
4. The suspected income anomaly was excluded from the Pearson correlation calculation of 0.7927, while missing income records were also excluded from that calculation.
5. Rare demographic categories and small customer segments may produce unstable averages and response rates.
6. Correlation and segment comparisons describe associations, not causal relationships.
7. Spending levels were created using quartile-based segmentation, so comparisons involving these groups should be interpreted as descriptive.

**Tools Used**: Microsoft Excel, Excel Tables, formulas, Pivot Tables, Pivot Charts, descriptive statistics, and correlation analysis.
