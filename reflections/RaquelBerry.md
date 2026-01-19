## My Major Contributions

**Most significant commits:** 
- [f4786df](https://github.com/lse-ds105/group-project-ds105a-2025-codingcats/commit/f4786df) - Complete NB02: Data transformation and database creation
- [452218f](https://github.com/lse-ds105/group-project-ds105a-2025-codingcats/commit/452218f) - Correct spelling mistakes and fix manufacturing verification query
- [8d6109e](https://github.com/lse-ds105/group-project-ds105a-2025-codingcats/commit/8d6109e) - Updated processed database with corrected calculations

**What I implemented:**
[Detailed description of what you built or created]


## NB02 
NB02 - Data Transformation and Database Creation
I completed the data transformation notebook, which transformed raw Census Bureau data into a clean SQLite database. This included:
- Cleaning ACS demographic data (gini, median income, education, unemployment)
- Processing geographic data (land area conversion)
- Aggregating business data (average employees per business, manufacturing percentage)
- Designing database schema with proper PRIMARY KEY and FOREIGN KEY constraints
- Implementing comprehensive verification queries

**Technical decisions:**
[Explain choices you made and why. For example: "I chose to use a dictionary 
to store the API responses because..." or "I designed the database schema 
with separate tables for X and Y because..."]

**Challenges and solutions:**
[Describe problems you encountered and how you solved them]

### Challenge 1: Manufacturing Percentage Verification
**Problem:** Initial verification query showed mismatched percentages between stored and calculated values.

**Solution:** Corrected the SQL query to use NAICS total ('00') as denominator rather than summing all detailed industries, matching the original calculation method.

### Challenge 2: Foreign Key Enforcement
**Problem:** SQLite disables foreign key constraints by default.

**Solution:** Added `PRAGMA foreign_keys = ON` immediately after database connection to enforce referential integrity.


## Learning Integration