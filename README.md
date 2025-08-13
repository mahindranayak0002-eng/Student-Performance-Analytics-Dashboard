# Student-Performance-Analytics-Dashboard
Scenario / Background
Imagine you worked as a Data & Web Intern for a small educational institute (fictional company: EduTrack Solutions).
The institute wanted an internal dashboard to track students’ marks, attendance, and performance trends.
You were tasked to:

Collect and clean data using Excel.

Build an analytics script in Python.

Create a front-end dashboard using HTML + CSS.
What You Did (Step-by-Step)
1. Data Collection & Cleaning (Excel)
Received raw marksheets from multiple teachers in Excel format.

Used Excel formulas (VLOOKUP, IF, SUM, AVERAGE, conditional formatting) to:

Merge data into one master sheet.

Highlight students with attendance < 75%.

Calculate average marks for each subject.
Performed:

Percentage calculation for each student.

Classification into performance bands (Excellent / Average / Needs Improvement).

Automated Excel report generation with openpyxl so teachers get ready-to-use sheets.

Created Matplotlib charts showing:

Subject-wise average marks.

Attendance trends over the semester.

Web Dashboard (HTML + CSS)
Built a simple static dashboard:

HTML for structure (tables for student data, embedded graphs as images).

CSS for styling (color-coded performance levels: green for excellent, red for improvement).

Integrated a “Download Report” button linking to the Excel output from Python.

Example HTML snippet:
Example HTML snippet:

html
Copy
Edit
<table>
  <tr>
    <th>Student Name</th>
    <th>Percentage</th>
    <th>Status</th>
  </tr>
  <tr class="excellent">
    <td>John Doe</td>
    <td>92%</td>
    <td>Excellent</td>
  </tr>
</table>

Outcome
Teachers could see trends at a glance instead of going through hundreds of rows.

Monthly reports were generated in less than 2 minutes instead of hours.

The dashboard improved transparency and helped spot students who needed support early.

How to Explain in an Interview
When they ask “Tell me about your project,” you can say:

“During my internship at EduTrack Solutions, I developed a Student Performance Analytics Dashboard. I collected and cleaned raw student data using Excel, automated performance analysis with Python and Pandas, and created visual trends using Matplotlib. Then, I built a front-end dashboard with HTML and CSS to present the data in an easy-to-read format. The system reduced report generation time from hours to minutes, and teachers could easily identify students needing help.”

Extra Add-Ons (to impress)
Make the HTML dashboard responsive (CSS media queries).

Add charts as PNG from Python and embed in HTML.

Store data in CSV and have Python read it dynamically.

Give each student a “performance card” as a PDF (using Python’s reportlab).

If you want, I can write the full HTML, CSS, and Python code + sample Excel sheet so you can actually build and show it in your portfolio. That way, you’ll have real proof to talk about in interviews.

Do you want me to prepare that?
Data Analysis & Automation (Python)
Used Pandas to read the Excel sheet:

python
Copy
Edit
import pandas as pd
data = pd.read_excel("student_data.xlsx")
Designed and developed a Student Performance Analytics Dashboard using HTML, CSS, Python, and Excel, streamlining data visualization for 200+ students.

Automated data cleaning, report generation, and performance classification with Python (Pandas, Matplotlib), reducing report preparation time by 80%.

Created interactive, color-coded dashboards and Excel reports, enabling teachers to quickly identify trends and improve academic interventions.
