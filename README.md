# pr9..
# 📊 Student Sales Data Analysis & Visualization Tool

A command-line Python application built using Object-Oriented Programming (OOP) to load, clean, analyze, and visualize CSV datasets using **Pandas**, **NumPy**, **Matplotlib**, and **Seaborn**.

---

## 🚀 Features

1. **Dataset Loading**: Easily load any local `.csv` file with built-in error handling.
2. **Data Exploration**:
   - View the first 5 (`head`) and last 5 (`tail`) records.
   - Inspect column names, data types, and dataset summary (`info`).
3. **DataFrame Operations**:
   - **Merge**: Concatenate a second CSV dataset with the current dataset.
   - **Split**: Divide the dataset into two equal halves for quick inspection.
4. **Missing Data Management**:
   - Detect and display rows containing null (`NaN`) values.
   - Impute missing numeric values using the column **mean**.
   - Drop rows with missing values or replace them with a custom value.
5. **Descriptive Statistics & NumPy Analysis**:
   - Generate statistical summaries (count, mean, min, max, quartiles), standard deviation, and variance.
   - Perform array-level NumPy calculations (sum, average, highest, lowest) on numeric columns.
6. **Data Visualization**:
   - **Bar Chart** & **Trend Line Chart**
   - **Scatter Diagram** (custom X and Y column selection)
   - **Sales Distribution** (Grouped Pie Chart)
   - **Correlation Heatmap** (with annotations)
   - **Histogram** & **Stack Plot**
7. **Export Charts**: Save the most recently generated chart directly as an image file (`.png`, `.jpg`, etc.).

---

## 🛠️ Tech Stack & Prerequisites

Make sure you have Python 3.x installed along with the following libraries:

* `pandas`
* `numpy`
* `matplotlib`
* `seaborn`

### Installation

Install all required dependencies using `pip`:.

💻 How to Run
Save the Python script as sales_analyzer.py (or your preferred filename).

Open your terminal or command prompt and navigate to the project directory.

Run the script:

Bash
python sales_analyzer.py
Follow the interactive on-screen menu to load your CSV dataset and explore the features.

📋 Expected CSV Structure (For Best Visualization Results)
While data exploration, cleaning, and statistics work on any CSV file, the built-in default charts (Bar, Line, Pie, Histogram, Stack Plot) reference specific column indices:

Column Index 1: Category / Label (used for Bar Chart X-axis)

Column Index 2: Group Category (used for Pie Chart grouping)

Column Index 3: Numeric Values / Sales (used for Y-axis, Histogram, and Stack Plot)

📂 Menu Overview
Plaintext
========== Data Analysis & Visualization Program ==========
1. Load Dataset
2. Explore Data
3. Perform DataFrame Operations
4. Handle Missing Data
5. Generate Descriptive Statistics
6. Data Visualization
7. Save Visualization
8. Exit
===========================================================
🤝 Contributing
Feel free to fork this repository, improve the CLI menu (such as linking numeric_analysis to the main menu or adding dynamic column selection for all charts), and submit a pull request.


---

<ElicitationsGroup message="આગળ તમે શું કરવા માંગો છો?">
  <Elicitation label="આ README ને ડાઉનલોડ કરવા માટે .md ફાઇલ બનાવો" query="Create a downloadable README.md file for this StudentSalesAnalyze Python project."/>
  <Elicitation label="કોડમાં રહેલી નાની ભૂલો અને સુધારા બતાવો" query="Review my StudentSalesAnalyze Python code and fix any bugs or missing menu options like numeric_analysis."/>
</ElicitationsGroup>

```bash
pip install pandas numpy matplotlib seaborn
