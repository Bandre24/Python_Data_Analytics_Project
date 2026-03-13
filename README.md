# Overview 

Welcome to my analysis of the data job market, specifically focusing on data analyst jobs. This project was demonstrated to navigate and understand the job market more effectively. It delves into the top-paying and in-demand skills to help find optimal job opportunities for data analysts.

# The Questions

Below are the questiosn I want to answer in my project:

1. What are the most demanded skills for the top 3 most popular data roles?
2. How are in-demand skills trending for Data Analysts?
3. How well do jobs and skills pay for Data Analysts?
4. What is the most optimal skill to learn for Data Analysts?

# Tools I Used

For my project, I used several key tools:
* **Python**: The backbone of my analysis, allowing me to analyze the data and find critical insights. I also used the following Python libraries:
    * **Pandas Library:** This was used to analyze the data.
    * **Matplotlib Library:** This was used to visualize the data.
    * **Seaborn Library:** This was used to create more advanced visuals
* **Jupyter Notebooks:** The tool I used to run my Python scripts which allows to write note and analysis.
* **Visual Studio Code:** My go-to for executing my Python scripts.
* **Git & GitHub:** Essential for version control and sharing my Python project, ensuring collaboration among users.

# The Analysis
   
## 1. What are the most demanded skills for the top 3 most popular data roles?

To find the most demanded skills for the top 3 most popular data roles, there a few steps. First, filtered out those data roles by which ones were the most popular, and got thw top 5 skills for these top 3 roles. This query highlights the most popular job titles and their top skills, showing which skills I should pay attention to depending on the role I'm targeting. 

View my notebook with more detailed steps here:
[2_Skill_Demand.ipynb](5_Project/2_Skill_Demand.ipynb)

### Visualize Data

```python 
fig, ax = plt.subplots(len(job_titles), 1)

sns.set_theme(style='ticks')

for i, job_title in enumerate(job_titles):
    df_plot = df_skills_percentage[df_skills_percentage['job_title_short'] == job_title].head(5)
    # df_plot.plot(kind='barh', x='job_skills', y='skill_percent', ax=ax[i], title=job_title)
    sns.barplot(data=df_plot, x='skill_percent', y='job_skills', ax=ax[i], hue='skill_count', palette='dark:b_r')
    ax[i].set_title(job_title)
    # ax[i].invert_yaxis()
    ax[i].set_ylabel('')
    ax[i].set_xlabel('')
    # ax[i].legend().set_visible(False)
    ax[i].get_legend().remove()
    ax[i].set_xlim(0, 78)
    plt.show()
    
```

### Results

![Visualization of Top Skills](5_Project/Images/1.png)

### Insights

- Python is a versatile skill, highly demanded across all three roles, but most prominently for Data Scientists (72%) and Data Enginners (65%).
- SQL is the most requested skill for Data Analysts and Data Scientists, with it in over half the the job postings for both roles. For Data Engineers, Python is the most sought-after skill, appearing in 68% of job postings.
- Data Engineers require more specialized skills (AWS, Azure, Spark) compared to Data Analysts and Data Scientists who are expected to be proficient in more general data management and analysis tools (Excel, Tableau).

## 2. How are in-demand skills trending for Data Analysts?

### Visualize Data

```python
df_plot = df_DA_US_percent.iloc[:, 0:5]

sns.lineplot(data=df_plot, dashes=False, palette='tab10')
sns.set_theme(style='ticks')
sns.despine()

plt.title('Trending Top Skills for Data Analysts in the US')
plt.ylabel('Likelihood in Job Posting')
plt.xlabel('2023')
plt.legend().remove()

from matplotlib.ticker import PercentFormatter
ax = plt.gca()
ax.yaxis.set_major_formatter(PercentFormatter(decimals=0))


for i in range(5): # index, last number in the column, the column name
    plt.text(11.2, df_plot.iloc[-1, i], df_plot.columns[i])

plt.show()
```
### Results

![Trending Top Skills for Data Analysts in the US](5_Project/Images/2.png)
*Bar graph visualizing the trending top skills for data analysts in the US in 2023.*
 
### Insights

