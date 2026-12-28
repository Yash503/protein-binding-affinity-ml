# Predicting protein–compound binding affinity with IBM watsonx

**Yash Golwala**  
Presented at the Southern California Conferences for Undergraduate Research (SCCUR), November 22, 2025  
Mentor — Dr. S. H. Zaidi, San José State University

[View the 16-slide conference presentation (PDF)](presentation/SCCUR-2025.pdf)

## Research question

How closely can a machine learning model estimate the strength of a compound’s interaction with a protein? I explored this question using a [Kaggle dataset](https://www.kaggle.com/datasets/shahriarkabir/drug-discovery-virtual-screening-dataset) of 1,000 molecular samples. The presentation describes 16 molecular descriptors per sample and reports binding affinity as pKi.

## My work

I used IBM watsonx AutoAI to compare regression models, reviewed their prediction errors, and presented the findings at SCCUR. The modeling took place within watsonx. This repository documents the presentation and findings without standalone training code or raw data.

## What the comparison showed

Snap Boosting and Batched Tree Ensemble tied for the lowest reported cross-validation root mean square error (RMSE) at **0.287** (slide 12). RMSE measures how far predictions fall from the measured values, giving greater weight to larger errors.

For Snap Boosting (pipeline 4), the holdout RMSE was **0.284** and holdout R² was **0.915** (slide 14). These figures describe performance on the held-out portion of the dataset.

The result ranks the models in this comparison. It does not establish how accurately the model would predict binding affinity in a new dataset or whether it could replace experimental measurements.
