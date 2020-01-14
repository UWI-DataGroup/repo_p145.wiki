> ## repo_p145 – SES Index Computation   
### Project p145 (Streetscapes). Algorithm repository  

In this report we document the computation of a socioeconomic index score by enumeration district using
the 2010 Barbados Census. Data have been collected on all enumeration districts (small unit of area level statistical analysis) by the Barbados Statistical Service. Socioeconomic variables which have been collected in this census were income, education, crime, occupation, main activity, age, ethnicity, household size, single mothers and liveborn children, work activity, relationship to head of household, house tenureship, vehicle ownership, household amenities, number of rooms, number of bedrooms, number of bathrooms, religion, toilet presence and marital status. This dataset is anecdotally expected to represent full enumeration of the greater proportion of the living population of Barbados. The SES index will be computed using data reduction statistical techniques such as principle component analysis and/or Least Absolute Shrinkage and Selection Operator regression (LASSO). 

For details of each Stata algorithm in this project, see the Table below: 
  
|DO file|Description|
|---|---|
|`SES_BSS_ED_000.do`|Statistical Analysis Plan for SES index computation.|
|`SES_BSS_ED_001.do`|Data received from Barbados Statistical Service. October 1st, 2019. Data extraction, preparation and cleaning.|
|`SES_BSS_ED_002.do`|Data management and merging of individual datasets for one flat file dataset.|
|`SES_BSS_ED_003.do`|Transforming count variables into proportions for later analysis for principle component analysis (PCA).|
|`SES_BSS_ED_004_small` `SES_BSS_ED_004_medium` `SES_BSS_ED_004_small`|Data analysis: Correlations and PCA analysis. Sensitivity analysis also presented considering different methods for component retention and variable model combinations|
|`SES_BSS_ED_005.do`|Multiple Imputation and LASSO regression models. Multiple imputation will be conducted using chained regression equations. LASSO regression will be used as an alternative to PCA for variable selection in the computation of the SES Index by ED|
|`SES_BSS_ED_006` `SES_BSS_ED_007`|Sensitivity analysis using different LASSO regression models using methods such as cross-validation; minimum BIC and selection adaptive. Along with these analyses principle component analysis along with ranking of scores will be conducted. Final model utilized will be used to produce SES maps for Barbabdos.|
|`SES_BSS_ED_008`|Variable Selection models for Principle Component Analysis.|
