# AI/ML Learning Journey 🚀

Hands-on projects from my structured path into AI and machine learning, built from the perspective of a **Senior Technical Program Manager** who has shipped AI features at Snowflake and Amazon and wants to go deeper on the data and model side.

## 👋 About me
I'm **Sumana Sathyanarayana**, a Technical Program Manager with 12+ years of experience delivering AI, cloud, and device programs. At Snowflake I enabled AI features in regulated, air-gapped, and sovereign cloud environments. At Amazon I drove audio/video launches and LLM-based quality evaluations for Ring and Astro devices.

This repo is where I build hands-on fluency in the tools my engineering partners use every day: Python, data analysis, ML, and GenAI.

🔗 [LinkedIn](https://www.linkedin.com/in/sumana-sathyanarayana-scpd-pmp-csm/)

## 📚 Projects

| Week | Focus area | Project | Skills | Status |
|---|---|---|---|---|
| 1 | 📊 Data Analytics | [How Songs Changed Over the Decades](week1/) | Python, Pandas, NumPy, Seaborn | ✅ Complete |
| 2 | 🤖 Machine Learning (Classification) | [Will This Loan Default?](week2/) | Python, scikit-learn, Logistic Regression, Random Forest | ✅ Complete |
| 3 | 🏥 Explainable ML | [Who Will Be Readmitted to Hospital?](week3/) | XGBoost, SHAP, feature engineering, fairness check | ✅ Complete |
| 4 | 🚀 ML Deployment | Salary Prediction App | Streamlit, SHAP | ⚪ Planned |
| 5 | ✨ GenAI and RAG | Research Paper Assistant | LLM APIs, prompting, embeddings, vector search | ⚪ Planned |
| 6 | 💡 GenAI Applications | Resume Skill Matcher | LLM apps, document parsing | ⚪ Planned |
| 7 | 🧠 AI Agents | Meeting Assistant | Agents, tool use, APIs, memory | ⚪ Planned |
| 8 | 🏆 Capstone: ML + GenAI + Agents | Smart Career Advisor | End-to-end ML, LLMs and agents | ⚪ Planned |

### Week 1: How Songs Changed Over the Decades

[![Week 1 overview](week1/week1_overview.png)](week1/)

Exploring **32K+ Spotify tracks** to see how genres, song length, energy, and danceability have shifted since the 1970s.

**What I practiced:**
- **Data profiling:** shape, types, missing values, summary stats
- **Anomaly investigation:** traced suspicious zero values (tempo = 0) to a single 4-second non-song clip
- **Cleaning:** duplicates, date parsing, unit conversion
- **Aggregation:** `groupby`, `crosstab`, NumPy vectorization
- **Visualization:** trends by year, genre mix by decade, features by popularity

🔗 [Interactive dashboard](https://sumanas-ai-ml-tpm.github.io/ai-ml-learning/week1/) · 📓 [Open the notebook](week1/Week1_Music_Pandas.ipynb)

### Week 2: Will This Loan Default?

[![Week 2 overview](week2/week2_overview.png)](week2/)

A classifier that flags risky loans, with the model and threshold chosen by business cost. Logistic Regression caught **58 of 75** defaults in the test set.

🔗 [Interactive dashboard](https://sumanas-ai-ml-tpm.github.io/ai-ml-learning/week2/) · 📓 [Open the notebook](week2/Week2_Loan_Default_ML.ipynb)

### Week 3: Who Will Be Readmitted to Hospital?

[![Week 3 overview](week3/week3_overview.png)](week3/)

A model that flags diabetes patients likely to return to hospital within 30 days, built on **101,766** messy, real hospital stays. On patients it had never seen, it caught **1,412 of 2,334** returns (60.5%).

**What I practiced:**
- **Messy data:** columns up to 97% blank, hidden missing values, hundreds of diagnosis codes
- **Preventing leakage:** split by patient, so nobody is in two sets
- **Imbalance:** weighted models, judged on recall and precision instead of accuracy
- **Explainability and fairness:** SHAP, plus recall compared across racial groups

🔗 [Interactive dashboard](https://sumanas-ai-ml-tpm.github.io/ai-ml-learning/week3/) · 📓 [Open the notebook](week3/Week3_Hospital_Readmissions.ipynb)

## 🛠️ Tools
**Python** (language) · **Google Colab** & **Jupyter** (notebooks) · **GitHub** (version control & hosting) · **Pandas** (data tables) · **NumPy** (fast math) · **Seaborn** & **Matplotlib** (charts) · **Plotly** (interactive dashboards) · **scikit-learn** & **XGBoost** (machine learning) · **SHAP** (model explanations)

### Why I use Google Colab
- **Zero setup:** runs in the browser with Pandas, NumPy, PyTorch and TensorFlow already installed
- **Free cloud hardware:** GPUs and TPUs for training ML models, even from a basic laptop
- **Easy sharing:** notebooks save to Google Drive and can be shared by link for comments or co-editing
- **Built-in AI help:** Gemini can generate, explain and debug code inside the notebook
- **Code + narrative together:** live code, charts and notes in one document
- **Direct GitHub sync:** File → Save a copy in GitHub publishes notebooks straight to this repo

## 🎯 Why a TPM is doing this
The best TPMs on AI programs understand the data and model trade-offs their teams face. This repo is how I close that gap: by doing the work myself, one project at a time.
