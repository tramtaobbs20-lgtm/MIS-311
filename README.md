# MIS-311

## 1. Data Overview

For this individual assignment, I selected the Cost of Living dataset provided by the MIS 311 instructor. The dataset contains information about average monthly income and cost of living across different countries, regions, and years.

I chose this dataset because income and living costs are important factors that influence purchasing power and affordability. From a business analytics perspective, the dataset can be used to compare economic conditions across geographical areas and support decisions related to pricing, market selection, employee compensation, and customer spending capacity.

The original dataset contains 201 records and 5 columns. It covers 12 countries from 6 geographical regions during the period from 2000 to 2023. The original variables are Country, Year, Average_Monthly_Income, Cost_of_Living, and Region.

| Column | Description |
| :--- | :--- |
| **Country** | Name of the country included in the dataset |
| **Year** | Year in which the observation was recorded |
| **Average_Monthly_Income** | Average monthly income recorded for each observation |
| **Cost_of_Living** | Cost-of-living value recorded for each observation |
| **Region** | Geographical region of the country |

The dataset includes both categorical and numerical variables. Country and Region are categorical variables that allow comparisons between geographical groups. Year is a time-related variable, while Average_Monthly_Income and Cost_of_Living are numerical variables used to measure income and living-cost differences.

During the analysis, three additional variables were created. Affordability_Ratio compares monthly income with cost of living, while Disposable_Margin measures the difference between income and living costs. Cost Exceeds Income was coded as 1 when cost of living was higher than income and 0 otherwise. These variables provide different ways to evaluate affordability.

The analysis aims to answer the following questions:
1. How does the average affordability ratio differ across regions?
2. In which countries does cost of living exceed income most frequently?

These questions were selected because they examine affordability from two different perspectives. The first compares how well income covers living costs across regions, while the second identifies countries that experience affordability pressure more frequently. The findings may support business decisions related to pricing, market selection, and customer purchasing power.

### Sample Data
| Country | Year | Average_Monthly_Income | Cost_of_Living | Region |
| :--- | :--- | :--- | :--- | :--- |
| Australia | 2013 | 3483.92 | 1106.07 | Oceania |
| India | 2019 | 7771.03 | 5422.78 | Asia |
| Russia | 2004 | 6991.3 | 3972.36 | Europe |
| South Africa | 2011 | 6628.04 | 6755.75 | Africa |
| Brazil | 2015 | 2434.27 | 2656.36 | South America |
| Australia | 2015 | 1781.66 | 4575.3 | Oceania |
| China | 2020 | 5514.82 | 6551.39 | Asia |
| Japan | 2006 | 7470.32 | 1076.56 | Asia |
| Australia | 2003 | 4675.72 | 6585.71 | Oceania |
| Russia | 2000 | 4787.1 | 4940.05 | Europe |

---

## 2. Data Cleaning

Before conducting the analysis, I checked the dataset for missing values and duplicate records. Data cleaning was necessary because incomplete or duplicated observations could affect the accuracy of the descriptive statistics, PivotTables, charts, and final insights.

### Missing values

I first checked for missing values in the five original columns. I used the Filter function in Excel and selected Blanks in each column to display observations containing empty cells. The checking process showed that there were four missing values in the original dataset.

**Removed Missing Values (Missing Income):**
| Country | Year | Average_Monthly_Income | Cost_of_Living | Region |
| :--- | :--- | :--- | :--- | :--- |
| Australia | 2012 | | 4692.15 | Oceania |
| Mexico | 2006 | | 4219.26 | North America |

I removed these two rows because Average Monthly Income is one of the main numerical variables used in the analysis. Without income values, the Affordability Ratio and Disposable Margin could not be calculated accurately. These two records represented only approximately 1% of the original dataset, so removing them had a limited effect on the dataset size.

**Imputed Missing Values (Missing Region):**
| Country | Year | Average_Monthly_Income | Cost_of_Living | Region |
| :--- | :--- | :--- | :--- | :--- |
| Mexico | 2003 | 888.68 | 562.27 | *(Blank - Replaced with North America)* |
| Mexico | 2000 | 3588.81 | 5645.74 | *(Blank - Replaced with North America)* |

These missing values were replaced with North America because Mexico's geographical region could be identified accurately from the other records in the dataset. Therefore, these two observations were retained instead of being removed.

### Duplicate Rows

After handling the missing values, I used Excel's Remove Duplicates function and selected all five original columns to identify exact duplicate observations. Two duplicate records, China in 2022 and Mexico in 2010, were found and removed. Excel reported that 197 unique observations remained, preventing the same country-year data from being counted more than once and affecting the analysis. After cleaning, the final dataset contained 197 complete and unique observations, with no remaining missing values or duplicate records.

---

## 3. Descriptive Statistics

After cleaning the dataset, I calculated descriptive statistics for two main numerical variables:
<img width="1103" height="504" alt="image" src="https://github.com/user-attachments/assets/28022f69-ae66-4e2b-93f0-9710d563ae42" />

Based on the cleaned dataset of 197 observations, the average monthly income is 4,243.97, while the average cost of living is 3,697.51. This means that monthly income is approximately 546.46 higher than the cost of living on average within this dataset.

The median monthly income is 4,266.46, and the median cost of living is 3,649.03. The mean and median values are close, while the skewness values are near zero. This indicates that both variables have fairly balanced distributions and are not strongly skewed to either side. The mode is shown as #N/A because no value appears more frequently than the others.

Although the distributions are fairly balanced, the values vary considerably. The standard deviation is 2,127.41 for monthly income and 1,990.70 for cost of living, showing large differences across countries and years.

Monthly income ranges from 534.74 to 7,976.56 while cost of living ranges from 464.49 to 6,981.92. These wide ranges further show that income and living costs differ significantly among the observations in the dataset.

---

## 4. Insights

### Average Affordability Ratio by Region
<img width="927" height="464" alt="image" src="https://github.com/user-attachments/assets/1f84c091-13c8-4246-8bac-1b0d27954e09" />

Africa has the highest average affordability ratio at 2.35, while South America has the lowest at 1.66. All regions have a ratio above 1, meaning that average monthly income is generally higher than the cost of living within this dataset. However, the lower ratio in South America suggests less remaining spending power, so businesses may need to use more affordable pricing in this region.

### Percentage of Observations Where Cost Exceeds Income By Country
<img width="901" height="529" alt="image" src="https://github.com/user-attachments/assets/9ff26cfd-8141-4aae-b4cd-164f9ca69fc6" />
The United States has the highest percentage of observations where cost of living exceeds income at 64.3%, followed by Canada at 60.0% and Australia at 52.4%. In contrast, Germany records the lowest percentage at 33.3%. This suggests that people in the United States and Canada may face affordability pressure more often, so businesses should consider lower prices, discounts, or value-based products in these markets.

## Tools Used
-Microsoft Excel 
