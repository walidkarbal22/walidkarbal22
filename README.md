# Hi, I'm Walid Karbal 👋

### Data Science & Statistics Student @ INSEA 🇲🇦
**Applied Machine Learning · Geospatial AI · Statistical Modeling · Remote Sensing**

I am a Data Science and Statistics student at the **National Institute of Statistics and Applied Economics (INSEA), Morocco**.

I enjoy transforming complex datasets into meaningful insights and building practical applications that combine statistical thinking, machine learning, geospatial analysis, and software engineering.

My main interests include:

- Applied Machine Learning and Predictive Modeling
- Statistical Inference and Model Validation
- Geospatial Data Science and Satellite Imagery
- Environmental Analytics and Climate Technology
- End-to-End Data Science Applications

---

## 🌍 Featured Project — SYMBIOSE-TTA

<p align="center">
  <a href="https://github.com/walidkarbal22/symbiose-tta">
    <img src="https://img.shields.io/badge/PROJECT-SYMBIOSE--TTA-168B50?style=for-the-badge&logo=github&logoColor=white" alt="SYMBIOSE-TTA"/>
  </a>
  <a href="https://symbiose-tta.streamlit.app/">
    <img src="https://img.shields.io/badge/LIVE%20DEMO-Open%20Application-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white" alt="Live application"/>
  </a>
</p>

### AI-Powered Forest Intelligence for the Rif Region of Morocco

**SYMBIOSE-TTA** is a geospatial environmental intelligence platform designed to support forest monitoring, aboveground carbon estimation, restoration planning, and environmental project traceability in the Tanger-Tétouan-Al Hoceïma region of Morocco.

It combines multi-source satellite data, machine learning, geospatial analysis, and decision-support tools in an integrated application.

### 🛰️ Data Sources

- **Sentinel-2:** Seasonal vegetation indices and Red-Edge features.
- **Sentinel-1:** Synthetic Aperture Radar (SAR) features.
- **SRTM:** Elevation and terrain information.
- **ESA WorldCover:** Land-cover information.
- **WorldClim:** Climatic covariates.
- **Meta 3D Canopy:** Canopy structure information.
- **NASA GEDI L4B V2:** Reference aboveground biomass density.

### 🤖 Machine Learning

**XGBoost V4 — 30 geospatial and environmental features**

The reference target is derived from GEDI L4B aboveground biomass density (AGBD), converted into aboveground carbon density using the documented IPCC default carbon fraction of 0.47.

Scientific validation includes:

- Five-fold Spatial Block Cross-Validation.
- Nested spatial calibration for prediction intervals.
- P10–P90 uncertainty estimation with density-dependent scaling.
- Out-of-domain and data-quality checks.
- Model provenance and reproducible metadata.

### 📊 Model Performance

Two distinct evaluation experiments are documented:

| Evaluation | R² | RMSE (t C/ha) | MAE (t C/ha) |
|---|---:|---:|---:|
| Archived V4 benchmark | 0.7152 | 5.73 | 3.86 |
| Reconstructed nested-CV replication | 0.6634 | 6.22 | 4.19 |

The reconstructed nested spatial validation achieved:

- **Independent outer-test interval coverage:** 82.48%
- **95% block-bootstrap confidence interval:** 80.43%–84.33%

These results come from distinct evaluation runs and should not be interpreted as metrics from the same training experiment.

### 🌳 Vision 2.0 — Six Integrated Modules

| Module | Description |
|---|---|
| Forest Digital Twin | Indicative geospatial monitoring and parcel intelligence |
| Fire Risk Assessment | Heuristic assessment of forest fire susceptibility |
| Carbon Evolution | Observation-based vegetation monitoring |
| Smart Reforestation | Theoretical restoration scenarios and decision support |
| Green Carbon Marketplace | Conceptual environmental project marketplace |
| Smart MRV | Parcel-level monitoring and reporting traceability |

**Scientific integrity is a core design principle.**

The platform explicitly distinguishes satellite observations, model estimates, detected changes, theoretical simulations, and field-verified measurements.

Carbon estimates represent aboveground carbon stock, not total ecosystem carbon. The 300 m spatial layer is an indicative disaggregation of a model supported by 1 km GEDI reference data.

The Marketplace is conceptual and non-transactional. The platform does not issue or certify carbon credits.

### 🔗 Explore SYMBIOSE-TTA

