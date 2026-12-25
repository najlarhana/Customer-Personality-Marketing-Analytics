## Data Cleaning Log - Customer Personality Analysis

#### 1. Overview
Data cleaning was performed to improve data consistency, verify data validity, and identify potential data quality issues before conducting feature engineering and exploratory data analysis (EDA).

The process focused on checking duplicate records, missing values, inconsistent date formats, unusual numerical values, categorical inconsistencies, and binary variable validity.

The objective was to ensure that the dataset was sufficiently consistent and reliable for subsequent customer segmentation, spending analysis, and marketing campaign evaluation.

#### 2. Data Cleaning Summary
The following table summarizes the dataset condition before and after the cleaning process.

|                               Metric                               | Before Cleaning |       After Cleaning |
|:------------------------------------------------------------------:|----------------:|---------------------:|
| Total customer records                                             |           2,240 |                2,240 |
| Unique customer IDs                                                |           2,240 |                2,240 |
| Duplicate IDs                                                      |               0 |                    0 |
| Full duplicate records                                             |               0 |                    0 |
| Missing Income                                                     |              24 |        24 (retained) |
| Dt_Customer stored as dates                                        |             916 |                2,240 |
| Dt_Customer stored as text                                         |           1,324 |                    0 |
| Invalid date conversions                                           |    Not assessed |                    0 |
| Suspected invalid Income                                           |               1 | 1 flagged (retained) |
| Potential anomalous birth years                                    |               3 | 3 flagged (retained) |
| Negative values in checked spending columns                        |    Not assessed |                    0 |
| Invalid binary values in campaign, response, and complaint columns |    Not assessed |                    0 |

**Summary**: The dataset retained all 2,240 customer records. No customer records were removed during the cleaning process. Data preparation primarily involved standardizing date formats, validating values, and identifying potential anomalies for careful interpretation.

#### 3. Detailed Data Cleaning Log
##### 3.1 Data Standardization - Dt_Customer 
|     Attribute    |                                                                               Details                                                                               |
|:----------------:|:-------------------------------------------------------------------------------------------------------------------------------------------------------------------:|
| Identified Issue | Mixed data types within the same column: 916 date values and 1,324 text values.                                                                                     |
| Cleaning Action  | Converted text-based dates into Excel date values using a helper column (Dt_Customer_Clean). The standardized values were then used to replace the original column. |
| Reason           | Consistent date data types are required for accurate date sorting, filtering, and future date-based analysis.                                                       |
| Validation       | All 2,240 values were successfully converted into valid Excel dates, with zero failed conversions.                                                                  |
| Result           | The earliest registration date was 8 January 2012, and the latest was 6 December 2014.                                                                              |

**Outcome**: All values in Dt_Customer were standardized into consistent Excel date values.

##### 3.2 Missing Values - Income 
|     Attribute    |                                                                  Details                                                                  |
|:----------------:|:-----------------------------------------------------------------------------------------------------------------------------------------:|
| Identified Issue | 24 missing values, representing approximately 1.07% of the total records.                                                                 |
| Cleaning Action  | Retained all missing values without imputation or record deletion.                                                                        |
| Reason           | Avoids introducing potentially inaccurate income estimates and prevents missing income values from being incorrectly interpreted as zero. |
| Validation       | 24 missing values, 1.07% missing rate, and 2,216 non-missing values.                                                                      |
| Result           | Missing values were retained and flagged for further consideration during income-based analysis.                                          |

**Outcome**: No imputation was performed. Records with missing income were retained in the dataset.

##### 3.3 Suspected Extreme Value - Income 
|     Attribute    |                                                                                Details                                                                                |
|:----------------:|:---------------------------------------------------------------------------------------------------------------------------------------------------------------------:|
| Identified Issue | An unusually high income value of 666,666 was identified for customer ID 9432.                                                                                        |
| Cleaning Action  | Investigated the value by verifying the customer ID and its corresponding record. The value was flagged as a suspected invalid value but was not modified or removed. |
| Reason           | The value is substantially higher than the typical income range and may distort income-based statistical analysis and customer segmentation.                          |
| Validation       | Confirmed that customer ID 9432 corresponds to the record containing Income = 666666.                                                                                 |
| Result           | One suspected anomalous income value was retained and flagged for further assessment.                                                                                 |

**Outcome**: The suspected anomaly was preserved to maintain data traceability. Its potential influence was considered during income-related analysis.

##### 3.4 Potential Anomalous Values - Year_Birth
|     Attribute    |                                                              Details                                                             |
|:----------------:|:--------------------------------------------------------------------------------------------------------------------------------:|
| Identified Issue | Three unusually early birth years were identified: 1893, 1899, and 1900.                                                         |
| Cleaning Action  | Identified and flagged the three records for review. The original birth-year values and customer records were retained.          |
| Reason           | Unusually early birth years may produce unrealistic age calculations and affect demographic profiling and customer segmentation. |
| Validation       | Frequency checks identified one record for each year: 1893 (1), 1899 (1), and 1900 (1).                                          |
| Result           | Three potential anomalous birth-year records were documented for cautious interpretation.                                        |

**Outcome**: The original values were retained. During feature engineering, the age calculation applied a validation rule to exclude birth years below 1900. The record with birth year 1900 remained eligible for calculation and produced an unusually high calculated age, which requires cautious interpretation.

