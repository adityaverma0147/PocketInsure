# <img src="https://github.com/user-attachments/assets/58164bb5-1148-4ff1-8e70-d2f2e1a3ceed" width="80" align="center"/> PocketInsure
### Intelligent Parametric Insurance for Gig Professionals
> Delivering fast, reliable, and automated protection against income disruptions.

---
 
## 📋 Problem Statement
 
India's platform-based delivery partners (Zomato, Swiggy, Zepto, Amazon, Dunzo, etc.) are the backbone of our fast-paced digital economy. However, external disruptions such as **extreme weather, pollution, and natural disasters** can reduce their working hours and cause them to lose **20–30% of their monthly earnings**.
 
Currently, gig workers have **no income protection** against these uncontrollable events. When disruptions occur, they bear the full financial loss with no safety net.
 
---

## 🎯 The Challenge
 
Build an **AI-enabled parametric insurance platform** that safeguards gig workers against income loss caused by external disruptions such as extreme weather or environmental conditions.
 
The solution should:
- Provide **automated coverage and payouts**
- Incorporate **intelligent fraud detection mechanisms**
- Operate on a **simple weekly pricing model** aligned with the typical earnings cycle of gig workers
 
---

## 💡 Proposed Solution

**PocketInsure** is an AI-driven parametric insurance platform built to provide automated income protection for gig workers facing external disruptions.

### How It Works
- 📅 **Weekly Micro-Insurance** — Delivery partners subscribe to affordable weekly plans aligned with their earnings cycle
- 📡 **Real-Time Monitoring** — Continuously tracks weather conditions, air quality levels, and disaster alerts via external data sources
- ⚡ **Parametric Triggers** — Payouts are initiated automatically when predefined disruption conditions are met — no manual claim process required
- 🤖 **AI Risk Assessment** — Evaluates environmental factors and worker activity to ensure payouts are triggered only when disruptions genuinely impact earnings
- 🔍 **Fraud Detection** — Identifies suspicious claim patterns to maintain platform reliability and fairness

### Why Parametric?
Traditional insurance relies on slow, manual verification. PocketInsure eliminates that friction — when a trigger condition is met, the payout happens instantly and transparently, giving gig workers the safety net they need without the wait.

---

## 3. 👤 Delivery Persona & Scenarios

> PocketInsure is designed around the real lives of gig delivery professionals —
> people whose income is entirely dependent on conditions outside their control.

---

### Persona 1 — Ravi Kumar
**Platform:** Zomato / Swiggy
**Location:** Clement Town, Dehradun
**Age:** 28 | **Experience:** 3 years

| Attribute | Detail |
|-----------|--------|
| 🕐 Working Hours | 10 AM – 10 PM (12 hrs/day) |
| 💰 Weekly Earnings | ₹2,800 – ₹3,800 |
| 📦 Avg. Deliveries/Day | 15 – 20 orders |
| 🛵 Vehicle | Petrol bike |
| 📱 Device | Android smartphone (entry-level) |

**Background:**
Ravi is the sole breadwinner for his family of four, living in Clement Town — a densely populated residential area near the Rispana River. He depends entirely on daily delivery income to cover rent, groceries, and his children's school fees. Clement Town is particularly vulnerable to waterlogging and flash floods during monsoon season, frequently cutting off key delivery routes. He has no savings buffer and cannot afford even a 2-day income loss.

#### 🌧️ Scenario A — Monsoon Flash Flood / Waterlogging
> *It's mid-July. Heavy overnight rain causes the Rispana River to overflow, waterlogging major roads in Clement Town. Zomato suspends deliveries in Ravi's zone for 16 hours due to unsafe road conditions.*

- **Income Lost:** ~₹650 (2 missed shifts)
- **Trigger:** Rainfall > 60mm in 6 hours (IMD weather API) + road alert in Clement Town zone
- **PocketInsure Action:** Parametric trigger fires automatically → claim initiated → ₹580 payout credited to Ravi's UPI within minutes
- **Ravi's Experience:** No forms, no calls — just a notification: *"Flood disruption detected in Clement Town. ₹580 credited to your account."*

#### 🌫️ Scenario B — Winter Fog Disruption
> *It's January. Dense fog blankets Clement Town for 3 consecutive mornings, reducing visibility to near zero. Swiggy sees a sharp drop in orders and Ravi cannot safely ride during peak breakfast hours.*

- **Income Lost:** ~₹900 (3 days of lost morning shifts)
- **Trigger:** Visibility < 200m sustained for 4+ hours (IMD fog alert)
- **PocketInsure Action:** Weekly coverage activates → partial payout of ₹750 processed
- **Ravi's Experience:** Weekly summary shows: *"Fog disruption covered — 3 days. ₹750 protected this week."*

---

### Persona 2 — Priya Sharma
**Platform:** Zepto / Blinkit
**Location:** Rajpur Road, Dehradun
**Age:** 24 | **Experience:** 1.5 years

| Attribute | Detail |
|-----------|--------|
| 🕐 Working Hours | 7 AM – 3 PM (8 hrs/day) |
| 💰 Weekly Earnings | ₹2,000 – ₹2,800 |
| 📦 Avg. Deliveries/Day | 20 – 28 orders (quick commerce) |
| 🛵 Vehicle | Electric scooter |
| 📱 Device | Android smartphone (mid-range) |

**Background:**
Priya is a part-time delivery partner working the Rajpur Road corridor — an uphill stretch connecting the city center to the foothills of the Himalayas. She uses this income to fund her evening college education. Rajpur Road is highly prone to landslides, road blockages, and extreme weather events due to its proximity to the Mussoorie hills. Even a single disrupted week significantly impacts her monthly budget.

#### 🌧️ Scenario A — Landslide / Road Blockage
> *Heavy pre-monsoon rains trigger a landslide on the upper Rajpur Road stretch. The route is blocked for 11 hours. Zepto and Blinkit cannot service the upper Rajpur zone and Priya loses her entire morning shift.*

- **Income Lost:** ~₹550 (1 full shift)
- **Trigger:** IMD landslide alert for Dehradun district + rainfall > 40mm in 3 hours
- **PocketInsure Action:** Automatic trigger → ₹480 payout initiated instantly
- **Priya's Experience:** App notification: *"Landslide disruption detected on your route. Payout processed."*

