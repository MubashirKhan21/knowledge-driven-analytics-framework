# A Knowledge-Driven Analytics Framework

An intelligent analytics framework integrating **Knowledge Graphs, Machine Learning, and Explainable AI (XAI)** to support predictive analysis, knowledge discovery, and data-driven decision-making.

## 1. Project Overview

The Knowledge-Driven Analytics Framework aims to combine structured knowledge representation with machine learning techniques to generate meaningful insights from domain-specific data.

The initial implementation focuses on the Education domain, analyzing student academic performance, learning behaviour, skill gaps, and learning resource requirements.

## 2. Key Features

- **Academic Performance Prediction:** Predicts student academic performance using Machine Learning models.
- **Knowledge Graph Construction:** Represents relationships between students, courses, learning resources, and skills.
- **3D Knowledge Graph Visualization:** Explores entities and their relationships through interactive 3D visualizations.
- **Learning Behaviour Analytics:** Analyzes student engagement and learning resource interactions.
- **Skill Gap Analysis:** Identifies missing skills based on course requirements and learning resource coverage.
- **Learning Resource Recommendation:** Recommends resources based on identified skill gaps.
- **Explainable AI:** Uses SHAP to explain the factors influencing model predictions.
- **Intelligent Decision Support:** Combines analytical outputs to generate actionable insights.

## 3. Technology Stack

| Category | Technologies |
|---|---|
| Programming Language | Python |
| Data Analysis | Pandas, NumPy |
| Machine Learning | Scikit-learn |
| Knowledge Graphs | NetworkX |
| Explainable AI | SHAP |
| Visualization | Plotly, Matplotlib |
| Development Environment | Jupyter Notebook |
| Backend (Planned) | FastAPI |
| Frontend (Planned) | HTML, CSS, JavaScript |
| Deployment (Planned) | Netlify |

## 4. System Architecture

The proposed architecture consists of four major layers:

1. **Data Layer:** Handles datasets, preprocessing, and data integration.
2. **Analytics Layer:** Performs machine learning, knowledge graph analysis, and skill gap identification.
3. **Intelligence Layer:** Generates predictions, explanations, recommendations, and decision-support insights.
4. **Presentation Layer:** Provides an interactive web dashboard for exploring analytical results.

## 5. Project Domain

**Initial Domain: Education**

The framework currently uses an education-focused dataset containing information about students, courses, academic performance, learning resources, and skills.

The architecture is intended to support future expansion into additional domains.

## 6. Dataset Information

The initial dataset contains synthetic educational records created for development and technical validation.

It includes:
- Student information
- Course information
- Academic performance
- Learning resource interactions
- Skill mappings
- Knowledge graph nodes and relationships

**Note:** The dataset is synthetic and should not be interpreted as real institutional student data.

## 7. Repository Structure

```text
knowledge-driven-analytics-framework/
│
├── notebooks/
│   └── education_analytics.ipynb
│
├── datasets/
│   └── education_kg_ml_dataset/
│
├── saved_models/
│   ├── education_ridge_model.pkl
│   └── education_complete_engine.pkl
│
├── outputs/
│   ├── knowledge_graph_analytics/
│   ├── skill_gap_outputs/
│   ├── resource_recommendation_outputs/
│   └── 3d_knowledge_graph_outputs/
│
├── backend/                 # Planned
│
├── frontend/                # Planned
│
└── README.md
```

*Adjust this structure to match the actual files committed to the repository.*

## 8. Installation and Setup

Clone the repository:

```bash
git clone https://github.com/YOUR-USERNAME/knowledge-driven-analytics-framework.git

cd knowledge-driven-analytics-framework
```

Install the Python dependencies:

```bash
pip install pandas numpy scikit-learn
pip install networkx plotly matplotlib shap
pip install jupyter joblib
```

Launch Jupyter Notebook:

```bash
jupyter notebook
```

Open the project notebook and execute the modules in sequence.

## 9. Current Development Status

- [x] Education dataset preparation
- [x] Academic performance prediction model
- [x] Model evaluation and SHAP-based explanations
- [x] Knowledge graph construction
- [ ] Complete learning behaviour analytics integration
- [ ] Complete skill gap and recommendation integration
- [ ] Interactive 3D graph exploration
- [ ] FastAPI backend integration
- [ ] HTML, CSS, and JavaScript dashboard
- [ ] Netlify frontend deployment

## 10. Future Scope

- Extend the framework to HR, healthcare, and other application domains.
- Develop a unified multi-domain knowledge graph engine.
- Integrate additional machine learning algorithms.
- Improve interactive graph exploration and analytics.
- Implement a complete web-based decision-support platform.

## 11. Author

**M.E. Computer Engineering Project**

Project: A Knowledge-Driven Analytics Framework

---

*This project is developed for academic and research purposes.*
