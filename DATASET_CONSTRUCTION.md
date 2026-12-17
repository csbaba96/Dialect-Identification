# Dataset Construction and Preparation

## 1. Target Linguistic Varieties

The corpus focuses on three closely related Indo-Aryan linguistic varieties:

- Standard Hindi (HIN)
- Awadhi (AWA)
- Braj (BRA)

## 2. Data Sources

The composite corpus integrates independently collected regional textual resources with existing Indo-Aryan language identification datasets.

The resources include social media platforms, regional news portals, blogs, folk literature, literary archives, and publicly available linguistic resources associated with VarDial ILI research.

## 3. Annotation Methodology

A semi-automated annotation methodology is employed for independently collected textual resources using three complementary weak supervisory signals:

- Geographic metadata
- Lexical and morphological patterns
- Source-domain information

Existing linguistic resources contribute their available class labels, which are standardized to the three target categories.

## 4. Manual Validation

A stratified subset of 1,500 sentences was manually reviewed by three annotators to assess the reliability of the original annotation procedure.

| Parameter | Value |
|---|---:|
| Reviewed sentences | 1,500 |
| Samples per class | 500 |
| Corrected labels | 162 |
| Label correction rate | 10.8% |
| Label consistency rate | 89.2% |
| Cohen's Kappa | 0.86 |
| Fleiss' Kappa | 0.83 |

The manual validation represents a partial assessment of annotation reliability rather than complete human verification of the experimental corpus.

## 5. Dataset Preprocessing

The preprocessing pipeline incorporates text normalization, missing-value removal, label standardization, exact duplicate removal, class-wise sampling, and near-duplicate filtering.

Near-duplicate detection employs character-level TF-IDF representations with an n-gram range of (3, 5) and a cosine similarity threshold of 0.88.

## 6. Dataset Statistics

| Linguistic variety | Initial instances | Selected instances | Final instances |
|---|---:|---:|---:|
| Hindi | 19,737 | 10,000 | 9,986 |
| Awadhi | 12,297 | 8,500 | 8,466 |
| Braj | 19,576 | 9,200 | 9,168 |
| Total | 51,610 | 27,700 | 27,620 |

A total of 80 near-duplicate instances were removed from the sampled corpus before dataset partitioning.

## 7. Dataset Partitioning

The final corpus is divided into training, validation, and testing subsets using a stratified 70:15:15 distribution with a fixed random seed of 42.

## 8. Annotation Limitations

The use of weak supervisory signals may introduce annotation circularity, lexical dependency, and source-domain biases. Complete instance-level annotation provenance is unavailable, preventing retrospective quantification of individual supervisory signals.

Lexical-marker masking is incorporated as a complementary robustness analysis. However, it does not eliminate all potential annotation biases.

## 9. Existing Linguistic Resources

Ritesh Kumar et al. (2018). Automatic Identification of Closely-related Indian Languages: Resources and Experiments.

https://arxiv.org/abs/1803.09405

VarDial 2018 linguistic resources:

https://github.com/kmi-linguistics/vardial2018

The combined corpus is subject to the licensing and redistribution conditions of its constituent resources.
