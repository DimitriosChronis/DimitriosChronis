## Dimitrios Chronis

**Civil Engineer · Quantitative Risk Researcher · RICS Student Member**
National Technical University of Athens (NTUA) · Athens, Greece

[![ORCID](https://img.shields.io/badge/ORCID-0009--0001--9557--4175-brightgreen?style=flat&logo=orcid)](https://orcid.org/0009-0001-9557-4175)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Dimitrios%20Chronis-0077B5?style=flat&logo=linkedin)](https://www.linkedin.com/in/dimitrios-chronis/)
[![Email](https://img.shields.io/badge/Email-dim.chronis.eng%40gmail.com-D14836?style=flat&logo=gmail)](mailto:dim.chronis.eng@gmail.com)

---

### Research

**Construction Cost-Risk Research Suite** — a seven-paper, first-author research programme on quantitative construction cost risk: copula-based tail dependence, commodity-transmission networks, LSTM crisis early-warning, and portfolio-level risk monitoring on public procurement data. **One paper published Open Access** (*Construction Management and Economics*, 44(12), 1086–1106, Taylor & Francis) **and one in press** (*Journal of Computing in Civil Engineering*, ASCE); four further papers under peer review and one in development.

[![Repository](https://img.shields.io/badge/Code-construction--risk--suite-181717?style=flat&logo=github)](https://github.com/DimitriosChronis/construction-risk-suite)

**Global Commodity Transmission to European Construction Cost Inflation: A Vine Copula Network Topology and System VARX Analysis**
*Published (Open Access), Construction Management and Economics, 44(12), 1086–1106 · DOI: [10.1080/01446193.2026.2732227](https://doi.org/10.1080/01446193.2026.2732227)*

A two-layer dependence analysis of five Greek construction price indices against five US commodity benchmarks (299 monthly observations, 2000–2024): a ten-dimensional R-vine copula identifies **US Fuel PPI as the dominant contemporaneous hub**, while a system VARX shows that bilateral specifications **overstate** matched-channel transmission (Steel FEVD 22.2% → 13.5%) and that for Fuel/Energy and PVC the transmission operates through **cross-material spillovers**. Transmission lags of 1–4 months give cost engineers actionable procurement lead time; the revised P95 contingency for a EUR 2.3M reference project is **EUR 28,510 (1.24%)** versus a EUR 45,174 textbook benchmark.

**Real-Time Crisis-Regime Detection for Construction Fuel and Energy Costs: An Explainable LSTM Early-Warning Agent**
*In press, Journal of Computing in Civil Engineering (ASCE) · DOI: [10.1061/JCCEE5/CPENG-8417](https://doi.org/10.1061/JCCEE5/CPENG-8417)*

An automated early-warning pipeline that classifies Greek construction fuel/energy cost crisis regimes two months ahead using only public US Producer Price Index series as leading indicators. A five-seed LSTM ensemble with strictly point-in-time (leak-free) crisis labels attains **AUC = 0.908** out-of-sample; SHAP explainability reveals regime-dependent feature importance, and eight probability-driven procurement rules save **EUR 2.35M over a 72-month simulation** versus a static baseline.

**Copula-Based Tail Risk in Construction Cost Overruns**
*Under review — full title and journal withheld during double-blind peer review*

Standard industry risk models assume Gaussian dependence between construction material prices — a structural flaw with zero upper tail dependence that underestimates capital requirements during crises. Using 24 years of Greek ELSTAT data and 100,000 Monte Carlo simulations with Gumbel copulas (Marshall–Olkin sampler, bootstrap CIs, R-vine cross-check), the study quantifies a **hidden P85 contingency gap of EUR 8,133 (base case) to EUR 44,461 (stress scenario)** on a EUR 2.3M reference project over 24 months — equivalent to **7–11% of contractor net profit in the base case and 39–60% under stress**.

---

### Academic Service

- **Peer Reviewer** — *Journal of Computing in Civil Engineering* (ASCE)
- **Peer Reviewer** — *Automation in Construction* (Elsevier)

---

### Computational Projects

| Project | Method | Output |
| :--- | :--- | :--- |
| **Commodity Transmission Network** (Published, T&F) | 10-D R-vine copula · system VARX · block-exogeneity | US Fuel PPI hub · 1–4M procurement lead times |
| **LSTM Early-Warning Agent** (In press, ASCE) | 5-seed LSTM ensemble · SHAP · walk-forward validation | Crisis detection AUC 0.908 · EUR 2.35M simulated savings |
| **Tail Risk Engine** (Paper) | Gumbel Copula · Marshall–Olkin sampler · Bootstrap CI | P85 gap EUR 8,133 (base) – 44,461 (stress) |
| **Seismic Fragility Analysis** | Non-linear time history · 500+ runs | Probabilistic collapse curves |
| **Credit Risk Modeling** (JPMorgan Forage) | Dynamic programming · FICO quantization | PD estimation · loan book analysis |
| **Structural Anomaly Detection** | Isolation Forest · OpenCV | Automated SHM pipeline |

---

### Stack

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat&logo=pytorch&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat&logo=numpy&logoColor=white)
![SciPy](https://img.shields.io/badge/SciPy-8CAAE6?style=flat&logo=scipy&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat&logo=pandas&logoColor=white)
![Scikit-Learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat&logo=scikit-learn&logoColor=white)
![MATLAB](https://img.shields.io/badge/MATLAB-ED1C24?style=flat&logo=mathworks&logoColor=white)
![Revit](https://img.shields.io/badge/Autodesk%20Revit-BB0000?style=flat&logo=autodesk&logoColor=white)

---

### Education & Certifications

- **NTUA** - Diploma in Civil Engineering (Integrated M.Eng.), Expected 2028
- **RICS** - Student Member · Royal Institution of Chartered Surveyors
- **Università Bocconi** - Financing and Investing in Infrastructure
- **Yale University** - American Contract Law I
- **Columbia University** - Construction Management Specialization
- **IBM** - Data Analysis & Visualization (Certified)

*Valedictorian (19.9/20) · Eurobank Scholarship · G.A. Mavroulias Foundation Scholarship*

---

### Experience

**CHRONIS GROUP** - R&D Lead & Commercial Manager *(Sept 2023 – Present)*
Engineering, construction & real-estate development firm (est. 1996). Founded the firm's technology & research function. Public-works engagements: quantity surveying, contract administration & probabilistic risk assessment on a €15M+ public infrastructure programme · Commercial delivery of residential & PV projects (€2M+) · First production pilot of Chronos Risk (live commodity data → EUR-denominated procurement alerts)

**CERN** - HSSIP Engineering Intern *(Sept 2021)*
Top 25 nationwide · Particle detection systems · Computational safety simulations
