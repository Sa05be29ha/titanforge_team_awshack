# Design: Health Risk Prediction System

## Overview

This document outlines the technical design for a Progressive Web Application (PWA) that evaluates cumulative dietary patterns and predicts future health risks to enable early, preventive intervention. The system will track food intake, analyze long-term consumption patterns, and provide personalized health risk assessments for lifestyle diseases.

## Technology Stack

### Frontend
- **Framework**: React 18+ with TypeScript
- **State Management**: Redux Toolkit or Zustand
- **UI Library**: Material-UI (MUI) or Tailwind CSS
- **PWA**: Workbox for service workers
- **Offline Storage**: IndexedDB (via Dexie.js)
- **Charts**: Recharts or Chart.js
- **Camera/Barcode**: react-webcam + quagga.js for barcode scanning
- **Build Tool**: Vite

### Backend
- **Runtime**: Node.js 18+ with TypeScript
- **Framework**: Express.js or NestJS
- **API**: RESTful API with OpenAPI/Swagger documentation
- **Authentication**: AWS Cognito or JWT with bcrypt
- **Validation**: Zod or Joi

### Database
- **Primary Database**: PostgreSQL 14+ (user data, food logs, profiles)
- **Time-Series Data**: TimescaleDB extension for PostgreSQL (dietary trends)
- **Cache**: Redis (session management, frequently accessed data)
- **File Storage**: AWS S3 (meal photos)

### Machine Learning
- **ML Framework**: Python with scikit-learn, TensorFlow, or PyTorch
- **ML API**: FastAPI microservice
- **Model Storage**: AWS S3 or model registry
- **Features**: Pandas for data processing, NumPy for numerical operations

### Infrastructure (AWS)
- **Compute**: AWS ECS/Fargate or EC2
- **Database**: AWS RDS (PostgreSQL)
- **Cache**: AWS ElastiCache (Redis)
- **Storage**: AWS S3
- **CDN**: AWS CloudFront
- **Authentication**: AWS Cognito
- **Monitoring**: AWS CloudWatch
- **Load Balancer**: AWS ALB

### DevOps
- **CI/CD**: GitHub Actions or AWS CodePipeline
- **Containerization**: Docker
- **IaC**: Terraform or AWS CDK
- **Monitoring**: CloudWatch, Sentry for error tracking

## System Architecture

### High-Level Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                         Client Layer                         │
│  ┌──────────────────────────────────────────────────────┐   │
│  │   React PWA (TypeScript)                             │   │
│  │   - Service Worker (Workbox)                         │   │
│  │   - IndexedDB (Offline Storage)                      │   │
│  │   - Redux/Zustand (State Management)                 │   │
│  └──────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────┘
                            │
                            │ HTTPS/REST API
                            ▼
┌─────────────────────────────────────────────────────────────┐
│                      API Gateway / ALB                       │
└─────────────────────────────────────────────────────────────┘
                            │
                ┌───────────┴───────────┐
                ▼                       ▼
┌───────────────────────────┐  ┌──────────────────────────┐
│   Backend API Service     │  │   ML Prediction Service  │
│   (Node.js/Express)       │  │   (Python/FastAPI)       │
│   - Authentication        │  │   - Risk Prediction      │
│   - Food Logging          │  │   - Pattern Analysis     │
│   - User Management       │  │   - Model Inference      │
│   - Data Aggregation      │  │                          │
└───────────────────────────┘  └──────────────────────────┘
        │           │                      │
        │           │                      │
        ▼           ▼                      ▼
┌─────────────┐ ┌──────────┐      ┌─────────────┐
│ PostgreSQL  │ │  Redis   │      │   AWS S3    │
│ (RDS)       │ │ (Cache)  │      │  (Models)   │
│ - Users     │ │          │      │             │
│ - Food Logs │ │          │      │             │
│ - Profiles  │ │          │      │             │
└─────────────┘ └──────────┘      └─────────────┘
```

## Data Models

### User Profile
```typescript
interface UserProfile {
  id: string;
  email: string;
  passwordHash: string;
  createdAt: Date;
  updatedAt: Date;
  
  // Basic profile
  age: number;
  gender: 'male' | 'female' | 'other';
  height: number; // cm
  weight: number; // kg
  lifestyle: 'sedentary' | 'lightly_active' | 'moderately_active' | 'very_active';
  
