# Lecture 4

## Applied Statistical Analysis
"Applied statistical analysis refers to the use of statistical method sand techniques to analyze real-world data in order to make in formed decisions, draw conclusions, and solve practical problems. It involves the application of statistical principles to various fields such as science, engineering, business, healthcare, social sciences, and more. The primary goal of applied statistical analysis is to extract meaningful information from data, uncover patterns and trends, test hypotheses, and make predictions or recommendations based on the data."

"Applied statistics is the root of data analysis. The practice of applied statistics involves analyzing data to help define and determine business needs. Modern workplaces are overwhelmed with big data and are looking for statisticians, data analysts, data scientists, and other professionals with applied statistics knowledge who can organize, analyze, and use data to solve real-world problems."

### Key Aspects
* Data Collection
* Data Cleaning and Preprocessing
* Descriptive Statistics
* Exploratory Data Analysis
* Inferential Statistics
* Regression Analysis
* Data Visualization
* Interpretation and Reporting

![image](https://github.com/user-attachments/assets/0c3f22c5-ced0-4514-a870-ffe690686afe)

## Correlation
Correlation is a statistical measure that describes the extent to which two variables change together (i.e., their relationship). 
* 1 is a perfect positive correlation
* 0 means there is no correlation
* -1 is a perfect negative correlation

Correlation (a linear relationship): is important because we want to include features that have the right strength and direction (i.e., features that are correlated with the target)

![image](https://github.com/user-attachments/assets/0da2282a-181e-49e2-b136-d8cfa559f999)

## ROC - Receiver Operating Characteristic
ROC stands for Receiver Operating Characteristic. It's a graphical plot that illustrates the diagnostic ability of a binary classifier system as its discrimination threshold is varied.
* True Positive Rate (TPR) or Sensitivity: This is plotted on the y-axis. It represents the proportion of actual positives correctly identified by the model (e.g., the percentage of cryptojacking cases correctly detected).
* False Positive Rate (FPR): This is plotted on the x-axis. It represents the proportion of actual negatives incorrectly identified as positives (e.g., the percentage of normal cases incorrectly flagged as cryptojacking).

The ROC curve shows the trade-off between sensitivity and specificity (1 - FPR). A model with a curve closer to the top-left corner indicates a better performance, as it shows a higher true positive rate with a lower false positive rate.
The area under the ROC curve (AUC) is often used as a single metric to summarize the model's performance. An AUC of 1.0 represents a perfect model, while an AUC of 0.5 suggests no discrimination, akin to random guessing.

![image](https://github.com/user-attachments/assets/608b2184-545e-439a-828b-f27f26d16b89)

Unsupervised learning for image processing involves analyzing and extracting patterns from images without using labeled data. Unlike supervised learning, where models are trained on labeled datasets (i.e., images with corresponding labels), unsupervised learning works with unlabeled data, discovering hidden structures and relationships in the data. Here are some common techniques and their applications in image processing:

### Clustering
Technique: Clustering algorithms like K-means, hierarchical clustering, and DBSCAN group similar images or regions within images into clusters based on pixel intensity, color, texture, or other features.

**Applications**
* Image segmentation (dividing an image into meaningful segments)
* Organizing large image datasets by grouping similar images together
* Anomaly detection in images by identifying clusters of unusual patterns





































































































