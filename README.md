# Employee_Retention_Predictive_Modeling

## Executive Summary: 

##### The HR department of Salifort Motors want to improve employee satisfaction within the company. They have collected data and want to know what causes employees to leave the company and they want to predict which employees will leave the company in the future. After some analysis, it is clear that the last evaluation date of an employee, the number of projects and employee has, employee tenure and whether or not an employee is overworked have the highest impact on is a employee will leave or not. With this information a Random Forest model was created to predict furure churn. 

##### With this information, the HR department can implement programs that will help improve factors that lead to employees leaving. 

## Business Problem:

##### This project addresses the issue of employee rentention at Salifort Motors. The goal of the following analysis is to understand what factors cause employees to leave and to create a model that predicts whether or not a employee will leave the company.

## Methodology 

##### Since the variable we are analyzing ("left") is a binary catergorical value I built a logistic regression model and tree-based models. The **Random Forest** model's predicitive power outperformed logisitc regression and decision tree models.

##### Additionally, many visuals were created to analyze the relationship between variables. 

 <img width="546" height="482" alt="Screen Shot 2026-08-04 at 4 19 23 PM" src="https://github.com/user-attachments/assets/4296dc6d-24f1-478f-9e3d-c5f9b8e93e82" />
               
            
## Skills: 
##### - Python: pandas, numpy, seaborn, matplotlib, xgboost,sklearn


## Key Insights & Recommendation: 

##### Based on the data The top 4 variables that help predict wheater a employee will leave or not are:
1. last_evaluation
2. number_project
3. tenure
4. overworked

<img width="504" height="283" alt="Screen Shot 2026-08-04 at 4 16 32 PM" src="https://github.com/user-attachments/assets/fe8b55d3-4d90-48f2-839b-3bedbfb00503" />


##### After various correlation tests stakeholders should consider: 
- Placing a cap on the number or projects and hours individual employees can work
- Implementing a more frequent promotion program based on tenure
- Implementing a reward system for working overtime
- Hiring more employees to decrease workload. 


