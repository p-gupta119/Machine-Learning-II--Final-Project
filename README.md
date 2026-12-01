# Machine-Learning-II--Final-Project
DS 4021 final group project repository

Research Question: How much do wearable-derived heart signals (such as resting heart rate and heart-rate variability) and self-reported lifestyle factors improve the prediction of heart disease beyond traditional clinical markers, and is this added value consistent across linear, kernel, ensemble, and neural network models?


scale the dataset down to 2000 total, and then make the development and reporting out of that. replace it in github, but keep the original data set in a separate folder. 

do it in a way we keep the same proportion of classes since it's binary. 

Group	Columns
Clinical (baseline):	age, sex, bmi, diabetes, hypertension, family_history, previous_heart_event, resting_bp, cholesterol, fasting_blood_sugar, max_heart_rate, resting_ecg, exercise_angina, st_depression, st_slope
Wearable:	avg_resting_hr, hrv_score
Lifestyle (self-reported):	smoking_status, alcohol_intake, physical_activity, diet_quality, sleep_hours, stress_level
Unassigned:	region, income_level: decide whether these go in the baseline, the lifestyle group or nowhere
