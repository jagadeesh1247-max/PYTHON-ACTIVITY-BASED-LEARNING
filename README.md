Python Activity-Based Learning
Complete Python solutions for 10 selected case studies from the Python Activity-Based Learning assignment.
	
Student	Your Name
Registration / Roll No.	Your Roll No.
Course	Python Programming
Faculty	Faculty Name
Full report	`Python_Activity_Based_Learning_10_Case_Studies.pdf`
---
About this repository
Each case study is solved using only the assigned syllabus: computational thinking, algorithms, flowcharts, pseudocode, variables, data types, operators, conditional statements, loops, strings, pattern generation, lists, nested lists, tuples, tuple operations and unpacking.
No functions, dictionaries, sets or imported modules are used.
For every case study the PDF report contains all mandatory deliverables:
Problem statement
Objectives
Assumptions
Algorithm
Flowchart
Pseudocode
Python source code
Test cases
Output screenshots
Conclusion
---
Selected case studies
Case No.	Title	Program	Key concepts
2	Progressive Electricity Billing	`cs02_electricity_billing.py`	conditions, slabs, lists, loops
7	Retail Billing with Multiple Discount Rules	`cs07_retail_billing.py`	nested lists, tax rules, discount cap
11	Examination Result and Grace-Mark Validation	`cs11_exam_grace.py`	nested lists, policy rules
13	ATM Transaction Sequence Simulation	`cs13_atm_sequence.py`	sentinel loop, validation, logs
27	Advanced Numeric Pattern Generator	`cs27_diamond_pattern.py`	nested loops, patterns
29	Password Policy Validation Engine	`cs29_password_policy.py`	strings, flags, lists
35	Text Compression Using Character Runs	`cs35_run_length.py`	strings, while loops, encoding
42	Student Marks Matrix Analysis	`cs42_marks_matrix.py`	matrix (nested list), statistics
48	Tuple-Based Employee Shift Conflict Detection	`cs48_shift_conflicts.py`	tuples, interval overlap
49	Tuple-Based Product Catalogue Audit	`cs49_product_catalogue.py`	tuples, unpacking, validation
---
Repository structure
```
PythonActivity-Based-Learning/
├── README.md
├── Python_Activity_Based_Learning_10_Case_Studies.pdf
├── CS02_Electricity_Billing/
│   ├── cs02_electricity_billing.py
│   ├── flowchart.png
│   └── output_T1.png, output_T2.png, output_T3.png
├── CS07_Retail_Billing/
├── CS11_Exam_Grace_Marks/
├── CS13_ATM_Sequence/
├── CS27_Diamond_Pattern/
├── CS29_Password_Policy/
├── CS35_Run_Length_Encoding/
├── CS42_Marks_Matrix/
├── CS48_Shift_Conflicts/
└── CS49_Product_Catalogue/
```
Every case folder contains the program, its `flowchart.png` and the output screenshots of its test cases (`output_T1.png`, `output_T2.png`, ...).
---
How to run
Requires Python 3.8 or later. No extra packages are needed.
```bash
git clone https://github.com/<your-username>/PythonActivity-Based-Learning.git
cd PythonActivity-Based-Learning/CS02_Electricity_Billing
python3 cs02_electricity_billing.py
```
All programs are interactive and read their input from the keyboard.
Input formats
Case	What the program asks for
2	Number of months (2-12), then units used in each month
7	Number of items, then one line per item: `name category price qty` (categories: GROCERY, CLOTHING, STATIONERY, ELECTRONICS)
11	Number of students, then one line per student: `Name m1 m2 m3 m4 m5`
13	Opening balance, then transactions `D amount` or `W amount`; `Q` to finish
27	Pattern choice (1 = hollow, 2 = symmetric), then size (2-9)
29	Number of passwords, then each password
35	A text string without digits
42	Number of students, then one line per student: `Name m1 m2 m3 m4`
48	Shift lines `EmpID Day Start End` (for example `E101 Mon 09:00 17:00`); `done` to finish
49	Records `ID,Name,Price,Stock,ReorderLevel` (for example `P101,Pen,10.5,120,50`); `done` to finish
---
Sample run (Case 27 - Hollow numeric diamond, size 4)
```
=== NUMERIC PATTERN GENERATOR ===
1. Hollow numeric diamond
2. Symmetric numeric diamond
Choose pattern (1/2): 1
Enter size (2-9): 4

   1
  2 2
 3   3
4     4
 3   3
  2 2
   1
```
---
Testing
Each program was run with 2-3 test cases covering normal input, invalid input and boundary conditions. All 25 test cases passed. The test inputs, expected results and output screenshots are listed in the PDF report.
---
Submission
Repository name: `PythonActivity-Based-Learning`
Evaluation: 10 marks, awarded by the Python Programming faculty member as per the regular academic schedule.
