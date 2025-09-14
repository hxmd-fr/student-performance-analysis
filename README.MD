# Student Performance Analysis 📊

An exploratory data analysis (EDA) of the "Students Performance in Exams" dataset. This project uses Python with the **Seaborn** and **Matplotlib** libraries to create 10 distinct visualizations, uncovering key patterns and insights about student academic performance.

---

## 📂 Dataset Description

The dataset contains data on 1,000 students, detailing their demographic background and their scores in three subjects.

* **`gender`**: The gender of the student (male/female).
* **`race/ethnicity`**: The student's ethnic background (Groups A, B, C, D, E).
* **`parental level of education`**: The highest education level of the student's parents.
* **`lunch`**: The type of lunch the student receives (standard or free/reduced).
* **`test preparation course`**: Whether the student completed a test prep course.
* **`math score`**: The student's score in the math exam.
* **`reading score`**: The student's score in the reading exam.
* **`writing score`**: The student's score in the writing exam.

---

## 🚀 How to Use

To run this analysis on your local machine, follow these steps:

1.  **Prerequisites**: Make sure you have Python 3 installed.

2.  **Clone the repository (or download the files)**:
    ```bash
    git clone <https://github.com/hxmd-fr/student-performance-analysis>
    cd <student-performance-analysis>
    ```

3.  **Install the required libraries**:
    ```bash
    pip install pandas seaborn matplotlib
    ```

4.  **Place the dataset** (`StudentsPerformance.csv`) in the same directory as the Python script.

5.  **Run the script**:
    ```bash
    python main.py
    ```
    This will generate and save all 10 charts as PNG image files in the project directory.

---

## 📈 Visualizations and Insights

### Seaborn Visualizations

#### 1. Writing Scores by Ethnicity (Box Plot)
Compares the distribution of writing scores across different ethnic groups.

* **Insight**: There is a clear upward trend in median scores from **Group A to Group E**. Group E students consistently achieve the highest scores, while Group A has the lowest median.
* ![A box plot comparing the distribution of writing scores across five categories: ethnic groups A, B, C, D, and E, showing a rising median score from A to E.](./images_of_graphs/1_seaborn_boxplot_ethnicity.png)

#### 2. Math Scores by Parental Education (Violin Plot)
Shows the relationship between parental education level and students' math scores.

* **Insight**: Students with parents holding a **master's or bachelor's degree** tend to have higher and less varied math scores. Lower levels of parental education correlate with wider and lower-scoring distributions.
* ![A horizontal violin plot showing that math score distributions are higher and less spread out for students whose parents have a master's or bachelor's degree.](./images_of_graphs/2_seaborn_violinplot_parental_education.png)

#### 3. Test Preparation Course Completion (Count Plot)
Counts the number of students who completed a test preparation course, separated by gender.

* **Insight**: A significant majority of students (**over 60%**) did not take the test preparation course.
* ![A bar chart showing that a majority of students did not complete the test preparation course, with bars split by gender showing roughly equal participation.](./images_of_graphs/3_seaborn_countplot_test_prep.png)

#### 4. Reading vs. Writing Scores (Regression Plot)
Visualizes the strong linear relationship between reading and writing scores.

* **Insight**: There is an **extremely strong positive correlation** between reading and writing scores. This relationship is consistent for both male and female students.
* ![A scatter plot demonstrating a strong positive linear correlation between reading and writing scores, with nearly identical regression lines for male and female students.](./images_of_graphs/4_seaborn_lmplot_reading_writing.png)

#### 5. Score Correlation Matrix (Heatmap)
A heatmap showing the Pearson correlation coefficients between the three exam scores.

* **Insight**: All three subjects are highly correlated. The strongest correlation is between **reading and writing scores (0.95)**, indicating that proficiency in one strongly predicts proficiency in the other.
* ![A heatmap displaying the high positive correlation between math, reading, and writing scores, with the reading-writing correlation coefficient being the highest at 0.95.](./images_of_graphs/5_seaborn_heatmap_correlation.png)

### Matplotlib Visualizations

#### 6. Distribution of Math Scores (Histogram)
Shows the frequency distribution of math scores for all students.

* **Insight**: The math scores follow a **roughly normal distribution** (a bell curve), with the average score centered around 66. Most students score between 50 and 80.
* ![A histogram of student math scores, which form a bell-shaped curve indicating a normal distribution. A dashed red line marks the mean score at 66.09.](./images_of_graphs/6_matplotlib_histogram_math_scores.png)

#### 7. Average Scores by Subject (Bar Chart)
A direct comparison of the average scores across math, reading, and writing.

* **Insight**: On average, students perform best in **reading**, followed closely by writing. The average math score is the lowest of the three.
* ![A bar chart comparing the average scores for three subjects, showing reading as the highest, followed by writing, and then math as the lowest.](./images_of_graphs/7_matplotlib_barchart_avg_scores.png)

#### 8. Math vs. Reading Scores by Lunch Type (Scatter Plot)
Shows the relationship between math and reading scores, colored by the student's lunch plan.

* **Insight**: Students with a **"standard" lunch plan consistently outperform** students with a "free/reduced" lunch, clustering in the top-right (high-score) area of the plot. This suggests a link between socioeconomic status and academic performance.
* ![A scatter plot of math versus reading scores, where blue dots (standard lunch) are clustered in the high-score region and red dots (free/reduced lunch) are in the low-score region.](./images_of_graphs/8_matplotlib_scatterplot_lunch.png)

#### 9. Proportion of Ethnic Groups (Pie Chart)
Visualizes the percentage breakdown of students by ethnic group.

* **Insight**: **Group C is the largest demographic** in this dataset, representing nearly one-third (31.9%) of the students, while Group A is the smallest (8.9%).
* ![A pie chart illustrating the ethnic distribution of students, with Group C being the largest segment at 31.9% and Group A being the smallest at 8.9%.](./images_of_graphs/9_matplotlib_piechart_ethnicity.png)

#### 10. Average Scores by Gender (Grouped Bar Chart)
Compares the average performance of male and female students in all three subjects.

* **Insight**: **Males score higher on average in math**, while **females score significantly higher in both reading and writing**. This highlights a clear gender-based performance difference across subjects.
* ![A grouped bar chart showing that males have a higher average math score, while females have higher average scores in both reading and writing.](./images_of_graphs/10_matplotlib_grouped_bar_gender.png)

