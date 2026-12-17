# Dialect Identification in Closely Related Indian Languages

### A Transformer-Based Approach Using Low-Resource Regional Corpora

## Overview

This repository provides the experimental resources and implementation associated with the research study on automatic identification of three closely related Indo-Aryan linguistic varieties: Standard Hindi, Awadhi, and Braj.

The study investigates the effectiveness of conventional machine learning, sequential neural networks, and multilingual transformer architectures for fine-grained linguistic classification. It additionally examines annotation reliability, statistical significance, linguistic interpretability, and sensitivity to dialect-specific lexical markers.

## Authors

- Dr. Sandeep Kumar
- Samridhi Dev

## Research Contributions

- Construction of a composite Indo-Aryan linguistic corpus.
- Integration of independently collected regional textual resources and existing linguistic datasets.
- Semi-automated annotation and partial human validation.
- Character-level similarity-based near-duplicate removal.
- Comparative evaluation of six classification architectures.
- Five-fold cross-validation and pairwise McNemar significance testing.
- SHAP-based linguistic interpretability.
- Lexical-marker masking and robustness analysis.

## Dataset Description

The composite dataset integrates regional textual resources, including social media, regional news portals, blogs, folk literature, and existing Indo-Aryan language identification resources associated with VarDial research.

The initial dataset comprises 51,610 labeled instances. Following class-wise sampling, normalization, and duplicate removal, the final experimental corpus contains 27,620 sentences.

| Linguistic variety | Label | Final instances |
|---|---|---:|
| Standard Hindi | HIN | 9,986 |
| Awadhi | AWA | 8,466 |
| Braj | BRA | 9,168 |
| Total | | 27,620 |

### Dataset Partitioning

| Partition | Instances | Percentage |
|---|---:|---:|
| Training | 19,334 | 70% |
| Validation | 4,143 | 15% |
| Testing | 4,143 | 15% |

The dataset contains two principal attributes:

- TEXT: Input textual sentence.
- Label: Corresponding linguistic category.

## Implemented Models

1. Multinomial Naïve Bayes
2. Random Forest
3. Support Vector Machine (TF-IDF)
4. Bidirectional LSTM with Attention
5. IndicBERT (Fine-Tuned)
6. XLM-RoBERTa (Fine-Tuned)

## Experimental Results

| Model | Accuracy (%) | Macro F1 (%) | ROC-AUC |
|---|---:|---:|---:|
| Naïve Bayes | 88.99 | 88.92 | 0.9783 |
| Random Forest | 84.96 | 84.83 | 0.9569 |
| SVM | 90.78 | 90.72 | 0.9805 |
| BiLSTM-Attention | 95.44 | 95.43 | 0.9958 |
| IndicBERT | 90.68 | 90.59 | 0.9801 |
| **XLM-R** | **97.20** | **97.14** | **0.9971** |

XLM-R achieves the highest classification performance among the evaluated models, with a five-fold cross-validation macro F1-score of 96.76 ± 0.13%.

These results correspond to the adopted three-class experimental protocol and are not directly comparable with the official five-class VarDial ILI benchmark.

## Explainability and Robustness

SHAP-based feature attribution is employed to investigate token-level contributions to IndicBERT predictions. Lexical-marker masking is additionally performed on 500 test sentences to examine sensitivity to selected dialect-associated expressions.

The masking experiment produces an overall accuracy reduction of 1.60 percentage points. These findings provide preliminary evidence of robustness to the selected lexical markers without establishing complete independence from annotation-induced biases.

## Implementation and Reproducibility

The implementation is provided as a Python-based Jupyter Notebook covering:

- Dataset loading and preprocessing
- Duplicate and near-duplicate removal
- Stratified dataset partitioning
- Feature extraction
- Machine learning model training
- Neural network training
- Transformer fine-tuning
- Performance evaluation
- Cross-validation
- Statistical significance testing
- SHAP explainability
- Lexical-marker masking
- Experimental visualization

The notebook can be executed using Jupyter Notebook, Google Colab, or a compatible Python environment. GPU acceleration is recommended for neural model training and transformer fine-tuning.

## Limitations

The corpus contains partially validated annotations and incomplete instance-level source provenance. Random stratified partitioning does not guarantee source independence. The final experimental test set has not been independently established as a fully human-verified benchmark.

Consequently, the reported results should be interpreted within the adopted experimental setting.

## Ethical Considerations and Data Usage

This research focuses on sentence-level linguistic variety identification rather than individual identification or demographic profiling.

The corpus incorporates publicly accessible textual resources and existing linguistic datasets. Users must comply with applicable copyright, privacy, licensing, and source-specific redistribution requirements.

## Citation

If you use this repository in your research, please cite:

Sandeep Kumar and Samridhi Dev. Dialect Identification in Closely Related Indian Languages: A Transformer-Based Approach Using Low-Resource Regional Corpora. Manuscript under revision, ACM Transactions on Asian and Low-Resource Language Information Processing.

The final publication details and DOI will be updated following publication.

## Acknowledgements

The authors acknowledge the developers of existing Indo-Aryan language identification resources, the VarDial research community, and the open-source machine learning and natural language processing communities.
