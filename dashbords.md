[![DEPI Logo](DEPILogo.png)](#top)

[![Home README](https://img.shields.io/badge/Home-README.md-blue?style=for-the-badge)](../README.md)

# Obesity: Lifestyle, Economy & Diabetes (2000–2022)

An end-to-end data analytics and business intelligence capstone project analyzing obesity prevalence across **Egypt, Japan, and the United States** from **2000 to 2022**. Rather than treating obesity as a uniform trend driven by a single metric, the project structures the findings into three narrative chapters:

1. **Chapter 1 — The Big Picture & Disparities:** Obesity increased across all six country–sex groups over time, yet its magnitude and gender gap differ sharply—led by **Egyptian women (+20.94 percentage points)** versus minimal growth among **Japanese women (+1.00 percentage point)**[cite: 1, 6, 9].
2. **Chapter 2 — Lifestyle & Health Impact:** Connects physical inactivity and diabetes prevalence with obesity trajectories, showing parallel upward pressures (notably in Egypt and the USA) while distinguishing co-movement from direct causation[cite: 1, 2, 9].
3. **Chapter 3 — Socioeconomic Drivers & The Paradox:** Contrasts GDP per capita and health expenditure against health outcomes, demonstrating that high income and healthcare spending in the USA do not prevent high obesity, while lower income in Egypt does not block rapid increases when lifestyle and dietary shifts occur[cite: 1, 5, 9].

---

## 🛠️ Technical Stack
- **Data Warehouse & Modeling:** Star Schema (`DimCountry`, `DimYear`, `DimSex`, and normalized `Fact` tables).
- **Tableau (`1.png` – `2.png`):** Initial comparative baseline and economic relationship views[cite: 5, 6].
- **Power BI (`3.png` – `5.png`):** Final multi-page interactive analytics views powered by **DAX**, **Python** custom visuals, and **HTML/CSS** interactive Q&A cards[cite: 7, 8, 9, 10].

---

## 📊 Dashboards Overview (Final Stage)

### Tableau Dashboards (Pages 1–2)

#### 1️⃣ Economic Factors & Obesity Patterns
![Economic Factors & Obesity Patterns](DASHBOARD/1.png)
- **Narrative Role:** Opens the economic paradox by comparing GDP per capita and health expenditure against obesity trends[cite: 5].
- **Key Findings:** High economic output and health spending in the **United States** coincide with elevated obesity, whereas **Japan** maintains low obesity levels despite strong economic indicators[cite: 5].

#### 2️⃣ Obesity Overview (Comparative Baseline)
![Obesity Overview](DASHBOARD/2.png)
- **Narrative Role:** Establishes the cross-country and gender baseline across 2000–2022[cite: 6].
- **Key Findings:** Average obesity stands at **37.70%** in Egypt, **36.43%** in the USA, and **3.93%** in Japan, with **Egyptian women** averaging **49.07%** and recording the steepest rise (**+20.94 pp**)[cite: 6].

---

### Power BI Dashboards (Pages 3–5)

#### 3️⃣ Socioeconomic Drivers & Deep Dive
![Socioeconomic Drivers & Deep Dive](DASHBOARD/3.png)
- **Narrative Role:** Deepens the socioeconomic analysis alongside diabetes treatment metrics and an interactive Arabic Q&A assistant[cite: 7].
- **Key Findings:** Tracks **Avg Diabetes Treatment Coverage (52.65%)**, **Treatment Gap (47.35%)**, and **Health Spending per Coverage Point ($76.32)**, showing that spending alone does not resolve rising disease burdens[cite: 7].

#### 4️⃣ Obesity Overview & Forecasting (2010–2030)
![Obesity Overview & Forecasting](DASHBOARD/4.png)
- **Narrative Role:** Summarizes overall prevalence (**26.02%**), severity classes, gender gaps, and projections through **2030** (95% uncertainty interval) with custom Python visuals[cite: 8].
- **Key Findings:** Female rates remain consistently higher than male rates across the timeline, and forward projections indicate continued upward risk without targeted intervention[cite: 8].

#### 5️⃣ Lifestyle & Health Impact
![Lifestyle & Health Impact](DASHBOARD/5.png)
- **Narrative Role:** Closes the analytical narrative by linking behavioral inactivity and diabetes prevalence to obesity across countries and genders[cite: 9].
- **Key Findings:** Tracks **Physical Inactivity (33.52% avg)** and **Diabetes Prevalence (11.92% avg)**, highlighting higher inactivity among **women (38%)** than **men (29%)** and reinforcing the need for targeted, gender-aware public health action[cite: 9].
