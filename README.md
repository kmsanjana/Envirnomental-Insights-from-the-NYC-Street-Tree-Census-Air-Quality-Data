## NYC Air Quality & Urban Tree Mapping Dashboard

# 🌳 Urban Tree Distribution & Air Quality Analysis – NYC

## 📌 Overview

This project explores spatial relationships between urban tree density, species diversity, and air pollution levels across New York City community districts using interactive Tableau visualizations.

The goal is not to establish causation, but to uncover geographic patterns and statistical associations that can inform urban planning, environmental equity discussions, and public health insights. The analysis integrates NYC’s Street Tree Census data with district-level air pollution metrics (PM2.5 and NO₂) to generate data-driven visual storytelling.

---

## 📊 Datasets

### 1️⃣ NYC Street Tree Census (2015)
**Source:** NYC Department of Parks & Recreation (NYC Open Data)  
**Records:** 683,788 street trees  

**Key Fields:**
- Tree species  
- Diameter at breast height (DBH)  
- Health condition  
- Stewardship participation  
- Physical stress indicators (stones, lights, grates, etc.)  
- Latitude & longitude  

> Note: Includes street trees only (excludes parks and private property).

---

### 2️⃣ NYC Community Air Quality Dataset
**Source:** NYC Department of Health & Mental Hygiene  
**Metrics:** PM2.5 and NO₂  
**Granularity:** Community District level  
**Records:** ~18,000 observations across multiple years  

---

## 🛠 Data Preparation

- Performed spatial joins using latitude/longitude coordinates  
- Aggregated tree-level data to Community District boundaries  
- Normalized tree density by district land area  
- Integrated air quality metrics using standardized district identifiers  
- Completed all preprocessing prior to Tableau ingestion  

---

## 📈 Key Analyses & Visual Insights

### 🌿 Tree Density & Biodiversity
- Higher tree coverage observed in Queens and Brooklyn; lower density in Manhattan  
- Significant variation in species diversity across districts  
- Dominance of a few species (e.g., London planetree) indicates potential biodiversity risk  

### 🌳 Tree Health & Stewardship
- Trees with active stewardship show higher proportions of “Good” health  
- Districts with stronger stewardship engagement demonstrate improved overall tree condition  
- Highlights the importance of community involvement in urban forestry  

### 🏗 Environmental Stress Factors
- ~21% of trees are affected by physical barriers (e.g., stones around tree beds)  
- Additional stressors include trunk damage, lighting infrastructure, and root obstruction  
- Suggests infrastructure-related impacts on long-term tree vitality  

### 🌫 Air Quality Patterns
- Higher PM2.5 concentrations near industrial zones and major traffic corridors  
- Cleaner air near parks and waterfront areas  
- Geographic disparities align with known environmental justice concerns  

---

## 🔍 Key Takeaways

- Urban tree distribution and biodiversity vary significantly across NYC  
- Community stewardship is positively associated with tree health  
- Built infrastructure is a major stress factor for street trees  
- Higher species diversity correlates with improved air quality (association, not causation)  
- Visualization enables clearer understanding of complex urban-environment relationships  

---

## 🧰 Tools & Methods

- Tableau  
- Geospatial mapping & spatial joins  
- NYC Open Data  
- Statistical regression (validation analysis)

---

## 🚀 Future Scope

This project provides a foundation for:
- Causal inference modeling  
- Longitudinal environmental analysis  
- Urban sustainability research  
- Policy-driven environmental justice studies  

---


<img width="1349" height="745" alt="image" src="https://github.com/user-attachments/assets/fff2228c-e02a-439e-8c3f-c7367acfa399" />

