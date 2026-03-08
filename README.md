# Excel-Data-Science-Salary-Analysis
## Introduction

The data job market is rapidly evolving, and understanding which roles and skills offer the best opportunities is essential for aspiring data professionals. This project analyzes real-world data science job postings to identify the most valuable skills, salary trends across regions, and the relationship between skills and compensation.

### Questions to Analyze

To understand the data science job market, I asked the following:

1. **Do more skills get you better pay?**
2. **What’s the salary for data jobs in different regions?**
3. **What are the top skills of data professionals?**
4. **What’s the pay for the top 10 skills?**

### Excel Skills Used

The following Excel skills were utilized for analysis:

- **📊 Pivot Tables**
- **📈 Pivot Charts**
- **🧮 DAX (Data Analysis Expressions)**
- **🔍 Power Query**
- **💪 Power Pivot**

### Data Jobs Dataset
The dataset used for this project contains real-world data science job information from 2023. It serves as the analytical foundation for exploring salary trends, job roles, and employment patterns within the data industry.

This dataset contains information on job titles, salaries, locations, and skills, allowing analysis of salary trends across regions, demand for data skills, and the relationship between skills and compensation.

It includes detailed information on:

- **👨‍💼 Job titles**
- **💰 Salaries**
- **📍 Locations**
- **🛠️ Skills**

## 1️⃣ Do more skills get you better pay?

### 🔍 Skill: Power Query (ETL)

#### 📥 Extract

- I first used Power Query to extract the original data (`ds_salaries_raw.xlsx`) and create two queries:
    - 🗃️ First one with all the data jobs information.
    - 🔧 The second listing the skills for each job ID.

#### 🔄 Transform

- Then, I transformed each query by changing column types, removing unnecessary columns, cleaning text to eliminate specific words, and trimming excess whitespace.
    - 📊 data_jobs_all

        <img width="244" height="312" alt="1data_jobs_all" src="https://github.com/user-attachments/assets/1c42aaef-424a-4052-b727-e79b0a71eec2" />


    - 🛠️ data_job_skills

        <img width="243" height="328" alt="2data_job_skills" src="https://github.com/user-attachments/assets/2fb81797-8694-4a10-b6d7-6c1ba78b8f1a" />


#### 🔗 Load

- Finally, I loaded both transformed queries into the workbook, setting the foundation for my subsequent analysis.
    - 📊 data_jobs_all

        <img width="1916" height="649" alt="3data_jobs_all" src="https://github.com/user-attachments/assets/7848f7c4-8584-4870-9cf2-5c2f09bd3bf3" />

    - 🛠️ data_job_skills

        <img width="1914" height="702" alt="4data_job_skills" src="https://github.com/user-attachments/assets/a1915735-ab47-4448-add9-f6f12da6b281" />


### 📊 Analysis

#### 💡 Insights

- 📈 There is a positive correlation between the number of skills requested in job postings and the median salary, particularly in roles like Senior Data Engineer and Data Scientist.
- 💼 Roles that require fewer skills, like Business Analyst, tend to offer lower salaries, suggesting that more specialized skill sets command higher market value.

  <img width="874" height="537" alt="5Insights" src="https://github.com/user-attachments/assets/3510fbf0-6e8e-4d97-885d-140290f14ad5" />

#### 🤔 So What

- This trend emphasizes the value of acquiring multiple relevant skills, particularly for individuals aiming for higher-paying roles.

## 2️⃣ What’s the salary for data jobs in different regions?

### 🧮 Skills: PivotTables & DAX

#### 📈Pivot Table

- 🔢 I created a PivotTable using the Data Model I created with Power Pivot.
- 📊 I moved the `job_title_short` to the rows area and `salary_year_avg` into the values area.
- 🧮 Then I added new measure to calculate the median salary for United States jobs.
    ```
    =CALCULATE(
        MEDIAN(data_jobs_all[salary_year_avg]),
        data_jobs_all[job_country] = "United States")
    ```

#### 🧮 DAX

