## My Major Contributions

**Most significant commits:** 
- 5497ff7 - In this commit, I pushed the first "skeleton" of the regression analysis. I first loaded the data from NB02, explored it, and made the initial regression analysis to see what the first preliminary results were.
- 63c8e3a - I decided to change our focus of variable of interest from average employee per business to population density and made the first few preliminary visualisations, as well as wrote up the economic theory behind what our expectations for our research question were.
- cce4658 - I wrote in more detail about the econometric assumptions underpinning our regression analysis and our limitations.
- f903598 - I wrote the conclusions to our findings.
- 3db2d0f - I made the final visualisation options. 

**What I implemented:**
My main responsibility was the making of NB03, from the regression and the several technical decisions that entailed, to the writing of the economic rationale/interest behind our question and the econometric theory. More specifically, in NB03, I implemented OLS, checked for multicollinearity across regressors and made visual checks to strengthen the credibility of our assumptions, such as the Q-Q plot and the residual scatter plot. I then discussed the Gauss-Markov assumptions and what was credible vs what had to be controlled (for example, heteroskedasticity). Moreover, I also created several visualisations of our regression outcome, such as the regression table output and the side-by-side comparison of the scatter plots between gini coefficient and log(population density) and gini coefficient and log(percentage of labour force employed in professional work sector at the county level, i.e. pct_professional). 

**Technical decisions:**
I chose to drop pct_bachelors from the regression after preliminary multicollinearity checks. The regressor exhibited a high correlation with both pct_professional and median_income, both essential controls for our regression. Given we were mainly concerned with the effects that education has on income levels and inequality, I think median_income already captures and controls for those aspects. This helped lower multicollinearity in our model, lowering standard errors and increasing precision of our linear estimates.

Having carried out the regression, some VIF checks indicated median_income and pct_retail drove moderately high multicollinearity thereby causing increased standard errors. As more thoroughly explained in NB03, this in some sense raises the bar for statistical significance and given pct_retail was statistically significant, whilst median_income was a key general socio-economic county level control, both were ultimately kept in order to favour a more accurate model at the expense of increased imprecision.

I decided to use HC1 heteroskedasticity robust standard errors despite our residual plot broadly indicating little of it because if there truly were very little the difference between the regression outcomes with or without the robust standard errors would be negligible. As it turned out, using them did indeed correct for heteroskedasticity and the difference ended up being non-trivial. HC3 heteroskedasticity and small-sample robust standard errors were initially used but were too punishing and were overcorrecting because, given our sample size of 72, we had no need to correct for small sample properties.


For the website, I chose a static website using GitHub Pages and Jekyll with custom CSS styling, choosing this approach for its simplicity, easy version control through Git, and the ability to write content in markdown while having full design control through CSS customisation. The design features interactive components (sliders for key findings, flip cards for team profiles, clickable info bubble for visualisation notes...) to create a cohesive and user-friendly presentation of our Wisconsin inequality analysis.

**Challenges and solutions:**
[Describe problems you encountered and how you solved them]

<img width="1756" height="930" alt="image" src="https://github.com/user-attachments/assets/e2a8de82-b807-4159-9b95-ddb8f9e800ce" />
NOTE: The above image contains all my actual commits. In attempting to clean up the repository, I  had to update the .env file and that led me to take Claude's advice to force push something, which ended up deleting most of my commits.
