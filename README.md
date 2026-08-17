# Introduction
Dive into the data job market through focusing on data analyst roles. This project looks at top paying roles, in demand skills, and where high demands meets high salary in data analytics.

SQL Queries:
[project_sql folder](/project_sql/)

# Background
Questions answered through the used queries:

1. What are the top paying data analyst jobs?
2. What skills are needed for these jobs?
3. What skills are most on demand for data analysts?
4. Which skills are related with higher salaries?
5. What are the most optimal skills to learn?

# Tools Used
For the analysis on the job market, several tools were used:

- **SQL**: The foundation of the analysis, allowing me to query the database and look at useful information.
- **PostgreSQL**: Database management system of choice, which is ideal for handling the data.
- **VSCode**: Used for database management and executing queries.
- **Git & GitHub**: Used for version control and sharing SQL scripts and assesment.

# Analysis

An end-to-end SQL analysis exploring the remote job market for **Data Analysts**. This project investigates top-paying roles, most in-demand skills, highest-value technical competencies, and optimal career pathways by querying real-world job posting data.

---

## 📌 Executive Summary & Key Findings

- **Top Salary Horizon:** The highest-paying remote Data Analyst position reaches **$650,000/year** (Mantys), with the top 10 remote positions averaging **$264,506/year**.
- **Core Market Essentials:** **SQL** (92,628 postings) and **Excel** (67,031 postings) remain non-negotiable baseline requirements across the industry.
- **Highest Paying Niche Skills:** Big Data processing and specialized storage engines lead raw average compensation, led by **PySpark** (**$208,172/year**) and **Bitbucket** (**$189,154/year**).
- **The "Optimal" Career Sweet Spot:** When balancing high market demand with top-tier compensation (minimum 10 postings), programming and cloud platforms emerge as the best ROI: **Go ($115,320)**, **Snowflake ($112,948)**, **Azure ($111,225)**, and **AWS ($108,317)**.

---

## 🛠️ Repository Structure & SQL Analysis Framework

The analysis is structured into 5 sequential SQL queries designed to narrow down raw job posting data into actionable career insights:

```
├── 1_top_paying_jobs.sql       # Top 10 highest-paying remote Data Analyst jobs
├── 2_top_paying_job_skills.sql # Specific skills required by the top 10 highest-paying jobs
├── 3_top_demanded_skills.sql   # Top 5 most in-demand skills across all Data Analyst postings
├── 4_top_paying_skills.sql     # Top 25 skills ranked by average salary (remote roles)
└── 5_optimal_skills.sql        # High-demand + high-salary skills (Optimal career targets)
```

---

## In-Depth Analysis & Results

### 1. Top 10 Highest Paying Remote Data Analyst Jobs
Focuses on remote positions (`Anywhere`, `Malaysia`) with specified compensation to benchmark maximum earning potential.

| Rank | Job Title | Company | Annual Salary | Location |
| :---: | :--- | :--- | :---: | :---: |
| **1** | Data Analyst | **Mantys** | **$650,000** | Remote |
| **2** | Director of Analytics | **Meta** | **$336,500** | Remote |
| **3** | Associate Director - Data Insights | **AT&T** | **$255,830** | Remote |
| **4** | Data Analyst, Marketing | **Pinterest** | **$232,423** | Remote |
| **5** | Data Analyst (Hybrid/Remote) | **UCLA Health** | **$217,000** | Remote |
| **6** | Principal Data Analyst (Remote) | **SmartAsset** | **$205,000** | Remote |
| **7** | Director, Data Analyst - HYBRID | **Inclusively** | **$189,309** | Remote |
| **8** | Principal Data Analyst, AV Performance | **Motional** | **$189,000** | Remote |
| **9** | Principal Data Analyst | **SmartAsset** | **$186,000** | Remote |
| **10** | ERM Data Analyst | **Get It Recruit - IT** | **$184,000** | Remote |

---

### 2. Skills Required for Top-Paying Roles
By joining the top-earning positions with skill taxonomy, we identify the exact stack required by peak employers:

