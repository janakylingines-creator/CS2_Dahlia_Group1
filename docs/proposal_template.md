# 📌 Project Proposal (Draft)

## 📝 Project Title  
*Attendance Checker Program*  

---

## 🔍 Problem Statement  art
What real-world problem does your project want to solve?  
- Describe the issue or need you identified.  
- Explain why this problem is relevant and worth solving.  
- Relate the problem to the dataset you selected (e.g., hospital, ecommerce, students, etc.).  

---

## 🎯 Project Objectives  art
Write at least **2–3 clear objectives** your project aims to achieve. Example:  
- Objective 1: To analyze and summarize data from the chosen JSON dataset.  
- Objective 2: To help users gain meaningful insights (e.g., averages, trends, patterns).  
- Objective 3: To practice JSON handling and Python programming concepts.  

---

## ⚙️ Planned Features  grace
Your program must have **at least 5 features (minimum)**.  
We have provided **2 starter ideas** for each dataset — you must design **at least 3 additional features**.  

- Feature 1: *(Starter idea)*  
- Feature 2: *(Starter idea)*  
- Feature 3: *(Your own idea)*  
- Feature 4: *(Your own idea)*  
- Feature 5: *(Your own idea)*  

*(You may add more features if you like.)*  

---

## ⌨️ Planned Inputs and Outputs  me

- **Inputs**  
  - What kind of data will the user provide (if any)?  
  - Example: student ID, date range, product name  

- **Outputs**  
  - What kind of results will your program display?  
  - Example: class averages, top products, weather summary  

---

## 🧠 Logic Plan  zab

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

### Flowchart  grace
Attach or draw a flowchart showing how the program will work.  

---

## 📂 GitHub Repository Link  all
Paste your GitHub repository link here:  
`https://github.com/username/project-proposal`  

---