#### ❄️ Scenario B — Hailstorm Disruption
> *An unseasonal hailstorm hits Rajpur Road in late March. Roads become dangerous and slippery. Blinkit halts operations for 6 hours. Priya is unable to complete her morning delivery slots.*

- **Income Lost:** ~₹480 (half-day loss)
- **Trigger:** Hailstorm alert issued for Dehradun (IMD severe weather API)
- **PocketInsure Action:** Weekly parametric review detects hailstorm event → prorated payout of ₹400
- **Priya's Experience:** Weekly digest: *"Hailstorm disruption covered. ₹400 added to your wallet."*

---

### 📍 Key Persona Insights

| Insight | Impact on Design |
|--------|-----------------|
| Dehradun-specific hazards | Triggers tuned for flash floods, fog, landslides, hailstorms |
| Hilly terrain & route sensitivity | Zone-based disruption detection, not just city-wide |
| UPI-first payment habit | Payouts via UPI/wallet, no bank transfer delays |
| Weekly earnings cycle | Insurance priced & paid weekly, not monthly |
| No time for claim filing | Zero-touch automated claims only |
| Low digital literacy | Simple Hindi-friendly onboarding UI |


---


## 🔄 Application Workflow

PocketInsure follows a **fully automated, event-driven workflow** that connects rider data, real-world signals, and intelligent payout computation into a seamless system.

---

### 1. User Onboarding & Income Profiling

The rider registers on the platform and provides:

- City / operational zone  
- Platform (Zomato / Swiggy / Blinkit)  
- Typical working hours  
- Expected weekly income  

The system computes a **30-day rolling income baseline (`ReferenceIncome`)** to ensure stable and fair payout calculations.

---

### 2. Risk Profiling & Dynamic Pricing

The backend evaluates:

- City risk (weather volatility, AQI patterns)  
- Seasonal risk (monsoon, heatwaves)  
- Rider activity pattern  

Based on this, a **risk-adjusted weekly premium** is generated and presented to the user.

---

### 3. Policy Activation

Once the rider selects a plan and completes payment:

- Policy becomes active instantly  
- Coverage includes defined triggers (rain, heat index, AQI, curfew, etc.)  
- Payout cap and zone coverage are locked  

---

### 4. Continuous Data Ingestion Layer

The system continuously ingests real-time data from:

- Weather APIs (rainfall, heat index / WBGT)  
- AQI APIs  
- Government alert systems (curfews, lockdowns)  
- *(Optional)* Platform-level signals (order volume trends)  

---

### 5. Dual-Trigger Detection Engine (Core Innovation)

For **weather-based events**, the system uses a dual-trigger mechanism:

- **Trigger 1:** Official threshold crossed (e.g., rainfall > 50 mm)  
- **Trigger 2:** Local disruption signal (e.g., drop in order volume or delivery activity)  

Only when both conditions are satisfied is the event considered valid.  
This significantly reduces **basis risk** and ensures payouts reflect real income loss.

For **civic disruptions** (curfew, lockdown), a single verified government alert is sufficient.

---

### 6. Contextual Validation Layer

Before payout initiation, the system verifies:

- Policy is active during the event  
- Rider belongs to the affected zone  
- Event duration overlaps with working hours  
- Trigger severity level is valid  

---

### 7. Intelligent Payout Computation

The payout is calculated using a **duration-aware, severity-driven model**:

```text
Payout = min(
  ReferenceIncome × LossRate × (HoursAffected / TotalWorkingHours) × RiskFactor,
  PolicyCap
)

```

---

## 📅 Weekly Premium Model

> PocketInsure follows a **weekly micro-insurance pricing model** designed specifically for gig delivery workers. Since platforms like Zomato and Swiggy operate on a weekly earning cycle, the premium is aligned with the rider’s cash flow, making the product affordable, flexible, and easy to adopt.

---

### 💡 Why Weekly Pricing?

| Factor | Traditional Insurance | PocketInsure |
|--------|----------------------|-------------|
| Payment cycle | ❌ Monthly (misaligned) | ✅ Weekly (matches income) |
| Affordability | ❌ High upfront cost | ✅ Micro-premium |
| Flexibility | ❌ Locked period | ✅ Cancel weekly |
| Risk alignment | ❌ Static pricing | ✅ Adjusts by season & risk |
| Trust | ❌ Delayed value | ✅ Immediate protection |

> **Design Principle:** Premium must stay within **1–2% of weekly income**, ensuring affordability for gig workers.

---

### 📦 Plan Tiers

Plans are designed based on real income bands and risk exposure observed in delivery partners.

| | 🥉 Basic | 🥈 Standard | 🥇 Pro |
|-|---------|------------|-------|
| **Weekly Premium (Base)** | ₹29 | ₹49 | ₹79 |
| **Weekly Payout Cap** | ₹500 | ₹900 | ₹1,500 |
| **Best For** | Part-time riders | Regular riders | Full-time riders |
| **Income Band** | < ₹3,000/week | ₹3,000–₹5,000/week | ₹5,000+/week |
| **Premium % of Income** | ~1.0% | ~1.0–1.6% | ~1.2–1.6% |
| **Triggers Covered** | All parametric triggers | All triggers | All triggers |

---

### 🧮 Premium Calculation Model

The final weekly premium is **risk-adjusted** based on real-world exposure:

```text
WeeklyPremium = BasePlan × SeasonFactor × CityRiskFactor × ZoneRiskFactor

```

---

## ⚡ Parametric Triggers & Thresholds

PocketInsure uses a parametric model where payouts are triggered automatically when predefined real-world conditions are met. The system is designed to minimize basis risk by combining environmental signals with local disruption confirmation.

---

### 🔁 Dual-Trigger Logic for Weather Events

For weather-based disruptions, PocketInsure uses a dual-trigger mechanism:

- **Trigger 1:** A verified environmental threshold is crossed
- **Trigger 2:** A local disruption signal confirms that delivery activity is actually affected

Only when both conditions are satisfied is the payout event activated.

For civic disruptions such as curfews or official zone closures, a single verified government alert is sufficient.

