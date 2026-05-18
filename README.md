# FIRST-QUARTER-EMMA-DUNAMIX-INVESTMENT-CONCEPT-LIMTED-ANALYSIS
This script analyzes data for the first quarter (January to March). It focuses on cleaning the data and getting simple insights from it.

## What the Script Does

### 1. Load Data
- Reads data from a file into a table format.

### 2. Clean Data
- Fixes the date column so it can be used properly
- Cleans the amount column by removing symbols like ₦ and commas
- Converts the amount into numbers

### 3. Filter Data
- Keeps only records from January to March

### 4. Total Spending
- Calculates the total amount spent in the first quarter

### 5. Item Analysis
- Groups data by items
- Counts how many times each item appears
- Sums how much was spent on each item
- Shows the top items

### 6. Truck Analysis
- Groups data by truck number
- Counts how many repairs each truck had
- Sums total cost per truck
- Shows top trucks by:
  - highest cost
  - highest number of repairs

## Output
- Displays results in a readable format
