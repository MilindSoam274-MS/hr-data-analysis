# HR Data Analysis with Pandas

## Project Overview

This project focuses on data cleaning, manipulation, and analysis of Human Resources (HR) data. Using the Pandas library in Python, this project demonstrates how to handle multiple data sources, clean messy data, perform conditional transformations, and derive insights from employee and project information.

---

## Datasets

The analysis is based on three distinct datasets:

**1. Employee DataFrame:** Contains basic information about each employee.
| Column | Description |
|---|---|
| **ID** | Unique Employee ID |
| **Name** | Full Name |
| **City** | Employee's Location |
| **Age** | Employee's Age |

**2. Seniority Level DataFrame:** Maps employees to their designation level.
| Column | Description |
|---|---|
| **ID** | Unique Employee ID |
| **Designation Level**| Seniority level of the employee |

**3. Project DataFrame:** Contains details about the projects assigned to employees.
| Column | Description |
|---|---|
| **ID** | Employee ID |
| **Project** | Name of the project |
| **Cost** | Cost of the project |
| **Status** | Current status (e.g., Finished, Ongoing, Failed) |

---

## Analysis Tasks Performed

The project involves a series of 10 key data manipulation and analysis tasks:

1.  Created three distinct DataFrames from the raw data sources.
2.  Computed and imputed missing values in the 'Cost' column using the column average.
3.  Split the 'Name' column into 'First Name' and 'Last Name' for more granular analysis.
4.  Joined the three separate DataFrames into a single, comprehensive dataset.
5.  Calculated and added a new bonus column (5% of project cost) for employees who have 'Finished' their projects.
6.  Applied conditional logic to demote designation levels for employees on 'Failed' projects.
7.  Added a new 'gender' column and formatted names by adding 'Mr.' and 'Mrs.' prefixes.
8.  Implemented conditional logic to promote employees older than 29.
9.  Aggregated the total cost of all projects for each employee into a new summary DataFrame.
10. Performed text-based filtering to find all employees whose city name contains the letter "o".

---

## Tools and Libraries

* **Python**: Core programming language
* **Pandas**: For data manipulation and analysis
* **Jupyter Notebook**: For interactive code development and presentation

---

## How to Run

1.  Ensure you have Python and the Pandas library installed (`pip install pandas`).
2.  Place the Jupyter Notebook file and the three `.csv` files (if generated) in the same directory.
3.  Run the Jupyter Notebook to see the step-by-step data transformation and analysis.