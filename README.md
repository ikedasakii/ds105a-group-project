[![Review Assignment Due Date](https://classroom.github.com/assets/deadline-readme-button-22041afd0340ce965d47ae6ef1cefeee28c7c493a6346c4f15d667ab976d596c.svg)](https://classroom.github.com/a/nbUfoLSy)
# Group Project DS105A Coding cats

![](docs/homepage.png)

**Authors:**  
- Raquel Berry (https://github.com/RaquelBerry)

- Riccardo Crocetta (https://github.com/riccardocrocetta) 

- Saki Ikeda (https://github.com/ikedasakii)

 
Our individual reflections available in the [`reflections/`](reflections/) folder. 



This project is part of the [LSE DS105A Autumn Term 2025/2026](https://lse-dsi.github.io/DS105/2025-2026/autumn-term/course-info.qmd) course and aims to answer the question: **"Is urbanization associated with income inequality in Wisconsin counties?"** with data from the [US Economic Census API](https://www.census.gov/data/developers/data-sets/economic-census.html). 

We investigate whether population density (our proxy for urbanization) is associated with income inequality (measured by the Gini coefficient) after controlling for economic structure, employment patterns, and industry composition across all 72 Wisconsin counties. 

We decided to address the project the following way: rather than expanding to multiple states or time periods, we focused the analysis on all 72 Wisconsin counties using the most recent complete dataset (2022 ACS 5-year estimates). This provided full geographic coverage of Wisconsin while keeping the data collection manageable. We prioritized variables that could be pulled directly from the Census Bureau API: Gini coefficients, median income, unemployment rates, and industry employment shares. This ensured that the analysis would remain rigorous without requiring manual data integration or additional sources. We invested the saved time in robust econometric methods: heteroscedasticity-corrected standard errors (HC1), multicollinearity diagnostics (VIF checks), and comprehensive residual analysis to ensure valid statistical inference. This focus enabled us to complete the full workflow (collection, cleaning, exploration, and communication) to a high standard, while still producing insights that genuinely address the question of whether urbanization is associated with income inequality after controlling for economic structure.


Our answer to the question is: urbanization itself shows no meaningful association with income inequality in Wisconsin counties. While population density is statistically significant in our regression (p = 0.002), the association is practically negligible: the "urbanization effect" accounts for just 1.1% of Wisconsin's total Gini range, with substantial noise in the relationship. More importantly, we observe stronger associations with economic composition. Professional services employment shows the strongest association in our model (β = 0.0011, p < 0.001), explaining 12.2% of the total Gini range, more than ten times the explanatory power of population density. After controlling for all economic factors, only 3 of 12 tested predictors showed robust significant associations: professional services (strong), retail employment (modest positive), and population density (statistically significant but substantively trivial). The urban-rural inequality gap appears to operate through economic structure rather than urbanization, though our cross-sectional design establishes associations, not causal effects. 

Check out the [website](https://lse-ds105.github.io/group-project-ds105a-2025-codingcats/) to understand how we arrived at this conclusion. 

## Team Contributions & Project Organisation

The project was planned and completed collaboratively, with clear division of responsibilities and regular coordination across team members. We agreed early on the research question, key variables, and overall workflow, and then worked sequentially through the pipeline (data collection → transformation → analysis → website), with each stage building directly on the previous one to minimise conflicts.

Team members also supported one another across sections, providing feedback and assistance where needed to ensure consistency and quality throughout the project.

- Raquel Berry - Data transformation, building the SQLite database, regression analysis and diagnostics, README documentation, and generation of core figures.

- Riccardo Crocetta - Data collection, exploratory data analysis, and development of supporting visualisations.

- Saki Ikeda - Data collection and creation of the GitHub Pages website, including organising content and integrating figures and findings.

Although each member had primary responsibilities, major decisions about variable selection, model specification, and interpretation were discussed and agreed jointly. This ensured the final project is coherent and well integrated rather than a collection of separate parts.


## 📂 Repository Structure 

If you decide to clone this project and try to replicate our analysis, you will eventually end up with the following structure: 

```output 
/
group-project-ds105a-2025-codingcats 
├── Heatmap-notebook.ipynb                         # Generates correlation heatmap 
├── NB01-Data-Collection.ipynb                     # Pulls raw data from APIs / sources 
├── NB02-Data-Transformation.ipynb                 # Cleans, merges, builds SQLite database 
├── NB03-Data-Analysis-and-Visualisation-Final.ipynb # Regression analysis + figures 
├── README.md                                      # Project overview 
├── data/ 
│   ├── raw/                                       # Unprocessed source data 
│   │   ├── .gitkeep 
│   │   ├── wisconsin_acs_data.json               
│   │   ├── wisconsin_business_data.json         
│   │   └── wisconsin_geographic_data.json        
│   └── processed/                                 # Cleaned and structured outputs 
│       ├── key_findings.json                      
│       ├── urban_rural_comparison.csv             
│       └── wisconsin_data.db                      
├── docs/                                          # GitHub Pages website 
│   ├── assets/css/ 
│   │   └── style.scss                             # Site styling 
│   ├── Coding Cats Project Presentation/         
│   │   ├── 1.png 
│   │   ├── 2.png 
│   │   ├── 2-new.png 
│   │   ├── 2-final.png 
│   │   └── 3.png 
│   ├── _config.yml                                configuration 
│   ├── index.md                                   # Home page 
│   ├── aboutus.md                                 # Team page 
│   ├── mainfindings.md                            # Key findings 
│   ├── methodology.md                             # Methods & data 
│   ├── rationale.md                               # Research motivation 
│   ├── references.md                              # Bibliography 
│   ├── homepage.jpg                               
│   ├── aboutus.jpg                               
│   ├── mainfindings.jpg                          
│   ├── methodology.jpg                           
│   ├── rationale.jpg                              
│   ├── references.jpg                             
│   ├── Raquel-profile.jpg                         
│   ├── Ric-profile.jpg                          
│   ├── Saki-profile.jpg                         
│   └── wisconsin_density_gini_sidebyside.png     
├── figures/                                       # Figures generated by analysis 
│   ├── correlation_heatmap_complete.png          
│   ├── main_findings_publication.png              
│   ├── professional_services_log.png            
│   ├── professional_services_quartiles.png       
│   ├── qq_plot_urbanization.png                  
│   ├── residual_plot_urbanization.png            
│   ├── three_panel_story.png                    
│   ├── urban_rural_boxplots.png                   
│   ├── urbanization_inequality_log.png          
│   ├── wisconsin_choropleth_with_numbers.png     
│   ├── wisconsin_density_gini_sidebyside.png     
│   └── wisconsin_gini_choropleth_with_numbers.png 
├── reflections/              # Individual reflection 
│   ├── RaquelBerry.md                              
│   ├── riccardocrocetta.md 
│   └── Sakilkeda.md  
├── .gitignore                                     # Ignored files 
└── .env                                           # File store you will have to make this yourself 
 
```


## How to Run 

1. Clone this repository to your local machine 

    ```bash 

    git clone <github-repo-ssh-url> 

    ``` 

2. Create a `.env` file in the root directory and add your US Economic Census API key:

    ```text
    API_KEY=your_key_here
    ```

3. Install the additional Python packages if you haven't already:

    ```bash
    
    pip install requests python-dotenv pandas numpy matplotlib seaborn statsmodels scipy
    ```

4. Run `NB01-Data-Collection.ipynb` to collect the data.  

    This will populate the `data/raw/` folder with the raw JSON data. 

 
5. Run `NB02-Data-Transformation.ipynb` to recreate the `data/processed/` data.  

    This notebook reads all raw JSON files from `data/raw/`, cleans and standardises demographic, business, and geographic datasets for Wisconsin counties, constructs analysis variables, and builds the final SQLite database.

 
6. Browse `NB03-Data-Analysis-and-Visualisation-Final.ipynb` to see how we explored the data and generated the insights curated for the [website](https://lse-ds105.github.io/group-project-ds105a-2025-codingcats/) .

7. Run `Heatmap-notebook.ipynb` to see how we generated the heatmap correlation figure for the [website](https://lse-ds105.github.io/group-project-ds105a-2025-codingcats/).

8. View the [website](https://lse-ds105.github.io/group-project-ds105a-2025-codingcats/) content to see our full methodology.
 

# 📟 Get in touch 

If you like our work, get in touch with us on LinkedIn or GitHub:
- [Raquel's LinkedIn](https://www.linkedin.com/in/raquel-berry-4b7096207) or [Raquel's GitHub](https://github.com/RaquelBerry)

- [Riccardo's LinkedIn](https://www.linkedin.com/in/riccardo-crocetta-576585289) or [Riccardo's GitHub](https://github.com/riccardocrocetta)

- [Saki's LinkedIn](https://www.Linkedin.com/in/sakiikeda) or [Saki's GitHub](https://github.com/ikedasakii)
