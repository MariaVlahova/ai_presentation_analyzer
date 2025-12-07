# Case Study: Personalized Presentation Recommendation System

## Executive Summary

This case study documents the development and deployment of an AI-powered recommender system designed to provide personalized presentation recommendations to users. The system leverages collaborative filtering techniques combined with user profiling and interaction data to deliver intelligent, context-aware recommendations that improve user engagement and presentation discovery.

**Key Outcomes:**
- Successfully implemented a production-ready recommender system using TensorFlow
- Deployed scalable microservices architecture with Docker and TensorFlow Serving
- Established CI/CD pipeline for automated model training and deployment
- Integrated monitoring and observability with Prometheus and Grafana

---

## 1. Business Challenge

### Problem Statement

In today's digital landscape, users are overwhelmed with vast amounts of presentation content. Finding relevant presentations that match their interests, expertise level, and learning goals has become increasingly challenging. Traditional search-based approaches fail to capture user preferences and contextual nuances, leading to:

- **Low Discovery Rate**: Users struggle to find exact learning materials that will help them improve their presentation skills
- **Poor User Experience**: Generic recommendations don't account for individual preferences or real neeeds
- **Reduced Engagement**: Users abandon the platform due to irrelevant content
- **Inefficient Content Utilization**: High-quality learning msterials remain undiscovered

### Objectives

The primary objectives of this project were to:

1. Develop an intelligent recommendation engine that understands user preferences
2. Provide personalized presentation suggestions based on user profiles and interaction history
3. Create a scalable, production-ready system that can handle real-time inference
4. Establish a robust deployment pipeline for continuous model improvement

---

## 2. Solution Overview

### Approach

We developed a **collaborative filtering-based recommender system** that combines:

- **User Profiling**: Comprehensive user feature engineering capturing preferences, expertise, and behavior
- **Interaction Analysis**: Historical user-presentation interactions and engagement patterns
- **Content Features**: Learning materials metadata, embeddings, and content characteristics
- **Utility Scoring**: Advanced scoring mechanism to rank recommendations by relevance

### Technology Stack

- **Machine Learning Framework**: TensorFlow/Keras
- **Data Processing**: Pandas, NumPy
- **Database**: PostgreSQL (data storage for presentation checker and pstyle checker)
- **Model Serving**: TensorFlow Serving
- **Containerization**: Docker, Docker Compose
- **CI/CD**: GitHub Actions
- **Monitoring**: Prometheus, Grafana

---

## 3. Methodology & Implementation

### 3.1 Data Pipeline

The system processes multiple data sources, with the recommendation engine extracting user-specific data from a centralized PostgreSQL database:

```
Data Sources:
├── PostgreSQL Database (Primary Data Source)
│   ├── Presentation Checker Results (quality metrics, classifications)
│   ├── PStyle Checker Results (style coherence, font consistency)
│   ├── User Profiles (demographics, preferences, expertise)
│   ├── Presentation Metadata (content, categories, features)
│   └── Interaction History (views, ratings, engagement)
└── Feature Engineering (embeddings, time-based features)
```

**Data Integration Architecture:**

The recommendation system integrates with other AI modules in the platform:

1. **Presentation Checker Module**: Analyzes presentation quality and stores results in PostgreSQL
   - Multi-label classifications (agenda, bullets, graphics, readability, etc.)
   - Quality scores and feature vectors
   - User-specific presentation analysis history

2. **PStyle Checker Module**: Evaluates style and font coherence, storing results in PostgreSQL
   - Style coherence scores between slide pairs
   - Font consistency metrics
   - Visual style patterns per user

3. **Recommendation Engine**: Extracts all user-specific data from PostgreSQL
   - Queries user's presentation analysis history
   - Retrieves style preferences and patterns
   - Aggregates interaction data and quality metrics
   - Generates personalized recommendations based on complete user profile

**Key Data Components:**
- **PostgreSQL Tables**: User profiles, presentation metadata, interaction history, analysis results
- **CSV Exports** (for training/development):
  - `user_profiles.csv` - User demographic and preference data
  - `presentations_df.csv` - Presentation content and metadata
  - `interaction_data.csv` - User-presentation interaction history
  - `ratings_matrix.csv` - User ratings for presentations
  - Feature matrices (`X.csv`, `y.csv`) - Engineered features for model training

