# **E-Commerce Customer Segmentation & Persona Analytics**

An end-to-end Unsupervised Machine Learning and Customer Analytics pipeline that segments e-commerce shoppers into distinct behavioral personas using **K-Means Clustering**. Built with a modular Python architecture (`src/`), an interactive **Streamlit** web application, and **Docker** containerization to turn raw purchasing behavior into actionable marketing and retention strategies.

## Business Problem & Objectives
E-commerce businesses lose marketing budget when treating all customers identically. This project analyzes customer purchasing patterns, order frequency, spending habits, and engagement metrics to:
1. **Discover Distinct Customer Personas:** Group customers into interpretable behavioral segments (e.g., High-Value VIPs, Frequent Loyalists, Price-Sensitive Occasional Buyers, and At-Risk Churners).
2. **Optimize Cluster Quality:** Evaluate clustering performance using the **Elbow Method** and **Silhouette Score** to select the optimal number of segments ($k$).
3. **Deliver Actionable Retention Playbooks:** Map each cluster to tailored discounting, loyalty rewards, and re-engagement campaigns.

## Project Architecture
```text
E-Commerce Customer Dataset
        │
        ▼
┌────────────────────────────────────────┐
│  Data Ingestion & Feature Engineering  │ ──► Cleans & scales behavioral spending/frequency metrics
└────────────────────────────────────────┘
        │
        ▼
┌────────────────────────────────────────┐
│  K-Means Clustering Pipeline           │ ──► Segments customers & evaluates cluster separation
└────────────────────────────────────────┘
        │
        ▼
┌────────────────────────────────────────┐
│  Streamlit App & Docker Container      │ ──► Real-time customer segment prediction & visual insights
└────────────────────────────────────────┘