- SQL remains the most consitently demanded skill throughout the year, although it shows a gradual decrease in demand.
- Excel experienced a significant increase in demand starting around September, surpassing both Python and Tableau by the end of the year.
- Both Python and Tableau show relatively stable demand throughout the year with some fluctuations but remain essential skills for data analysts. SAS, while less demaned compared to the others, shows a slight upward trend towards the year's end.

## 3. How well do jobs and skills pay for Data Analysts?

### Salary Analysis

### Visualize Data

```python
sns.boxplot(data=df_US_top6, x='salary_year_avg', y='job_title_short', order=job_order)
sns.set_theme(style='ticks')

plt.title('Salary Distribution in the United States')
plt.xlabel('Yearly Salary (USD)')
plt.ylabel('')
plt.xlim(0, 600000)
ticks_x = plt.FuncFormatter(lambda x, pos: f'${int(x/1000)}K')
plt.gca().xaxis.set_major_formatter(ticks_x)
plt.show()

```

### Results

![Salary Distribution of Data Jobs in the US](5_Project/Images/3.png)
*Box plot visualizing the salary distributions for the top 6 data job titles.*

### Insights

- Based on the findings, there's a significant variation in salary ranges across different job titles. Senior Data Scientist positions tend to have the highest salary potential, with up to $600K, indicating the high value placed on advanced data skills and experience in the industry.

- Senior Data Engineer and Senior Data Scientist roles show a considerable number of outliers on the higher end of the salary spectrum, suggesting that exceptional skills or circumstances can lead to high pay in these roles. In contrast, Data Analyst roles demonstrate more consistency in salary, with fewer outliers.

- The median salaries increase with the seniority and specialization of the roles. Sneior roles (Senior Data Scientist, Senior Data Engineer) not only have higher median salaries but also larger differences in typical salaries, reflecting greater variance in compensation as responsibilities increase.

### Highest Paid & Most Demanded Skills for Data Analysts

### Visualize Data

```python
# Top 10 Highest Paid Skill for Data Analysts
sns.barplot(data=df_DA_top_pay, x='median', y=df_DA_top_pay.index, hue='median', ax=ax[0], palette='dark:b_r')
ax[0].legend().remove()
ax[0].set_title('Top 10 Highest Paid Skills for Data Analysts')
ax[0].set_ylabel('')
ax[0].set_xlabel('')
ax[0].xaxis.set_major_formatter(plt.FuncFormatter(lambda x, pos: f'${int(x/1000)}K'))

# Top 10 Most In-Demand Skills for Data Analysts
sns.barplot(data=df_DA_skills, x='median', y=df_DA_skills.index, hue='median', ax=ax[1], palette='light:b')
ax[1].legend().remove()
ax[1].set_title('Top 10 Most In-Demand Skills for Data Analysts')
ax[1].set_ylabel('')
ax[1].set_xlabel('Median Salary (USD)')
ax[1].xaxis.set_major_formatter(plt.FuncFormatter(lambda x, pos: f'${int(x/1000)}K'))
ax[1].set_xlim(ax[0].get_xlim())
fig.tight_layout()
plt.show()

```

![Highest Paid & Most In-Demand Skills for Data Analysts in the US](5_Project/Images/4.png)
*Two separate bar graphs visualizing the highest paid skills and most in-demand skills for data analysts in the US.*

### Insights

- The top graph shows specialized technical skills like 'dplyr', 'Bitbucket', and 'Gitlab' are associated with higher salaries, some reaching up to $200k, suggesting that advanced technical proficiency can increase earning potential.

- The bottom graph highlights that foundational skills like 'Excel', 'PowerPoint', and 'SQL', are the most in-demand, even though they may not offer the highest salaries. This demonstrates the importance of these core skills for employability in data analyst roles.

- There's a clear distinction between the skills that are highest paid and those that are most in-dmeand. Data analysts aiming to maximize their career potential should consider developing a diverse skill set that includes both high-paying specialized skills and widely demanded foundational skills.

## 4. What is the most optimal skill to learn for Data Analysts?

### Visualize Data

