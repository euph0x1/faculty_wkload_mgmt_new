# Faculty Workload & Timetable Management System  

A web-based application built using **vanilla JavaScript, HTML, and CSS** to manage faculty workloads, subjects, and class timetables in academic institutions. This project demonstrates dynamic DOM manipulation, data handling, conflict detection, and local storage usage — all without external libraries or frameworks.  

---

## Features  

### Faculty Management  
- Add, edit, and delete faculty records.  
- Track department-wise faculty details.  
- Auto-calculate each faculty’s workload (hours/week).  

### Subject Management  
- Add subjects with subject code, name, and weekly hours.  
- Display all subjects in a tabular format.  
- Track assigned vs. remaining hours for each subject.  

### Timetable Management  
- Assign classes by selecting **day, time slot, faculty, subject, and room**.  
- Display a **weekly timetable grid** (Mon–Fri, slots by hour).  
- Prevent conflicts (no double-booking of faculty or overlapping slots).  

### Reports & Validation  
- Show **faculty workload summary**.  
- Highlight subjects with unassigned hours.  
- Detect scheduling conflicts in real-time.  

### Data Storage  
- Store data using **JavaScript objects & arrays**.  
- Persist information with **localStorage** (data remains after page reload).  

---

## Project Workflow  

1. **Faculty Setup**  
   - Add faculty using a simple form (ID, Name, Department).  
   - View all faculty in a table with current workloads.  

2. **Subject Setup**  
   - Add subjects with subject code, name, and weekly hours.  
   - Display subjects in a list for reference during timetable assignment.  

3. **Timetable Assignment**  
   - Select a day, time slot, faculty, subject, and room.  
   - System checks for **conflicts** (faculty already teaching, subject hours exceeded).  
   - If valid, slot is assigned and timetable grid updates dynamically.  

4. **Workload & Conflict Checks**  
   - Faculty workload updates automatically after each assignment.  
   - System prevents over-allocating subjects or double-booking faculty.  

5. **Reports / Summary**  
   - Dashboard shows number of faculty, subjects, and filled slots.  
   - Timetable overview provides quick access to free/occupied slots.  

---

## Tech Stack  

- **HTML5** – Structure  
- **CSS3** – Styling  
- **Vanilla JavaScript (ES6)** – Logic, DOM manipulation, conflict detection  
- **LocalStorage** – Persistent data storage  

---

## Future Enhancements  

- Export timetable as PDF/Excel.  
- Add role-based login (Admin / Faculty).  
- Generate automatic timetable suggestions.  
- Add color-coded timetable view (faculty/subject-wise). 

