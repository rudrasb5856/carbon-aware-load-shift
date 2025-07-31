**Project Overview**

Carbon-Aware Load Shifting is a real-time AI-driven system that predicts electricity grid carbon intensity and intelligently schedules flexible energy loads (like EV charging, data centers, or smart appliances) to operate when the grid is greenest. This minimizes the carbon footprint of energy consumption using smart, data-driven automation.

**How the Project Works?**

1. Live Grid Intelligence: The AI analyzes features such as grid carbon intensity, demand, renewable share, job types, and flexibility. 
2. Smart Scheduling: Flexible loads are automatically deferred or advanced to periods with lower emissions for the same energy needs.
3. ML Models: Includes regression (to predict job emissions) and classification (to identify job flexibility or green scheduling) using Random Forests and other algorithms.
4. Data-Driven Optimization: Models are trained on real or synthetic timestamped datasets (carbon_aware_load_shifting.csv), with human-like accuracy achieved through data variety and injected noise.

**How to Use?**

1. Clone or Download Repository
   Download the code and (optionally) the sample dataset file.

2. Install Requirements
   Run the following command if using Jupyter or Google Colab:
   !pip install pandas scikit-learn matplotlib seaborn

3. Prepare Dataset
   Use the provided CSV (carbon_aware_load_shifting.csv), or generate your own using the Python data-generation script provided in the repository.

4. Run Notebooks or Scripts
    Load dataset, preprocess features, and train ML models for regression and classification as described.

5. Experiment
   Predict emissions for new jobs.
   Classify job flexibility or scheduling optimality.
   Visualize and interpret results.

**Key Resources**

- Sample Dataset:

- carbon_aware_load_shifting.csv (included or generated via script)

- Dataset Generation Script:
  See data_generation.py or notebook cell for building realistic datasets.

- Further Reading:
     1.ElectricityMap API for real-time grid carbon intensity
     2.Tomorrow.io Carbon Intensity API
     3.Google & Microsoft carbon-aware computing initiatives

**Project Statement**

This project uses AI to make energy smarter and greener! By predicting the carbon intensity of the electric grid and automating when flexible tasks run, it reduces environmental impact without new hardware or disruption—just better, greener choices, powered by data.
