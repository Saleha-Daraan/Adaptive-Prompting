
# Adaptive Prompting for Arabic Hate Speech Detection

An experimental study of confidence-controlled adaptive prompting for Arabic hate speech detection using Large Language Models (LLMs), with a comparative evaluation against static prompting strategies.

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![OpenAI](https://img.shields.io/badge/OpenAI-412991?style=flat-square&logo=openai&logoColor=white)
![GPT-4.1-mini](https://img.shields.io/badge/GPT--4.1--mini-00897B?style=flat-square)
![Hugging Face](https://img.shields.io/badge/Hugging_Face-FFD21E?style=flat-square&logo=huggingface&logoColor=black)
![Arabic NLP](https://img.shields.io/badge/Arabic_NLP-397DE0?style=flat-square)
![LLMs](https://img.shields.io/badge/LLMs-7454C6?style=flat-square)
![Prompt Engineering](https://img.shields.io/badge/Prompt_Engineering-D97706?style=flat-square)
![Adaptive Prompting](https://img.shields.io/badge/Adaptive_Prompting-00897B?style=flat-square)
![Developed](https://img.shields.io/badge/Developed-2026-7454C6?style=flat-square)

## Project Overview

Arabic hate speech detection presents several challenges due to linguistic diversity, dialectal variations, implicit expressions, sarcasm, and contextual ambiguity.

This project investigates an adaptive prompting framework that dynamically adjusts prompt complexity based on model confidence and prediction consistency.

Instead of applying a fixed prompting strategy to every input, the framework progressively escalates uncertain cases through multiple prompting stages.

The experiments use GPT-4.1-mini without additional model fine-tuning.

## Research Objectives

- Investigate adaptive prompting for Arabic hate speech detection.
- Evaluate false positive rates and classification performance.
- Analyze prediction confidence and consistency.
- Investigate robustness across different data sources, domains, and tasks.
- Evaluate the trade-off between classification performance and computational cost.


The framework consists of three progressive prompting stages.
### Stage 1 — Lightweight Prompting
### Stage 2 — Context-Rich Prompting
### Stage 3 — Few-Shot Reasoning

## Experimental Configuration
| Parameter | Value |
|---|---|
| Language Model | GPT-4.1-mini |
| Main Inference Temperature | 0.0 |
| Consistency Temperature | 0.2 |
| Consistency Runs | 3 |
| Consistency Threshold | 0.67 |
| Maximum Output Tokens | 300 |
| Dataset Sampling Seed | 42 |
| Concurrent API Calls Limit | 10 |
| Inference Method | Asynchronous |

### Confidence Thresholds

Class-specific confidence thresholds are used to control prediction acceptance and escalation.

| Classification | Stage 1 | Stage 2 |
|---|---:|---:|
| Hate Speech | 0.75 | 0.65 |
| Non-Hate Speech | 0.90 | 0.85 |

## Prompting Strategies

The adaptive framework is evaluated against three static prompting baselines.

| Strategy | Description |
|---|---|
| Adaptive Prompting | Dynamic escalation based on confidence and consistency |
| Static Lightweight | Fixed concise classification prompt |
| Static Context-Rich | Fixed prompt with contextual instructions |
| Static Few-Shot | Fixed prompt with illustrative examples |
All strategies use the same underlying language model.

## Datasets

### Arabic Hate Speech Superset
A collection of Arabic hate speech datasets available through Hugging Face.
The experiments use samples from:
- L-HSAB
- OSACT
- T-HSAB
- Let-Mi
A balanced evaluation subset of 2,000 samples was constructed.

| Class | Samples |
|---|---:|
| Hate Speech | 1,000 |
| Non-Hate Speech | 1,000 |
| Total | 2,000 |

Dataset: [Arabic Hate Speech Superset](https://huggingface.co/datasets/manueltonneau/arabic-hate-speech-superset)

### SANAD Dataset

SANAD is an Arabic news dataset used to investigate the adaptability of the prompting framework beyond social media hate speech detection.

- Task: Multiclass Arabic topic classification.
- Domain: Arabic news articles.
- Categories: Culture, Finance, Medical, Politics, Religion, Sports, and Technology.

Dataset: [SANAD on Kaggle](https://www.kaggle.com/datasets/haithemhermessi/sanad-dataset)

## Evaluation Metrics

### Classification Performance

- Accuracy
- Balanced Accuracy
- Precision
- Recall
- Specificity
- Macro-F1
- Micro-F1
- False Positive Rate (FPR)
- False Discovery Rate (FDR)
- Confusion Matrix

### Confidence and Reliability

- Expected Calibration Error (ECE)
- Brier Score
- Confidence-Accuracy Correlation
- Prediction Consistency
- Abstention Rate
- Acceptance Rate

### Computational Efficiency

- Average Reasoning Calls
- Total API Calls
- Escalation Rate
- Stage Distribution

## Experimental Results

### RQ1 — Classification Performance

| Method | Balanced Accuracy | Macro-F1 | FPR |
|---|---:|---:|---:|
| Adaptive | **76.00%** | **75.89%** | 30.80% |
| Static Lightweight | 74.85% | 74.85% | 25.20% |
| Static Context-Rich | 73.18% | 73.07% | **20.30%** |
| Static Few-Shot | 74.04% | 73.91% | 32.90% |

Adaptive prompting achieved the highest reported Macro-F1 and balanced accuracy, while Static Context-Rich prompting achieved the lowest false positive rate.

### RQ2 — Implicit and Explicit Hate Speech Detection

| Method | Implicit Hate Recall | Explicit Hate Recall |
|---|---:|---:|
| Adaptive | **72.09%** | **99.74%** |
| Static Lightweight | 59.28% | 99.49% |
| Static Context-Rich | 46.22% | 98.72% |
| Static Few-Shot | 70.56% | 97.44% |

Adaptive prompting achieved the highest reported recall for both implicit and explicit hate speech.

The implicit and explicit subsets are based on LLM-generated hate-type annotations.

### RQ3 — Cross-Domain and Cross-Task Evaluation

The SANAD experiments evaluate whether the adaptive prompting framework can be applied to a different Arabic text classification task.

The evaluation includes:

- Multiclass classification performance.
- Per-category F1-score.
- Worst-group and best-group performance.
- Performance variation across categories.
- Prediction consistency and robustness.

## Ablation Study

Three configurations were investigated to evaluate the contribution of confidence and consistency mechanisms.

| Configuration | Description |
|---|---|
| A | Verbal Confidence Only |
| B | Prediction Consistency Only |
| C | Combined Adaptive Framework |

### Ablation Results

| Configuration | Macro-F1 | ECE | Brier Score | Abstention Rate |
|---|---:|---:|---:|---:|
| A | 75.51% | 0.1507 | 0.2023 | 7.60% |
| B | 75.52% | 0.1543 | 0.2101 | 2.15% |
| C | **75.59%** | **0.1427** | **0.1995** | **0.00%** |

The combined adaptive configuration achieved lower reported calibration error and abstention rate than the individual confidence and consistency configurations.

## Computational Complexity Analysis

| Method | Estimated API Calls | Average Calls per Sample |
|---|---:|---:|
| Static Lightweight | 2,000 | 1.000 |
| Static Context-Rich | 2,000 | 1.000 |
| Static Few-Shot | 2,000 | 1.000 |
| Adaptive | 7,512 | 3.756 |

### Adaptive Stage Distribution

| Stage | Samples | Percentage |
|---|---:|---:|
| Stage 1 | 1,586 | 79.3% |
| Stage 2 | 144 | 7.2% |
| Stage 3 | 270 | 13.5% |

The adaptive framework achieved an estimated 46.3% reduction in API calls compared with its worst-case escalation scenario.

However, it requires more API calls than single-stage static prompting.


## Experimental Visualizations

### Classification Performance

![Classification Performance](figures/rq1_analysis.png)

### Implicit and Explicit Hate Speech Detection

![Implicit and Explicit Hate Speech Detection](figures/rq2_analysis.png)

## Technologies
- Python
- OpenAI API
- GPT-4.1-mini
- Hugging Face Datasets
- KaggleHub
- Scikit-learn
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Asyncio
- Google Colab
- Jupyter Notebook


