# Communicating to Stakeholders - Data Science Nanodegree

### Table of Contents

1. [Installation](#installation)
2. [Project Motivation](#motivation)
3. [File Descriptions](#files)
4. [Results](#results)
5. [Licensing, Authors, and Acknowledgements](#licensing)

## Installation <a name="installation"></a>

The following Python libraries are required to run the code:

- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn (sklearn)

All libraries are included in the Anaconda distribution of Python. The code should run with no issues using Python versions 3.*.

**Note:** The data files (`survey_results_public.csv` and `survey_results_schema.csv`) are not included in this repository but are required to run the notebooks.

## Project Motivation<a name="motivation"></a>

For this project, I was interested in using Stack Overflow Developer Survey data from 2017 to better understand:

1. **How do developers break into the field?** - What educational paths and methods do current developers suggest for those looking to enter the field?
2. **What predicts developer salary?** - Which factors about an individual contribute most significantly to their salary?
3. **Do bootcamps help with diversity?** - What was the state of bootcamps for assisting individuals with breaking into developer roles and increasing diversity in tech careers?
4. **Bootcamp effectiveness** - What does the data suggest about bootcamp graduates in terms of job placement, salary, and educational backgrounds?

The full set of files related to this course are owned by Udacity, so they are not publicly available here. However, you can see pieces of the analysis here. This README also serves as a template for students to follow in creating their own project README files.

## File Descriptions <a name="files"></a>

The repository contains the following files:

1. **HowToBreakIntoTheField.ipynb** - Exploratory analysis examining what current developers suggest as the best methods for breaking into the field of software development. Includes analysis of education recommendations, salary correlations, and job satisfaction by suggested method.

2. **BootcampStats.ipynb** - Analysis focused on bootcamp attendees, including:
   - Gender diversity comparison between bootcamp and non-bootcamp developers
   - Formal education backgrounds of bootcamp attendees
   - Time after bootcamp completion
   - Comparative statistics

3. **Salary.ipynb** - Comprehensive analysis of factors that predict developer salary, including:
   - Data exploration and visualization
   - Correlation analysis
   - Linear regression modeling workflow
   - Feature engineering and selection

4. **Salary_ML.py** - Python script containing helper functions for the salary prediction model:
   - `clean_data()`: Cleans and prepares the dataset for modeling
   - `find_optimal_lm_mod()`: Finds the optimal linear regression model by testing different feature cutoffs
   - Includes data preprocessing, dummy variable creation, and model evaluation

Each notebook uses Markdown cells to walk through the thought process and analysis steps.

## Results<a name="results"></a>

The main findings of the code can be found at the post available [here](https://medium.com/@josh_2774/how-do-you-become-a-developer-5ef1c1c68711).

Key findings include:
- Online courses are the most commonly suggested method for breaking into software development
- Contributing to open source is associated with higher average salaries
- Bootcamps show modest improvements in tech diversity
- Multiple factors contribute to salary predictions, with the model optimized through feature selection

## Licensing, Authors, and Acknowledgements<a name="licensing"></a>

Must give credit to Stack Overflow for the data. You can find the Licensing for the data and other descriptive information at the Kaggle link available [here](https://www.kaggle.com/stackoverflow/so-survey-2017/data).

This project is part of the Udacity Data Science Nanodegree program. Otherwise, feel free to use the code here as you would like! 

