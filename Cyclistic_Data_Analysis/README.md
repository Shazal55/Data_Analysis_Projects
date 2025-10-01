# 🚲 Cyclistic Bike-Share Case Study  

## 📌 Introduction  
This project is part of the Google Data Analytics Capstone (Case Study 1). The fictional company **Cyclistic** wants to analyze how **annual members** and **casual riders** use their bike-share program differently.  

The ultimate business goal is to design marketing strategies that encourage **casual riders to convert into annual members**.  

---

## 🎯 Business Task  
**Main Question:**  
👉 *How do annual members and casual riders use Cyclistic bikes differently?*  

**Final Deliverables:**  
1. State the business task clearly.  
2. Identify the data sources.  
3. Document the cleaning and preparation process.  
4. Analyze the data with summaries and visualizations.  
5. Identify insights into member vs casual usage.  
6. Provide **three actionable recommendations** for marketing.  

---

## 📂 Data Sources  
- **Data:** Public Divvy/Cyclistic Trip Data (Aug 2024 – Jul 2025)  
- **Format:** 12 monthly CSV files, combined into one dataset (~5.6M rows, 17 columns).  
- **Fields used:**  
  - `ride_id`, `rideable_type`, `started_at`, `ended_at`  
  - `start_station_name`, `end_station_name`  
  - `member_casual`  
- **Limitations:** No demographic or personally identifiable information. Analysis is based only on trip-level usage.  

---

## 🛠 Tools Used  
- **Python (Pandas, Matplotlib, Seaborn)** for cleaning, analysis, and visualization  
- **Jupyter Notebook** for documentation and storytelling  

---

## 🔧 Data Cleaning & Preparation  
Steps performed:  
1. **Combined 12 months of data** into one DataFrame.  
2. **Converted timestamps** (`started_at`, `ended_at`) to datetime.  
3. **Created new features:**  
   - `ride_length_min` (duration in minutes)  
   - `day_of_week` (weekday name)  
   - `hour_of_day` (hour of ride start)  
   - `month` (year-month)  
4. **Filtered invalid rides:**  
   - Removed nulls  
   - Dropped rides with negative or extreme duration (> 24 hrs)  

Result: A clean dataset with **5615411 rides** ready for analysis.  

---

## 📊 Analysis & Key Findings  

### 1. Ride Counts & Durations  
- **Members** take more rides overall.  
- **Casual riders** take fewer rides but have nearly **2× longer trips**.  
- Insight: Casuals = leisure/tourism; Members = commuting.  

---

### 2. Weekday vs Weekend  
- **Members:** Peak on weekdays → commuting pattern.  
- **Casuals:** Peak on weekends → leisure usage.  

---

### 3. Time of Day  
- **Members:** Peak at **commute hours** (7–9 AM, 5–7 PM).  
- **Casuals:** Peak in **afternoons/evenings**.  

---

### 4. Seasonal Trends  
- **Casuals:** Strongly seasonal → spike in summer, drop in winter.  
- **Members:** More consistent year-round, though winter dips slightly.  

---

### 5. Station Usage  
- **Casuals:** Start at stations near **tourist areas, waterfronts, and parks**.  
- **Members:** Start at stations near **commuter hubs and neighborhoods**.  

---

### 6. Bike Type Preferences  
- **Casuals:** Heavily use **electric bikes** (convenience & fun).  
- **Members:** Dominate **classic and docked bikes** (commuting & cost-efficient).  

---

## 📝 Insights Summary  
- Members = **commuters** → short, frequent, consistent rides, mostly weekdays.  
- Casuals = **leisure/tourists** → fewer but longer rides, weekends, afternoons, and summer-focused.  
- Geography & bike type choices confirm these behavioral differences.  

---

## 💡 Recommendations  

### 1. When should we target casual riders?  
- **Finding:** Casual usage peaks in summer and drops in winter.  
- **Action:** Launch **summer membership campaigns** (especially end of summer) to convert casuals when engagement is highest.  

---

### 2. Where should we market memberships?  
- **Finding:** Casuals cluster at **tourist-heavy stations**.  
- **Action:** Place **QR codes, ads, and app prompts** at these stations to encourage upgrading to membership.  

---

### 3. What message will resonate most?  
- **Finding:** Members = commuters; Casuals = leisure/tourists.  
- **Action:** Promote the **cost savings, reliability, and convenience** of annual membership, positioning it as the smarter choice for regular riders.  

---

## 📌 Conclusion  
This analysis confirms clear behavioral differences between **members** and **casuals**. By targeting **when, where, and how** casual riders use Cyclistic, the marketing team can design campaigns that effectively drive **membership conversions**, increasing long-term revenue and retention.  

---