  // Medical history
  familyHistory: {
    diabetes: boolean;
    obesity: boolean;
    heartDisease: boolean;
    hypertension: boolean;
  };
  
  // Preferences
  alertThresholds: {
    obesity: number;
    diabetes: number;
    cardiovascular: number;
    metabolic: number;
  };
}
```

### Food Log Entry
```typescript
interface FoodLogEntry {
  id: string;
  userId: string;
  timestamp: Date;
  mealType: 'breakfast' | 'lunch' | 'dinner' | 'snack';
  
  foods: Array<{
    foodId: string;
    name: string;
    portionSize: number;
    unit: string;
    
    // Nutritional data
    calories: number;
    protein: number; // g
    carbs: number; // g
    fat: number; // g
    fiber: number; // g
    sugar: number; // g
    sodium: number; // mg
    
    // Processing level
    processingLevel: 'unprocessed' | 'minimally_processed' | 'processed' | 'ultra_processed';
    
    // Additives/preservatives
    hasAdditives: boolean;
    hasPreservatives: boolean;
  }>;
  
  // Optional
  photoUrl?: string;
  barcode?: string;
  notes?: string;
  
  // Sync status
  synced: boolean;
  localId?: string; // For offline entries
}
```

### Daily Activity Log
```typescript
interface DailyActivityLog {
  id: string;
  userId: string;
  date: Date;
  
  waterIntake: number; // ml
  sleepDuration?: number; // hours
  
  physicalActivity: Array<{
    type: string;
    duration: number; // minutes
    intensity: 'low' | 'moderate' | 'high';
  }>;
  
  // Optional clinical data
  bloodSugar?: number; // mg/dL
  bloodPressure?: {
    systolic: number;
    diastolic: number;
  };
  cholesterol?: {
    total: number;
    ldl: number;
    hdl: number;
  };
}
```

### Health Risk Assessment
```typescript
interface HealthRiskAssessment {
  id: string;
  userId: string;
  calculatedAt: Date;
  dataRangeDays: number; // Number of days of data used
  
  // Overall dietary score
  dietaryScore: number; // 0-100
  
  // Individual risk scores
  risks: {
    obesity: {
      score: number; // 0-100
      level: 'low' | 'medium' | 'high';
      trend: 'improving' | 'stable' | 'worsening';
    };
    diabetes: {
      score: number;
      level: 'low' | 'medium' | 'high';
      trend: 'improving' | 'stable' | 'worsening';
    };
    cardiovascular: {
      score: number;
      level: 'low' | 'medium' | 'high';
      trend: 'improving' | 'stable' | 'worsening';
    };
    metabolic: {
      score: number;
      level: 'low' | 'medium' | 'high';
      trend: 'improving' | 'stable' | 'worsening';
    };
  };
  
  // Contributing factors
  factors: {
    ultraProcessedFoodFrequency: number; // percentage
    sugarIntake: number; // avg daily grams
    fiberIntake: number; // avg daily grams
    sodiumIntake: number; // avg daily mg
    calorieBalance: number; // avg daily surplus/deficit
  };
  
  // Recommendations
  recommendations: Array<{
    id: string;
    priority: 'high' | 'medium' | 'low';
    category: 'dietary' | 'activity' | 'lifestyle';
    message: string;
    actionable: string;
  }>;
}
```

### Food Database
```typescript
interface FoodItem {
  id: string;
  name: string;
  brand?: string;
  barcode?: string;
  
  // Nutritional info per 100g
  nutritionPer100g: {
    calories: number;
    protein: number;
    carbs: number;
    fat: number;
    fiber: number;
    sugar: number;
    sodium: number;
  };
  
  // Classification
  category: string;
  processingLevel: 'unprocessed' | 'minimally_processed' | 'processed' | 'ultra_processed';
  
  // Flags
  hasAdditives: boolean;
  hasPreservatives: boolean;
  isOrganic: boolean;
  
