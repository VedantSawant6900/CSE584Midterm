# Which LLM Wrote This? Source Identification for LLM Completions

Penn State CSE 584 (Machine Learning) midterm project.

## Task

Give several large language models the same truncated sentence `xi` (for example, "Yesterday I went") and let each one complete it with `xj` (for example, "to Costco and purchased a floor cleaner."). Given an `(xi, xj)` pair, the classifier predicts which LLM wrote the completion.

## Dataset

I generated completions from five model families: **LLaMA, GPT-J, Pythia, OPT, and BLOOM**.

- 12,944 samples in `dataset.csv`, balanced across the 5 classes (about 2,589 each)
- 70% for training and 30% for validation
- Random guessing would score 20%

## Results

| Model | Validation accuracy |
|---|---|
| Fine-tuned BERT (`bert-base-uncased`) | **40.3%** |
| BERT with other learning rates and batch sizes | 37.0% |
| LSTM built from scratch | 22.0% |

BERT reached about twice the chance rate and beat the LSTM by a wide margin. Both models overfit: the LSTM reached 82% training accuracy, and a 5-fold cross-validation run reached 92% training accuracy, while validation accuracy stayed low. Dropout raised the LSTM from about 25% to 30% in the report's runs. More data is the main next step. The full analysis, including per-class metrics and the confusion matrix, is in [`Vedant_Sawant_Midterm_Report.pdf`](Vedant_Sawant_Midterm_Report.pdf).

## Repository layout

```
.
├── DeepLearningBertClassifier.ipynb     # best model: fine-tuned BERT (40.3%)
├── HyperParameterTestClassifier.ipynb   # BERT with other learning rates and batch sizes
├── DeepLearningClassifier.ipynb         # LSTM classifier built from scratch
├── bloom.ipynb, gptj.ipynb, llama.ipynb,
│   opt.ipynb, pythia.ipynb              # generate completions (xj) for each model
├── xi.txt                               # the truncated prompts (xi)
├── dataset.csv                          # final labeled dataset
├── Dataset/, Miscellaneous/             # intermediate files from dataset creation
├── Vedant_Sawant_Midterm_Report.pdf     # project report
└── requirements.txt
```

## Run it

Use Python 3.8 or later:

```bash
pip install -r requirements.txt
```

`dataset.csv` is already built, so to reproduce the results, run the cells in `DeepLearningBertClassifier.ipynb` or `DeepLearningClassifier.ipynb`. To rebuild the dataset, run the five generation notebooks first.
