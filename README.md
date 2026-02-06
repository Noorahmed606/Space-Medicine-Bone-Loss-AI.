Project Title: Predictive Modeling of Bone Mineral Density (BMD) Loss in Astronauts
1. The Problem
Astronauts lose 1% to 2% of bone mass every month in microgravity. This poses a significant risk for long-term missions (like Mars). Monitoring this manually is difficult, so we need a system to predict the loss before it happens.

2. The Solution (My Work)
I developed a Machine Learning model using Python and Scikit-learn to predict bone loss percentage based on:

Age

Duration of the mission (Days)

Exercise hours per day

3. Technical Implementation
Model: Linear Regression (for its transparency in medical predictions).

Library: Scikit-learn, Pandas, NumPy.

Evaluation: The model achieved a Mean Absolute Error (MAE) of 1.6%, which is highly accurate given the simulated constraints.

4. Key Finding
A test on a 40-year-old astronaut on a 100-day mission with 1.5 hours of exercise predicted a 7.27% bone loss, highlighting the need for increased physical activity for this age group.