- To calculate the median year salary I used DAX.

    ```
    Median Salary := MEDIAN(data_jobs_all[salary_year_avg])
    ```

### 📊 Analysis

#### 💡 Insights

- 💼 Job roles like Senior Data Engineer and Data Scientist command higher median salaries both in the US and internationally, showcasing the global demand for high-level data expertise.
- 💰 The salary disparity between US and Non-US roles is particularly notable in high-tech jobs, which might be influenced by the concentration of tech industries in the US.
  
  <img width="1776" height="738" alt="6Insights" src="https://github.com/user-attachments/assets/1e7f0729-ae14-43fe-ab49-01361e8bc448" />

#### **🤔 So What**

- These salary insights are important for planning and salary negotiations, helping professionals and companies align their offers with market standards while considering geographical variations.

## 3️⃣ What are the top skills of data professionals?

### 🔧 Skill: Power Pivot

#### 💪 Power Pivot

- 🔗 I created a data model by integrating the `data_jobs_all` and `data_jobs_skills` tables into one model.
- 🧹 Since I had already cleaned the data using Power Query; Power Pivot created a relationship between these two tables.

#### 🔗 Data Model

- I created a relationship between my two tables using the `job_id` column.
 
   <img width="1788" height="1264" alt="7Data Model" src="https://github.com/user-attachments/assets/5a1ec8db-a088-4cbf-b3c7-94bf972c2199" />

#### 📃 Power Pivot Menu

- The Power Pivot menu was used to refine my data model and makes it easy to create measures.

   <img width="1918" height="742" alt="8Power Pivot Menu" src="https://github.com/user-attachments/assets/0f3b2988-0d65-4416-b617-470016a43428" />

### 📊Analysis

#### 💡Insights

- 💻 SQL and Python dominate as top skills in data-related jobs, reflecting their foundational role in data processing and analysis.
- ☁️ Emerging technologies like AWS and Azure also show significant presence, underlining the industry's shift towards cloud services and big data technologies.

  <img width="759" height="513" alt="9Instghts" src="https://github.com/user-attachments/assets/852d035b-e526-4ea7-b049-942944bddbc8" />

#### 🤔So What

- Understanding prevalent skills in the industry not only helps professionals stay competitive but also guides training and educational programs to focus on the most impactful technologies.

## 4️⃣ What’s the pay of the top 10 skills?

### 📊 Skill: Advanced Charts (Pivot Chart)

#### 📈 PivotChart

- I created a combo PivotChart to plot median salary and skill likelihood (%) from my PivotTable.
    - 🪙 **Primary Axis:** Median Salary (as a Clustered Column)
    - 👍 **Secondary Axis:** Skill Likelihood (as a Line with Markers)
- To customize the chart, I added a title axis title, removed the lines (skill likelihood), and changed the markers to diamonds.

### 📊 Analysis

#### 💡Insights

- 💰 Higher median salaries are associated with skills like Python, Oracle, and SQL, suggesting their critical role in high-paying tech jobs.
- 📉 Skills like PowerPoint and Word have the lowest median salaries and likelihood, indicating less specialization and demand in high-salary sectors.

  <img width="862" height="452" alt="10Insights" src="https://github.com/user-attachments/assets/a5bfbbaa-bece-414c-9425-d3915507cc42" />

### 🤔So What

- This chart highlights the importance of investing time in learning high-value skills like Python and SQL, which are evidently tied to higher paying roles, especially for those looking to maximize their salary in the tech industry.

## Conclusion
This project explores trends in the data science job market using real-world job posting data. By analyzing job titles, salaries, locations, and required skills, the project uncovers meaningful insights about compensation patterns and skill demand in the data industry.

Using Excel tools such as Power Query, Pivot Tables, Pivot Charts, Power Pivot, and DAX, the analysis highlights the relationship between technical skills and salary levels, as well as regional salary differences.

These findings provide a clearer understanding of which skills are most valuable for data professionals and how developing multiple technical skills can contribute to higher earning potential.


