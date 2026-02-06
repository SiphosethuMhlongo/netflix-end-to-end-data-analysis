# netflix-end-to-end-data-analysis
## Overview 
End-to-end Netflix data analytics project demonstrating Excel data cleaning, SQL-based relational modeling in MySQL, and interactive Power BI dashboards.
The dashboard focuses on content composition, growth trends, genre and rating distribution, and title-level exploration to support data-driven insights into Netflix’s global content strategy.

The project demonstrates how messy, real-world data can be transformed into a clean relational model and meaningful analytics through structured data preparation and visualization.

---

## Problem Statement
The raw Netflix dataset contained all information in a single flat table, with several challenges:
- Multiple values stored in single cells (e.g. countries, cast members, genres)
- Inconsistent formatting and missing values
- No relational structure suitable for scalable analysis
- Limited ability to explore individual titles without cluttering high-level insights

The objective was to:
- Clean and normalize the data
- Design a relational database structure
- Build dashboards that support both high-level overview analysis and detailed title-level exploration

---

## Data Pipeline

### Data Source
- Netflix Movies and TV Shows dataset sourced from **Kaggle**
- Original format: **Excel (.xlsx)**
- Original columns included:
- show_id, type, title, director, cast, country,
date_added, release_year, rating, duration,
listed_in, description

---

### Data Preparation (Excel)
The dataset was cleaned and prepared using Microsoft Excel before being loaded into a database.

Key steps included:
- Using **Text to Columns (comma-delimited)** to separate multi-value fields such as:
  - Countries
  - Cast members
  - Directors
  - Genres (`listed_in`)
- Applying **Find & Replace** to handle missing values and inconsistencies
- Standardizing column names and data formats
- Creating new helper columns where necessary to support analysis

To validate and explore the data, common Excel functions were used:
- `IF`
- `SUMIFS`
- `COUNTIFS`
- `VLOOKUP`
- `XLOOKUP`

Pivot tables were also created to confirm:
- Distribution of Movies vs TV Shows
- Titles by rating
- Titles by genre

This step ensured the data was accurate and logically consistent before database modeling.

---

### Data Modeling & SQL (MySQL Workbench)
After cleaning, the dataset was normalized into multiple tables using **`show_id` as the primary key** to create a relational structure.

The following tables were created:
- Titles
- Descriptions
- Cast
- Directors
- Countries
- Genres (`listed_in`)

Each table was imported individually into **MySQL Workbench**, where relationships were established to support one-to-many mappings between titles and their related attributes.

SQL was used to:
- Validate relationships between tables
- Perform aggregations and joins
- Prepare the data for business intelligence reporting

This relational design reduced redundancy and enabled efficient querying and filtering.

---

### Visualization (Power BI)
Power BI was connected directly to the MySQL database to maintain a clean and scalable data pipeline.

The report was designed with two complementary views:
- A high-level **overview dashboard** for strategic insights
- A **title-level drill-down view** for detailed content exploration

Interactive slicers allow users to:
- Search for specific titles
- Filter content by genre

Dynamic cards display key metadata such as content type, rating, release year, and formatted runtime, while maps and charts provide geographical and categorical context.

---

## Dashboard Preview

 **Overview Dashboard**  
<img width="1043" height="626" alt="Image" src="https://github.com/user-attachments/assets/8d04bc49-bfd2-4361-b2e0-d0ddfbc68c2d" />
This view highlights overall content volume, growth trends over time, top genres, rating distribution, and global availability.



**Title-Level Drill-Down Dashboard**  
<img width="1046" height="627" alt="Image" src="https://github.com/user-attachments/assets/b52c769f-0163-47eb-a82e-b54d052e0e99" />  
This view shows searchable title and genre filters, detailed metadata, country availability, and content descriptions.

---

## Key Insights

### Content Composition & Growth
- Netflix hosts **8,800+ titles**, with movies forming the majority of the catalog.
- Content additions increased significantly after **2016**, reflecting Netflix’s rapid global expansion.
- International Movies and Dramas are among the most dominant genres.

### Ratings & Audience Targeting
- **TV-MA and TV-14** account for the largest share of content, indicating a strong focus on mature audiences.
- Family-oriented content exists but represents a smaller portion of the overall catalog.

### Global Availability
- Netflix content spans **120+ countries**, reinforcing its position as a global streaming platform.
- Certain regions show higher concentrations of available titles, suggesting regional production and licensing strategies.

### Title-Level Exploration
- Separating overview analysis from title-level drill-down improves clarity and usability.
- Searchable filters enable quick discovery of specific titles or genres.
- Formatting runtime into hours and minutes improves readability and user experience.

---

## Analytical Focus
This project demonstrates core **data analyst skills**, including:
- Cleaning and preparing messy, real-world data for analysis
- Structuring data into a relational model for efficient querying
- Using SQL to validate, aggregate, and explore data
- Building interactive dashboards to analyze trends, distributions, and patterns
- Translating raw data into clear, interpretable insights through visualization

The focus of this project is on **data accuracy, structure, and exploratory analysis**, rather than business strategy or decision-making.

---

## Tools Used
- **Microsoft Excel** – Data cleaning, text-to-columns, validation, pivot tables
- **MySQL Workbench** – Relational database design and SQL querying
- **Power BI** – Data modeling, DAX calculations, and interactive dashboards

---

## How to Explore This Project
- View dashboard screenshots in the `screenshots` folder
- Download and open the Power BI `.pbix` file to interact with slicers and explore insights dynamically

---

## Notes
- The dataset is publicly available and used for educational and portfolio purposes.
- All analysis and design decisions reflect real-world data analytics practices.

---

## Author
Siphosethu Shaun Mhlongo Computer Science Graduate