<p align="center">
  <a href="https://github.com/walidkarbal22/symbiose-tta">
    <img src="https://img.shields.io/badge/GitHub-Source%20Code-181717?style=for-the-badge&logo=github&logoColor=white" alt="Source code"/>
  </a>
  <a href="https://symbiose-tta.streamlit.app/">
    <img src="https://img.shields.io/badge/Streamlit-Live%20Application-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white" alt="Live application"/>
  </a>
</p>

---

## 🛠️ Technical Skills

### Programming & Data Science

<p>
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white"/>
  <img src="https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white"/>
  <img src="https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white"/>
  <img src="https://img.shields.io/badge/Scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white"/>
  <img src="https://img.shields.io/badge/XGBoost-189FDD?style=flat-square"/>
</p>

### Geospatial & Remote Sensing

<p>
  <img src="https://img.shields.io/badge/Google%20Earth%20Engine-4285F4?style=flat-square&logo=googleearthengine&logoColor=white"/>
  <img src="https://img.shields.io/badge/Sentinel--1-SAR-003399?style=flat-square"/>
  <img src="https://img.shields.io/badge/Sentinel--2-Optical-003399?style=flat-square"/>
  <img src="https://img.shields.io/badge/NASA-GEDI-0B3D91?style=flat-square"/>
  <img src="https://img.shields.io/badge/Remote%20Sensing-Geospatial%20AI-168B50?style=flat-square"/>
</p>

### Backend & Application Development

<p>
  <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white"/>
  <img src="https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white"/>
  <img src="https://img.shields.io/badge/REST%20APIs-005571?style=flat-square"/>
  <img src="https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white"/>
  <img src="https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white"/>
</p>

### Statistical & Scientific Methods

- Regression and predictive modeling.
- Statistical inference and hypothesis testing.
- Cross-validation and spatial validation.
- Feature engineering and model evaluation.
- Uncertainty quantification and prediction intervals.
- Geospatial analysis and environmental monitoring.
- Reproducible data workflows.

---

## 🎯 What Makes My Work Different

I aim to combine three complementary approaches:

**1. Statistical Rigor**

I focus on model evaluation, validation design, uncertainty quantification, and transparent interpretation rather than relying on performance metrics alone.

**2. End-to-End Implementation**

I enjoy building complete solutions, from data acquisition and feature engineering to model development, API integration, interactive applications, and reporting.

**3. Real-World Applications**

I am particularly interested in applying data science to environmental challenges, territorial intelligence, and sustainable development.

---

## 📚 Currently Learning & Exploring

- Advanced Machine Learning and Statistical Learning.
- Spatial Statistics and Geospatial Modeling.
- Remote Sensing and Earth Observation.
- Model Interpretability and Uncertainty Estimation.
- Scalable Data Science Applications.

---

## 📊 GitHub Statistics

<p align="center">
  <img height="165" src="https://github-readme-stats.vercel.app/api?username=walidkarbal22&show_icons=true&theme=tokyonight&hide_border=true&rank_icon=github" alt="Walid's GitHub statistics"/>
  <img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=walidkarbal22&layout=compact&theme=tokyonight&hide_border=true&langs_count=8" alt="Most used programming languages"/>
</p>

<p align="center">
  <img src="https://streak-stats.demolab.com?user=walidkarbal22&theme=tokyonight&hide_border=true" alt="GitHub contribution streak"/>
</p>

---

## 🤝 Let's Connect

I am interested in collaborating on projects involving:

- Data Science and Applied Statistics.
- Geospatial AI and Remote Sensing.
- Environmental Intelligence.
- Machine Learning Applications.
- Data-Driven Decision Support Systems.

Feel free to explore my repositories, try my applications, and connect with me!

<p align="center">
  <a href="https://github.com/walidkarbal22">
    <img src="https://img.shields.io/badge/GitHub-walidkarbal22-181717?style=for-the-badge&logo=github" alt="GitHub profile"/>
  </a>
  <a href="https://github.com/walidkarbal22/symbiose-tta">
    <img src="https://img.shields.io/badge/Featured%20Project-SYMBIOSE--TTA-168B50?style=for-the-badge&logo=github" alt="Featured project"/>
  </a>
</p>

<p align="center">
  <i>Building with data. Thinking statistically. Solving real-world problems.</i>
</p>
