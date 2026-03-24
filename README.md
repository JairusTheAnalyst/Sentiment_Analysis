# Sentiment Analysis

A comprehensive sentiment analysis project demonstrating multiple approaches to sentiment classification using Python libraries.

## Contents

- **Sentiment_Analysis.ipynb** - Main Jupyter notebook with three different sentiment analysis methods

## Methods Covered

1. **VADER (Valence Aware Dictionary and sEntiment Reasoner)**
   - Excellent for social media and short texts
   - Rule-based approach with pre-built lexicon
   - Fast and lightweight

2. **TextBlob**
   - Simple and intuitive API
   - Good for general text analysis
   - Easy to understand for beginners

3. **Transformers (HuggingFace)**
   - State-of-the-art deep learning models
   - Provides superior accuracy
   - More computationally intensive

## Installation

```bash
pip install nltk textblob transformers torch scikit-learn pandas numpy matplotlib seaborn
```

## Usage

1. Open the notebook in Jupyter:
```bash
jupyter notebook Sentiment_Analysis.ipynb
```

2. Run all cells to see sentiment analysis results and visualizations

## Dataset

The notebook uses sample text data for demonstration purposes. You can replace with your own dataset.

## Key Insights

- **VADER** - Best for social media and informal text
- **TextBlob** - Good general-purpose solution
- **Transformers** - Best accuracy for production systems

## Visualizations

The notebook includes:
- Sentiment distribution charts for each method
- Score comparison plots
- Summary statistics and insights

## Requirements

- Python 3.7+
- Jupyter Notebook
- Libraries: nltk, textblob, transformers, torch, scikit-learn, pandas, numpy, matplotlib, seaborn

## Author

JairusTheAnalyst

## License

MIT