- **Core Foundation:** **SQL** (required in 8/8 top jobs with listed skills) and **Python** (7/8 jobs).
- **Data Visualization:** **Tableau** (6/8 jobs) dominates upper-tier reporting over Power BI (2/8 jobs).
- **Cloud & DevOps Ecosystem:** **Snowflake**, **Azure**, **AWS**, **Git/Bitbucket**, **Jira**, and **Confluence** regularly appear in high-tier engineering-adjacent analyst roles.

---

### 3. Top 5 Most In-Demand Skills (Volume)
Analyzing overall market volume across all job postings highlights the essential entry qualifications:

```
Rank  Skill        Demand Count (Postings)
----  -----------  -----------------------
1     SQL          ██████████████████████ 92,628
2     Excel        ████████████████ 67,031
3     Python       █████████████ 57,326
4     Tableau      ███████████ 46,554
5     Power BI     █████████ 39,468
```

> **Takeaway:** Mastery of SQL, Python, Excel, and a primary BI tool (Tableau/Power BI) covers over 80% of foundational job requirements.

---

### 4. Top Paying Skills (Raw Average Salary)
Evaluating skills linked to high salaries regardless of total posting count reveals specialized niche technologies:

| Rank | Skill | Category | Avg Annual Salary |
| :---: | :--- | :--- | :---: |
| **1** | **PySpark** | Big Data Processing | **$208,172** |
| **2** | **Bitbucket** | Version Control | **$189,155** |
| **3** | **Couchbase** | NoSQL Database | **$160,515** |
| **4** | **Watson** | AI / Machine Learning | **$160,515** |
| **5** | **DataRobot** | AutoML Platform | **$155,486** |
| **6** | **GitLab** | DevOps / Version Control | **$154,500** |
| **7** | **Jupyter** | Notebook Environment | **$152,777** |
| **8** | **Pandas** | Python Data Analysis | **$151,821** |

---

### 5. Optimal High-Value Skills (High Demand + High Salary)
To avoid niche single-job anomalies, this query filters for skills with **`demand_count > 10`** in remote postings, uncovering tools with high compensation **and** realistic job availability.

| Skill | Demand Count | Avg Annual Salary | Career Strategic Value |
| :--- | :---: | :---: | :--- |
| **Go (Golang)** | 27 | **$115,320** | High-performance backend analytics pipeline language |
| **Confluence** | 11 | **$114,210** | Agile documentation & team workflow tracking |
| **Hadoop** | 22 | **$113,193** | Distributed storage & big data processing framework |
| **Snowflake** | 37 | **$112,948** | Cloud data warehousing standard |
| **Azure** | 34 | **$111,225** | Enterprise Microsoft cloud architecture |
| **BigQuery** | 13 | **$109,654** | Serverless Google Cloud data warehouse |
| **AWS** | 32 | **$108,317** | Leading cloud provider infrastructure |
| **Looker** | 49 | **$103,795** | High-earning modern BI & data modeling tool |
| **Python** | 236 | **$101,397** | Balanced high demand + solid salary baseline |
| **Tableau** | 230 | **$99,288** | Gold standard enterprise visualization |



# What Was Learned
- **The Value of Multi-Dimensional Analysis:** Querying isolated metrics (like raw salary or raw volume) gives an incomplete picture. Combining demand volume with average compensation yields the true market value of technical skills.
- **Data Engineering Convergence:** Modern data analyst roles with high compensation ($150,000+) increasingly require software engineering and DevOps principles (version control with Git/Bitbucket, cloud architecture with AWS/Azure, and big data tools like PySpark).
- **Core vs. Specialized Skills:** Core foundational tools (SQL, Excel, Python) get you in the door, but specialized domain tools (Snowflake, Go, Hadoop) unlock top-tier compensation bands.

# Conclusions
This analysis demonstrates that the Data Analyst job market highly rewards specialized technical knowledge over basic reporting capabilities. While mastery of SQL, Excel, and visualization software remains necessary for baseline employment, there is a need for strategic investment in cloud technologies, software development workflows, and big data frameworks. By following the phased learning roadmap, job seekers can systematically transition from foundational data manipulation to high-ROI engineering capabilities.
