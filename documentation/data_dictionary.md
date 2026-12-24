## Data Dictionary - Customer Personality Analysis

#### 1. Dataset Overview 
The Customer Personality Analysis dataset contains customer-level information related to demographics, household composition, purchasing behavior, product spending, and marketing campaign responses.

This dataset is used to understand customer characteristics, identify spending patterns, evaluate product preferences, and explore customer responses to marketing campaigns.
|      Attribute     |               Description              |
|:------------------:|:--------------------------------------:|
| Dataset Name       | Customer Personality Analysis          |
| Data Source        | Kaggle – Customer Personality Analysis |
| Number of Records  | 2,240 customers                        |
| Original Variables | 29 columns                             |
| Unit of Analysis   | Individual customer                    |
| Data Type          | Structured tabular data                |

#### 2. Dataset Column Classification
The 29 original variables are organized into seven categories based on their analytical purpose.

|         Category         |                                                  Columns                                                 |
|:------------------------:|:--------------------------------------------------------------------------------------------------------:|
| Customer Identification  | ID                                                                                                       |
| Demographics & Household | Year_Birth, Education, Marital_Status, Income, Kidhome, Teenhome                                         |
| Customer Relationship    | Dt_Customer, Recency                                                                                     |
| Product Spending         | MntWines, MntFruits, MntMeatProducts, MntFishProducts, MntSweetProducts, MntGoldProds                    |
| Purchase Behavior        | NumDealsPurchases, NumWebPurchases, NumCatalogPurchases, NumStorePurchases, NumWebVisitsMonth            |
| Marketing Campaign       | AcceptedCmp1, AcceptedCmp2, AcceptedCmp3, AcceptedCmp4, AcceptedCmp5, Response, Z_CostContact, Z_Revenue |
| Customer Feedback        | Complain                                                                                                 |

#### 3. Detailed Data Dictionary
The following table describes each original variable, including its data type, category, meaning, and initial data observations.

