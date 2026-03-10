# AI-Powered Parametric Insurance for India's Gig Economy

## Project Overview
This project builds an AI-enabled parametric insurance platform designed to protect gig economy delivery partners in India from income loss caused by external disruptions such as extreme weather, pollution, or social restrictions.

Delivery partners working with platforms like Zomato, Swiggy, Zepto, and Amazon rely on daily deliveries for income. When environmental or social disruptions occur, deliveries stop and workers lose earnings.

Our platform automatically detects these disruptions and triggers insurance payouts to compensate for lost income.

---

# Persona-Based Scenario

## Persona
Ravi – Delivery Partner (Swiggy/Zomato)

Age: 26  
Location: Bangalore  
Daily Deliveries: 20–25  
Weekly Income: ₹4500–₹6000  

### Problem Scenario
Heavy rainfall or extreme pollution prevents Ravi from working for 1–2 days. As a result, he loses part of his weekly earnings.

### Solution
Our system monitors external conditions using APIs and triggers an automated payout when predefined thresholds are crossed.

---

# Workflow of the Application

1. User registers as a gig worker
2. User connects delivery platform details
3. AI system evaluates risk score
4. Weekly insurance premium is calculated
5. External conditions are monitored continuously
6. If disruption conditions are triggered:
   - Claim is automatically generated
   - Fraud checks are performed
   - Instant payout is processed

---

# Weekly Premium Model

Gig workers are paid weekly, so our pricing model follows the same cycle.

Premium calculation parameters:

- Location risk score
- Weather probability
- Historical disruptions
- Average weekly earnings

Example Pricing:

Weekly Income Range | Weekly Premium
--------------------|---------------
₹3000–₹5000 | ₹40
₹5000–₹8000 | ₹70
₹8000+ | ₹100

---

# Parametric Triggers

The system automatically triggers payouts based on measurable external parameters.

Examples:

Heavy Rainfall
Rainfall > 50mm for 3+ hours

Extreme Heat
Temperature > 45°C

Severe Pollution
AQI > 400

Curfew or Zone Shutdown
Government restriction APIs

These triggers automatically initiate claim processing.

---

# AI / ML Integration

AI is used for two major purposes:

## Risk Assessment
Machine learning models predict disruption probability based on location and historical data.

Models considered:
- Random Forest
- Gradient Boosting
- Logistic Regression

## Fraud Detection
AI identifies suspicious claim patterns such as:

- Fake location data
- Repeated claims
- Unusual delivery inactivity

Techniques:
- Anomaly Detection
- Behaviour analysis

---

# Integration APIs

Weather Data
OpenWeather API

Air Quality
AQI APIs

Traffic Data
Google Maps APIs

Platform Integration
Mock APIs for delivery platforms

Payments
Razorpay / Stripe sandbox

---

# Technology Stack

Frontend
React.js

Backend
Python FastAPI

Database
PostgreSQL

AI/ML
Scikit-learn
Pandas
NumPy

Cloud / Deployment
AWS / Render / Vercel

---

# Analytics Dashboard

The platform includes a dashboard showing:

- Active policies
- Weekly premiums collected
- Disruptions detected
- Claims triggered
- Fraud alerts

---

# Future Improvements

- Mobile application
- IoT based real-time tracking
- Integration with delivery platforms
- Advanced AI risk prediction

---

# Repository Structure

frontend/
backend/
ml-models/
docs/

---

# Demo Video

Comming Soon