### 3.2 Model Architecture

The recommender system implements a **hybrid collaborative filtering approach**:

1. **Feature Engineering Module** (`dataset_generator.ipynb`)
   - Prepares recommendation system input data
   - Generates user-item interaction matrices
   - Creates temporal and contextual features

2. **Core Recommendation Algorithm** (`RS-official algorithm.ipynb`)
   - Collaborative filtering with user profiles
   - Interaction-based similarity computation
   - Personalized ranking generation

3. **Utility Scoring Module** (`utility_score_module.ipynb`)
   - Computes relevance scores for recommendations
   - Ranks presentations by predicted utility
   - Filters and optimizes recommendation lists

4. **Evaluation Module** (`recommender_evaluation_module.ipynb`)
   - Model performance assessment
   - Regression metrics evaluation
   - Recommendation quality analysis

### 3.3 Data Extraction & Processing

**PostgreSQL Integration:**

The recommendation engine connects to PostgreSQL to extract comprehensive user data:

```python
# Example data extraction workflow
1. Connect to PostgreSQL database
2. Query user-specific data:
   - Presentation analysis results from Presentation Checker
   - Style coherence data from PStyle Checker
   - User profile and preferences
   - Historical interactions and engagement
   - Presentation metadata and features
3. Aggregate and transform data for model input
4. Generate feature vectors for recommendation
```

**Data Sources per User:**
- **Presentation Checker Data**: Quality scores, classification labels, feature vectors
- **PStyle Checker Data**: Style patterns, font preferences, coherence metrics
- **User Profile**: Demographics, expertise level, learning goals
- **Interaction History**: Views, ratings, time spent, completion rates

### 3.4 Model Training Workflow

```
Training Pipeline:
1. Data Extraction from PostgreSQL (user-specific queries)
2. Data Loading & Preprocessing
3. Feature Engineering (combining data from all modules)
4. Model Training (TensorFlow/Keras)
5. Model Evaluation
6. Model Export (SavedModel format)
7. Model Deployment (TensorFlow Serving)
```

---

## 4. Technical Architecture

### 4.1 Project Structure

```
presentation_advisor/
│
├── models/
│   └── recommender_system/
│       ├── notebooks/
│       │   ├── RS-official algorithm.ipynb          # Main recommendation algorithm
│       │   ├── dataset_generator.ipynb              # Data preparation
│       │   ├── utility_score_module.ipynb            # Utility scoring
│       │   ├── recommender_evaluation_module.ipynb  # Model evaluation
│       │   └── utils_notebook.ipynb                 # Utility functions
│       │
│       ├── exported_model/
│       │   └── 1/
│       │       └── saved_model.pb                   # TensorFlow SavedModel
│       │
│       ├── data/                                    # Training and inference data
│       │   ├── user_profiles.csv
│       │   ├── presentations_df.csv
│       │   ├── interaction_data.csv
│       │   └── ...
│       │
│       ├── cicd/
│       │   └── recommender_system.yml               # CI/CD pipeline configuration
│       │
│       ├── monitoring/
│       │   └── prometheus.yml                       # Prometheus monitoring config
│       │
│       ├── Dockerfile                               # TensorFlow Serving container
│       ├── docker-compose.yml                       # Multi-service orchestration
│       ├── requirements.txt                         # Python dependencies
│       └── README.md.txt                            # This document
│
└── .github/workflows/
    └── recommender_system.yml                       # GitHub Actions workflow
```

### 4.2 Deployment Architecture

The system is deployed as a **microservices architecture** with PostgreSQL as the central data repository:

```
┌─────────────────┐
│  Client Apps    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ TensorFlow      │  Port 8501
│ Serving         │  (REST API)
└────────┬────────┘
         │
         ├─────────────────┐
         │                 │
         ▼                 ▼
┌─────────────────┐  ┌──────────────┐
│ PostgreSQL      │  │ Prometheus   │
│ Database        │  │ (Metrics)    │
│ Port 5432       │  │ Port 9090    │
│                 │  └──────┬───────┘
│ Data Sources:   │         │
│ • Pres. Checker │         ▼
│ • PStyle Checker│  ┌──────────────┐
│ • User Data     │  │ Grafana      │
│ • Interactions  │  │ (Dashboards) │
└────────┬────────┘  │ Port 3000    │
         │           └──────────────┘
         │
         ▼
┌─────────────────┐
│ Recommendation  │
│ Engine          │
│ (Data Extraction│
│  & Processing)  │
└─────────────────┘
```