  // Common serving sizes
  servingSizes: Array<{
    unit: string;
    grams: number;
  }>;
}
```

## API Design

### Authentication Endpoints

```
POST   /api/v1/auth/register
POST   /api/v1/auth/login
POST   /api/v1/auth/logout
POST   /api/v1/auth/refresh
POST   /api/v1/auth/forgot-password
POST   /api/v1/auth/reset-password
```

### User Profile Endpoints

```
GET    /api/v1/users/profile
PUT    /api/v1/users/profile
PATCH  /api/v1/users/profile/weight
PATCH  /api/v1/users/profile/preferences
```

### Food Logging Endpoints

```
POST   /api/v1/food-logs
GET    /api/v1/food-logs?startDate=&endDate=
GET    /api/v1/food-logs/:id
PUT    /api/v1/food-logs/:id
DELETE /api/v1/food-logs/:id
POST   /api/v1/food-logs/sync (bulk sync for offline entries)
```

### Food Database Endpoints

```
GET    /api/v1/foods/search?q=
GET    /api/v1/foods/:id
GET    /api/v1/foods/barcode/:barcode
POST   /api/v1/foods/photo (upload and recognize)
```

### Activity Logging Endpoints

```
POST   /api/v1/activity-logs
GET    /api/v1/activity-logs?date=
PUT    /api/v1/activity-logs/:id
```

### Health Risk Assessment Endpoints

```
GET    /api/v1/health-risks/current
GET    /api/v1/health-risks/history?days=
GET    /api/v1/health-risks/trends?startDate=&endDate=
POST   /api/v1/health-risks/calculate (trigger recalculation)
```

### Recommendations Endpoints

```
GET    /api/v1/recommendations
PATCH  /api/v1/recommendations/:id/dismiss
PATCH  /api/v1/recommendations/:id/complete
```

## Machine Learning Design

### Risk Prediction Model

**Model Type**: Ensemble model combining:
1. Gradient Boosting (XGBoost/LightGBM) for risk scoring
2. Time-series analysis (LSTM) for trend prediction
3. Rule-based system for threshold alerts

**Input Features**:
- User demographics (age, gender, BMI)
- Family medical history
- 30-90 days of dietary data:
  - Daily calorie intake
  - Macronutrient distribution
  - Ultra-processed food percentage
  - Sugar, sodium, fiber intake
  - Meal timing patterns
- Physical activity levels
- Sleep patterns
- Optional: Clinical data (blood sugar, BP, cholesterol)

**Output**:
- Risk scores (0-100) for each disease category
- Confidence intervals
- Contributing factors
- Trend direction

**Training Data**:
- Synthetic data generation initially
- Real user data (anonymized) over time
- Public health datasets (NHANES, etc.)
- Research papers on diet-disease correlations

**Model Updates**:
- Retrain monthly with new data
- A/B testing for model improvements
- Version control for models
- Rollback capability

### Dietary Score Calculation

**Algorithm**:
```python
def calculate_dietary_score(food_logs, days=30):
    """
    Calculate cumulative dietary score (0-100)
    Higher score = healthier diet
    """
    
    # Weighted factors
    factors = {
        'ultra_processed_ratio': -30,  # Negative impact
        'fiber_intake': +15,
        'sugar_intake': -20,
        'sodium_intake': -15,
        'fruit_veg_ratio': +20,
        'whole_grains_ratio': +15,
        'hydration': +10,
        'meal_regularity': +15
    }
    
    # Calculate each factor score
    scores = {}
    for factor, weight in factors.items():
        scores[factor] = calculate_factor_score(food_logs, factor)
    
    # Weighted sum normalized to 0-100
    total_score = sum(scores[f] * factors[f] for f in factors)
    normalized_score = normalize(total_score, 0, 100)
    
    return normalized_score, scores
```

## Offline Capability Design

### Service Worker Strategy

**Caching Strategy**:
- **App Shell**: Cache-first (HTML, CSS, JS, fonts)
- **API Responses**: Network-first with cache fallback
- **Food Database**: Cache-first with periodic updates
- **User Data**: Network-first, cache for offline viewing

**Offline Queue**:
```typescript
class OfflineQueue {
  private db: IDBDatabase;
  
  async addToQueue(request: OfflineRequest): Promise<void> {
    // Store request in IndexedDB
    await this.db.add('offline_queue', {
      id: generateId(),
      endpoint: request.endpoint,
      method: request.method,
      body: request.body,
      timestamp: Date.now(),
      retries: 0
    });
  }
  
