# Marouane Daouki

**AI and data science developer, Casablanca.** I build machine learning systems that ship as software people can use: agent workflows that explain their decisions, retrieval over legal and biomedical text, computer vision and molecular models.

**[Portfolio](https://shirahex.github.io/marouane-daouki-portfolio/)** · [LinkedIn](https://www.linkedin.com/in/daouki-marouane/) · [Email](mailto:daoukimarouane@gmail.com)

I’m completing a **Master of Excellence in Artificial Intelligence at Hassan II University, Casablanca**. My earlier training in IT systems and networks shapes how I approach APIs, infrastructure and deployment.

## Featured: AgentForge

<a href="https://agentforge-credit-audit.onrender.com">
  <img src="https://raw.githubusercontent.com/shirahex/agentforge-credit-audit/main/docs/screenshots/01-product-page.jpg" alt="AgentForge product page: a real credit audit replayed, from 57% to 22% risk" width="100%">
</a>

**Every refused loan leaves with a reason and a way back.** Five LangGraph agents audit a credit decision: they score the file with a calibrated LightGBM model, explain it with exact SHAP values, search for the smallest realistic change that turns a refusal into an approval, test it for bias and write the letter. When they are unsure, a person decides.

- On 200 files the model never saw, **78% of refusals** leave with a verified way to approval, against 35% for the model with DiCE alone.
- **All 22 decisions** that depend on sex or nationality are caught and sent to a human reviewer.
- The language model never produces a number: every answer is checked against the tools, retried once, then replaced by rules.
- Shipped as a product: FastAPI and React console with live agent activity, a what-if simulator, human review, PDF reports and 104 tests, deployed from this repository.

[**Open the live app**](https://agentforge-credit-audit.onrender.com) · [Source code](https://github.com/shirahex/agentforge-credit-audit) · Python, LangGraph, LightGBM, SHAP, DiCE, Fairlearn, FastAPI, React

## Selected projects

| Project | What you can explore | Main technologies |
| --- | --- | --- |
| [AgentForge · Credit decision audit](https://github.com/shirahex/agentforge-credit-audit) | Five agents with a rejection loop, verified counterfactuals, fairness tests, human review and a [live console](https://agentforge-credit-audit.onrender.com) | LangGraph, LightGBM, SHAP, DiCE, FastAPI, React |
| [Qannouni · Moroccan legal assistant](https://github.com/shirahex/moroccan-legal-chatbot) | Retrieval over the Moroccan Penal Code **and** Code of Criminal Procedure, multilingual questions and cited article references | Python, Flask, FAISS, BM25, Google models, React |
| [PipelineForge · Biomedical RAG assistant](https://github.com/pipelineforge-mlops/pipelineforge-rag-assistant) | Team project across four Agile sprints, from PMC article ingestion to question answering and experiment tracking; my contribution includes corpus collection | Python, FastAPI, Chroma, MLflow, Docker |
| [Carton Compliance Analyzer](https://github.com/shirahex/warehouse-management-app) | Carton detection, geometric stacking checks and an analysis dashboard. Includes a recorded demo and technical report | YOLOv8, OpenCV, Streamlit, Plotly |
| [Molecular Property Prediction](https://github.com/shirahex/gnn-transformer-molecular-property-prediction-) | GCN/GAT and molecular Transformer experiments, training workflows and model explanations | PyTorch, PyG, RDKit, FastAPI, React |
| [Cloud DevOps Delivery Lab](https://github.com/shirahex/devops-project) | Tested Flask API, container images, Kubernetes manifests and infrastructure configuration | Docker, GitHub Actions, Terraform, Ansible, AWS |
| [Moroccan Car Price Predictor](https://github.com/shirahex/moroccan-car-price-predictor) | Vehicle feature preparation and a model-backed price estimation interface | Pandas, Scikit-learn, XGBoost, Streamlit |

These are academic and personal projects. Each repository explains its implementation, setup and current limitations.

## How I work

I use Python and Pandas to prepare and inspect data, PyTorch and gradient boosting for models, and Flask or FastAPI to connect them to applications. For agent systems, numbers come from deterministic tools and every model answer is checked before it is used. For RAG work, I focus on the corpus, retrieval choices and traceable answers. Docker, Git and CI workflows make those experiments easy to share, run and deploy.

**Toolbox:** Python, Pandas, NumPy, Scikit-learn, LightGBM, XGBoost, PyTorch, PyG, LangGraph, SHAP, FAISS, OpenCV, YOLOv8, FastAPI, Flask, React, TypeScript, SQLite, Docker, GitHub Actions, Terraform, AWS.

Alongside my studies, I supervise escalations at **IO Solutions**, supporting Rogers and Fido customers in Canada. That work has developed my communication in English, problem solving and team coaching.

## Recognition

- **Best Innovative Project** at university for the warehouse vision application, built in a two-person team at an event with approximately 300 participants.
- **2nd in the Licence d’Excellence AI cohort**, with Mention Bien.

## Connect

[Portfolio](https://shirahex.github.io/marouane-daouki-portfolio/) · [LinkedIn](https://www.linkedin.com/in/daouki-marouane/) · [Email](mailto:daoukimarouane@gmail.com)

Interested in exchanging ideas about AI, data science and software development.
