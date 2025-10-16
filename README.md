<!-- 1️⃣ Project Banner / Logo -->
<p align="center">
  <img src="/docs/banner.png" alt="Fake News Detection Banner" width="100%" />
</p>

<p align="center">
  <a href="#"><img alt="Python" src="https://img.shields.io/badge/python-3.8%2B-3776AB?logo=python&logoColor=white"></a>
  <a href="#"><img alt="scikit-learn" src="https://img.shields.io/badge/scikit--learn-1.x-F7931E?logo=scikitlearn&logoColor=white"></a>
  <a href="#"><img alt="Jupyter" src="https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white"></a>
  <a href="#"><img alt="Project Status" src="https://img.shields.io/badge/status-research/prototype-blue"></a>
  <a href="#-license"><img alt="License" src="https://img.shields.io/badge/license-not%20specified-lightgrey"></a>
</p>

# Fake News Detection

A practical machine learning project to classify news articles as fake or real using TF‑IDF features and multiple classifiers (Logistic Regression, Decision Tree, Gradient Boosting, Random Forest).

## Table of Contents
- [📖 About the Project](#-about-the-project)
- [🎬 Demo / Preview](#-demo--preview)
- [⚙️ Tech Stack](#️-tech-stack)
- [🚀 Features](#-features)
- [📦 Installation](#-installation)
- [🧠 Usage](#-usage)
- [🏗️ Architecture Overview](#️-architecture-overview)
- [🧩 API / CLI Reference](#-api--cli-reference)
- [📈 Roadmap](#-roadmap)
- [🤝 Contributing](#-contributing)
- [👥 Contributors / Credits](#-contributors--credits)
- [📜 License](#-license)
- [🌐 Links & Resources](#-links--resources)
- [⭐ Acknowledgements](#-acknowledgements)
- [⬆️ Back to Top](#️-back-to-top)

## 📖 About the Project
- What it does: Trains and evaluates models to automatically detect and classify news articles as fake or real.
- Why it exists: Misinformation spreads rapidly online; this project explores ML techniques to help flag suspect content.
- Who it’s for: Students, researchers, and practitioners exploring text classification, NLP pipelines, and model evaluation.

## 🎬 Demo / Preview
- Interactive evaluation and manual testing are available inside the notebook.
- Screenshots:
  - Not Fake News  
    <img src="https://github.com/kapilsinghnegi/Fake-News-Detection/assets/118688453/3d079c46-118a-4c53-a515-43b9146001c5" alt="Not a Fake News" width="60%" />
  - Fake News  
    <img src="https://github.com/kapilsinghnegi/Fake-News-Detection/assets/118688453/2f5262f7-801d-4293-824c-13c29fb97fed" alt="Fake News" width="60%" />

Optional assets:
- Short clip: `/docs/demo.gif`
- Notebook preview: `/docs/notebook-preview.png`

## ⚙️ Tech Stack
- Languages: Python 3.8+
- Libraries: scikit-learn, pandas, numpy, seaborn, matplotlib
- NLP: Regex-based text cleaning, `TfidfVectorizer` for feature extraction
- Notebook: Jupyter (.ipynb)

## 🚀 Features
- 🧹 Text preprocessing (lowercasing, punctuation/URL/digit removal)
- 🧮 TF‑IDF vectorization for sparse text features
- 🧪 Train/test split with consistent evaluation
- 🧱 Multiple classifiers: Logistic Regression, Decision Tree, Gradient Boosting, Random Forest
- 📊 Classification reports with precision, recall, F1
- ✍️ Interactive manual testing for custom input text

## 📦 Installation
1. Clone the repository:
   ```bash
   git clone <YOUR_REPO_URL>.git
   cd Fake-News-Detection
   ```

2. (Recommended) Create and activate a virtual environment:
   ```bash
   python -m venv .venv
   # Windows
   .\.venv\Scripts\activate
   # macOS/Linux
   source .venv/bin/activate
   ```

3. Install dependencies:
   ```bash
   pip install --upgrade pip
   pip install pandas numpy scikit-learn seaborn matplotlib jupyter
   ```
   Note: `re` is part of Python’s standard library; no installation needed.

4. Prepare the dataset:
   - Unzip `Datasets/datasets.zip`.
   - Ensure `Fake.csv` and `True.csv` are available. Place them in the project root or adjust the notebook paths accordingly.

## 🧠 Usage
- Launch the notebook:
  ```bash
  jupyter notebook "Fake News Detection using machine learning.ipynb"
  ```
- Follow the notebook cells to:
  - Load and explore the dataset.
  - Clean and preprocess text.
  - Fit TF‑IDF and train classifiers.
  - Evaluate metrics and run manual tests.

Example: Manual testing cell (inside the notebook)
```python
news = "Breaking: Major policy change announced by government."
manual_testing(news)
```

Advanced options:
- Adjust `train_test_split(test_size=0.25)` for different splits.
- Tune model hyperparameters (e.g., `RandomForestClassifier(n_estimators=300, max_depth=...)`).
- Replace `TfidfVectorizer()` with custom tokenization or n-gram settings.

## 🏗️ Architecture Overview
High-level workflow from raw text to prediction and evaluation.

```mermaid
flowchart TD
    A[Raw News Articles\n(Fake.csv, True.csv)] --> B[Preprocessing\nlowercase, strip HTML, remove URLs,\npunctuations, digits]
    B --> C[TF‑IDF Vectorizer\nfit/transform]
    C --> D[Train/Test Split]
    D --> E1[Logistic Regression]
    D --> E2[Decision Tree]
    D --> E3[Gradient Boosting]
    D --> E4[Random Forest]
    E1 --> F[Predictions + Classification Report]
    E2 --> F
    E3 --> F
    E4 --> F
    F --> G[Manual Testing\nsingle-text input]
```

Main components:
- Data ingestion: `Fake.csv`, `True.csv`
- Preprocessing: Regex-based cleaning
- Feature extraction: `TfidfVectorizer`
- Modeling: Multiple scikit-learn classifiers
- Evaluation: `classification_report`, accuracy

## 🧩 API / CLI Reference
- Not applicable. This project is currently notebook-driven.
- Consider adding a CLI wrapper (e.g., `python app.py --text "..."`) in the future.

## 📈 Roadmap
- [ ] Add `requirements.txt` and pinned versions
- [ ] Provide a reproducible script/CLI for training and inference
- [ ] Add cross-validation and hyperparameter search (Grid/Random/Bayes)
- [ ] Persist models and vectorizer (e.g., `joblib`) and add a simple API
- [ ] Improve preprocessing (stopwords, lemmatization)
- [ ] Evaluate advanced methods (n-grams, SVM, linear SVM)
- [ ] Explore transformer baselines (e.g., BERT)
- [ ] Add unit tests and CI workflow
- [ ] Add dataset documentation and provenance

## 🤝 Contributing
Contributions are welcome!
- Fork the repo and create a feature branch.
- Keep changes focused and documented.
- Open a pull request with a clear description and screenshots if UI/plots change.
- Be respectful and collaborative in code reviews.

If you plan substantial changes, please open an issue first to discuss scope.

## 👥 Contributors / Credits
- Yohannes Nigusse
- Project contributors: Add yourself via PR in `README.md` or a `CONTRIBUTORS.md`.

## 📜 License
No license file is currently provided. If you intend to share or reuse this code, please add a license (e.g., MIT, Apache-2.0) in a `LICENSE` file and update this section.

## 🌐 Links & Resources
- scikit-learn: https://scikit-learn.org/
- pandas: https://pandas.pydata.org/
- seaborn: https://seaborn.pydata.org/
- matplotlib: https://matplotlib.org/
- Jupyter: https://jupyter.org/

## ⭐ Acknowledgements
- Thanks to the open-source communities behind scikit-learn, pandas, seaborn, and matplotlib.
- Inspiration from common text classification patterns and public fake/real news datasets.

## ⬆️ Back to Top
[Back to Top ↑](#fake-news-detection)
