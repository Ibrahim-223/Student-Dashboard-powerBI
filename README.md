# 📊 Student Performance Dashboard (Power BI)

## 📌 Project Overview
This Power BI dashboard analyzes student academic performance, attendance, and behavior data.  
It provides insights into overall performance, subject-wise scores, attendance percentage, and behavior trends.

The report includes interactive visuals, drill-through pages, bookmarks, and conditional formatting for better data storytelling.

---

## 📂 Dataset Description

The project uses the following datasets:

### 1️⃣ Students Table
- StudentID
- Student Name
- Gender
- Class
- Section

### 2️⃣ Score Table
- StudentID
- Subject
- Exam Type
- Score
- MaxScore
- Term

### 3️⃣ Attendance Table
- StudentID
- Date
- Status (Present/Absent)
- Reason

### 4️⃣ Behavior Table
- StudentID
- Date
- Behavior Type
- Notes

---

## 🏗 Data Modeling

- Star Schema Model
- Students table as Dimension table
- Score, Attendance, Behavior as Fact tables
- Relationships:
  - Students[StudentID] → Score[StudentID]
  - Students[StudentID] → Attendance[StudentID]
  - Students[StudentID] → Behavior[StudentID]

---

## 🧮 DAX Measures Created

- Average % Score
- Performance Category (Excellent, Good, Average, Poor)
- Attendance %
- Present Count
- Behavior Count
- Student Count

---

## 📊 Dashboard Features

✔ Student-wise Performance Analysis  
✔ Subject-wise Score Visualization  
✔ Attendance Percentage KPI  
✔ Behavior Count by Type  
✔ Conditional Formatting (>80% Green, <40% Red)  
✔ Drill-through Page for Individual Student Profile  
✔ Bookmark Toggle (Academic View ↔ Behaviour View)  

---

## 🎯 Performance Classification Logic

| Score % | Category |
|----------|----------|
| ≥ 90% | Excellent |
| ≥ 75% | Good |
| ≥ 50% | Average |
| < 50% | Poor |

---

## 🛠 Tools Used

- Power BI Desktop
- Power Query (Data Cleaning)
- DAX (Data Analysis Expressions)

---

## 📌 Key Learnings

- Data Modeling using Star Schema
- Creating Relationships
- Handling Null Values
- Writing DAX Measures
- Using Drill-through
- Using Bookmarks for View Switching
- Applying Conditional Formatting

---

## 🚀 Author

Ibrahim Ansari  
Power BI Project – Student Performance Analysis