---

### 🌧️ Rainfall / Flooding

| Level | Threshold | Estimated Impact |
|------|-----------|------------------|
| Light Rain | 10–30 mm / 24h | Minor delays, 10–20% loss |
| Heavy Rain | 50–100 mm / 24h | Major disruption, 30–50% loss |
| Extreme Rain / Flood | >100–150 mm / 24h | Severe disruption, 60–100% loss |

---

### 🌡️ Heat Stress (WBGT / Heat Index)

PocketInsure uses **WBGT / Heat Index** instead of only dry temperature, since humidity and sunlight significantly affect rider safety.

| Level | Threshold | Estimated Impact |
|------|-----------|------------------|
| Moderate Heat | WBGT ≥ 28°C | 15–25% loss |
| Severe Heat | WBGT ≥ 32°C | 30–50% loss |
| Extreme Heat | WBGT ≥ 35°C | 60–80% loss |

---

### 🌫️ Air Quality (AQI)

| Level | Threshold | Estimated Impact |
|------|-----------|------------------|
| Unhealthy | AQI 200–300 | 10–20% loss |
| Hazardous | AQI > 300 | 30–50% loss |
| Severe | AQI > 400 | 70–100% loss |

---

### 🌁 Fog / Low Visibility

| Level | Threshold | Estimated Impact |
|------|-----------|------------------|
| Dense Fog | Visibility < 200m for 3+ hours | 20–40% loss |

---

### 💨 Storm / Hailstorm

| Level | Threshold | Estimated Impact |
|------|-----------|------------------|
| Severe Storm | High wind, hailstorm alert, or unsafe road conditions | 50–75% loss |

---

### 🌊 Flood / Landslide

| Level | Threshold | Estimated Impact |
|------|-----------|------------------|
| Zone Disruption | Official flood or landslide alert for the rider’s area | 80–100% loss |

---

### 🚧 Civic Disruption

| Event | Threshold | Estimated Impact |
|------|-----------|------------------|
| Curfew / Zone Closure | Official government order for the rider’s area | 100% loss |

---

### 📊 Trigger Summary

| Trigger | Entry Condition | Data Source | Dual Trigger |
|---------|----------------|-------------|--------------|
| Rainfall | >10 mm / 24h | Weather API / official weather feed | Yes |
| Heat | WBGT > 28°C | Weather API / heat index feed | Yes |
| AQI | >200 | AQI API / pollution feed | Yes |
| Fog | Visibility <200m | Weather / visibility feed | Yes |
| Storm / Hail | Official alert or unsafe wind levels | Weather alert feed | Yes |
| Flood / Landslide | Official zone alert | Government alert feed | Yes |
| Curfew / Closure | Official government order | Government alert feed | No |

---

## 📱 Platform Choice — Web Application

> PocketInsure is currently designed as a **web-based platform**, optimized for accessibility, speed of development, and ease of adoption for gig workers.

---

### 🌐 Why Web-Based?

PocketInsure focuses on solving a real-world problem quickly and efficiently. A web application allows us to build, test, and deploy the system without the overhead of native mobile development.

| Reason | Explanation |
|--------|------------|
| Faster Development | Web apps enable rapid iteration and deployment |
| Lower Cost | No need for separate Android and iOS builds |
| Instant Access | Riders can use the platform directly via browser — no installation required |
| Cross-Platform | Works across all devices (Android, iOS, desktop) |
| Easier Updates | No app store approvals or version fragmentation |

---

### 📱 Mobile-Friendly Experience

Although PocketInsure is web-based, it is designed with a **mobile-first approach**:

- Responsive UI optimized for smartphones  
- Simple onboarding and dashboard flow  
- UPI-based payment integration  
- Lightweight design for low-bandwidth environments  

This ensures that riders can use the platform seamlessly on their phones, which are their primary devices.

---

### 🔗 Alignment with System Design

The web-based approach aligns well with PocketInsure’s architecture:

- Real-time data ingestion (weather, AQI, alerts) via APIs  
- Backend-driven logic for triggers and payouts  
- AI/ML models running server-side  
- No dependency on device-specific features  

This makes the system **scalable, maintainable, and easy to deploy**.

---

###🚀  Future Scope (Optional)

If required, PocketInsure may expand into a **mobile application** in the future to enhance:

- Real-time notifications  
- Background activity tracking  
- Improved user experience  

However, the current focus remains on building a **robust and fully functional web platform**.

---

### 🎯 Final Decision

PocketInsure adopts a **web-first strategy** to ensure:

- Faster development  
- Wider accessibility  
- Lower entry barrier for users  

> The goal is to validate and scale the core system before considering platform expansion.

---

# 🤖 AI/ML Integration — PocketInsure
 
> PocketInsure is not just a rules engine — it is an **AI-assisted parametric insurance platform**.  
> Each core function — from risk profiling to fraud detection — is enhanced using purpose-selected ML models, chosen based on their proven effectiveness in insurance and anomaly detection systems.
 
---
 
## Overview — Where AI/ML Is Used
 
| Module | AI/ML Role | Model Type |
|--------|-----------|-----------|
| Risk Profiling | Rider + zone risk scoring at onboarding | XGBoost Classifier |
| Dynamic Premium Pricing | Weekly risk-adjusted pricing | Gradient Boosting (GBM) |
| Trigger Validation | Multi-signal fusion and confidence scoring | Rule Engine + Anomaly Detection |
| Fraud Detection | Suspicious claim pattern detection | Isolation Forest + Rule Engine |
| Predictive Risk Forecasting | Next-week disruption probability | LSTM / ARIMA Time-Series Model |
| Income Baseline Estimation | Stable income reference for payouts | Statistical Smoothing + Outlier Removal |
 
---
 
## Module 1 — 🎯 AI Risk Profiling (Onboarding)
 
**Problem:**  
Delivery riders operate under varying levels of risk depending on location, working hours, platform type, and seasonal conditions. Flat pricing fails to capture this variability.
 
**Solution:**  
An **XGBoost classifier** assigns a risk score at onboarding using structured rider and environmental features.
 
### Input Features
 
