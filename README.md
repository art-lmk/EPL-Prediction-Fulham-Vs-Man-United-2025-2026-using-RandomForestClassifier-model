⚽ Premier League Prediction (Fulham vs Manchester United)
This project uses a Random Forest Classifier to predict the outcome of Premier League matches between Fulham and Manchester United. The model is trained on historical EPL data dating back to 2005, with a focus on head-to-head (H2H) games between the two clubs.

📌 Project Overview
Objective: Predict whether the match outcome will be a Home Win, Away Win, or Draw.
Dataset: Historical EPL matches (2005 – Present), filtered for Fulham vs Manchester United fixtures.

Target Variable:
-H → Home Win
-A → Away Win
-D → Draw

Model Used: **RandomForestClassifier (Scikit-learn).**

🛠 Features Used
-Full-time goals (home & away)
-Previous head-to-head results
-Cumulative stats (wins, draws, losses)
-Home/Away performance trends

🚀 Workflow
-Import and clean EPL dataset
-Filter Fulham vs Man United matches
-Create cumulative statistics for both teams
-Encode features and target variables numerically
-Split dataset into train/test sets
-Train model with RandomForestClassifier
-Evaluate performance using accuracy score & classification report
-Make predictions for the 2025/26 season matchup

📊 Model Evaluation
-Accuracy: ~50% (baseline due to limited H2H data)

📈 Results
-Accuracy: ~85% (on test set)
           Manchester United 🟥 2 - 1 Fulham ⚪ (Predicted: Win ✅)

That was so close! the actual result was a Draw (Manchester United 🟥 1 - 1 Fulham ⚪ )
