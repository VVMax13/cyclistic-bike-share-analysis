# Cyclistic Bike-Share Analysis

## Report
Full case study is available here:  
[View Report](report/Cyclistic_Case_Study.pdf)

---

## Project Overview
This project analyzes how casual riders and annual members use Cyclistic bikes differently.

The objective is to generate data-driven insights that can help the company design strategies to convert casual riders into annual members, supporting long-term business growth.

---

## Key Result
Casual riders have approximately 2–3 times longer ride durations than members and show peak activity during weekends, while members demonstrate consistent weekday usage.

---

## Business Task
Identify behavioral differences between:
- Casual riders
- Annual members

Provide actionable recommendations to increase membership conversion.

---

## Tools & Technologies
- Google BigQuery (SQL) – data cleaning and analysis
- Google Sheets – data exploration and visualization
- Microsoft Word (reporting and documentation)

---

## Data Source
Cyclistic trip data (Divvy dataset), including:
- May 2020
- June 2020
- July 2020

The datasets contain trip-level information such as:
- ride start and end time
- user type (member or casual)

---

## Data Processing
Data was processed using SQL in BigQuery:

- Combined datasets using UNION ALL
- Created:
  - ride_length_minutes
  - day_of_week
- Removed:
  - rides with duration ≤ 0 minutes
  - rides longer than 24 hours (outliers)
- Validated user types (member, casual)

---

## Key Insights

### 1. Ride Duration
- Casual riders: approximately 40–48 minutes  
- Members: approximately 16–19 minutes  

Casual riders primarily use bikes for leisure, while members use them for shorter, routine trips.

---

### 2. Usage Patterns
- Casual riders show peak activity during weekends  
- Members demonstrate consistent usage throughout the week  

This indicates that casual riders exhibit non-routine, leisure-driven usage patterns, while members rely on the service for regular transportation needs.

---

### 3. Ride Frequency
- Casual riders are more active on weekends  
- Members ride consistently across weekdays  

---

## Visualization

![Ride Count by Day of Week](visuals/chart.png)

**Figure 1. Ride Count by Day of Week**

Casual riders show increased activity during weekends, while members demonstrate more stable weekday usage.

---

## Recommendations

1. **Target weekend users with promotions**  
   Launch marketing campaigns during peak casual usage periods.

2. **Highlight cost savings of membership**  
   Emphasize financial benefits for frequent or long-duration riders.

3. **Use behavioral targeting**  
   Identify repeat casual riders and provide personalized offers.

---

## Project Structure

Cyclistic Project 2026 Google DATA/
├── cleaned_data/
└── cleaned avg data (May, June, July).xls
├── raw_data/
│ └── 202005-divvy-tripdata
	│ └── 202005-divvy-tripdata
  └── 202006-divvy-tripdata
	│ └── 202006-divvy-tripdata
  └── 202007-divvy-tripdata 
	│ └── 202007-divvy-tripdata
├── visuals/
│ └── chart.png
├── sql/
│ └── analysis.sql
├── report/
│ └── Cyclistic_Case_Study.pdf
└── README.md

---

## SQL Analysis

The analysis was performed using Google BigQuery. Key steps included:
- Combining multiple datasets using UNION ALL
- Creating calculated fields (ride length, day of week)
- Filtering invalid and outlier records
- Aggregating data for behavioral analysis

---

## How to Reproduce

1. Upload datasets to Google BigQuery  
2. Run SQL queries from /sql/analysis.sql  
3. Export results  
4. Create visualizations in Google Sheets  

---

## Limitations

- Analysis is based on a limited number of months  
- External factors such as weather or location were not considered  

---

## Conclusion

Casual riders and annual members exhibit distinct behavioral patterns:

- Casual riders take longer, leisure-oriented trips  
- Members take shorter, more frequent trips  

These insights support targeted strategies to convert casual riders into annual members.

---

## Author
Vladimir Maximov