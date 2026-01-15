📊 EDA Capstone Project
Exploratory Data Analysis on Online Retail Purchase Behavior (2022–2024)
📌 Project Overview

This project analyzes online retail transaction data from 2022 to 2024 to understand customer buying behavior and sales trends.
Using R, the project explores product demand, revenue patterns, and regional performance to support data-driven business decisions.

🎯 Objectives

Clean and preprocess the dataset

Analyze sales trends and seasonal patterns

Identify top-selling products

Find high-revenue countries

Calculate key metrics like total revenue and average order value

Visualize insights using ggplot2

Generate an automated EDA report

🛠 Tools & Technologies

R

RStudio

ggplot2

dplyr

janitor

DataExplorer

📂 Dataset

File: online_sales_dataset.csv

Contains transaction details like:

Invoice number

Product description

Quantity

Unit price

Date

Country

⚙️ Methodology

Imported data using read.csv()

Cleaned column names using janitor::clean_names()

Removed duplicates using distinct()

Converted date format using as.Date()

Created new feature:

revenue = quantity * unit_price

Extracted year and month from date

Visualized:

Monthly revenue trends

Top 10 products by revenue

Top 10 countries by revenue

Generated EDA report using DataExplorer::create_report()

📈 Key Insights

Identified top-performing products

Found peak sales months (seasonal trends)

Discovered countries contributing highest revenue

Understood relationship between quantity, price, and revenue features

