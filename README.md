# STRA Market Intelligence Hub

A web-based market intelligence dashboard for hotel and Short-Term Rental (STRA) business development in Malaysia.

## 🎯 Purpose

This tool helps **Tommy** (Business Development Manager at Surprise-5/Exsim Hospitality) identify market opportunities based on events, school holidays, and demand forecasting. It provides data-backed insights to win property deals.

## ✨ Features

### 1. Event Calendar
- Displays upcoming Malaysia events (festivals, concerts, sports, school holidays)
- Color-coded by expected demand impact (High/Medium/Low)
- Filterable by month

### 2. Demand Forecaster
- Historical demand patterns by area (KL, Penang, Johor, Langkawi, Malacca)
- Interactive bar charts showing seasonal trends
- Peak/off-peak period identification with strategic recommendations

### 3. Property Opportunity Score Calculator
- Input: Location + Property Type
- Calculates 0-100 opportunity score based on:
  - Nearby events (30%)
  - Competition level (30%)
  - Seasonality (40%)
- Actionable insights (Act now / Worth exploring / Need more data)

### 4. Pricing Intelligence
- Dynamic pricing recommendations based on events (like Uber surge)
- Multiplier display (1.0x - 2.5x)
- Base rate vs event rate comparisons

### 5. Competitor Heatmap
- Visual STRA density map by area
- Color-coded competition levels
- Active unit counts and average daily rates

## 🛠 Tech Stack

- **React 18** via CDN
- **Bootstrap 5** for styling
- **Chart.js** for data visualization
- Single HTML file - easy to deploy anywhere

## 📊 Mock Data Included

- Hari Raya Aidilfitri 2026 (March 17-23)
- Chinese New Year 2027 (Feb 17)
- Taylor Swift, Coldplay, Ed Sheeran concerts in KL
- Malaysia Open 2026 (Badminton)
- School holidays throughout 2026
- Deepavali, Merdeka Day, Thaipusam

## 🚀 How to Use

1. Open `index.html` in any modern browser
2. Use the sidebar to navigate between features
3. For Opportunity Score: Select location + property type to get instant rating
4. Use Pricing Intelligence to plan surge pricing around events

## 💼 Why This Helps Tommy's BD Work

- **"Why Now?"** - Show property owners the upcoming events driving demand
- **Identify Gaps** - Find underserved markets (low competition areas)
- **Time Pitches** - Align outreach with demand windows
- **Win Deals** - Data-backed recommendations = stronger proposals

## 📁 Files

```
surprise-5/
├── index.html    # Main application
└── README.md     # This file
```

## 🌐 Live Demo

Deployed on Vercel: [https://surprise-5.vercel.app](https://surprise-5.vercel.app)

---
*Built for Surprise-5 Business Development Team*
