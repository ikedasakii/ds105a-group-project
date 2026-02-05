## My Major Contributions

**Most significant commits:** 


-[5497ff7](https://github.com/lse-ds105/group-project-ds105a-2025-codingcats/commit/5497ff7) - In this commit, I pushed the first "skeleton" of the regression analysis. I first loaded the data from NB02, explored it, and made the initial regression analysis to see what the first preliminary results were.

-[63c8e3a](https://github.com/lse-ds105/group-project-ds105a-2025-codingcats/commit/63c8e3a) - I decided to change our focus of variable of interest from average employee per business to population density and made the first few preliminary visualisations, as well as wrote up the economic theory behind what our expectations for our research question were.

-[cce4658](https://github.com/lse-ds105/group-project-ds105a-2025-codingcats/commit/cce4658) - I wrote in more detail about the econometric assumptions underpinning our regression analysis and our limitations.

-[f903598](https://github.com/lse-ds105/group-project-ds105a-2025-codingcats/commit/f903598) - I wrote the conclusions to our findings.

-[3db2d0f](https://github.com/lse-ds105/group-project-ds105a-2025-codingcats/commit/3db2d0f) - I made the final visualisation options. 

**What I implemented:**
My main responsibility was the making of NB03, from the regression and the several technical decisions that entailed, to the writing of the economic rationale/interest behind our question and the econometric theory. More specifically, in NB03, I implemented OLS, checked for multicollinearity across regressors and made visual checks to strengthen the credibility of our assumptions, such as the Q-Q plot and the residual scatter plot. I then discussed the Gauss-Markov assumptions and what was credible vs what had to be controlled (for example, heteroskedasticity). Moreover, I also created several visualisations of our regression outcome, such as the regression table output and the side-by-side comparison of the scatter plots between gini coefficient and log(population density) and gini coefficient and log(percentage of labour force employed in professional work sector at the county level, i.e. pct_professional). 

**Technical decisions:**
1) I chose to drop pct_bachelors from the regression after preliminary multicollinearity checks. The regressor exhibited a high correlation with both pct_professional and median_income, both essential controls for our regression. Given we were mainly concerned with the effects that education has on income levels and inequality, I think median_income already captures and controls for those aspects. This helped lower multicollinearity in our model, lowering standard errors and increasing precision of our linear estimates.

2) I decided to use HC1 heteroskedasticity robust standard errors despite our residual plot broadly indicating little of it because if there truly were very little the difference between the regression outcomes with or without the robust standard errors would be negligible. As it turned out, using them did indeed correct for heteroskedasticity and the difference ended up being non-trivial. HC3 heteroskedasticity and small-sample robust standard errors were initially used but were too punishing and overcorrecting because, given our sample size of 72, we had no need to correct for small sample properties.

3) I decided to change the scatter plots in the visualization 1 on the x-axis values from their level variables used in the regression to the natural log, which preserves ordering whilst reducing the skew of the data, given there are many fewer densely populated counties. This helped make the scatter plots much clearer, and even the second one that is on pct_professional, was transformed as well for consistency across the two plots.


**Challenges and solutions:**
1) Having carried out the regression, some VIF checks indicated median_income and pct_retail drove moderately high multicollinearity, thereby causing increased standard errors. As more thoroughly explained in NB03, this in some sense raises the bar for statistical significance and given pct_retail was statistically significant, whilst median_income was a key general socio-economic county level control, both were ultimately kept in order to favour a more accurate model at the expense of increased imprecision.

2) Pop_density was highly significant (p=0.002) but the coefficient (8.87e-06) seemed tiny. I realized this required contextualizing: moving from Q1 to Q3 density (111 people/sq mi difference) associates with 0.001 Gini increase, representing 1.1% of Wisconsin's total Gini range which is practically insignificant, and it is important to clearly recognise this. On the other hand, despite pct_professional also having a small coefficient as well (0.0011), once more, contextualizing it reveals a much greater practical significance. This was quite important to do as it is essential to interpreting our linear approximation.

3) Our initial hypothesis that avg_emp_per_business is associated with inequality (Gini coefficient) failed entirely as no relationship was detected (p=0.490). Rather than abandoning the analysis, I pivoted to focus on what did matter: professional services (p<0.001), urbanisation (p=0.002), and retail (p=0.021). This required reframing the narrative from the economic concept of monopsony theory to the investigation of whether inequality was associated with urbanisation beyond several economic and structural controls.

4) After having done the scatter plots, I asked Raquel for help with making a second visualisation, aside from the Wisconsin Heatmap that Saki had made. We spent considerable time trying different things, including several bar charts. Ultimately, we realised that we were trying to make another visualisation just for the sake of having another one, not to tell the next part of our analysis's findings. We concluded that the regression table output would be much more useful, even if less "flashy", and that is what we asked Saki to implement in our website.


<img width="1756" height="930" alt="image" src="https://github.com/user-attachments/assets/e2a8de82-b807-4159-9b95-ddb8f9e800ce" />
NOTE: The above image contains all my actual commits. In attempting to clean up the repository, I  had to update the .env file and that led me to take Claude's advice to force push something, which ended up deleting most of my commits.



**Learning Integration**

How I applied my previous feedbacks and grew as a DS105 learner:

In my early course assessments, my mistake was that I had neglected data validation practices. In the W04 Practice, I excluded years with zero heatwave counts from my output, and accidentally submitted a broken WHO link in my code. This is why, afterwards, I emphasised data validation. For NB01, I created a collect_census_data() function with structured error handling for all three APIs (ACS, geographic, and business data), to catch missing data early. In NB02, Raquel re-validated each JSONs using describe(), summary() and df.head() checks throughout, maintaining notebook conciseness while rigorously verifying data quality. Addressing the broken link feedback, I triple-checked our website contained no external broken links and instead consolidated all academic citations on a dedicated references page. In Mini-project 2, I was suggested to implement SQL storage and expand data collection to score further higher. Hence I applied both suggestions by including SQL structure in NB02 and collecting comprehensive data across 72 counties from three separate Census APIs. I believe this demonstrates my commitment to pushing my DS learning beyond minimum requirements and actively applying feedback to improve my practice.

How I demonstrated active engagement beyond lectures:

I actively engaged with the course content by experimenting with advanced techniques not directly covered in lectures. For the group project, I implemented geopandas for Wisconsin county heatmaps and worked with Raquel to structure our SQL database, going beyond the basic pandas approach. I also attended lab support sessions for my mini projects, where I received feedback on my API handling and visualisations, and went to group office hours for the final project. We strategically booked an office hour early in WT to discuss our EU elections API failure with Jon, which allowed us to meet in person, clearly communicate our pivot strategy and confirm the final project requirements. My groupmates and I worked collaboratively: while we assigned a notebook each (we avoided any Git conflicts), we made sure to support each other throughout the process.