| Feature | Source | Why It Matters |
|---------|--------|---------------|
| Delivery zone | GPS / user input | Different zones have different disruption risks |
| Platform type | Self-declared | Order sensitivity varies across platforms |
| Daily working hours | Self-declared | Higher hours = higher exposure |
| Month / season | System calendar | Seasonal risk variation (monsoon, heatwave, fog) |
| Historical disruption frequency | External datasets | Captures zone-specific event probability |
 
### Output
- Risk Score (0–100)
- Risk Category: `Low` / `Medium` / `High`
- Derived `ZoneRiskFactor` for pricing
- Recommended plan tier
 
### Why XGBoost?
- Strong performance on tabular insurance data
- Captures non-linear relationships between features
- Handles heterogeneous input types effectively
 
---
 
## Module 2 — 💰 Dynamic Premium Pricing
 
**Problem:**  
Risk is not linear — multiple factors interact (zone + season + exposure), making fixed multipliers insufficient.
 
**Solution:**  
A **Gradient Boosting Machine (GBM)** computes a weekly risk multiplier used in pricing.
 
```
WeeklyPremium = BasePremium × RiskMultiplier
```
 
### GBM Inputs
- Risk score (from Module 1)
- Current season / week of year
- Forecasted environmental conditions (next 7 days)
- Historical claim frequency
- Rider exposure level
 
### Constraints
- Premium ≤ 2% of weekly income
- Minimum premium = base tier (₹29 / ₹49 / ₹79)
- No claim-based repricing
 
### 🔍 Explainability Layer (SHAP)
 
To ensure transparency, PocketInsure uses **SHAP** (SHapley Additive Explanations) to break down premium components:
 
> *"Your premium this week is ₹82 — ₹49 base + ₹20 seasonal risk + ₹13 high-risk zone"*
 
This ensures:
- Regulatory compliance
- User trust
- Auditable AI decisions
 
---
 
## Module 3 — ⚡ Trigger Validation & Signal Fusion
 
**Problem:**  
Single-source triggers (e.g., one weather API) can be inaccurate or misaligned with actual rider disruption, leading to basis risk.
 
**Solution:**  
A **multi-signal fusion engine** combines environmental and behavioural signals.
 
```
TriggerConfidence = f(
  EnvironmentalSignal,
  BehaviouralSignal,
  TemporalConsistency,
  SpatialAlignment
)
 
If TriggerConfidence > threshold → TriggerConfirmed
Else → EventLogged (no payout)
```
 
### Signals Used
- Weather / AQI / official alerts
- Rider activity (inactivity during event window)
- Duration consistency
- Location matching
 
### Outcome
- Reduces false positives
- Ensures real disruption validation before payout
 
---
 
## Module 4 — 🔍 AI Fraud Detection
 
**Problem:**  
Parametric systems are vulnerable to GPS spoofing, duplicate identities, timing-based exploitation, and income manipulation.
 
### Layer 1 — Rule-Based (Pre-Payout)
 
```
IF policy_activated < threshold     → REJECT
IF duplicate identity               → REJECT
IF activity contradicts disruption  → REJECT
IF declared_income > platform cap   → ADJUST
```
 
> **Purpose:** Instant validation before any payout is processed.
 
### Layer 2 — ML-Based (Post-Payout Audit)
 
**Model:** Isolation Forest (unsupervised anomaly detection)
 
**Why Isolation Forest?**
- Detects unknown fraud patterns without labeled data
- Effective on high-dimensional behavioural signals
 
### Signals Monitored
 
| Signal | Detection Logic |
|--------|----------------|
| Claim frequency | Excess claims over short period |
| Geographic clustering | Multiple users in same zone |
| Behavioral patterns | Repeated inactivity alignment |
| Payout patterns | Frequent near-max payouts |
 
### Action Flow
```
Flag → Review Queue
  ├── Confirm Fraud → Account Suspension
  └── False Positive → Model Recalibration
```
 
---
 
## Module 5 — 📈 Predictive Risk Forecasting
 
**Problem:**  
The system must anticipate disruption patterns and claim load to manage capacity and pricing proactively.
 
### Model Options
 
| Model | Use Case |
|-------|---------|
| ARIMA | Short-term forecasting (Phase 1) |
| LSTM | Complex temporal dependencies (Phase 2+) |
 
### Inputs
- Historical environmental data
- Forecast (rainfall, WBGT, AQI)
- Seasonal patterns
- Past trigger events
 
### Outputs
- Weekly disruption probability
- Expected claim volume
- Risk alerts
 
### Use Cases
- Premium adjustment
- Proactive rider alerts
- Backend capacity planning
 
---
 
## Module 6 — 📊 Income Baseline Estimation
 
**Problem:**  
Gig worker income is highly variable and skewed, making simple averages unreliable for payout calculation.
 
**Solution:**
 
```python
# Pseudocode — ReferenceIncome calculation
recent_30_days = get_active_days(rider_id, last=30)
daily_earnings = fetch_earnings(recent_30_days)
 
# Remove outliers (top/bottom 10%)
trimmed = trim_outliers(daily_earnings, percentile=10)
 
# Use median for stability
ReferenceIncome = median(trimmed)
 
# Cap based on platform limits
ReferenceIncome = min(ReferenceIncome, PLATFORM_MAX[platform])
```
 
**Why Median?**
- Robust to extreme income values
- Reflects typical daily earnings
- Prevents payout inflation from outlier days
 
---
 
## 🧩 AI/ML System Architecture
 
```
ONBOARDING
  └── XGBoost Risk Model ──────────────→ Risk Score
 
PRICING
  └── GBM Model ───────────────────────→ Weekly Premium
  └── SHAP ────────────────────────────→ Premium Explanation
 
MONITORING
  └── Signal Fusion Engine ────────────→ Trigger Detection
 
PAYOUT
  └── Rule Engine ─────────────────────→ Payout Formula
 
POST-PAYOUT
  └── Isolation Forest ────────────────→ Fraud Detection
 
FORECASTING
  └── Time-Series Model (ARIMA/LSTM) ──→ Risk Prediction
```
 
---
 
## 🔬 Model Selection Rationale
 
