Possible methods are:  
using physics based models with DEM and weather. This would include fluid dynamics, snow shear, etc  
Using machine learning with weather/snow layers and observed hits. 
Machine learning models  
SVM is better tuned than Linear Logistic Regression. As Dyer found. However, in the case of streaming data it is easier to update dataset with LLR(pg 74 Python Machine Learning)
Consider using ensemble classifier, may get better accuracy with minimal extra work. So do nearest neighbor and SVM and LLR