  async processQueue(): Promise<void> {
    // When online, process queued requests
    const queue = await this.db.getAll('offline_queue');
    
    for (const item of queue) {
      try {
        await fetch(item.endpoint, {
          method: item.method,
          body: JSON.stringify(item.body)
        });
        await this.db.delete('offline_queue', item.id);
      } catch (error) {
        item.retries++;
        if (item.retries > 3) {
          // Move to failed queue
          await this.db.add('failed_queue', item);
          await this.db.delete('offline_queue', item.id);
        }
      }
    }
  }
}
```

### IndexedDB Schema

```typescript
const dbSchema = {
  name: 'HealthRiskDB',
  version: 1,
  stores: {
    food_logs: {
      keyPath: 'localId',
      indexes: ['userId', 'timestamp', 'synced']
    },
    user_profile: {
      keyPath: 'id'
    },
    food_database: {
      keyPath: 'id',
      indexes: ['name', 'barcode']
    },
    offline_queue: {
      keyPath: 'id',
      indexes: ['timestamp']
    },
    cached_risks: {
      keyPath: 'id',
      indexes: ['userId', 'calculatedAt']
    }
  }
};
```

## Security Design

### Authentication Flow

1. **Registration**:
   - Client sends email + password
   - Server validates, hashes password (bcrypt, 12 rounds)
   - Creates user in database
   - Returns JWT access token (15 min) + refresh token (7 days)

2. **Login**:
   - Client sends credentials
   - Server validates against hashed password
   - Returns JWT tokens
   - Refresh token stored in httpOnly cookie

3. **Token Refresh**:
   - Client sends refresh token
   - Server validates and issues new access token
   - Refresh token rotation for security

### Data Encryption

- **In Transit**: TLS 1.3, HTTPS only
- **At Rest**: 
  - Database: AWS RDS encryption
  - S3: Server-side encryption (SSE-S3)
  - Sensitive fields: Application-level encryption (AES-256)

### Access Control

```typescript
enum Role {
  USER = 'user',
  NUTRITIONIST = 'nutritionist',
  ADMIN = 'admin'
}

interface Permission {
  resource: string;
  actions: string[];
}

const rolePermissions: Record<Role, Permission[]> = {
  [Role.USER]: [
    { resource: 'own_profile', actions: ['read', 'update'] },
    { resource: 'own_food_logs', actions: ['create', 'read', 'update', 'delete'] },
    { resource: 'own_health_risks', actions: ['read'] }
  ],
  [Role.NUTRITIONIST]: [
    // ... user permissions +
    { resource: 'client_profiles', actions: ['read'] },
    { resource: 'client_food_logs', actions: ['read'] },
    { resource: 'client_health_risks', actions: ['read'] }
  ],
  [Role.ADMIN]: [
    // ... all permissions
  ]
};
```

## Performance Optimization

### Backend Optimizations

1. **Database Indexing**:
```sql
CREATE INDEX idx_food_logs_user_date ON food_logs(user_id, timestamp DESC);
CREATE INDEX idx_health_risks_user ON health_risks(user_id, calculated_at DESC);
CREATE INDEX idx_food_items_name ON food_items USING gin(to_tsvector('english', name));
```

2. **Caching Strategy**:
   - User profiles: Cache for 1 hour
   - Food database: Cache for 24 hours
   - Health risks: Cache for 15 minutes
   - Recommendations: Cache for 1 hour

3. **Query Optimization**:
   - Use connection pooling (pg-pool)
   - Implement pagination for large datasets
   - Use database views for complex aggregations
   - Batch insert for offline sync

4. **API Rate Limiting**:
```typescript
const rateLimits = {
  '/api/v1/food-logs': { windowMs: 60000, max: 100 },
  '/api/v1/health-risks': { windowMs: 60000, max: 20 },
  '/api/v1/auth/login': { windowMs: 900000, max: 5 }
};
```

### Frontend Optimizations

1. **Code Splitting**: Lazy load routes and heavy components
2. **Image Optimization**: WebP format, lazy loading, responsive images
3. **Bundle Size**: Tree shaking, minification, compression
4. **Memoization**: React.memo, useMemo, useCallback for expensive operations
5. **Virtual Scrolling**: For long lists of food logs

## Monitoring and Observability

### Metrics to Track

**Application Metrics**:
- API response times (p50, p95, p99)
- Error rates by endpoint
- Request throughput
- Database query performance
- Cache hit rates

**Business Metrics**:
- Daily active users
- Food logs per user per day
- Risk assessment completion rate
- Recommendation acceptance rate
- Offline sync success rate

**ML Metrics**:
- Model prediction latency
- Prediction accuracy (when ground truth available)
- Model drift detection
- Feature importance changes

### Logging Strategy

```typescript
interface LogEntry {
  timestamp: Date;
  level: 'debug' | 'info' | 'warn' | 'error';
  service: string;
  userId?: string;
  requestId: string;
  message: string;
  metadata?: Record<string, any>;
  error?: {
    name: string;
    message: string;
    stack: string;
  };
}
```

**Log Levels**:
- DEBUG: Development only
- INFO: Important business events (user registration, risk calculation)
- WARN: Recoverable errors (API timeout with retry)
- ERROR: Unrecoverable errors (database connection failure)

## Testing Strategy

### Unit Tests
- All business logic functions
- Data transformation utilities
- Validation schemas
- Target: 80%+ code coverage

### Integration Tests
- API endpoint tests
- Database operations
- Authentication flows
- ML model inference

### End-to-End Tests
- Critical user journeys:
  - User registration and login
  - Food logging flow
  - Risk assessment viewing
  - Offline-to-online sync

### Performance Tests
- Load testing: 10,000 concurrent users
- Stress testing: Find breaking point
- Endurance testing: 24-hour sustained load
- Spike testing: Sudden traffic increases

### Property-Based Tests
- Input validation properties
- Data consistency properties
- API contract properties

## Deployment Strategy

### Environments

1. **Development**: Local development with Docker Compose
2. **Staging**: AWS environment mirroring production
3. **Production**: AWS multi-AZ deployment

### CI/CD Pipeline

```yaml
# GitHub Actions workflow
name: Deploy

