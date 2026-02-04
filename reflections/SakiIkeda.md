## My Major Contributions

**Most significant commits:** 
- [22ea792](https://github.com/lse-ds105/group-project-ds105a-2025-codingcats/commit/22ea792f4c836acf84b87f548f484068254dff31) Create the NB01 basics, including API calls and retrieving data for ACS, geographic and business data
- [c9d6a86](https://github.com/lse-ds105/group-project-ds105a-2025-codingcats/tree/c9d6a86eb971e3aef38233e00d71cf26fb042cb9) Add reflections folder structure and update NB01 with error handling
- [2167692](https://github.com/lse-ds105/group-project-ds105a-2025-codingcats/actions/runs/21676928281) Final additions to the website made

**What I implemented:**

In NB01, I collected Wisconsin Census Data from three APIs: ACS (American Community Survey), Geographic API for county land areas, and Business data for employment and business establishment data. I constructed a function which includes error handling with try-except blocks to manage API failures, authentication errors and networking issues. 

Then, the function converts raw JSON responses into pandas df, displays data previews and handles all API request in one place. Finally, I saved the data to sepearte JSON files in the `data/raw/` folder for use in NB02 and NB03. 

I was also responsible for creating the website. I collaborated with Riccardo, who was in charge of NB03, to extract the markdowns, tables and scatterplots from NB03. Specifically, these included the correlation analysis and county-level visualisations because they directly answered our research question about urbanisation and inequality. Then, I built a static website using GitHub pages and Jekyll using custom CSS styling, featuring 

**Technical decisions:**

1. I chose to create a single `collect_census_data()` function instead of writing separate API request code for each datasets. This eliminates duplicate codes, and ensures consistent error handling across all three APIs.  

2. I integrated try-except blocks to check status codes (401 for authentication, 400 for bad requests) over simpler error catching because providing specific error messages helps with debugging API key issues or parameter problems.

3. I saved each dataset as separate JSON files (ACS, geographic, business) because this preserves the raw data structure for reproducibility, and allows each dataset to be loaded independently in NB02. 

4. I included `df.head(3)` within the collection function because immediate data validation helps catch API response structure changes early, and seeing the column names and data types helps verify that the correct variables were requested.

5. For the website, I chose a static website using GitHub Pages and Jekyll with custom CSS styling, choosing this approach for its simplicity, easy version control through Git, and the ability to write content in markdown while having full design control through CSS customisation. The design features interactive components (sliders for key findings, flip cards for team profiles, clickable info bubble for visualisation notes...) to create a cohesive and user-friendly presentation of our Wisconsin inequality analysis.

**Challenges and solutions:**

Our original idea focused on European parliamentary elections, using the Elections Guide API and Eurostat data. However, we encountered persistent 401 authentication errors with the Elections Guide API. This forced us to completely pivot our research question and use our plan B, even before starting NB01. 

We switched to analysing Wisconsin inequality patterns using the US Census Bureau APIs, which provided reliable access to demographic, geographic and business data. Looking back, brainstorming a plan B during Auterm Term to mitigate risks was the right choice. This taught me the importance of having backup data sources and testing API access early in projects. 

My main challenge for the website creation was the trial-and-error process of making the website visually engaging while keeping in mind all of the DS105 assesment critereas (how to best tell our narrative, answering the research question... etc.). For example, making the OLS output table scrollable while preserving formatting required testing multiple CSS approaches. I tried my best to mix interactive sliders and aesthetic colours whilst communicating with my groupmates to ensure that all of the criterea were met. 

## Learning Integration

**How I applied my previous feedbacks and grew as a DS105 learner**

In my early course assessments, my mistake was that I had neglected data validation practices. In the W04 Practice, I excluded years with zero heatwave counts from my output, and accidentally submitted a broken WHO link in my code. This is why, afterwards, I emphasised data validation. For NB01, I created a collect_census_data() function with structured error handling for all three APIs (ACS, geographic, and business data), to catch missing data early. In NB02, Raquel re-validated each JSONs using describe(), summary() and df.head() checks throughout, maintaining notebook conciseness while rigorously verifying data quality. Addressing the broken link feedback, I triple-checked our website contained no external broken links and instead consolidated all academic citations on a dedicated references page. In Mini-project 2, I was suggested to implement SQL storage and expand data collection to score further higher. Hence I applied both suggestions by including SQL structure in NB02 and collecting comprehensive data across 72 counties from three separate Census APIs. I believe this demonstrates my commitment to pushing my DS learning beyond minimum requirements and actively applying feedback to improve my practice.

**How I demonstrated active engagement beyond lectures**

I actively engaged with the course content by experimenting with advanced techniques not directly covered in lectures. For the group project, I implemented geopandas for Wisconsin county heatmaps and worked with Raquel to structure our SQL database, going beyond the basic pandas approach. I also attended lab support sessions for my mini projects, where I received feedback on my API handling and visualisations, and went to group office hours for the final project. We strategically booked an office hour early in WT to discuss our EU elections API failure with Jon, which allowed us to meet in person, clearly communicate our pivot strategy and confirm the final project requirements. My groupmates and I worked collaboratively: while we assigned a notebook each (we avoided any Git conflicts), we made sure to support each other throughout the process. 