| Model | Task | Why Selected |
|-------|------|-------------|
| XGBoost | Risk classification | High accuracy on tabular insurance data |
| GBM | Pricing optimization | Handles complex non-linear risk interactions |
| SHAP | Explainability | Transparent and auditable AI decisions |
| Isolation Forest | Fraud detection | Detects unknown anomalies without labeled data |
| LSTM / ARIMA | Forecasting | Captures temporal dependencies in event patterns |
| Median + Trimming | Income baseline | Robust to skewed gig worker distributions |
 
---


# 🔍 Fraud Detection Architecture — PocketInsure

> Fraud prevention is a **core system requirement** in PocketInsure.  
> Since payouts are automated and instant, the platform must ensure that only **genuine disruption events** result in payouts.  
> A weak fraud system would directly impact pricing sustainability and user trust.

---

## 🎯 Why Parametric Systems Are Vulnerable

Unlike traditional insurance, PocketInsure:
- Does not require manual claim filing
- Does not require document verification
- Executes payouts automatically

While this improves user experience, it also creates new attack surfaces.

---

## ⚠️ Key Fraud Vectors

| Vector | Description |
|--------|------------|
| GPS Spoofing | Rider fakes inactivity during a disruption window |
| Retroactive Sign-Up | User activates policy just before a known event |
| Cluster Fraud | Multiple users claim the same event from the same location |
| Income Inflation | User inflates declared income to increase payout amount |
| Device / Identity Sharing | Multiple users operating through the same account |
| Duplicate Claims | Same event claimed more than once |

---

## 🏗️ Three-Layer Fraud Defence Architecture

PocketInsure uses a **multi-layered defence system**:

```
Layer 1 → Prevention (Onboarding)
Layer 2 → Real-Time Detection (Trigger + Payout)
Layer 3 → Post-Payout ML Audit
```

Each layer complements the others to ensure comprehensive protection.

---

## 🛡️ Layer 1 — Prevention at Onboarding

**Goal:** Stop fraudulent users before they enter the system.

### Key Controls

**Identity Binding**
- Phone number with OTP verification
- UPI ID validation
- One active policy permitted per identity

**Income Validation**
- Declared income capped against platform benchmarks
- Prevents inflated payout calculations from the start

**Zone Locking**
- Rider location captured at onboarding
- Limited zone changes permitted post-signup

**Policy Timing Lock**
- Policy must be active before a trigger event occurs
- Prevents last-minute activation to exploit known disruptions

---

## 🔍 Layer 2 — Real-Time Detection

**Goal:** Validate every payout before execution.

### Sequential Validation Checks

```
CHECK 1: Policy active?
CHECK 2: Zone matches trigger?
CHECK 3: Activity confirms disruption?
CHECK 4: GPS integrity valid?
CHECK 5: Duplicate claim?
CHECK 6: Income within declared limits?

→ All checks must pass for payout to proceed.
```

### 📍 GPS Integrity (Anti-Spoofing)

To detect fake inactivity, the system evaluates the following signals:

| Signal | Normal | Suspicious |
|--------|--------|-----------|
| Movement pattern | Natural drift | Static or physically unrealistic |
| Speed | Road-consistent | Teleportation between points |
| Signal variation | Slight fluctuation | Perfectly stable (no variance) |
| Device flags | No mock location | Mock location app detected |

Suspicious cases are flagged for further review rather than auto-rejected.

---

## 🤖 Layer 3 — Post-Payout ML Audit

**Goal:** Detect complex fraud patterns not visible during real-time checks.

### Model 1 — Isolation Forest (Unsupervised)

Detects anomalies across the full claim population without requiring labeled fraud data.

**Monitored Features:**

| Feature | Anomaly Condition |
|---------|------------------|
| Claim frequency | Excess claims within a short period |
| Geographic clustering | Many users claiming the same event from the same zone |
| Behaviour pattern | Repeated inactivity at suspiciously aligned times |
| Payout ratio | Near-maximum payouts occurring repeatedly |
| Onboarding timing | Claim filed shortly after account creation |

### Model 2 — XGBoost (Supervised)

Learns from confirmed historical fraud cases to score new claims.

**Trained On:**
- GPS spoofing patterns
- Duplicate claim behaviour
- Suspicious onboarding sequences
- Income manipulation signatures

**Output:**
- Fraud probability score per claim
- High-risk claims routed to review queue

### 🔄 ML Audit Process

```
All Claims
  └── ML Models (Isolation Forest + XGBoost)
        └── Risk Scoring
              ├── Clean Claims ────────→ Auto-Approved
              └── Suspicious Claims ───→ 24-Hour Review
                    ├── False Positive ─→ Cleared, Model Recalibrated
                    └── Fraud Confirmed → Account Blocked
```

---

## 📊 Fraud Risk Matrix

| Fraud Type | Likelihood | Impact | Primary Defence Layer |
|------------|-----------|--------|----------------------|
| GPS Spoofing | High | High | Layer 2 |
| Retroactive Sign-Up | High | Medium | Layer 1 |
| Income Inflation | Medium | Medium | Layer 1 |
| Cluster Fraud | Medium | High | Layer 3 |
| Duplicate Claims | Low | Medium | Layer 2 |

---

## ⚖️ Fraud vs. Fairness Balance

PocketInsure is designed to minimise false positives while preventing fraud.

| Principle | Implementation |
|-----------|---------------|
| Auto-approval by default | Claims processed instantly unless a flag is raised |
| Transparent rejection | Clear reason provided to the user on every rejection |
| Fast review | Flagged cases resolved within 24 hours |
| No silent blocking | Every action is communicated to the user |
| No penalty for genuine claims | Premium unaffected by false positive flags |

---

## 🎯 Design Philosophy

PocketInsure uses a **hybrid fraud detection approach**:

- **Rules** → immediate, deterministic checks at payout time
- **ML** → adaptive pattern detection across historical claim data

This ensures:
- Strong fraud protection without over-blocking legitimate users
- Fair treatment of genuine claims
- A sustainable pricing model supported by low fraud losses

> A robust fraud detection system is essential to maintaining trust, ensuring fairness, and enabling automated parametric payouts at scale.


___


# 🛠️ Tech Stack — PocketInsure