**Services:**
- **PostgreSQL Database**: Centralized data storage for all AI modules
  - Presentation Checker results and quality metrics
  - PStyle Checker style coherence data
  - User profiles and interaction history
  - Presentation metadata and features
- **TensorFlow Serving**: Model inference API endpoint
- **Prometheus**: Metrics collection and storage
- **Grafana**: Visualization and monitoring dashboards

**Data Flow:**
1. Presentation Checker and PStyle Checker modules write analysis results to PostgreSQL
2. Recommendation Engine queries PostgreSQL to extract all data for a specific user
3. User-specific data is processed and fed into the recommendation model
4. Personalized recommendations are generated and returned via TensorFlow Serving API

---

## 5. Deployment & Operations

### 5.1 Local Development Setup

**Prerequisites:**
- Docker and Docker Compose installed
- Python 3.8+ (for notebook development)
- PostgreSQL database (accessible via connection string)
- Database credentials configured in environment variables

**Quick Start:**

```bash
# Navigate to project directory
cd models/recommender_system/

# Start all services
docker-compose up --build
```

**Service Endpoints:**

| Service    | URL                                                                       | Credentials          |
| ---------- | ------------------------------------------------------------------------- | -------------------- |
| TF Serving | [http://localhost:8501](http://localhost:8501)                            | N/A                  |
| Prometheus | [http://localhost:9090](http://localhost:9090)                            | N/A                  |
| Grafana    | [http://localhost:3000](http://localhost:3000)                            | `admin` / `admin`    |

### 5.2 Docker Deployment

**Build and Run Standalone Container:**

```bash
# Build the Docker image
docker build -t recommender-system-server .

# Run the container
docker run -p 8501:8501 recommender-system-server
```

**Test Inference API:**

```bash
curl -X POST http://localhost:8501/v1/models/recommender_system:predict \
    -H "Content-Type: application/json" \
    -d '{"instances": [[1.0, 2.0, 3.0, 4.0]]}'
```

### 5.3 CI/CD Pipeline

The project includes a **GitHub Actions workflow** for automated:

1. **Notebook Conversion**: Convert Jupyter notebooks to Python scripts
2. **Model Training**: Execute training pipeline
3. **Model Export**: Save model in SavedModel format
4. **Docker Build**: Create containerized model serving image
5. **Registry Push**: (Optional) Push to container registry

**Pipeline Location:**
- Configuration: `.github/workflows/recommender_system.yml`
- Template: `models/recommender_system/cicd/recommender_system.yml`

**Note:** Pipeline YAML files must be copied to `.github/workflows/` directory to be executed by GitHub Actions.

---

## 6. Model Export & Serving

### 6.1 Model Export Process

The training notebook exports the trained model to `exported_model/1/` in **TensorFlow SavedModel format**:

```python
# Model export (in notebook)
model.save('exported_model/1/', save_format='tf')
```

This SavedModel format is optimized for:
- TensorFlow Serving deployment
- Version management (versioned directories)
- Production inference performance

### 6.2 TensorFlow Serving

The Dockerfile configures TensorFlow Serving to:
- Load models from `/models` directory
- Expose REST API on port 8501
- Support model versioning
- Enable monitoring endpoints

---

## 7. Monitoring & Observability

### 7.1 Metrics Collection

**Prometheus** collects metrics from:
- TensorFlow Serving performance metrics
- Model inference latency
- Request rates and error rates
- Resource utilization

### 7.2 Visualization

**Grafana** dashboards provide:
- Real-time model performance monitoring
- Request/response time analytics
- Error rate tracking
- System health indicators

**Access:** http://localhost:3000 (default: `admin`/`admin`)

---

## 8. Development Workflow

### 8.1 Code Quality

**Linting with nbqa + black:**

```bash
# Install linting dependencies
pip install -r requirements_with_linting.txt

# Format notebook
nbqa black models/recommender_system/notebooks/RS-official\ algorithm.ipynb
```

### 8.2 Notebook Development

The project follows a modular notebook architecture:

1. **Data Preparation** → `dataset_generator.ipynb`
2. **Model Training** → `RS-official algorithm.ipynb`
3. **Utility Scoring** → `utility_score_module.ipynb`
4. **Evaluation** → `recommender_evaluation_module.ipynb`
5. **Utilities** → `utils_notebook.ipynb`

---

## 9. Results & Impact

### 9.1 Technical Achievements

✅ **Production-Ready Deployment**
- Containerized model serving with Docker
- Scalable microservices architecture
- Automated CI/CD pipeline

✅ **Model Performance**
- Content & Collaborative filtering with user profiling
- Utility-based recommendation ranking
- Real-time inference capabilities
- Integration with Presentation Checker and PStyle Checker data

✅ **Data Integration**
- Centralized PostgreSQL database for all AI modules
- Seamless data extraction from multiple sources
- Comprehensive user profiling from cross-module data

✅ **Operational Excellence**
- Comprehensive monitoring setup
- Version-controlled model deployment
- Reproducible training pipeline

### 9.2 Business Impact

- **Improved User Experience**: Personalized recommendations increase content discovery
- **Increased Engagement**: Relevant suggestions lead to higher user interaction rates
- **Scalability**: System can handle growing user base and content catalog
- **Maintainability**: Automated deployment reduces operational overhead

---

## 10. Future Enhancements

### Planned Improvements

- [ ] **Real-time Learning**: Online learning for dynamic preference updates
- [ ] **A/B Testing Framework**: Systematic evaluation of recommendation strategies
- [ ] **Multi-armed Bandits**: Exploration-exploitation balance optimization

### Technical Debt

- [ ] Optimize PostgreSQL query performance for large user bases
- [ ] Implement database connection pooling for better scalability
- [ ] Add data caching layer to reduce database load
- [ ] Enhanced error handling and retry mechanisms for database connections
- [ ] Performance optimization for large-scale inference
- [ ] Comprehensive unit and integration tests including database mocking

---

## 11. Lessons Learned

### Key Insights

1. **Modular Design**: Separating data preparation, training, and serving enables independent iteration
2. **Containerization**: Docker simplifies deployment and ensures consistency across environments
3. **Monitoring First**: Early integration of observability tools aids production debugging
4. **CI/CD Automation**: Automated pipelines reduce manual errors and accelerate deployment cycles

### Challenges Overcome

- **Model Versioning**: Implemented directory-based versioning for model artifacts
- **Notebook to Production**: Established clear path from research notebooks to production serving
- **Service Orchestration**: Docker Compose simplified multi-service deployment
- **Dependency Management**: Requirements.txt ensures reproducible environments
- **Data Integration**: Successfully integrated data from multiple AI modules (Presentation Checker, PStyle Checker) via PostgreSQL
- **User-Specific Queries**: Optimized PostgreSQL queries to efficiently extract all relevant data for individual users

---

## 12. Conclusion

This case study demonstrates a successful implementation of a production-grade recommender system, from initial research and development through to containerized deployment. The system showcases best practices in:

- **Machine Learning Engineering**: From notebooks to production
- **DevOps**: CI/CD, containerization, and monitoring
- **Software Architecture**: Microservices and scalable design

The recommender system provides a solid foundation for personalized presentation recommendations and can be extended with advanced techniques such as deep learning and real-time learning as the platform evolves.

---

## Appendix: Quick Reference

### Common Commands

```bash
# Start services
docker-compose up --build

# Stop services
docker-compose down

# View logs
docker-compose logs -f

# Rebuild specific service
docker-compose build tf-serving

# Format notebooks
nbqa black models/recommender_system/notebooks/*.ipynb
```

### File Locations

- **Model Export**: `models/recommender_system/exported_model/1/`
- **Data Files**: `models/recommender_system/data/`
- **Notebooks**: `models/recommender_system/notebooks/`
- **CI/CD Config**: `.github/workflows/recommender_system.yml`
- **Docker Config**: `models/recommender_system/Dockerfile`

---

**Document Version**: 1.0  
**Last Updated**: 2024  
**Maintained By**: AI Presentation Analyzer Team