on:
  push:
    branches: [main]

jobs:
  test:
    - Run unit tests
    - Run integration tests
    - Run linting
    - Security scanning
  
  build:
    - Build Docker images
    - Push to ECR
  
  deploy-staging:
    - Deploy to staging
    - Run E2E tests
    - Run performance tests
  
  deploy-production:
    - Manual approval
    - Blue-green deployment
    - Health checks
    - Rollback on failure
```

### Database Migrations

- Use migration tool (Flyway or TypeORM migrations)
- Version controlled migrations
- Backward compatible changes
- Automated rollback capability

## Scalability Considerations

### Horizontal Scaling
- Stateless API servers (scale with load balancer)
- Database read replicas for read-heavy operations
- Redis cluster for distributed caching
- ML service auto-scaling based on queue depth

### Data Partitioning
- Partition food_logs table by user_id and date
- Archive old data (>1 year) to cold storage
- Implement data retention policies

### Future Optimizations
- GraphQL for flexible data fetching
- WebSocket for real-time notifications
- CDN for static assets and images
- Edge computing for faster global access

## Correctness Properties

### Property 1: Data Consistency
**Property**: All food log entries must maintain referential integrity with user profiles
**Test**: For any food log entry, the associated user_id must exist in the users table
**Validation**: Database foreign key constraints + property-based tests

### Property 2: Risk Score Bounds
**Property**: All risk scores must be within the range [0, 100]
**Test**: Generate random dietary data and verify all calculated risk scores are in valid range
**Validation**: Property-based tests with random input generation

### Property 3: Offline Sync Idempotency
**Property**: Syncing the same offline data multiple times should not create duplicate entries
**Test**: Create offline entries, sync multiple times, verify no duplicates in database
**Validation**: Integration tests with offline queue simulation

### Property 4: Authentication Token Expiry
**Property**: Expired access tokens must be rejected by all protected endpoints
**Test**: Generate expired tokens and verify all API calls return 401 Unauthorized
**Validation**: Integration tests with time manipulation

### Property 5: Minimum Data Requirement
**Property**: Risk predictions require at least 30 days of food log data
**Test**: Attempt risk calculation with <30 days of data, verify appropriate error/warning
**Validation**: Unit tests with various data ranges

## Open Questions

1. **Food Database**: Use existing API (e.g., USDA FoodData Central) or build custom database?
2. **ML Model**: Start with rule-based system or train ML model from day one?
3. **Photo Recognition**: Use third-party API (Google Vision, Clarifai) or build custom model?
4. **Wearable Integration**: Which wearables to support initially (Fitbit, Apple Health, Google Fit)?
5. **Compliance**: What specific healthcare data regulations apply (HIPAA, GDPR)?
6. **Barcode Database**: Use Open Food Facts API or commercial solution?

## Next Steps

1. Review and approve this design document
2. Create detailed implementation tasks
3. Set up development environment
4. Initialize project repositories
5. Begin Phase 1 implementation (core features)
