# Analysis Documentation

## Calculations Used

Total Marks:
=SUM(D2:H2)

Percentage:
=I2/500*100

Grade:
=IF(J2>=75,"Distinction",IF(J2>=60,"First Class",IF(J2>=50,"Second Class",IF(J2>=40,"Pass","Fail"))))

Result:
=IF(J2>=40,"Pass","Fail")

---

## Analysis Performed

### Student Performance
- Identified highest scorer
- Identified lowest scorer
- Ranked students based on percentage

### Subject Analysis
- Calculated average marks for each subject
- Determined toughest subject

### Classification
Students grouped into:
- Distinction
- First Class
- Second Class
- Pass
- Fail

---

## Visualization Created
- Bar chart → Student vs Total Marks
- Pie chart → Grade Distribution
- Line chart → Subject Averages

---

## Conclusion
The Excel-based analysis provides a structured and automated approach to evaluate student performance. It helps educators quickly identify trends, strengths, weaknesses, and take data-driven decisions.