# NYC Airbnb Listings – Exploratory Data Analysis (EDA)

## Project Overview

This project focuses on performing Exploratory Data Analysis (EDA) on the **New York City Airbnb Open Data (2019)** dataset. The main objective is to understand Airbnb listing patterns, room types, pricing, availability, and customer review trends across different neighbourhoods in New York City.

The project includes data inspection, data cleaning, handling missing values, outlier detection, statistical analysis, and data visualization. Sweetviz is also used to generate automated EDA reports.

## Project Structure

```text
.
├── daproject/
│   ├── 09_NYC_Airbnb_Listings_EDA_Project.pdf
│   ├── AB_NYC_2019.csv
│   ├── Airbnb_EDA_Report.html
│   ├── Airbnb_Room_Type_Target_Report.html
│   ├── cleaned_dataset.csv
│   └── daproject.ipynb
│
└── README.md
```

## Dataset Description

**Dataset:** AB_NYC_2019.csv

The dataset contains Airbnb listing information for New York City in 2019.

Important columns include:

- `id` – Unique listing ID
- `name` – Name of the Airbnb listing
- `host_id` – Unique host ID
- `neighbourhood_group` – Borough of the listing
- `neighbourhood` – Neighbourhood name
- `latitude` and `longitude` – Geographic coordinates
- `room_type` – Type of room offered
- `price` – Price per night
- `minimum_nights` – Minimum nights required for booking
- `number_of_reviews` – Total reviews received
- `reviews_per_month` – Average monthly reviews
- `availability_365` – Number of available days in a year

## Objectives

- Understand the structure and characteristics of the dataset.
- Identify and handle missing values.
- Remove duplicate records.
- Detect and handle outliers.
- Perform descriptive statistical analysis.
- Analyze room types, prices, and neighbourhood patterns.
- Create meaningful visualizations.
- Generate automated EDA reports using Sweetviz.

## Technologies Used

- **Python** – Data analysis and processing
- **Jupyter Notebook** – Writing and executing code
- **Pandas** – Data manipulation and cleaning
- **NumPy** – Numerical operations
- **Matplotlib** – Data visualization
- **Seaborn** – Statistical visualization
- **Sweetviz** – Automated exploratory data analysis

## Project Workflow

1. Import the required Python libraries.
2. Load the Airbnb dataset.
3. Inspect the dataset structure and data types.
4. Perform data cleaning and preprocessing.
5. Handle missing values and duplicate records.
6. Detect and handle outliers using the IQR method.
7. Perform descriptive statistical analysis.
8. Analyze important features and relationships.
9. Create visualizations to understand data patterns.
10. Generate automated reports using Sweetviz.

## Visualizations

The project includes visualizations such as:

- Number of listings by neighbourhood group.
- Average price by room type.
- Price distribution across boroughs.
- Relationship between price and number of reviews.
- Correlation heatmap of numerical features.

## Sweetviz Reports

Two automated EDA reports are generated:

1. **Airbnb_EDA_Report.html** – General exploratory data analysis report.
2. **Airbnb_Room_Type_Target_Report.html** – EDA report using the encoded room type feature as the target.

These HTML reports provide a visual summary of the dataset and its feature relationships.

## How to Run the Project

1. Clone or download this repository.
2. Open the project folder.
3. Install the required libraries:

```bash
pip install pandas numpy matplotlib seaborn sweetviz scikit-learn jupyter
```

4. Open Jupyter Notebook:

```bash
jupyter notebook
```

5. Open `daproject/daproject.ipynb`.
6. Run the notebook cells sequentially.

## Project Outcome

This project helps understand the distribution of Airbnb listings across New York City, differences in room types and pricing, and patterns in reviews and availability. It also demonstrates practical skills in Python-based data cleaning, statistical analysis, visualization, and exploratory data analysis.

## Conclusion

The NYC Airbnb Listings EDA project provides insights into the Airbnb rental market using data analysis techniques. Through data preprocessing, statistical methods, visualizations, and automated reporting, the project demonstrates how raw data can be transformed into meaningful information to support better understanding and decision-making.

---

**Project Type:** Exploratory Data Analysis (EDA)  
**Dataset:** NYC Airbnb Open Data – 2019  
**Language:** Python