```python
from adjustText import adjust_text

df_DA_skills_high_demand.plot(kind='scatter', x='skill_percent', y='median_salary')

# Prepare texts for adjustText
texts = []
for i, txt in enumerate(df_DA_skills_high_demand.index):
    texts.append(plt.text(df_DA_skills_high_demand['skill_percent'].iloc[i], df_DA_skills_high_demand['median_salary'].iloc[i], txt))

# Adjust text to avoid overlap
adjust_text(texts, arrowprops=dict(arrowstyle='->', color='gray'))

# Set axis labels, title, and legend
plt.xlabel('Percent of Data Analyst Jobs')
plt.ylabel('Meidan Yearly Salary')
plt.title('Most Optimal Skills for Data Analysts in the US')

from matplotlib.ticker import PercentFormatter
ax = plt.gca()
ax.yaxis.set_major_formatter(plt.FuncFormatter(lambda y, pos: f'${int(y/1000)}K'))
ax.xaxis.set_major_formatter(PercentFormatter(decimals=0))
# Adjust layout and display plot
plt.tight_layout()
plt.show()
```
![Most Optimal Skills for Data Analysts in the US](5_Project/Images/5.png)
#A scatter plot visualizing the most optimal skills (high paying & high demand) for data analyst in the US.*

### Insights:
- The scatter plot shows that most of the 'programming' skills (colored blue) tend to cluster at higher salary levels compared to other categories, indicating that programming expertise might offer greater salary benefits within the data analytics field.

- Analyst tools (colored green), including Tableau and Power BI, are prevalent in job postings and offer competitive salaries, showing that visualization and data analyis software are crucial for current data roles. This category not only has good salaries but is also versatile across different types of data tasks.

- The database skills (colored orange), such as Oracle and SQL Server, are associated with some of the highest salaries among data analyst tools. This indicates a significant demand and valuation for data management and manipulation expertise in the industry.

# What I Learned

Throughout this project, I realized the importance of the data analyst job market and deepened my understanding of it. Additonally, I enhanced my technical skills in Python, especially in data manipulation and visualization. Here are few specific things I learned:

* **Advanced Python Usage:** Utilizing libraries such as Pandas for data manipulation, Seaborn and Matplotlib for data visualization, and other libraires helpled me perform complex data analysis tasks more efficiently.

* **Data Cleaning Importance:** I leanred that through data cleaning and preparation are crucial before any analysis can be conducted and examined, ensuring the accuracy of insights derived from the data.

* **Strategic Skill Analysis:** The project emphasized the importance of aligning one's skills with marked demand. Understanding the importance of the relationship between skilll deman, salary, and job availability allows for more strategic career planning in the tech industry.

# Insights

This project provided several general insight into the data job market for analysts:

* **Skill Demand and Salary Correlation: There is a clear correlation between the deman for specific skills and salaries these skills command. In addition, advanced and specialized skills like Python and Oracle often lead to higher salaries.
* **Market Trends: There are changing trends in skill demand, highlighting the dynmaic nature of the data job market. Keeping up to date with these trends is essential for career growth in data analytics.
* **Economic Value of Skills: Understanding which skills are both in-demand and well-compensated can guide data analysts in prioritizing learning to maximize their economic returns.

# Challenges I Faced

This project was not without its challenges, but it provided good learning opportunities:

* **Data Inconsistencies:** Handling missing or inconsistent data entires requires careful consideration and thorough analysis to use techniques to ensure the integrity of the analysis.

* **Complex Data Visualization:** Designing effective visual representations of complex datasets was challenging. However, it improves helping conveying insights clearly and compellingly.
 
* **Balancing Breadth and Depth:** Deciding how deeply to dive into each analysis while maintaining a broad oversight of the analysis. In other words, it is important to stay focus on actual task without getting lost in details.

# Conclusion

This exploration into the data analyst job market has been incredibly informativre, highlighting the critical skills and trends that shape this evolving field. The insights I got enhance my understanding and providing actionable guidance for anyone looking to advance their career in data analytics. As the market continues to change, ongoing analysis will be essential to stay ahead in data analytics. This project is good foundation for future trends, directions and explorations by understanding the importance of continuous learning and adaptation in the data field.
