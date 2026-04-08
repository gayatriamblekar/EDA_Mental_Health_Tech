# 🧠 Mental Health in Tech - Exploratory Data Analysis (EDA)

## 📌 Overview
This project explores **mental health in the technology industry** using survey data collected by [Open Sourcing Mental Illness (OSMI)] in 2014, with references to the ongoing 2016 survey.  
The analysis focuses on **attitudes toward mental health, workplace support, and predictors of treatment-seeking behavior** among tech employees.

---

## 📊 Dataset
- Source: [OSMI Mental Health in Tech Survey](https://osmihelp.org/research)  
- Year: 2014 (with ongoing 2016 survey)  
- Key Features:
  - Demographics: Age, Gender, Country, State
  - Employment: Self-employed, Company size, Remote work, Tech company
  - Workplace Support: Benefits, Care options, Wellness programs
  - Attitudes: Disclosure to coworkers/supervisors, Interview discussions
  - Consequences: Observed stigma, perceived risks
  - Treatment & Family history

---

## 🎯 Research Questions
1. How do mental health attitudes vary by geography?  
2. What workplace factors influence whether employees seek treatment?  
3. Do tech companies provide adequate support compared to physical health issues?  

---

## ⚙️ Project Workflow
1. **Data Cleaning**
   - Handle missing values
   - Standardize categorical responses
   - Filter unrealistic ages
2. **Exploratory Data Analysis (EDA)**
   - Demographics distribution
   - Family history vs treatment
   - Workplace interference
   - Company size vs benefits
   - Disclosure attitudes
   - Mental vs physical health comparison
3. **Insights & Recommendations**
   - Predictors of treatment
   - Impact of company size
   - Stigma in disclosure
   - Policy gaps between mental and physical health

---

## 📈 Visualizations
- Age distribution histogram  
- Country-wise respondent counts  
- Family history vs treatment bar chart  
- Workplace interference stacked bar chart  
- Company size vs benefits grouped bar chart  
- Disclosure attitudes comparison chart  
- Mental vs physical health pie chart  

---

## 💡 Key Insights
- Family history and workplace interference strongly predict treatment-seeking.  
- Larger companies are more likely to provide benefits, but awareness remains low.  
- Employees hesitate to disclose mental health issues to supervisors or in interviews.  
- Mental health is not treated with the same seriousness as physical health.  

---

## ✅ Recommendations
- Expand mental health benefits across all company sizes.  
- Increase awareness of available care options.  
- Normalize open discussions to reduce stigma.  
- Ensure parity between mental and physical health policies.  

---

## 🚀 How to Run

Run the following in your terminal to clone the repo, install dependencies, and launch the notebook:

```bash
git clone https://github.com/your-username/mental-health-tech-eda.git && \
cd mental-health-tech-eda && \
pip install -r requirements.txt && \
jupyter notebook Mental_Health_EDA.ipynb
