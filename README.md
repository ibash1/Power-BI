# Power-BI

📊 Data Professional Survey — Breakdown of Survey Takers
An interactive Power BI dashboard that analyzes global survey responses from data professionals. This project explores demographics, salary trends, programming language preferences, job satisfaction, and the perceived difficulty of entering the data field. The goal is to turn raw survey data into clear, actionable insights for anyone interested in the data profession.

🚀 Project Overview
This dashboard provides a comprehensive breakdown of 630 survey participants, offering insights into:
- 🌍 Country distribution of survey takers
- 💻 Favourite programming languages
- 💼 Average salary by job title
- 😊 Happiness with work–life balance
- 💰 Happiness with salary
- 🎓 Difficulty of breaking into the data field
- 👤 Average age of survey takers
The dashboard is designed for easy exploration, allowing users to interact with visuals and uncover patterns across roles, regions, and experience levels.

🧹 Data Source & Preparation
Dataset:
- Data Professional Survey (public dataset)
- 630 responses
- Includes demographic, salary, and satisfaction metrics
Data Cleaning & Transformation:
- Removed duplicates and incomplete responses
- Standardised country names and job titles
- Converted salary fields to numeric values
- Created satisfaction scoring fields
- Ensured consistent data types
- Built a clean model for efficient filtering and analysis
Tools used: Power BI Desktop, Power Query, DAX

🧠 Data Model
The data model follows a simple, clean structure:
- Fact Table: Survey Responses
- Dimension Tables: Country, Job Title, Programming Language
- Schema: Star schema with one‑to‑many relationships
- Key DAX Measures:
- Average Salary
- Count of Survey Takers
- Average Age
- Work–Life Balance Score
- Salary Happiness Score
- Difficulty Rating

📈 Dashboard Features
🌍 Country of Survey Takers
A treemap visual showing the distribution of respondents across Canada, India, the United States, the United Kingdom, and other regions.
💻 Favourite Programming Language
A bar chart ranking languages such as Python, R, C/C++, JavaScript, Java, and “Other,” segmented by job title.
💼 Average Salary by Job Title
A comparison of average salaries across roles including:
- Data Scientist
- Data Engineer
- Data Architect
- Data Analyst
- Database Developer
- Student/Looking
- Other
😊 Satisfaction Metrics
Two gauge visuals showing:
- Work–Life Balance Happiness: 5.74 / 10
- Salary Happiness: 4.27 / 10
🎓 Difficulty Breaking Into Data
A donut chart showing how respondents rate the challenge of entering the data field:
- Difficult (42.7%)
- Easy (24.76%)
- Neither (21.2%)
- Very Difficult (6.98%)
- Very Easy (4.29%)
👤 Demographic Indicators
- Total Survey Takers: 630
- Average Age: 29.87

💡 Key Insights
- Python is the most popular programming language among data professionals.
- The highest‑earning roles include Data Scientist, Data Engineer, and Data Architect.
- Work–life balance satisfaction is moderate, while salary satisfaction is noticeably lower.
- A significant portion of respondents find it difficult to break into the data field.
- Survey takers are relatively young, with an average age of 29.87.
These insights help illustrate the realities of working in data and the expectations of aspiring professionals.

📁 Repository Structure
📂 Data-Professional-Survey-Dashboard
│── 📄 README.md
│── 📊 Data_Professional_Survey.pbix
│── 📁 Data
│     └── survey_data.csv
│── 📁 Images
│     └── dashboard_preview.png


🛠️ How to Use
- Download the .pbix file
- Open it in Power BI Desktop
- Interact with slicers and visuals
- Explore insights across roles, countries, and satisfaction metrics

📸 Dashboard Preview
(Insert your screenshot here)
[![Dashboard Preview](https://github.com/ibash1/Power-BI/blob/main/Dashboard%20Preview.png)](https://github.com/ibash1/Power-BI/blob/main/Dashboard%20Preview.png)

🎯 Skills Demonstrated
- Data cleaning & transformation
- Data modelling (Star Schema)
- DAX calculations
- Dashboard design & storytelling
- Insight communication
- Business analysis & data interpretation
