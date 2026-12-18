This project tries to predict close prices for houses in California using variables such as number of bedrooms, number of bathrooms, house size, and school district. 

The data comes from the California Regional Multiple Listing Service (CRMLS), a real estate dataset. There are also shapefiles for the school districts in California, from the CA School District Areas 2024-25 dataset. These shapesfiles are used to create categorical predictor variables. 

Preprocessing is done by first removing all missing values (of which there are not a lot). Then, a train/test split is created. Some engineered features are also created (# of bedrooms / # of bathrooms, age of property).

The models tested are linear regression, linear regession with engineered features (0.58 R^2 for test set), decision tree, random forest, and XGBoost (also with engineered features). Linear regression with engineered features and XGBoost perform the best. 

To obtain the results, run the 05_advanced_models and the 03_baseline_model notebooks. 