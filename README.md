# Contract & Part-Time Employee Turnover Analysis

## 📊 Project Overview

This project analyzes the turnover patterns of non-full-time employees (contract and part-time workers) to identify trends, high-risk departments, and provide actionable recommendations for improving retention rates.

**Analysis Period:** 2020-2023  
**Dataset Source:** [Kaggle - Synthetic Employee Records Dataset](https://www.kaggle.com/datasets/ravindrasinghrana/employeedataset)

---

## 🎯 Key Findings

### Executive Summary
- **Overall Turnover Rate:** 12.23% (non-full-time employees)
- **Trend:** Turnover increased **3x from 2020-2023** (0.75% → 9.30%) 
    ![Turnover Trend](results/non_full_timePemp_turnover_6years.png)

- **High-Risk Departments:** TNS (5.79%), MSC (4.38%), CCDR (3.62%)
- **Low-Risk Departments:** SVG (2.05%), BPC (2.19%)

### Critical Insights

#### 1. Department Disparity
- **High-turnover departments** (TNS, MSC, CCDR) show **2x higher** turnover rates than other departments
    ![Turnover Trend](results/non_full_timePemp_turnover_by_department.png)
- This suggests departmental environment, management practices, or organizational culture are key factors

#### 2. Job Title Concentration
- **Production Technician I & II** represent the majority of terminations
- In 2023, Production Technician II in high-turnover departments showed **37.5% turnover** - the highest risk group
     ![Turnover Trend](results/turnover_rate_2023.png)

#### 3. Performance is Not the Issue
- Most terminated employees had **"Fully Meets"** or **"Exceeds"** performance ratings
- 100% of terminated employees had received training
- This indicates performance and training adequacy are NOT the root causes

#### 4. Root Cause Appears Environmental
Since quantitative factors (performance, training, tenure) are not significant, the turnover issue likely stems from:
- Departmental management practices
- Team dynamics and communication
- Workplace culture
- Career development opportunities

---

## 📁 Project Structure

```
Contract-Part-Time-Employee-Turnover-Analysis/
│
├── README.md (this file)
├── notebooks/
│   ├── 01_data_loading_exploration.ipynb
│   ├── 02_turnover_analysis.ipynb
│   ├── 03_department_analysis.ipynb
│   └── 04_performance_analysis.ipynb
│
├── presentation/
│   └── Turnover_Analysis_Report.html (Interactive presentation)
│
├── results/
│   ├── turnover_trend.png
│   ├── department_comparison.png
│   └── production_technician_2023.png
│
└── data/
    └── dataset_info.txt
```

---

## 🔬 Methodology

### Analysis Approach

1. **Data Loading & Exploration**
   - Loaded 4 datasets (employee, recruitment, training, engagement survey)
   - Total: 3,000 non-full-time employees analyzed

2. **Turnover Calculation**
   - Defined turnover as employees hired and terminated in the same year
   - Avoided double-counting employees who left in subsequent years

3. **Comparative Analysis**
   - Department-by-department comparison
   - Year-over-year trend analysis
   - Job title and performance correlation studies

4. **Limitation Identification**
   - Recognized data gaps (e.g., termination descriptions lacked meaningful detail)
   - Identified need for qualitative research (exit interviews)

### Key Metrics

- **Turnover Rate** = (Terminated Employees / Hired Employees) × 100
- **Cohort Analysis** = Tracking employees by hiring year and exit year
- **Performance Distribution** = Analyzing performance scores of departed employees

---

## 💡 Key Takeaways

### What This Analysis Shows ✅
- Clear identification of high-risk departments
- Quantification of the turnover problem
- Evidence that the issue is NOT performance or training-related
- Specific data-driven recommendations

### What This Analysis Cannot Show ❌
- Specific reasons why employees left (requires exit interviews)
- Details about departmental management styles
- Employee satisfaction with workplace culture
- Information about team dynamics

### Why This Matters 🎯
**Good analysis is not about having perfect data - it's about asking the right questions and drawing valid conclusions within known limitations.**

This analysis demonstrates:
- Problem-solving ability (identifying the real issue isn't performance)
- Data validation skills (discovering and correcting calculation errors)
- Business acumen (connecting data to actionable insights)
- Honest communication (acknowledging data limitations)

---

## 📈 Technologies Used

- **Python 3.x**
- **Pandas** - Data manipulation and analysis
- **NumPy** - Numerical computations
- **Matplotlib** - Data visualization
- **Jupyter Notebook** - Interactive analysis environment

---

## 🚀 How to Use This Project

### View the Analysis
1. Open the Jupyter notebooks in `notebooks/` folder
2. Notebooks are numbered in recommended reading order
3. Each notebook builds on previous analyses

### View the Presentation
1. Open `presentation/Turnover_Analysis_Report.html` in a web browser
2. Navigate slides using arrow buttons or keyboard arrows
3. Interactive presentation suitable for stakeholder meetings

### Reproduce the Analysis
1. Ensure Python packages are installed: `pip install pandas numpy matplotlib jupyter`
2. Place CSV files in the `data/` folder
3. Run Jupyter notebooks sequentially

---

## 📋 Recommendations

### Immediate Actions
1. **Conduct exit interviews** with terminated employees from TNS, MSC, CCDR departments
2. **Survey current employees** in high-turnover departments
3. **Review management practices** in these departments
4. **Assess team dynamics** and communication patterns

### Medium-term Initiatives
1. Implement departmental **culture improvement program**
2. Provide **management training** for department leaders
3. Establish **career development pathways** for Production Technicians
4. Create **retention incentive programs** for high-risk roles

### Strategic Priority
Focus immediate efforts on **TNS, MSC, and CCDR departments** - they represent the highest risk area with 2x higher turnover rates than other departments.

---

## 🔄 About This Project as a Portfolio Piece

### What This Demonstrates

**Problem-Solving Skills:**
- Identified that the real issue wasn't obvious (not performance/training)
- Validated calculations when initial results seemed wrong
- Recognized data limitations and suggested next steps

**Data Analysis Skills:**
- Extracted insights from multiple data sources
- Performed cohort and comparative analysis
- Created meaningful visualizations

**Communication Skills:**
- Translated technical analysis into business insights
- Acknowledged limitations honestly
- Provided actionable recommendations

### Note on AI Assistance

This project utilized AI tools (ChatGPT) for:
- Code generation and debugging
- Presentation design (HTML/CSS)

However, the following were conducted independently:
- Problem definition and research questions
- Data exploration and validation
- Analysis design and execution
- Result interpretation and recommendations
- Critical thinking about limitations

**This reflects modern professional practice** - effectively using available tools while maintaining analytical rigor and business acumen.

---

## 📞 Contact & Questions

For questions about this analysis or methodology, feel free to reach out.

---

## 📜 License

This project is for educational and portfolio purposes. The dataset used is a synthetic dataset from Kaggle.

---

## 🙏 Acknowledgments

- Dataset: Kaggle - Synthetic Employee Records Dataset
- Analysis Tools: Python, Pandas, Jupyter
- Presentation: HTML/CSS with JavaScript

---

**Last Updated:** November 2025  
**Status:** Complete Analysis#   C o n t r a c t - P a r t - T i m e - E m p l o y e e - T u r n o v e r - A n a l y s i s  
 