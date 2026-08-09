# FedEx Supply Chain — Exploratory Data Analysis

## Project Overview

This project performs an Exploratory Data Analysis (EDA) of FedEx supply chain data to understand shipment patterns, delivery performance, product characteristics, fulfillment methods, and operational factors.

The analysis focuses on converting raw supply chain data into meaningful business insights that can help improve delivery operations, resource planning, and supply chain decision-making.

---

## Business Problem

A large supply chain generates shipments across different countries, products, vendors, manufacturing sites, shipment modes, and fulfillment methods.

The business needs to understand:

- How shipments are distributed across different shipment modes and fulfillment methods
- Which vendors and manufacturing sites handle the highest shipment volumes
- Which countries and product groups experience higher delivery delays
- How shipment weight and shipment value vary across different categories
- Which operational factors may require further investigation
- How these insights can support better supply chain planning

---

## Business Objective

The objective of this analysis is to identify important patterns and relationships in the FedEx supply chain data and provide actionable insights that can help the business:

- Improve delivery performance
- Identify areas with higher delivery delays
- Understand shipment volume distribution
- Improve resource and capacity planning
- Identify important vendors and manufacturing locations
- Understand product and shipment characteristics
- Support better transportation and fulfillment decisions

---

## Dataset

The dataset contains supply chain shipment information covering areas such as:

- Shipment details
- Product groups
- Vendors
- Manufacturing sites
- Countries
- Shipment modes
- Fulfillment methods
- Shipment weight
- Line item quantity
- Line item value
- Insurance value
- Delivery delay

The dataset contains both categorical and numerical variables, allowing analysis using univariate, bivariate, and multivariate techniques.

### Dataset Source

The SCMS Delivery History dataset is a publicly available supply chain dataset used for educational and analytical purposes. The dataset is included in this repository for reproducibility of the analysis.

---

## Tools & Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Google Colab
- GitHub

---

## Analysis Performed

The project follows a structured EDA workflow.

### 1. Data Understanding

- Imported the required Python libraries
- Loaded the dataset
- Examined the dataset structure
- Reviewed rows and columns
- Identified variable types
- Checked unique values
- Checked duplicate records
- Investigated missing/null values

### 2. Data Cleaning & Preparation

- Reviewed data quality
- Checked numerical and categorical variables
- Investigated duplicate and missing values
- Prepared the dataset for analysis and visualization

### 3. Exploratory Data Analysis

Multiple visualizations were created to investigate shipment and operational patterns.

The analysis includes:

- Shipment distribution
- Vendor shipment volume
- Manufacturing site shipment volume
- Shipment weight distribution
- Shipment mode analysis
- Fulfillment method analysis
- Delivery delay analysis
- Product group analysis
- Country-level delivery performance
- Shipment value analysis
- Correlation analysis
- Pair plot analysis
- Other category-level comparisons

A total of **20 visualizations** were used to explore the dataset from different perspectives.

---

## Key Insights

### Shipment & Fulfillment

- Shipment volume is distributed across multiple fulfillment methods, with both **From RDC** and **Direct Drop** handling significant shipment volumes.
- The distribution of shipments across different shipment modes provides useful information for transportation and capacity planning.
- Air, Air Charter, Ocean, and Truck shipments show substantial differences in their average shipment characteristics.

### Vendors & Manufacturing Sites

- A small number of vendors handle a significantly larger number of shipments than other vendors.
- Some manufacturing sites contribute substantially more shipments than the remaining sites.
- High-volume vendors and manufacturing locations are important from an operational and supply-chain dependency perspective.

### Delivery Performance

- Delivery delay varies considerably across shipment modes.
- Certain countries show substantially higher average delivery delays than others.
- **Congo, DRC** shows the highest average delivery delay among the countries analyzed.
- Product groups also show differences in average delivery delay, which can help identify areas requiring further investigation.

### Product & Shipment Characteristics

- Product groups differ significantly in their average line item values.
- **ARV** has the highest average line item value among the analyzed product groups.
- Shipment weight and line item quantity show meaningful relationships with shipment value-related variables.
- The correlation analysis indicates a strong positive relationship between **Line Item Value and Line Item Insurance**, while **Line Item Quantity and Line Item Value** also show a strong positive relationship.

### Shipment Mode

- Different shipment modes handle shipments with substantially different average weights and values.
- The analysis of shipment mode and delivery delay can help the business investigate transportation efficiency and service performance.

---

## Business Recommendations

Based on the analysis, the following actions can be considered:

1. **Investigate high-delay locations**

   Countries with significantly higher delivery delays should be investigated to identify possible causes such as transportation constraints, customs processes, infrastructure limitations, or operational bottlenecks.

2. **Review shipment mode performance**

   Shipment modes showing unusual delivery-delay patterns should be evaluated further to determine whether transportation planning or mode allocation can be improved.

3. **Monitor high-volume vendors**

   Vendors handling a large proportion of shipments should be monitored closely because operational issues at these vendors could have a larger impact on the overall supply chain.

4. **Strengthen high-volume manufacturing sites**

   Manufacturing sites responsible for a large shipment volume should receive appropriate capacity and resource planning.

5. **Improve planning for high-value products**

   Product groups with high average shipment values should receive appropriate transportation, insurance, and handling considerations because operational issues may have a larger financial impact.

6. **Use shipment characteristics for capacity planning**

   Differences in shipment weight, quantity, value, and transportation mode can be incorporated into better logistics and capacity-planning decisions.

7. **Perform deeper root-cause analysis**

   The EDA identifies important patterns, but further analysis should be performed to determine the underlying causes of delivery delays and other operational issues.

---

## Project Structure
fedex-supply-chain-eda/
│
├── FedEx_Supply_Chain_EDA.ipynb
└── README.md


## How to Run the Project

1. Clone or download this repository.
2. Open `FedEx_Supply_Chain_EDA.ipynb`.
3. Open the notebook using Google Colab or Jupyter Notebook.
4. Upload/provide the required dataset.
5. Run the notebook cells sequentially.

---

## Conclusion

This project demonstrates how Exploratory Data Analysis can be used to understand supply chain operations and transform raw shipment data into actionable business insights.

The analysis identified important differences across vendors, manufacturing sites, shipment modes, fulfillment methods, countries, and product groups. It also highlighted areas where delivery performance and operational efficiency may require further investigation.

Overall, the findings can support better transportation planning, capacity management, vendor monitoring, and identification of potential delivery bottlenecks.

The project also demonstrates a structured approach to data analysis using Python, Pandas, NumPy, Matplotlib, and Seaborn, from initial data understanding and cleaning through visualization, insight generation, and business recommendations.
