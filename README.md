# Exercises from *Python Machine Learning By Example*

My solutions to the hands-on exercises from the book **Python Machine Learning By Example** by Yuxi (Hayden) Liu (Packt Publishing). Each exercise is implemented as a Jupyter notebook so the code, the output and short explanations stay together.

> **Disclaimer:** This is an independent, educational repository. It is not affiliated with the author or Packt. The book's text and original code belong to their respective owners; this repo contains only my own solutions and notes.

## Contents

The notebooks follow the chapter order of the book.

| Chapter | Topic | Notebook(s) |
|---------|-------|-------------|
| 1 | Getting started with machine learning and Python | `<notebook-name>.ipynb` |
| 2 | Exploring text data (e.g. 20 Newsgroups) | `<notebook-name>.ipynb` |
| 3 | Clustering and topic modeling (NMF, LDA, t-SNE) | `<notebook-name>.ipynb` |
| ... | ... | ... |

*(Replace the placeholders above with the actual folders/notebooks in this repo.)*

## Getting started

### Prerequisites

- Python 3.9 or newer
- Jupyter Notebook or JupyterLab

### Installation

```bash
git clone https://github.com/BenyaminTo/Exercises-from-the-book-on-Python-Machine-Learning-by-example.git
cd Exercises-from-the-book-on-Python-Machine-Learning-by-example

python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate

pip install numpy pandas matplotlib scikit-learn nltk jupyter
```

Depending on the chapter, you may also need `tensorflow`/`keras`, `torch`, `gymnasium`, or other libraries. Each notebook lists its imports at the top.

### Running the notebooks

```bash
jupyter notebook
```

Open any `.ipynb` file and run the cells from top to bottom.

## Repository structure

```
.
├── ChapterXX/          # Notebooks grouped by chapter (adjust to your layout)
├── README.md
└── requirements.txt    # Optional: pinned dependencies
```

## Topics covered

- Text analysis and preprocessing
- Clustering and topic modeling
- Classification (Naïve Bayes, SVM, tree-based models, logistic regression)
- Regression for prediction tasks
- Neural networks and deep learning
- Reinforcement learning basics
- Best practices for training, evaluation and deployment

## Reference

Liu, Yuxi (Hayden). *Python Machine Learning By Example*. Packt Publishing.
Official code repository: https://github.com/PacktPublishing

## Contributing

Suggestions and corrections are welcome. Please open an issue or submit a pull request.

## License

Add a license of your choice (e.g. MIT) and state it here.

## Author

[BenyaminTo](https://github.com/BenyaminTo)
