# Obesity: Lifestyle, Economy & Diabetes (2000–2022)

A comprehensive data analytics and business intelligence project exploring the prevalence of obesity across **Egypt, Japan, and the United States** from **2000 to 2022**. The project investigates how obesity interacts with behavioral factors (physical inactivity), health outcomes (diabetes prevalence and treatment coverage), and socioeconomic indicators (GDP per capita and health expenditure).

---

## 🛠️ Tools & Technologies
* **Data Modeling & ETL:** Star Schema architecture (`DimCountry`, `DimYear`, `DimSex`, and multiple normalized `Fact` tables).
* **Tableau:** Exploratory and comparative dashboards (`1.png` – `2.png`).
* **Power BI:** Multi-page interactive storytelling dashboards (`3.png` – `5.png`) enhanced with **DAX** measures, **Python** custom anthropometric visuals, and interactive **HTML/CSS** data Q&A cards.

---

## 📊 Dashboards Overview

### 1. Tableau Dashboards

#### 1️⃣ Economic Factors & Obesity Patterns
![Economic Factors & Obesity Patterns](DASHBOARD/1.png)
* **Focus:** Examines the relationship between economic prosperity (GDP per capita & Health Expenditure) and obesity rates across the three countries.
* **Key Insights:** 
  * Higher national income and health spending do not automatically prevent obesity—the **United States** leads in both GDP/health spending and obesity prevalence.
  * **Japan** maintains remarkably low obesity rates despite high economic development, highlighting the stronger role of lifestyle and dietary culture over income alone.

---

#### 2️⃣ Obesity Overview (Comparative Baseline)
![Obesity Overview](DASHBOARD/2.png)
* **Focus:** Provides a geographic and demographic baseline comparing overall obesity prevalence, severity classes, and gender disparities from 2000 to 2022.
* **Key Insights:**
  * Overall average obesity rates stand at **37.70%** in Egypt, **36.43%** in the USA, and **3.93%** in Japan.
  * **Egyptian women** experienced the steepest historical surge in obesity prevalence (**49.07%** period average, rising by **+20.94 percentage points** between 2000 and 2022).

---

### 2. Power BI Dashboards

#### 3️⃣ Socioeconomic Drivers & Deep Dive
![Socioeconomic Drivers & Deep Dive](DASHBOARD/3.png)
* **Focus:** Investigates whether economic growth and healthcare spending translate into better obesity and diabetes management outcomes, supported by an interactive Arabic Q&A data assistant.
* **Key Insights:**
  * Tracks **Avg Diabetes Treatment Coverage (52.65%)**, **Treatment Gap (47.35%)**, and **Health Spending per Coverage Point ($76.32)**.
  * Demonstrates that rising health expenditure tracks alongside rising obesity and diabetes burdens rather than reversing them on its own.

---

#### 4️⃣ Obesity Overview & Forecasting (2010–2030)
![Obesity Overview & Forecasting](DASHBOARD/4.png)
* **Focus:** Tracks historical obesity growth (**26.02%** overall average), severity class breakdown, gender gaps, and statistical projections through **2030** with 95% uncertainty intervals, paired with custom Python posture/walk indicators.
* **Key Insights:**
  * A persistent gender gap exists across the timeline, with female obesity rates consistently outpacing male rates overall.
  * Forecasting models project continued upward pressure unless targeted, demographic-specific preventive policies are implemented.

---

#### 5️⃣ Lifestyle & Health Impact
![Lifestyle & Health Impact](DASHBOARD/5.png)
* **Focus:** Evaluates the behavioral and clinical dimensions of obesity by linking **Physical Inactivity (33.52% avg)** and **Diabetes Prevalence (11.92% avg)** across countries and genders.
* **Key Insights:**
  * Obesity and diabetes trajectories move upward together most sharply in **Egypt** and the **United States**.
  * Physical inactivity is notably higher among **women (38%)** compared to **men (29%)**, reinforcing the need for gender-sensitive public health interventions.

---

## 💡 Core Takeaway
No single economic or lifestyle indicator explains cross-country obesity trends on its own. Effective public health strategies must combine **joint obesity-diabetes monitoring**, **gender-sensitive prevention**, and **localized lifestyle interventions** rather than relying solely on economic growth or higher healthcare spending.