> PocketInsure is built on a **modern, modular full-stack architecture** that supports real-time data processing, AI-driven decision making, and a seamless rider experience.  
> The architecture follows a clear **frontend → backend → AI service separation**, ensuring each layer is independently scalable and maintainable.

---

## Overview

| Layer | Technology | Role |
|-------|-----------|------|
| Frontend | Next.js (React) + Tailwind CSS | Rider-facing UI and server-rendered pages |
| Backend | Spring Boot (Java) | Core business logic, APIs, auth, payout orchestration |
| Database | MySQL + PostgreSQL | Transactional data and analytical records |
| AI / ML | Python | Risk scoring, fraud detection, forecasting, pricing |

---

## 🖥️ Frontend — Next.js

**Framework:** Next.js (React) · **Styling:** Tailwind CSS · **State:** React Hooks / Context API

### Responsibilities
- Rider onboarding and risk profiling flow
- Policy selection and premium display
- Real-time payout status and trigger notifications
- Coverage history and earnings visualisation

### Why Next.js?
- Server-side rendering (SSR) for fast load times
- Built-in routing — no separate routing library needed
- Optimised for performance and SEO on public-facing pages
- Scales cleanly from web to mobile in future phases

---

## ⚙️ Backend — Spring Boot (Java)

**Framework:** Spring Boot · **Architecture:** RESTful API · **Security:** Spring Security + JWT

Spring Boot is the **core of the platform** — all business logic, policy management, payout orchestration, and external API integration runs here.

### Responsibilities
- Rider authentication and session management (JWT)
- Policy lifecycle: activation, renewal, cancellation
- Premium calculation and plan management
- Trigger validation pipeline and payout orchestration
- Rule-based fraud detection (pre-payout layer)
- Integration with weather, AQI, and government alert APIs
- Internal communication with the Python ML microservice

### Key API Modules

| Module | Endpoint Prefix | Responsibility |
|--------|----------------|---------------|
| Auth | `/api/auth` | Registration, OTP verification, JWT issuance |
| Onboarding | `/api/onboarding` | Rider profile creation, ML risk score request |
| Policy | `/api/policy` | Plan selection, activation, status management |
| Trigger | `/api/trigger` | Environmental signal ingestion, confidence scoring |
| Payout | `/api/payout` | Fraud pre-checks, payout calculation, disbursement |
| Income | `/api/income` | Daily earnings ingestion, reference income fetch |
| Fraud | `/api/fraud` | Post-payout ML audit dispatch and review queue |

### Why Spring Boot?
- High throughput for concurrent policy and payout operations
- Robust security with fine-grained access control
- Strong transactional integrity — critical for financial records
- Mature ecosystem with excellent database and REST API support

---

## 🗄️ Database — MySQL + PostgreSQL

PocketInsure uses **both MySQL and PostgreSQL**, each suited to a different data concern.

### MySQL — Transactional Data

Used for all operational, high-write, day-to-day records.

| Table | Contents |
|-------|---------|
| `riders` | Profile, onboarding data, risk score, plan tier |
| `policies` | Active policies, activation timestamps, zone, plan |
| `income_records` | Daily earnings logs, reference income snapshots |
| `transactions` | Premium payments and payout disbursements |

**Why MySQL?**
- Fast read/write for high-frequency transactional operations
- Reliable for structured operational data with clear schemas
- Widely supported across the Java/Spring Boot ecosystem

### PostgreSQL — Analytical + Complex Data

Used for event-driven, audit, and ML-adjacent records that benefit from richer querying.

| Table | Contents |
|-------|---------|
| `claims` | Trigger events, payout amounts, status, fraud flags |
| `fraud_audit` | ML audit results, flagged claims, review outcomes |
| `disruption_events` | Environmental triggers, confidence scores, timestamps |

**Why PostgreSQL?**
- Advanced querying for fraud pattern analysis and audit trails
- Native JSON support for storing ML model outputs and SHAP values
- Better suited for complex analytical queries across event data

---

## 🤖 AI / ML — Python

**Serving:** FastAPI microservice · **Deployment:** Dockerised, private internal network

All model inference runs in a **dedicated Python microservice**, fully decoupled from Spring Boot. Spring Boot calls this service over internal HTTP — the ML layer is never exposed to the public internet.

### Endpoints

| Endpoint | Model | Output |
|----------|-------|--------|
| `POST /risk-score` | XGBoost Classifier | Risk score (0–100) + risk category |
| `POST /premium` | Gradient Boosting (GBM) | Weekly risk multiplier + SHAP breakdown |
| `POST /trigger-confidence` | Signal Fusion Engine | Confidence score + trigger decision |
| `POST /income-baseline` | Statistical smoothing + median | Reference income value |
| `POST /fraud-audit` | Isolation Forest + XGBoost | Fraud probability score + flag decision |
| `POST /forecast` | ARIMA / LSTM | Weekly disruption probability + claim volume |

### Libraries

| Library | Purpose |
|---------|---------|
| `scikit-learn` | Isolation Forest, preprocessing pipelines |
| `xgboost` | Risk classification and fraud scoring |
| `shap` | Premium explainability (SHAP values) |
| `statsmodels` | ARIMA time-series forecasting |
| `torch` | LSTM model (Phase 2 forecasting) |
| `pandas` / `numpy` | Data processing and feature engineering |
| `fastapi` + `uvicorn` | Model serving and API layer |
| `pydantic` | Request/response schema validation |

### Why a Separate Python Microservice?
- Python has the strongest ML ecosystem — no equivalent in Java
- Models can be retrained and redeployed without touching Spring Boot
- Independent scaling under high inference load
- Clean separation between business logic and intelligence

---

## 🏗️ System Architecture