|     Column Name     |      Data Type     |         Category         |                                         Description                                        |                                            Initial Observation                                           |
|:-------------------:|:------------------:|:------------------------:|:------------------------------------------------------------------------------------------:|:--------------------------------------------------------------------------------------------------------:|
| ID                  | Integer            | Customer Identification  | Unique identifier assigned to each customer.                                               | No duplicate customer IDs were identified.                                                               |
| Year_Birth          | Integer            | Demographics & Household | Customer's year of birth.                                                                  | Contains unusually early birth years, including 1893, 1899, and 1900.                                    |
| Education           | Categorical (Text) | Demographics & Household | Customer's highest recorded education level.                                               | Includes five categories: Basic, 2n Cycle, Graduation, Master, and PhD.                                  |
| Marital_Status      | Categorical (Text) | Demographics & Household | Customer's marital status.                                                                 | Contains rare categories such as Absurd, Alone, and YOLO, which require careful interpretation.          |
| Income              | Numeric            | Demographics & Household | Customer's annual household income.                                                        | Contains 24 missing values and one suspected anomalous value (666666).                                   |
| Kidhome             | Integer            | Demographics & Household | Number of young children in the customer's household.                                      | Used together with Teenhome to derive household composition.                                             |
| Teenhome            | Integer            | Demographics & Household | Number of teenagers in the customer's household.                                           | Used together with Kidhome to derive household composition.                                              |
| Dt_Customer         | Date               | Customer Relationship    | Date when the customer enrolled or registered with the company.                            | Contains inconsistent date representations, with some values recognized as dates and others as text.     |
| Recency             | Integer            | Customer Relationship    | Number of days since the customer's last purchase.                                         | Represents purchase recency rather than the customer's registration duration.                            |
| MntWines            | Integer            | Product Spending         | Amount spent on wine products by the customer during the recorded period.                  | One of the six product spending categories.                                                              |
| MntFruits           | Integer            | Product Spending         | Amount spent on fruit products by the customer during the recorded period.                 | One of the six product spending categories.                                                              |
| MntMeatProducts     | Integer            | Product Spending         | Amount spent on meat products by the customer during the recorded period.                  | One of the six product spending categories.                                                              |
| MntFishProducts     | Integer            | Product Spending         | Amount spent on fish products by the customer during the recorded period.                  | One of the six product spending categories.                                                              |
| MntSweetProducts    | Integer            | Product Spending         | Amount spent on sweet products by the customer during the recorded period.                 | One of the six product spending categories.                                                              |
| MntGoldProds        | Integer            | Product Spending         | Amount spent on gold products by the customer during the recorded period.                  | One of the six product spending categories.                                                              |
| NumDealsPurchases   | Integer            | Purchase Behavior        | Number of purchases made using a discount or promotional deal.                             | Represents deal-based purchasing behavior, not a separate sales channel.                                 |
| NumWebPurchases     | Integer            | Purchase Behavior        | Number of purchases made through the company's website.                                    | Used to analyze online purchasing behavior.                                                              |
| NumCatalogPurchases | Integer            | Purchase Behavior        | Number of purchases made through the company's catalog.                                    | Represents catalog-based purchasing behavior.                                                            |
| NumStorePurchases   | Integer            | Purchase Behavior        | Number of purchases made directly through physical stores.                                 | Represents in-store purchasing behavior.                                                                 |
| NumWebVisitsMonth   | Integer            | Purchase Behavior        | Number of visits to the company's website during the last month.                           | Measures website visits and should not be interpreted as the number of web purchases.                    |
| AcceptedCmp1        | Binary (0/1)       | Marketing Campaign       | Indicates whether the customer accepted Marketing Campaign 1.                              | 0 = No, 1 = Yes.                                                                                         |
| AcceptedCmp2        | Binary (0/1)       | Marketing Campaign       | Indicates whether the customer accepted Marketing Campaign 2.                              | 0 = No, 1 = Yes.                                                                                         |
| AcceptedCmp3        | Binary (0/1)       | Marketing Campaign       | Indicates whether the customer accepted Marketing Campaign 3.                              | 0 = No, 1 = Yes.                                                                                         |
| AcceptedCmp4        | Binary (0/1)       | Marketing Campaign       | Indicates whether the customer accepted Marketing Campaign 4.                              | 0 = No, 1 = Yes.                                                                                         |
| AcceptedCmp5        | Binary (0/1)       | Marketing Campaign       | Indicates whether the customer accepted Marketing Campaign 5.                              | 0 = No, 1 = Yes.                                                                                         |
| Complain            | Binary (0/1)       | Customer Feedback        | Indicates whether the customer complained within the last two years.                       | 0 = No, 1 = Yes.                                                                                         |
| Z_CostContact       | Integer            | Marketing Campaign       | Dataset-level cost parameter associated with contacting a customer.                        | Represents a campaign-related parameter rather than an individual customer's actual contact expenditure. |
| Z_Revenue           | Integer            | Marketing Campaign       | Dataset-level revenue parameter associated with the marketing campaign.                    | Represents a campaign-related parameter rather than individual customer revenue.                         |
| Response            | Binary (0/1)       | Marketing Campaign       | Indicates whether the customer responded positively to the most recent marketing campaign. | 0 = No, 1 = Yes. Used to calculate the latest campaign response rate.                                    |

#### 4. Categorical Variable Definitions
Some categorical variables require additional explanation to support accurate interpretation.

##### 4.1 Education 
The original dataset contains five education categories:

|  Category  |                              Description                             |   |   |   |
|:----------:|:--------------------------------------------------------------------:|---|---|---|
| Basic      | Basic-level education.                                               |   |   |   |
| 2n Cycle   | Second-cycle education category as recorded in the original dataset. |   |   |   |
| Graduation | Graduation-level education category.                                 |   |   |   |
| Master     | Master's-level education category.                                   |   |   |   |
| PhD        | Doctoral-level education category.                                   |   |   |   |

**Note**: The original category labels are retained to preserve consistency with the source dataset. The dataset does not provide enough detail to map every category precisely to a specific national education system.

##### 4.2 Marital Status
The original dataset contains the following marital status categories:

| Category |                      Description                      |
|:--------:|:-----------------------------------------------------:|
| Married  | Married customers.                                    |
| Together | Customers recorded as living together with a partner. |
| Single   | Single customers.                                     |
| Divorced | Divorced customers.                                   |
| Widow    | Widowed customers.                                    |
| Alone    | Original category label retained from the dataset.    |
| Absurd   | Original category label retained from the dataset.    |
| YOLO     | Original category label retained from the dataset.    |

