NVH Analysis Dashboard
Overview: This repository contains a Power BI dashboard (NVH Analysis Dashboard.pbix) built to analyze Noise, Vibration, and Harshness (NVH) data for automotive systems. The goal is to help engineers identify abnormal patterns, track test performance, and quickly isolate sources of NVH issues.

Key Features:
NVH KPI Summary: High-level metrics for noise levels, vibration amplitudes, harshness indices, and test conditions.
Spectrum & Frequency Insights: Visuals highlighting dominant frequencies, harmonic behavior, and frequency-domain anomalies.
Component-Level Breakdown: Comparison of NVH performance across components (engine, chassis, suspension, cabin points, etc.).
Time-Series Trends: Plots for noise and vibration levels over time under different operating conditions.
Test Condition Analysis: Insights by speed, load, RPM, temperature, and other relevant parameters.
Outlier Detection: Indicators showing abnormal spikes that may indicate defects or system degradation.

File Structure: 
NVH Analysis Dashboard.pbix   # Main Power BI dashboard
README.md                     # Project documentation

Data Requirements: The dashboard expects NVH measurement data with fields such as:
Test ID / Vehicle ID
Sensor location
Time
Frequency (if FFT-based)
Acceleration / Velocity / Displacement
Sound pressure level (SPL)
RPM / Load / Speed
Environmental parameters (optional)
If column names differ, update the model in Power BI.

How to Use: 
Open the .pbix file in Power BI Desktop.
Refresh the data connection to point to your NVH dataset.
Ensure the data fields align with the existing model.
Publish to Power BI Service if needed.

Requirements: 
Power BI Desktop (latest version)
Access to your NVH datasets (Excel, CSV, database, DAQ exports, etc.)
Customization Notes
DAX measures are created for NVH KPIs and derived metrics.
The dashboard uses slicers for sensor location, test type, and operating condition.
Themes and visuals can be customized as needed.
