# Student Grade Calculator 📊

A Python program to calculate student grades, percentage, and estimated CGPA based on marks entered.

## Features

* Enter any number of subjects
* Calculates percentage per subject
* Assigns letter grades (A+, A, B, C, D, F)
* Calculates overall percentage and CGPA (out of 10)
* Prints a formatted result card

## How to Run

```
python grade\_calculator.py
```

## Example Output

```
=====================================
  RESULT CARD - KHWAISH
=====================================
Subject              Marks        %        Grade
-------------------------------------
Mathematics          85/100       85.0%    A
Physics              72/100       72.0%    B
Chemistry            90/100       90.0%    A+
-------------------------------------
Total                247/300      82.3%    A

Estimated CGPA (out of 10): 9.00
```

## Grade Scale Used

|Marks (%)|Grade|Grade Points|
|-|-|-|
|90 - 100|A+|10|
|80 - 89|A|9|
|70 - 79|B|8|
|60 - 69|C|7|
|50 - 59|D|6|
|Below 50|F|0|

## What I Learned

* Working with lists of dictionaries
* String formatting and f-strings
* Mathematical calculations in Python
* Structuring a real-world utility program