```
┌──────────────────────────────────────┐
│           Rider (Browser)            │
└───────────────────┬──────────────────┘
                    │
┌───────────────────▼──────────────────┐
│         Next.js (Frontend)           │
│   App Router · Tailwind CSS · SSR    │
└───────────────────┬──────────────────┘
                    │ REST / JSON
┌───────────────────▼──────────────────┐
│       Spring Boot (Backend)          │
│  Auth · Policy · Payout · Triggers   │
│  Fraud Rules · External API Calls    │
└──────────┬──────────────┬────────────┘
           │ Internal HTTP │ SQL
┌──────────▼──────┐  ┌────▼────────────┐
│  Python (ML)    │  │ MySQL            │
│  XGBoost · GBM  │  │ PostgreSQL       │
│  Isolation      │  │                  │
│  Forest · LSTM  │  │                  │
└─────────────────┘  └──────────────────┘
                    │
┌───────────────────▼──────────────────┐
│           External APIs              │
│   Weather · AQI · Government Alerts  │
│   Razorpay / Stripe (Payments)       │
└──────────────────────────────────────┘
```

---

## 🎯 Design Philosophy

> **Each layer does one thing well — and hands off cleanly to the next.**

- **Next.js** owns the rider experience — fast, responsive, mobile-ready
- **Spring Boot** owns all business logic, transactions, and orchestration
- **MySQL + PostgreSQL** together cover both transactional speed and analytical depth
- **Python** owns all intelligence — models evolve independently of the product

---

# 🗓️ Development Plan — PocketInsure

> PocketInsure is being built by a **team of 4–6 people** over a **3–4 month runway** to ship a fully functional v1.  
> The plan is divided into 4 phases — each with clear goals, deliverables, and ownership areas — moving from foundation to a live, testable product.

---

## Timeline Overview

| Phase | Duration | Focus |
|-------|---------|-------|
| Phase 1 — Foundation | Weeks 1–3 | Project setup, DB schema, auth, base UI |
| Phase 2 — Core Product | Weeks 4–8 | Policy engine, trigger system, payouts |
| Phase 3 — AI/ML Integration | Weeks 9–12 | ML microservice, fraud detection, pricing |
| Phase 4 — Testing & Launch | Weeks 13–16 | QA, hardening, beta testing, v1 deploy |

---

## 👥 Team Structure

With a team of 4–6, ownership should be split clearly across layers to avoid bottlenecks.

| Role | Responsibility |
|------|---------------|
| Frontend (1–2) | Next.js UI, Tailwind, onboarding flow, dashboard |
| Backend (1–2) | Spring Boot APIs, policy logic, payout engine, auth |
| AI/ML (1) | Python microservice, model training, FastAPI endpoints |
| Full-stack / DevOps (1) | DB setup, deployment, CI/CD, integration glue |

> In a 4-person team, backend and full-stack roles merge. In a 6-person team, dedicated frontend and ML engineers are ideal.

---

## Phase 1 — 🏗️ Foundation
**Duration:** Weeks 1–3  
**Goal:** Every team member has a working local environment and the core skeleton is in place.

### Backend (Spring Boot)
- [ ] Project initialisation (Spring Initializr, folder structure)
- [ ] MySQL + PostgreSQL connection setup
- [ ] Rider authentication — registration, OTP, JWT issuance
- [ ] Base entity models: `Rider`, `Policy`, `Plan`
- [ ] Environment config (dev / staging / prod profiles)

### Frontend (Next.js)
- [ ] Next.js project setup (App Router, Tailwind CSS)
- [ ] Landing page and login / OTP verification flow
- [ ] Routing structure — onboarding, dashboard, policy pages
- [ ] Axios client configured to call Spring Boot APIs

### Database
- [ ] MySQL schema — `riders`, `policies`, `income_records`, `transactions`
- [ ] PostgreSQL schema — `claims`, `fraud_audit`, `disruption_events`
- [ ] Seed data for local development and testing

### AI/ML
- [ ] Python project setup (FastAPI, virtual environment, folder structure)
- [ ] Stub endpoints returning mock responses for all 6 ML routes
- [ ] Docker container for local ML service

### Deliverable
> A working login → onboarding → dashboard skeleton with real auth, connected databases, and a mock ML service running locally.

---

## Phase 2 — ⚙️ Core Product
**Duration:** Weeks 4–8  
**Goal:** The full policy and payout lifecycle works end-to-end without ML (rule-based only).

### Backend
- [ ] Onboarding API — rider profile creation, zone and income capture
- [ ] Policy API — plan selection, activation, status management
- [ ] Income API — daily earnings ingestion, reference income calculation (median logic)
- [ ] Trigger API — environmental signal ingestion, rule-based validation
- [ ] Payout API — payout formula, pre-payout fraud rule checks, disbursement trigger
- [ ] Payment integration — Razorpay webhook for premium collection and payout

### Frontend
- [ ] Onboarding flow — multi-step form (zone, platform, hours, income)
- [ ] Plan selection page — display ₹29 / ₹49 / ₹79 tiers with features
- [ ] Rider dashboard — policy status, coverage active/inactive indicator
- [ ] Payout history page — list of past payouts with amounts and trigger reasons
- [ ] Notification system — trigger alert and payout confirmation UI

### Database
- [ ] `income_records` ingestion pipeline
- [ ] `disruption_events` logging from trigger API
- [ ] `transactions` write on every premium and payout event

### Trigger System
- [ ] Weather API integration (rainfall, temperature)
- [ ] AQI API integration
- [ ] Government alert feed integration
- [ ] Multi-signal confidence scoring (rule-based, pre-ML)

### Deliverable
> A rider can sign up, pick a plan, pay a premium, and receive a rule-validated payout when a trigger fires — fully functional without AI.

---

## Phase 3 — 🤖 AI / ML Integration
**Duration:** Weeks 9–12  
**Goal:** Replace rule-based stubs with live ML inference across all modules.

### ML Microservice (Python)
- [ ] XGBoost risk classifier — train on synthetic onboarding data, expose `/risk-score`
- [ ] GBM premium model — weekly risk multiplier, expose `/premium`
- [ ] SHAP integration — per-rider premium breakdown, expose alongside `/premium`
- [ ] Signal fusion engine — multi-source trigger confidence, expose `/trigger-confidence`
- [ ] Income baseline model — outlier trimming + median, expose `/income-baseline`
- [ ] Isolation Forest fraud model — anomaly detection on claims, expose `/fraud-audit`
- [ ] ARIMA forecasting model — weekly disruption probability, expose `/forecast`

