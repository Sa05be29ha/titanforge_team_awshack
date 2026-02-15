# Requirements: Health Risk Prediction System

## Problem Statement

Across the world, modern lifestyles have led to increasing dependence on non-organic, ultra-processed, and packaged foods that are high in refined sugars, unhealthy fats, preservatives, and artificial additives. While these foods are convenient and affordable, continuous consumption significantly increases the risk of lifestyle diseases such as obesity, diabetes, cardiovascular disorders, and metabolic syndromes.

Existing nutrition and health applications primarily focus on calorie tracking or short-term fitness goals and fail to analyze long-term health risks associated with repeated processed food consumption. There is no intelligent system that evaluates cumulative dietary patterns and predicts future health risks to enable early, preventive intervention. This gap results in delayed diagnosis, rising healthcare costs, and declining quality of life worldwide.

## Target Users

### Primary Users
- Urban & semi-urban adults (18–45 years)
- Working professionals consuming packaged/fast food
- People with family history of diabetes, obesity, heart disease
- Fitness beginners who don't understand long-term health risks

### Secondary Users
- Nutritionists & dieticians
- Preventive healthcare providers
- Corporate wellness programs
- Health insurance companies (future scope)

## User Time Commitment

The app must be lightweight and quick to use.

**Daily Usage:**
- 2–5 minutes to log food
- 1 minute to check daily risk status

**Weekly:**
- 5 minutes to review health trends
- 2–3 minutes to read preventive suggestions

**Goal:** Low effort, high insight.

## User Stories and Acceptance Criteria

### 1. User Registration and Profile Management

#### 1.1 User Registration
**As a** new user  
**I want to** create an account with my basic health profile  
**So that** the system can personalize risk predictions for me

**Acceptance Criteria:**
- User can register with email and password
- User must provide: age, gender, height, weight
- User can optionally provide: family medical history, lifestyle type (sedentary/active)
- Registration completes in < 5 seconds
- User receives confirmation upon successful registration
- Password must meet security requirements (min 8 characters, mix of letters/numbers)

#### 1.2 User Authentication
**As a** registered user  
**I want to** securely log in to my account  
**So that** I can access my personalized health data

**Acceptance Criteria:**
- User can log in with email and password
- Authentication uses JWT or AWS Cognito
- Session persists across browser sessions
- Login completes in < 3 seconds
- User receives clear error messages for invalid credentials

#### 1.3 Profile Updates
**As a** user  
**I want to** update my profile information  
**So that** risk predictions remain accurate as my situation changes

**Acceptance Criteria:**
- User can update weight, lifestyle, family history
- Changes are saved immediately
- User receives confirmation of updates
- Historical data is preserved for trend analysis

### 2. Food Intake Logging

#### 2.1 Manual Food Entry
**As a** user  
**I want to** manually log my food intake  
**So that** the system can track my dietary patterns

**Acceptance Criteria:**
- User can search and select foods from a database
- User can specify portion sizes
- User can log multiple food items per meal
- Food log submission completes in < 3 seconds
- User can edit or delete logged entries within 24 hours

#### 2.2 Barcode Scanning
**As a** user  
**I want to** scan product barcodes  
**So that** I can quickly log packaged foods

**Acceptance Criteria:**
- User can access camera to scan barcodes
- System recognizes common product barcodes
- Nutritional information auto-populates from barcode
- User can confirm or adjust portion size
- Scan-to-log process completes in < 5 seconds

#### 2.3 Photo Upload (Optional)
**As a** user  
**I want to** upload photos of my meals  
**So that** I can log food without manual entry

**Acceptance Criteria:**
- User can capture or upload meal photos
- System provides food recognition suggestions
- User can confirm or correct identified foods
- Photo is stored with the food log entry

#### 2.4 Additional Daily Inputs
**As a** user  
**I want to** log water intake, sleep, and physical activity  
**So that** the system has complete health data

**Acceptance Criteria:**
- User can log water intake (glasses or ml)
- User can log sleep duration (optional)
- User can manually log physical activity or sync from wearables
- All inputs are timestamped
- User can view daily summary of all inputs

### 3. Health Risk Assessment

#### 3.1 Cumulative Dietary Score
**As a** user  
**I want to** view my cumulative dietary score  
**So that** I understand my overall dietary health

**Acceptance Criteria:**
- System calculates dietary score based on food quality over time
- Score is displayed on a 0–100 scale
- Score updates in real-time as new food is logged
- User can see score breakdown by food categories
- Score calculation considers processed food frequency and quantity