##### 3.5 Categorical Review - Marital_Status
|     Attribute    |                                                                     Details                                                                     |
|:----------------:|:-----------------------------------------------------------------------------------------------------------------------------------------------:|
| Identified Issue | Rare and unusual categories were identified: Alone (3), Absurd (2), and YOLO (2).                                                               |
| Cleaning Action  | Reviewed category frequencies and retained all original categories without recoding or merging.                                                 |
| Reason           | Avoids making unsupported assumptions about customers' marital status and prevents potentially valid records from being incorrectly reassigned. |
| Validation       | All eight original categories were reviewed, covering 2,240 customer records.                                                                   |
| Result           | Rare categories were retained separately for cautious interpretation.                                                                           |

**Category Frequency**:
| Marital Status | Customer Count |
|:--------------:|---------------:|
| Married        |            864 |
| Together       |            580 |
| Single         |            480 |
| Divorced       |            232 |
| Widow          |             77 |
| Alone          |              3 |
| Absurd         |              2 |
| YOLO           |              2 |
| Total          |          2,240 |

**Outcome**: No categories were removed or merged during data cleaning. Rare categories were considered separately when interpreting demographic findings.

##### 3.6 Categorical Review - Education
|     Attribute    |                                                                Details                                                               |
|:----------------:|:------------------------------------------------------------------------------------------------------------------------------------:|
| Identified Issue | Category review was required to check for potentially invalid or inconsistent education values.                                      |
| Cleaning Action  | Reviewed the category values and retained all original categories without modification.                                              |
| Reason           | Basic and 2n Cycle are valid categories in the source dataset and should not be treated as errors without evidence of inconsistency. |
| Validation       | Frequency checks confirmed five education categories covering 2,240 customer records.                                                |
| Result           | All original education categories were retained.                                                                                     |

**Category Frequency**:
|  Education | Customer Count |
|:----------:|---------------:|
| Graduation |          1,127 |
| PhD        |            486 |
| Master     |            370 |
| 2n Cycle   |            203 |
| Basic      |             54 |
| Total      |          2,240 |

**Outcome**: No categorical recoding or removal was performed.

##### 3.7 Numerical Validation - Product Spending Columns 
|     Attribute    |                                             Details                                            |
|:----------------:|:----------------------------------------------------------------------------------------------:|
| Columns Checked  | MntFruits, MntFishProducts, and MntSweetProducts.                                              |
| Identified Issue | Potential numerical data quality issues, including negative spending values.                   |
| Cleaning Action  | Conducted numerical validation to identify negative values. No data modification was required. |
| Reason           | Negative product spending values would be inconsistent with the expected spending measures.    |
| Validation       | Number of negative values found: 0.                                                            |
| Result           | All checked values were retained.                                                              |

**Outcome**: No negative values were identified in the checked product spending columns.

##### 3.8 Binary Validation – Marketing Campaign and Feedback Variables
|     Attribute    |                                                   Details                                                  |
|:----------------:|:----------------------------------------------------------------------------------------------------------:|
| Columns Checked  | AcceptedCmp1, AcceptedCmp2, AcceptedCmp3, AcceptedCmp4, AcceptedCmp5, Response, and Complain.              |
| Identified Issue | Binary variables needed to be checked to ensure that their values were restricted to 0 and 1.              |
| Cleaning Action  | Validated all seven columns for values other than 0 and 1. No data modification was required.              |
| Reason           | Ensures that campaign acceptance, campaign response, and complaint indicators contain valid binary values. |
| Validation       | Total values other than 0 and 1: 0 across all seven columns.                                               |
| Result           | All checked binary values were valid.                                                                      |

**Binary Validation Results**:
|   Variable   | Invalid Values |
|:------------:|---------------:|
| AcceptedCmp1 |              0 |
| AcceptedCmp2 |              0 |
| AcceptedCmp3 |              0 |
| AcceptedCmp4 |              0 |
| AcceptedCmp5 |              0 |
| Response     |              0 |
| Complain     |              0 |
| Total        |              0 |

**Outcome**: All seven binary variables passed the validation process.

#### 4. Data Cleaning Outcome 
The data cleaning process focused on improving data consistency and documenting potential quality issues while preserving the original customer records.

The main outcomes were:
- **Record integrity**: All 2,240 customer records were retained, with no duplicate customer IDs or full duplicate records.
- **Date consistency**: All 2,240 Dt_Customer values were standardized into valid Excel date values.
- **Missing data**: 24 missing income values were retained without imputation.
- **Anomaly identification**: One suspected anomalous income value and three unusual birth-year records were flagged for cautious interpretation.
- **Categorical consistency**: Original Education and Marital_Status categories were retained without unsupported recoding.
- **Numerical validity**: No negative values were found in the checked product spending columns.
- **Binary validity**: All seven campaign, response, and complaint indicators contained only valid binary values (0 and 1).

#### 5. Important Data Handling Considerations
Several decisions were made to maintain data integrity and avoid introducing unsupported assumptions:
1. Missing income values were not replaced with zero or estimated values.
2. The suspected income anomaly (666666) was flagged rather than automatically removed or corrected.
3. Unusual birth-year values were documented, with age calculation subject to a validation rule.
4. Rare marital status categories were retained instead of being automatically merged.
5. Original education categories were preserved.
6. Only the specified product spending columns were included in the negative-value validation documented above.
7. No customer records were deleted during the data cleaning process.

These decisions were carried forward into feature engineering and exploratory data analysis, where the potential effects of missing and anomalous values were considered when interpreting the findings.

**Documentation Note**: This cleaning log records the data quality checks, cleaning decisions, and validation results performed in Microsoft Excel for the Customer Personality Analysis project. It provides a traceable reference for the subsequent feature engineering, exploratory data analysis, business insights, and interactive dashboard development.