### Backend Integration
- [ ] Replace rule-based risk scoring with `/risk-score` ML call at onboarding
- [ ] Replace fixed premium with GBM-driven `/premium` call
- [ ] Replace rule-based trigger validation with `/trigger-confidence` fusion engine
- [ ] Wire post-payout fraud audit to `/fraud-audit` endpoint
- [ ] Fraud review queue — flagged claims routed to admin review

### Frontend
- [ ] SHAP premium breakdown display — "₹49 base + ₹20 seasonal + ₹13 zone"
- [ ] Risk category badge on rider dashboard (Low / Medium / High)
- [ ] Fraud flag notification if claim is under review

### Deliverable
> All AI modules are live. Risk scoring, dynamic pricing, ML-driven trigger validation, and fraud detection are fully integrated and running on real data.

---

## Phase 4 — 🧪 Testing & Launch
**Duration:** Weeks 13–16  
**Goal:** Harden the system, fix edge cases, run beta with real riders, and ship v1.

### Testing
- [ ] Unit tests — Spring Boot service layer (JUnit + Mockito)
- [ ] API integration tests — all endpoints tested with real DB
- [ ] ML model validation — accuracy benchmarks on holdout data
- [ ] Frontend E2E tests — onboarding → plan → payout flow (Playwright / Cypress)
- [ ] Load testing — simulate concurrent payout events (k6 / JMeter)
- [ ] Fraud simulation — test GPS spoofing and duplicate claim detection

### Security
- [ ] JWT expiry and refresh token handling
- [ ] Rate limiting on payout and trigger endpoints
- [ ] Input validation across all Spring Boot APIs (Bean Validation)
- [ ] SQL injection and XSS hardening
- [ ] Penetration test on auth and payout flows

### Deployment
- [ ] Vercel deployment — Next.js frontend with environment variables
- [ ] AWS / Render deployment — Spring Boot backend (Dockerised)
- [ ] Docker deployment — Python ML microservice (private network)
- [ ] AWS RDS / Supabase — PostgreSQL managed instance
- [ ] CI/CD pipeline — GitHub Actions for all three layers
- [ ] Staging environment — full mirror of production for final testing

### Beta Testing
- [ ] Onboard 20–50 pilot riders from a single delivery zone
- [ ] Monitor first real trigger event and payout cycle end-to-end
- [ ] Collect feedback on onboarding UX and premium display
- [ ] Review fraud audit results and tune Isolation Forest thresholds
- [ ] Fix critical bugs from beta feedback

### Deliverable
> PocketInsure v1 is live — real riders, real premiums, real payouts, real ML.

---


## ⚠️ Key Risks & Mitigations

| Risk | Likelihood | Mitigation |
|------|-----------|-----------|
| ML model accuracy insufficient on limited data | Medium | Use synthetic data + conservative fallback rules |
| External API downtime (weather / AQI) | Medium | Cache last-known values, graceful degradation |
| Payment integration delays (Razorpay KYC) | High | Start Razorpay onboarding in Week 1 in parallel |
| Scope creep delaying v1 | High | Freeze feature scope after Phase 2; extras go to v2 |
| Team bandwidth gaps | Medium | Cross-train backend/full-stack on each other's modules |

---

## 🎯 Definition of Done — v1

A successful v1 ships when:

- Rider can sign up, complete onboarding, and receive a risk score
- Rider can select a plan and pay a weekly premium
- A trigger event fires, is validated, and a payout is disbursed automatically
- Dynamic pricing with SHAP explanation is visible to the rider
- Fraud detection (Layer 1 rules + Layer 3 ML) is running on all claims
- The system handles at least 500 concurrent riders without degradation
- All critical paths have test coverage and the staging environment is stable

---

# 👥 Team — PocketInsure

> PocketInsure is built by a team of 4 members, working together to design and develop an AI-assisted parametric insurance platform for gig economy workers.

---

## Team Members

| Name | Role | Domain |
|------|------|--------|
| Aditya Verma | Team Leader | Backend + Database |
| Aditi Bisht | Member | Frontend |
| Raghav Khandelwal | Member | Frontend |
| Shuruti Priyama | Member | AI / ML |

---

## 👤 Aditya Verma — Team Leader · Backend & Database

Leads the overall project vision, architecture decisions, and cross-team coordination. Owns the core backend and database layer end-to-end.

**Focus Areas:**
- Project architecture and technical direction
- Spring Boot — policy engine, payout orchestration, auth, trigger validation
- Database design and management (MySQL + PostgreSQL)
- External API integrations (weather, AQI, government alerts)
- Payment integration (Razorpay)
- Sprint planning and milestone tracking

---

## 👤 Aditi Bisht — Member · Frontend

**Focus Areas:**
- Next.js UI — onboarding flow, plan selection, rider dashboard
- Tailwind CSS styling and responsive design
- API integration with Spring Boot backend
- Payout history and coverage visualisation pages

---

## 👤 Raghav Khandelwal — Member · Frontend

**Focus Areas:**
- Next.js UI — trigger notifications, real-time payout status
- Tailwind CSS component development and UI consistency
- SHAP premium breakdown display
- Cross-browser testing and frontend performance optimisation

---

## 👤 Shuruti Priyama — Member · AI / ML

**Focus Areas:**
- Python ML microservice (FastAPI) development and deployment
- Model training and evaluation — XGBoost, GBM, Isolation Forest, ARIMA
- SHAP explainability integration for premium breakdown
- Data processing pipelines and income baseline estimation
- Docker containerisation of the ML service

---

## 🎯 Team Philosophy

> Build lean. Ship real. Iterate fast.

PocketInsure is designed from the ground up as a research-backed, production-ready platform. Every technical decision — from Spring Boot for the backend to a dedicated Python ML microservice — is made with long-term scalability and maintainability in mind.

The team operates across three clear ownership areas — frontend, backend + database, and AI/ML — with shared responsibility for testing, deployment, and product quality.

---

# 🔗 Project Links — PocketInsure

| Resource | Link |
|----------|------|
| 📦 GitHub Repository | [View Source Code](https://github.com/adityaverma0147/PocketInsure) |
| 🎬 Introduction Video | [Watch on YouTube](https://youtu.be/_87iG8HVeP4) |

> The introduction video features all four team members presenting the project concept, problem statement, and development roadmap.


