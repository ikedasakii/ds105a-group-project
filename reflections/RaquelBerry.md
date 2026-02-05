# Individual Reflection
## Section 1: Personal Contributions

## My Major Contributions

**Most significant commits:** 
- [f4786df](https://github.com/lse-ds105/group-project-ds105a-2025-codingcats/commit/f4786df) - Complete NB02: Data transformation and database creation
- [8d6109e](https://github.com/lse-ds105/group-project-ds105a-2025-codingcats/commit/8d6109e) - Updated processed database with corrected calculations
- [21a6c43](https://github.com/lse-ds105/group-project-ds105a-2025-codingcats/commit/21a6c43) - Helping modify NB03 and start to implement a new visualisation that supported our testings
-[345f8fc](https://github.com/lse-ds105/group-project-ds105a-2025-codingcats/commit/345f8fc) - Complete README

**What I implemented:**
[Detailed description of what you built or created]

My main contribution was creating NB02 - Data Transformation and Database Creation. I transformed raw Census Bureau data into a clean SQLite database. As shown in [f4786df](https://github.com/lse-ds105/group-project-ds105a-2025-codingcats/commit/f4786df), I calculated __ education and unemployment rate, total population due to __. Additionally, I converted metric of land area because__ so then I was able to measure population density population / land_area_sqmi which acted as the variable of interest representing urbanisation levels in the regression model. Following on, I aggregated . 



## NB02 
NB02 - Data Transformation and Database Creation
I completed the data transformation notebook, which transformed raw Census Bureau data into a clean SQLite database. This included:
- Cleaning ACS demographic data (gini, median income, education, unemployment)
- Processing geographic data (land area conversion)
- Aggregating business data (average employees per business, manufacturing percentage)
- Designing database schema with proper PRIMARY KEY and FOREIGN KEY constraints
- Implementing comprehensive verification queries


Three-stage data transformation pipeline: JSON loading → pandas DataFrames → cleaned variables → SQLite database
Variable calculations: education percentage (bachelor's/total 25+), unemployment rate (unemployed/labor force), population density (population/land area in sq miles)
Sector employment aggregation: extracted 2-digit NAICS codes, grouped by county and sector, pivoted to wide format, calculated percentages
Two-table database schema: counties table (72 rows, 18 variables) with PRIMARY KEY on county code, businesses table (30,083 rows) with FOREIGN KEY linking to counties
Data quality enforcement: pd.to_numeric() with error handling, NaN filling strategy for sector employment, zero-value validation
Comprehensive verification suite: table existence checks, row count validation, foreign key relationship testing, business logic recalculation (manufacturing percentages)
Database optimization: created index on foreign key column, used 'append' mode to preserve constraints

## NB03
Data loading and integrity validation: defined 14 analysis variables upfront, implemented assert statements for data quality checks (missing values, county count, duplicate detection)
Descriptive statistics analysis: calculated summary statistics for all regression variables, applied IQR outlier detection (1.5×IQR threshold), justified retention of outliers as genuine economic diversity
Correlation analysis: computed correlation matrix for 14 variables, flagged multicollinearity concerns (|r| > 0.7 threshold), identified bivariate relationships with gini
Log transformations: created log(population density) and log(professional services) using np.log1p() to handle zero values and normalize skewed distributions for visualization
Code enhancement: improved variable naming consistency, refined inline comments for clarity, optimized pandas operations for readability
Visualization collaboration: worked with Riccardo on dual-panel scatterplots (urbanization vs professional services), provided regression coefficients and data for plotting, contributed to semantic color scheme selection (teal/purple for urbanization, orange/red for professional ser

## README
I wrote the README.md which covered an overall brief description of our project covering project overview, data sources, repository structure, installation instructions, team member contributions, and key findings summary. This ensured clear documentation for reproducibility and understanding of our project workflow with key context. I wanted to include group contributions as well to emphasis our project management and collaboration.

**Technical decisions:**
[Explain choices you made and why. For example: "I chose to use a dictionary 
to store the API responses because..." or "I designed the database schema 
with separate tables for X and Y because..."]

I decided to Two-table database schema: counties table (72 rows, 18 variables) with PRIMARY KEY on county code, businesses table (30,083 rows) with FOREIGN KEY linking to counties. I researched using Claude the best implentation strategy and tested a few options like using a single table but it would require 30,083 rows with repeated county data, duplicating variables like gini and median_income 417 times per county. Therefore, I came to the conclusion that two tables of counties and businesses would provide clean separation and usability for exploratory analysis.  I also consulted my group to ensure they were on board with this decision. Counties table uses 'county' as PRIMARY KEY since it uniquely identifies each row. The businesses table has a FOREIGN KEY linking each business record to its parent county, establishing a one-to-many relationship because ____. used 'append' mode to preserve constraints

CHATGPT
- I loaded JSON files separately before processing to enable independent verification of each data source (ACS, geographic, business) and simplify debugging.
I converted JSON to DataFrames immediately because vectorized operations are more efficient than nested dictionary manipulation for statistical analysis.

Variable Transformations:

I used pd.to_numeric() with errors='coerce' to safely handle non-numeric values by converting them to NaN rather than breaking the pipeline, allowing data quality investigation.
I calculated education and unemployment as percentages rather than raw counts because percentages are comparable across counties with different populations, essential for regression analysis.
I converted land area to square miles using the standard factor (2,589,988.11 sq m per sq mile) for intuitive US density interpretation.

Sector Employment:

I extracted first 2 NAICS digits to capture major industry categories while maintaining enough granularity to distinguish economic structures.
I used groupby().sum() rather than loops because vectorized operations are faster for 30,083 records and produce cleaner code.
I filled sector NaN with 0 rather than dropping rows because NaN represents genuine zero employment in that sector, not missing data.

Database Design:

I designed two tables (counties + businesses) rather than one denormalized table to avoid duplicating county variables 417 times per county.
I used explicit CREATE TABLE with PRIMARY KEY and FOREIGN KEY constraints because pandas' to_sql() cannot create these - they ensure referential integrity.
I added an index on businesses.county to speed up JOIN operations in NB03.
I used if_exists='append' rather than 'replace' to preserve schema constraints that 'replace' would drop.

Verification:

I included verification queries (row counts, foreign key tests, business logic validation) to catch errors at transformation stage rather than debugging incorrect results later.
I recalculated manufacturing percentages from raw data and compared to stored values to validate aggregation logic, not just data loading.


**Challenges and solutions:**
[Describe problems you encountered and how you solved them]

### Challenge 1: Manufacturing Percentage Verification
**Problem:** Initial verification query showed mismatched percentages between stored and calculated values.

**Solution:** Corrected the SQL query to use NAICS total ('00') as denominator rather than summing all detailed industries, matching the original calculation method.

### Challenge 2: Foreign Key Enforcement
**Problem:** SQLite disables foreign key constraints by default.

**Solution:** Added `PRAGMA foreign_keys = ON` immediately after database connection to enforce referential integrity.

Challenge – nb03 for claude to use metrics and code that riccy put on nb03 and for me to modify, claude gave diff 

Modified visualisations 

challenge didnt know hwy over 100 intially but ehn research and checked with riccy and claude and due to commuting? should i mention or not




## Section 2: Learning Integration
I learnt about merge, and originally thought when I merged it, it caused a conflict but it didnt 

My learning throughout the course 
This influenced my contributions in the project 

From W04 Practice, 
Long outputs in final submission: For your final submission, remove or comment out any print() . Your reflections could have more depth and provide more insight into your technical decisions and learning process. 

From Mini Project 1, I received feedback that I had a slightly chaotic structure in my NB02 with import functions within certain sections and so ensured when working on the Group Project, I implemented a clean structure, keeping all imports grouped at the top, to ensure clear logical flow and professional standards. Additionally, there were comments on my visualization 1 and that I didn't use seaborn and problems with the title as it only mentioned the beginning and end of the data. Consequently, I made sure when helping with NB03 visualisation that it used seaborn styling and the title showcased the overall trend to guide interpretation for analysis.

For Mini Project 2, I obtained praise for my strong technical skills with clean, vectorised code and effective JSON handling.
 - hence i took lead with nb02 naturally fitted my strong suit 
make more use of Method Chaining – what i tried to implement in this project 



W04 Practice 

completed nearly all the objective requirements successfully 

code and logic is very neat 

Variable naming 

Your reflections could have more depth and provide more insight into your technical decisions and learning process. One area for improvement is to remember not to leave lengthy print statements in your final submission. why that choice mattered in the context of the problem you were solving. Consider documenting more of the "aha!" moments or the moments when you realised a different approach might work better 

Long outputs in final submission: For your final submission, remove or comment out any print() 

 

Mini project 1 

reflections show authentic thinking linked back to specific weeks of the course 

good technical pipeline 

work use the patterns we taught 

error bars effort 

two insights with strong storytelling and put real effort into your visualisations. 

Organised notebooks 

Regular Git commits 

small structure tidy-up, keeping all imports grouped at the top and having your first insight rely on the overall trend instead of the beginning and end of the data. 

one advanced helper that wasn't described pd.json_normalize() 

Didnt use seaborn for viz 1 

 

Mini project 2 

strong technical skills with clean, vectorised code and effective JSON handling. - hence i took lead with nb02 naturally fitted my strong suit 

visualisations are publication-quality with sophisticated seaborn styling, and your narrative titles effectively communicate your findings 

methodology was thoughtful 

make more use of Method Chaining – what i tried to implement in this project 

some titles could (maybe) be simplified for even greater clarity. 
