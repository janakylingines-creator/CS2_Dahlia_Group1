# 📌 Project Proposal (draft)

## 📝 Project Title  
*Attendance Checker Program*  

---

## 🔍 Problem Statement  
What real-world problem does your project want to solve?  

The problem is finding a solution to helping people check and store attendance related information. This problem is relevant and worth solving because manually writing down the attendance of people can be time wasting, tiring, and some of the information may be lost. This  is related to student datasets because it is about storing and tracking student attendance. 

---

## 🎯 Project Objectives  
Write at least **2–3 clear objectives** your project aims to achieve. Example:  
- Objective 1: To organize, store, and summarize daily student attendance records using a persistent JSON dataset so teachers and class advisers can avoid manual tracking and misplaced records.

- Objective 2: To generate meaningful attendance insights such as individual attendance histories, attendance percentages, and class trends to help advisers, administrators, and parents monitor regular class participation.

- Objective 3: To automatically identify and flag students with frequent unexcused absences or cut classes to support timely intervention for at-risk students.

- Objective 4: To apply core Python programming concepts, including JSON file handling, loops, functions, and conditional logic, in building a practical data management tool. 

---

## ⚙️ Planned Features  
Your program must have **at least 5 features (minimum)**.  
We have provided **2 starter ideas** for each dataset — you must design **at least 3 additional features**.  

- Feature 1: Add, Edit, Delete, and View Attendance Records (Starter idea)
• Allows users to log new daily attendance entries (with Student ID/name, date, and status such as Present, Tardy, Absent - Excused, Absent - Unexcused, or Cut Class), update or delete existing records, and view stored records saved in a persistent JSON file.
- Feature 2: Search and Filter Attendance Records by Student or Date (Starter idea)
• Enables users to search and filter attendance entries by Student ID or name, a specific date or date range (e.g., 2025-09-01 to 2025-09-06), and/or attendance status.
- Feature 3: Individual Student Attendance Summary & Rate Calculator (Your own idea)
• Generates a breakdown of a specific student's total Present, Absent, Tardy, and Cut Class counts alongside their overall attendance rate/percentage.
- Feature 4: Daily Class Attendance Averages & Trend Report (Your own idea)
• Computes daily class attendance averages and summarizes class-wide attendance patterns over time so advisers can monitor regular participation.
- Feature 5: Automatic At-Risk / Truancy Flagging System (Your own idea)
• Scans the JSON dataset to automatically identify and flag students with frequent Absent - Unexcused or Cut Class records for timely intervention.

---

## ⌨️ Planned Inputs and Outputs  

- **Inputs**  
  - Menu option number (e.g., 1–5)     
  - Student ID or student name (e.g., S001 or Alice Johnson)     
  - Specific date or date range (e.g., 2025-09-01 to 2025-09-06)    
  - Attendance status filter (e.g., Present, Tardy, Absent - Excused, Absent - Unexcused, Cut Class)

- **Outputs**  
  - Individual student attendance summary (total Present, Absent, Tardy, and Cut Class counts)   
  - Individual student attendance rate / percentage   
  - Class attendance averages per day   
  - List of at-risk / truant students (flagged for Cut Class or Absent - Unexcused)   
  - Filtered attendance records by student, date, or status
---

## 🧠 Logic Plan  

### Pseudocode  
Describe your program’s logic:

Pseudocode
START
Initialize the student attendance records.
FOR each student in the student records:  
 a. Display the student's ID. 
 b. Display the student's name. 
 c. Set the following counters to zero: 
Present Count 
Absent Count 
Tardy Count 
Cut Class Count
FOR each attendance record of the student:       
 a. Display the attendance date.     
 b. Check the attendance status.    
 c. IF the status is "Present":    
 Display "Present".   
 Add 1 to Present Count.    
 ELSE IF the status is "Absent - Excused":  
 Display "Absent - Excused". 
 Add 1 to Absent Count. 
 ELSE IF the status is "Absent - Unexcused":    
 Display "Absent - Unexcused".   
 Add 1 to Absent Count.   
 ELSE IF the status is "Tardy":    
 Display "Tardy".    
 Add 1 to Tardy Count.
 ELSE IF the status is "Cut Class": 
 Display "Cut Class".   
 Add 1 to Cut Class Count.   
 d. END IF   
END FOR 

Display the student's attendance summary:       
Total Present.     
Total Absent.             
Total Tardy.  
Total Cut Class.  
END FOR   
END 

### Flowchart  
CHECK DOCS -> https://docs.google.com/document/d/1YvNAbQxAVhg2lknsVHcPA4R0hM7O4LWNPBV7wWsFm3c/edit?tab=t.112i94jzz9s4

---

## 📂 GitHub Repository Link 
Paste your GitHub repository link here:  
`https://github.com/username/project-proposal`  

---
