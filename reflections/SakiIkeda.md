## My Major Contributions

**Most significant commits:** 
- [22ea792](https://github.com/lse-ds105/group-project-ds105a-2025-codingcats/commit/22ea792f4c836acf84b87f548f484068254dff31) -
- Create the NB01 basics, including API calls and retrieving data for ACS, geographic and business data
- [c9d6a86](https://github.com/lse-ds105/group-project-ds105a-2025-codingcats/tree/c9d6a86eb971e3aef38233e00d71cf26fb042cb9) - Add reflections folder structure and update NB01 with error handling

**What I implemented:**
[Detailed description of what you built or created]

In NB01, I collected Wisconsin Census Data from three APIs: ACS (American Community Survey), Geographic API for county land areas, and Business data for employment and business establishment data. I constructed a function which includes error handling with try-except blocks to manage API failures, authentication errors and networking issues. 

Then, the function converts raw JSON responses into pandas df, displays data previews and handles all API request in one place. Finally, I saved the data to sepearte JSON files in the `data/raw/` folder for use in NB02 and NB03. 

**Technical decisions:**
[Explain choices you made and why. For example: "I chose to use a dictionary 
to store the API responses because..." or "I designed the database schema 
with separate tables for X and Y because..."]

1. I chose to create a single `collect_census_data()` function instead of writing separate API request code for each datasets. This eliminates duplicate codes, and ensures consistent error handling across all three APIs.  

2. I integrated try-except blocks to check status codes (401 for authentication, 400 for bad requests) over simpler error catching because providing specific error messages helps with debugging API key issues or parameter problems.

3. I saved each dataset as separate JSON files (ACS, geographic, business) because this preserves the raw data structure for reproducibility, and allows each dataset to be loaded independently in NB02. 

4. I included `df.head(3)` within the collection function because immediate data validation helps catch API response structure changes early, and seeing the column names and data types helps verify that the correct variables were requested.

**Challenges and solutions:**
[Describe problems you encountered and how you solved them]

Our original idea focused on European parliamentary elections, using the Elections Guide API and Eurostat data. However, we encountered persistent 401 authentication errors with the Elections Guide API. This forced us to completely pivot our research question and use our plan B, even before starting NB01. 

We switched to analysing Wisconsin inequality patterns using the US Census Bureau APIs, which provided reliable access to demographic, geographic and business data. Looking back, brainstorming a plan B during Auterm Term to mitigate risks was the right choice. This taught me the importance of having backup data sources and testing API access early in projects. 