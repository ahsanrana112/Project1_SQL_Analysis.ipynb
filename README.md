Project Overview

This project is part of an internship task to perform SQL-based analysis on the Olist e-commerce customer dataset. The goal is to gain insights into customer demographics and distribution using Google Colab and SQLite.

Dataset

File: olist_customers_dataset.csv

Columns:

customer_id — Unique internal ID for each customer

customer_unique_id — Unique identifier for customers across multiple orders

customer_zip_code_prefix — ZIP code of the customer

customer_city — Customer’s city

customer_state — Customer’s state

Tools Used

Python 3 (Google Colab)

Pandas

SQLite3

Google Colab notebook for running SQL queries

SQL Analysis Performed

Count total number of customers

Count total number of unique customers

Top 10 cities with the most customers

Top 10 states with the most customers

ZIP codes with the highest number of customers

Number of distinct cities per state

Check for duplicate customers (customers appearing multiple times)

How to Run

Open Project1_SQL_Analysis.ipynb in Google Colab.

Upload olist_customers_dataset.csv if not already in Colab.

Run all code cells sequentially to generate results.

Query outputs can be exported to CSV if needed.

Key Insights

The state of SP (São Paulo) has the most customers.

Sao Paulo city has the highest number of customers.

Some customers appear multiple times, indicating they may have multiple addresses or moved locations.

ZIP codes with the highest customer density are concentrated in major cities.