**Note**: Alone, Absurd, and YOLO have very small record counts. These categories are retained separately rather than automatically merged with other marital status groups because their meanings are not sufficiently established.

##### 4.3 Binary Variables
The following variables use binary values:

|         Variables         |        Value 0       |       Value 1      |
|:-------------------------:|:--------------------:|:------------------:|
| AcceptedCmp1–AcceptedCmp5 | Not accepted         | Accepted           |
| Complain                  | No complaint         | Complaint recorded |
| Response                  | No positive response | Positive response  |

#### 5. Data Quality Observations
Initial data understanding identified several data quality issues that required further investigation and preparation.

|    Variable    |                    Identified Issue                   |                      Handling / Consideration                      |
|:--------------:|:-----------------------------------------------------:|:------------------------------------------------------------------:|
| Income         | 24 missing values.                                    | Retained and flagged for review.                                   |
| Income         | One suspected anomalous value: 666666.                | Retained and flagged rather than automatically modified.           |
| Year_Birth     | Unusually early birth years, including 1893 and 1899. | Excluded from age calculation using the project's validation rule. |
| Year_Birth     | Year 1900 produces an unusually high calculated age.  | Flagged for cautious interpretation.                               |
| Dt_Customer    | Inconsistent date and text representations.           | Standardized into a consistent date format.                        |
| Marital_Status | Rare categories such as Alone, Absurd, and YOLO.      | Retained as original categories without unsupported grouping.      |

These observations were used as the basis for the subsequent data cleaning and feature engineering processes.

#### 6. Derived Features
In addition to the 29 original variables, several derived features were created to support customer segmentation, spending analysis, and campaign evaluation.

|     Derived Feature     |                                                     Description                                                     |                                 Purpose                                |
|:-----------------------:|:-------------------------------------------------------------------------------------------------------------------:|:----------------------------------------------------------------------:|
| Age                     | Customer age calculated using the reference year 2015 and validated birth-year values.                              | Customer demographic analysis.                                         |
| Age_Group               | Customer age categorized into age segments.                                                                         | Age-based customer segmentation.                                       |
| Total_Children          | Combined number of children and teenagers in the household (Kidhome + Teenhome).                                    | Household composition analysis.                                        |
| Has_Children            | Indicates whether the customer has children or teenagers in the household.                                          | Comparison of spending and campaign response by household composition. |
| Total_Spend             | Sum of spending across the six product categories.                                                                  | Overall customer spending analysis.                                    |
| Total_Purchases         | Sum of purchases across web, catalog, and store channels.                                                           | Overall purchasing behavior analysis.                                  |
| Total_Campaign_Accepted | Total number of previously accepted campaigns (AcceptedCmp1 to AcceptedCmp5).                                       | Previous campaign engagement analysis.                                 |
| Campaign_Response       | Customer response indicator derived from the original Response variable.                                            | Latest campaign response analysis.                                     |
| Income_Group            | Customer income segment based on quartile thresholds, with a separate Review category for records requiring review. | Income-based customer segmentation.                                    |
| Spending_Level          | Customer spending segment based on quartile thresholds.                                                             | Spending-level comparison.                                             |
| Dt_Customer_Clean       | Standardized registration date.                                                                                     | Consistent date handling.                                              |

**Note**: The derived features are additional analytical variables and are not part of the original 29-column dataset. Their definitions reflect the transformations implemented in this project.

#### 7. Important Analytical Considerations 
- The dataset represents customer-level summarized information, not individual transaction-level records.
- Product spending variables represent customer spending during the recorded period; they should not be interpreted as monthly sales.
- Recency measures days since the last purchase, whereas Dt_Customer records customer enrollment.
- NumDealsPurchases represents discount-based purchases and should not be treated as an independent purchasing channel.
- AcceptedCmp1–AcceptedCmp5 describe previous campaign acceptance, while Response refers to the most recent campaign.
- Missing and anomalous income records should be considered when interpreting income-related findings.
- Observed relationships between customer characteristics, spending, and campaign responses are descriptive associations and do not establish causation.

**Documentation Note**: This data dictionary describes the original dataset and the derived features used in the Customer Personality Analysis project. It serves as a reference for the data cleaning, feature engineering, exploratory data analysis, business insights, and interactive Excel dashboard.