#### 3.2 Disease Risk Prediction
**As a** user  
**I want to** see predictions of my disease risk  
**So that** I can take preventive action

**Acceptance Criteria:**
- System predicts risk for: obesity, diabetes, cardiovascular disease, metabolic syndrome
- Risk predictions are based on at least 30 days of data
- Each risk is displayed with a score (0–100) and risk level (low/medium/high)
- Risk prediction response time < 5 seconds
- Predictions update as new data is logged

#### 3.3 Risk Trend Visualization
**As a** user  
**I want to** view historical trends of my health risks  
**So that** I can see if my habits are improving or worsening

**Acceptance Criteria:**
- User can view risk trends over 30, 60, 90 days, or custom periods
- Trends are displayed as line charts or graphs
- User can toggle between different risk types
- Dashboard loads in < 4 seconds
- Trends show correlation with dietary patterns

### 4. Preventive Recommendations

#### 4.1 Personalized Suggestions
**As a** user  
**I want to** receive personalized health recommendations  
**So that** I can improve my dietary habits

**Acceptance Criteria:**
- System provides at least 3 personalized recommendations
- Recommendations are specific to user's risk profile
- Suggestions include actionable dietary changes
- Recommendations update weekly based on new data
- User can mark recommendations as completed or dismissed

#### 4.2 Risk Threshold Alerts
**As a** user  
**I want to** receive alerts when my risk crosses a threshold  
**So that** I can take immediate corrective action

**Acceptance Criteria:**
- System sends alerts when risk score exceeds predefined thresholds
- Alerts are delivered via in-app notifications
- User can configure alert preferences
- Alerts include specific risk type and recommended actions
- User can snooze or acknowledge alerts

### 5. Offline Capability

#### 5.1 Offline Food Logging
**As a** user in a low-connectivity area  
**I want to** log food even without internet  
**So that** I can maintain consistent tracking

**Acceptance Criteria:**
- User can log food entries offline using PWA service workers
- Data is stored locally in IndexedDB or Local Storage
- User sees clear indication of offline mode
- Offline entries sync automatically when connection is restored
- No data loss occurs during offline-to-online transition

#### 5.2 Offline Data Viewing
**As a** user  
**I want to** view my recent data offline  
**So that** I can review my progress anywhere

**Acceptance Criteria:**
- User can view last 7 days of food logs offline
- User can view most recent risk scores offline
- Cached data is clearly marked with last sync time
- User receives notification when sync is needed

### 6. Advanced Health Inputs (Optional)

#### 6.1 Clinical Data Entry
**As a** user with medical test results  
**I want to** log blood sugar, cholesterol, and blood pressure  
**So that** risk predictions are more accurate

**Acceptance Criteria:**
- User can manually enter blood sugar levels
- User can enter cholesterol reports (LDL, HDL, total)
- User can log blood pressure readings
- All clinical data is timestamped
- System validates input ranges and warns of abnormal values

### 7. Secondary User Features (Future Scope)

#### 7.1 Nutritionist Dashboard
**As a** nutritionist  
**I want to** view my clients' dietary patterns and risks  
**So that** I can provide better guidance

**Acceptance Criteria:**
- Nutritionist can view client list
- Nutritionist can access client health data with permission
- Dashboard shows aggregated risk trends
- Nutritionist can add notes to client profiles

## Technical Constraints

### Platform Requirements
- Mobile-responsive web application (must work smoothly on phone browsers)
- Progressive Web App (PWA) preferred
- Optional future native app

### Security & Privacy
- Secure authentication (JWT / AWS Cognito)
- Data encryption at rest & in transit
- Role-based access control
- Comply with basic healthcare data privacy standards

### Performance Requirements
- Food log submission time < 3 seconds
- Risk prediction response < 5 seconds
- Dashboard load time < 4 seconds
- Scalable backend for 10,000+ concurrent users

### Non-Functional Requirements
- Scalable on AWS
- Highly available (99% uptime goal)
- Secure data storage
- Modular AI model (easy retraining)
- Low-latency response

## Measurable System Goals

1. Predict risk based on at least 30 days of data
2. Generate risk score between 0–100
3. Provide at least 3 personalized recommendations
4. Update digital health model in real-time
5. Support 10,000+ concurrent users
6. Maintain 99% uptime
7. Complete food logging in < 3 seconds
8. Generate risk predictions in < 5 seconds

## Out of Scope (Phase 1)

- Native mobile apps (iOS/Android)
- Integration with electronic health records (EHR)
- Telemedicine consultations
- Meal planning and recipe suggestions
- Social features and community forums
- Gamification and rewards system
- Multi-language support
- Payment processing for premium features
