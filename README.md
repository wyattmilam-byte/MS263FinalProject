Project Description:
Analysis of Reef Check Macroalgae data observations on brown macroalgae species abundance.

Read in KelpBeds.csv to access the dataset used by the Reef Check Dataset
use pd.read_csv

Packages Needed:
import numpy as np
import matplotlib.pyplot as plt
import pandas as pd
from scipy import linalg
import seaborn as sns
import pingouin as pg

Project Summaries:
1) Introduction - Broad overview on brown macroalgae distribution from cold to warmer water marine communties
2) Methods/Data Filter - Description of the Reef Check SWATHE survey methods and data filtering methods including functions that create subset indices that condense the intial data
   Ex: kelp_idx = (algae['Classcode']== 'giant kelp') | (algae['Classcode']== 'so. sea palm') | (algae['Classcode']== 'pterygophora')
        macro = (algae[kelp_idx])
3) Results - Creating a function that inputs each species and site to create a barplot to display visual differences
   Ex: def site_plot(site):
    '''Create a function that '''
    harryplotter = sns.catplot(data = site, kind = 'bar', x = 'Classcode', y = 'Amount')
    plt.xticks(rotation=30)
    plt.xlabel('Species Identified')
    plt.ylabel('SWATHE counts')
    return harryplotter
4) Statistical Testing: ANOVA and Post-Hoc tests across all group comparisons
5) Discussion/Conclusion

AI Policy: 
No AI assistance was not used during any the analysis of the filtered data, and all plots where made without the use of AI
