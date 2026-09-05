# Business Data Management – AJ Acoustic Music

## Overview

The project uses real-world business data from AJ Acoustic Music, a music
academy in Chennai, to understand student behaviour, revenue patterns,
resource utilization, and digital marketing performance.

The objective was to transform raw operational and social media data into
meaningful insights that could support better business decision-making.

---

## Business Problems

The analysis focuses on three major business challenges:

### 1. Student Enrolment & Retention
Understanding enrolment patterns, student retention, and dropout behaviour
to support better course and operational planning.

### 2. Digital Marketing & Lead Generation
Evaluating social media performance and engagement to identify opportunities
for improving the academy's digital presence.

### 3. Resource Utilization & Scheduling
Analysing class schedules, instruments, age groups, and time slots to identify
peak periods and support better instructor and timetable planning.

---

## Dataset

### Student Dataset

The student dataset contains 65 course-enrolment records representing
61 unique students.

Some students enrolled in more than one instrument. Therefore, student-level
and course-level analyses were handled separately to avoid treating multiple
course enrolments as additional students.

The dataset contains information such as:

- Student ID
- Age
- Date of Birth
- Instrument
- Enrolment Date
- Dropout Date
- Fee Amount
- Class Day
- Class Timing
- Mode of Class

### Social Media Dataset

The social media dataset contains 37 posts collected from Instagram and
Facebook between October and December 2025.

Variables include:

- Platform
- Post Type
- Publish Time
- Views
- Reach
- Likes
- Comments
- Shares
- Saves
- Follows

---

## Data Preprocessing

The datasets were cleaned and transformed using Python.

Major preprocessing steps included:

- Converting date columns into datetime format
- Handling missing values
- Identifying active and dropped students
- Calculating student stay duration
- Extracting joining month and day
- Extracting class hours and time slots
- Creating age groups
- Separating student-level and course-level analysis
- Calculating social media engagement
- Calculating engagement rate
- Removing inconsistencies and duplicate records where appropriate

---

## Analysis Performed

### Student Analysis

- Descriptive Statistics
- Enrolment Analysis
- Retention Analysis
- Dropout Analysis
- Cohort Analysis
- Age Group Analysis
- Revenue by Age Group
- Retention vs Revenue Analysis

### Revenue Analysis

- Revenue by Instrument
- Revenue Contribution
- Pareto Analysis

### Resource Utilization

- Day-wise Class Distribution
- Time-slot Analysis
- Age Group vs Time Slot
- Instrument vs Schedule
- Peak-hour Analysis

### Digital Marketing Analysis

- Engagement Analysis
- Engagement Rate
- Platform Comparison
- Post Type Analysis
- Engagement Trend Analysis

---

## Key Metrics

### Engagement

Engagement was calculated as:

Engagement = Likes + Comments + Shares + Saves

### Engagement Rate

Engagement Rate = (Engagement / Reach) × 100

### Revenue Contribution

Revenue Contribution (%) =
(Instrument Revenue / Total Revenue) × 100

### Coefficient of Variation

CV = (Standard Deviation / Mean) × 100

CV was used to compare relative variability between business metrics.

---

## Visualizations

The project uses multiple visualizations to communicate the findings:

- Bar Charts
- Clustered Column Charts
- Pareto Charts
- Donut Charts
- Scatter Plots
- Heatmaps
- Cohort Heatmaps
- Time-Series Charts

Each visualization was selected based on the business question being
addressed.

---

## Business Insights

The analysis helped identify:

- Differences in student retention and dropout patterns
- Revenue contribution across instruments
- Revenue contribution across age groups
- Concentration of classes during particular days and time slots
- Scheduling patterns across age groups and instruments
- Differences in social media performance between platforms
- Variations in engagement across different posts

The findings were subsequently translated into practical recommendations
for student retention, resource allocation, scheduling, revenue growth,
and digital marketing.

---

## Tools & Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Google Colab
- Microsoft Excel
