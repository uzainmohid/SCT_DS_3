<div align="center">
<h1 align="center">🎯 Customer Targeting Engine for Bank Marketing</h1>
<p align="center">
<strong>A Predictive Model to Optimize Campaign ROI</strong>
<br />
<em>Task 3 Submission for the SkillCraft Technology Data Science Internship</em>
</p>
</div>

💼 The Business Challenge: Inefficient Marketing Spend
In today's competitive landscape, banks invest heavily in telemarketing campaigns to attract customers for term deposits. However, a significant portion of this budget is often wasted on contacting customers who have no intention of subscribing.

The core problem: How can a bank intelligently identify and target customers with the highest likelihood of subscribing, thereby maximizing the return on investment (ROI) of its marketing campaigns?

✨ The Solution: A Predictive Classification Model
This project builds a Decision Tree Classifier that acts as a smart filter. Instead of a "spray and pray" approach, this model analyzes historical customer data—including demographics, past interactions, and economic factors—to predict future behavior.

The value proposition is simple: By focusing marketing efforts on the leads identified as "high-potential" by the model, the bank can:

✅ Increase Conversion Rates: Engage with customers who are genuinely interested.

📉 Reduce Operational Costs: Minimize time and resources spent on unproductive calls.

💡 Gain Actionable Insights: Understand the key characteristics of a converting customer.

🛠️ How It's Built: The Machine Learning Pipeline
This project was developed following a structured, end-to-end machine learning workflow.

Step

Description

Tools Used

1. Data Foundation

Loaded and inspected the UCI Bank Marketing dataset, which contains over 41,000 real-world customer records.

Pandas

2. Data Preparation

Cleaned and transformed the raw data into a model-ready format. This involved handling categorical variables via One-Hot Encoding.

Pandas, Scikit-learn

3. Model Construction

Trained a Decision Tree Classifier. A max_depth of 5 was chosen to create a model that is both accurate and easily interpretable.

Scikit-learn

4. Performance Audit

Rigorously evaluated the model's predictive power on unseen data using key metrics like Accuracy, Precision, and Recall.

Scikit-learn, Matplotlib

5. Deployment

The final trained model was saved as a .joblib file, ready to be integrated into a real-world application for scoring new leads.

Joblib

📈 Performance Insights: What the Numbers Mean
The model's performance goes beyond simple accuracy. It tells a story about its real-world effectiveness.

Overall Accuracy: 91.13%

While high, accuracy alone can be misleading in imbalanced datasets. The Confusion Matrix provides a deeper, more actionable insight.

<p align="center">
<img src="images/confusion_matrix.png" alt="Confusion Matrix Visualization" width="600"/>
</p>

Business Insight: The model is exceptionally good at identifying definite "No's" (7108 True Negatives), which helps the bank avoid wasting resources. However, it also correctly identifies 436 "Yes's" (True Positives), which are the high-value leads the marketing team should prioritize. The model provides a clear, data-driven starting point for the sales team.

🌳 Explainable AI: Inside the "Black Box"
A key advantage of a Decision Tree is its transparency. We can visualize the exact logic the model uses to make its predictions. This is crucial for building trust with business stakeholders.

<p align="center">
<img src="images/decision_tree.png" alt="Decision Tree Visualization" width="900"/>
</p>

Business Insight: The tree reveals that the duration of the last call is the most significant predictor. This provides immediate, actionable feedback to the marketing team: engaging calls are more effective than short, transactional ones.

🚀 Technologies & Deployment
Core Libraries: Python, Scikit-learn, Pandas, NumPy

Visualization: Matplotlib, Seaborn

Model Persistence: Joblib

Environment: Jupyter Notebook

To run this project, simply clone the repository and execute the task_3_decision_tree_classifier.ipynb notebook after installing the dependencies from requirements.txt.

👨‍💻 Author
Uzain Mohid S

GitHub: github.com/uzainmohid

uzainmohid@gmail.com

