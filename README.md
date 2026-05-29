# Airbnb Data Analysis Mini Project

This project is a beginner-friendly Python data analysis exercise focused on exploring Airbnb listing data using **Pandas** and **Matplotlib**. The notebook walks through loading an Airbnb dataset, exploring listing distribution across New York City neighbourhood groups, calculating estimated revenue, and visualizing revenue trends.

## Project Overview

The goal of this project is to practice core data analysis skills in Python, especially using Pandas for data manipulation and Matplotlib for visualization. The analysis focuses on answering business-style questions such as:

- Which neighbourhood group has the highest number of Airbnb listings?
- What percentage of total listings does each neighbourhood group represent?
- Which neighbourhood groups generate the highest average revenue?
- What are the top revenue-generating neighbourhoods within Manhattan, Brooklyn, and Queens?
- Which room types generate the highest average revenue in the top neighbourhoods?

## Dataset

The project uses an Airbnb CSV file named:

```text
airbnb_2.csv
```

The dataset includes Airbnb listing details such as neighbourhood group, neighbourhood, price, number of reviews, and room type.

> Note: The CSV file is not included in this notebook upload. To run the project locally, place `airbnb_2.csv` in your project folder and update the file path in the notebook.

## Tools and Libraries Used

- Python
- Jupyter Notebook
- Pandas
- Matplotlib
- Tabulate

## Key Skills Practiced

- Importing and reading CSV files with Pandas
- Inspecting datasets using `.info()`
- Subsetting DataFrames
- Filtering rows using conditions and `.isin()`
- Counting records using `.value_counts()`
- Creating calculated columns
- Grouping and aggregating data using `.groupby()`
- Sorting grouped results
- Identifying top-performing categories
- Creating bar charts with Matplotlib
- Formatting tabular output using Tabulate

## Project Workflow

### 1. Import Libraries

The notebook begins by importing the required Python libraries:

```python
import pandas as pd
import matplotlib.pyplot as plt
from tabulate import tabulate
from matplotlib.ticker import MaxNLocator
```

### 2. Load the Dataset

The Airbnb CSV file is loaded into a Pandas DataFrame:

```python
data = pd.read_csv(file_path)
df1 = pd.DataFrame(data)
```

The dataset structure is reviewed using:

```python
df1.info()
```

### 3. Analyze Listings by Neighbourhood Group

The project counts Airbnb listings across the five New York City neighbourhood groups:

- Manhattan
- Brooklyn
- Queens
- Bronx
- Staten Island

It also identifies the neighbourhood group with the largest number of listings.

### 4. Calculate Listing Percentages

The notebook calculates what percentage of total listings belongs to each neighbourhood group.

### 5. Create a Revenue Column

A new calculated column called `revenue` is created using:

```python
df1['revenue'] = df1['price'] * df1['number_of_reviews']
```

This provides an estimated revenue metric based on listing price and number of reviews.

### 6. Visualize Average Revenue by Neighbourhood Group

The project groups data by neighbourhood group and calculates average revenue. A bar chart is created to compare average revenue across groups.

### 7. Identify Top Revenue-Generating Neighbourhoods

The notebook filters the dataset to include only:

- Manhattan
- Brooklyn
- Queens

It then groups the data by neighbourhood group and neighbourhood to identify the top revenue-generating neighbourhoods.

### 8. Analyze Room Type Revenue

The final challenge identifies the top average revenue-generating room type for selected neighbourhoods and visualizes the results using a bar chart.

## How to Run This Project

1. Clone this repository:

```bash
git clone <your-repository-url>
```

2. Navigate to the project folder:

```bash
cd <your-project-folder>
```

3. Install the required libraries:

```bash
pip install pandas matplotlib tabulate
```

4. Place the dataset file in the project folder:

```text
airbnb_2.csv
```

5. Update the notebook file path if needed:

```python
file_path = "airbnb_2.csv"
```

6. Open the notebook:

```bash
jupyter notebook Airbnb_Exercise_Student_Facing_021023.ipynb
```

7. Run the cells in order.

## Recommended Repository Structure

```text
Airbnb-Data-Analysis/
│
├── Airbnb_Exercise_Student_Facing_021023.ipynb
├── airbnb_2.csv
├── README.md
└── images/
    └── airbnb_header.jpeg
```

## Sample Insights

This project helps uncover insights such as:

- Which NYC neighbourhood groups dominate Airbnb listing volume
- How listing volume is distributed across neighbourhood groups
- Which neighbourhood groups have higher estimated average revenue
- Which neighbourhoods are the strongest revenue contributors
- Which room types perform best within high-revenue neighbourhoods

## Future Improvements

Possible next steps for this project include:

- Cleaning missing or inconsistent values
- Adding more visualizations for price and review distributions
- Comparing revenue by room type across all neighbourhood groups
- Creating an interactive dashboard using Tableau, Power BI, or Plotly
- Replacing the estimated revenue formula with a more realistic metric if booking frequency data is available
- Adding markdown explanations for each business question and insight

## Author

Created by **Shraddha Debata** as part of a Python and Pandas data analysis practice project.
