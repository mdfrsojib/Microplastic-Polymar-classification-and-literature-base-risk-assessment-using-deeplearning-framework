# Microplastic-Polymar-classification-and-literature-base-risk-assessment-using-deeplearning-framework
Deep learning-based microplastic polymer identification using comparative CNN, Vision Transformer, and Hybrid CNN–ViT models, with explainability, uncertainty analysis, and literature-based environmental harmfulness assessment.
# Explainable and Uncertainty-Aware Microplastic Polymer Identification

A deep learning research project for identifying microplastic polymers from microscopy images through comparative evaluation of CNN, Vision Transformer (ViT), and Hybrid CNN–ViT architectures.

The project investigates model performance, explainability, prediction uncertainty, and literature-based environmental harmfulness assessment.

## Research Overview

Microplastic identification is an important task in environmental research. This project explores deep learning approaches to classify microplastic microscopy images into different polymer categories.

The research focuses on comparing individual deep learning architectures and hybrid feature-fusion approaches while investigating how explainability and uncertainty estimation can support more transparent predictions.

### Research Objectives

- Classify microplastic microscopy images into polymer categories.
- Compare CNN-based and Transformer-based architectures.
- Investigate hybrid CNN–ViT feature fusion.
- Analyze model performance using standard classification metrics.
- Explore explainability using Grad-CAM and Vision Transformer attention visualization.
- Investigate prediction uncertainty and reliability.
- Associate identified polymer categories with literature-based environmental harmfulness information.

## Dataset

**Primary Dataset:** Rermborirak et al. (2025) Microplastic Dataset.

The dataset contains microscopy images belonging to six polymer categories:

- ABS — Acrylonitrile Butadiene Styrene
- Nylon
- PE — Polyethylene
- PET — Polyethylene Terephthalate
- PS — Polystyrene
- PVC — Polyvinyl Chloride

**Dataset source:** [Rermborirak et al. Microplastic Dataset](https://github.com/sombsuk/dataset_microplastic)

Please refer to the original dataset repository and its license or usage conditions before redistributing any dataset files.

## Models Evaluated

The research investigates the following architectures:

| Model | Description |
|---|---|
| ResNet50 | CNN-based classification |
| ViT-B/16 | Vision Transformer-based classification |
| EfficientNet-B0 | Efficient CNN baseline |
| Hybrid CNN–ViT | Combined CNN and Transformer features |

Feature concatenation is investigated as a hybrid feature-fusion approach.

## Experimental Results

The following results are from the current reported test experiments. Hybrid CNN–ViT validation accuracy is shown separately because its corresponding test metrics are not included here.

| Model | Test Accuracy | Balanced Accuracy | Macro F1-score | ROC-AUC |
|---|---:|---:|---:|---:|
| ResNet50 | 93.84% | 93.51% | 92.31% | 99.47% |
| ViT-B/16 | 96.94% | 95.45% | 95.79% | 99.74% |
| EfficientNet-B0 | 94.26% | 92.63% | 92.42% | 99.45% |
| Hybrid CNN–ViT | Not reported | Not reported | Not reported | Not reported |

**Hybrid CNN–ViT validation accuracy:** 96.20%.

These are experimental results from the current study, not guaranteed results for other datasets or environments.

## Explainable AI

The project investigates visual explanation techniques to understand model predictions.

- **Grad-CAM:** Highlights image regions that influence CNN-based predictions.
- **Vision Transformer Attention:** Visualizes image patches receiving attention from the Transformer.

These visualizations support model interpretation but do not independently establish that a prediction is scientifically correct.

## Uncertainty and Environmental Assessment

The research investigates prediction reliability through uncertainty estimation and, where implemented, probability calibration and uncertainty-based selective classification.

The environmental assessment is literature-based. After polymer identification, the predicted polymer category can be associated with an existing literature-based environmental Harmfulness Score.

This project does not directly predict human toxicity or health effects from microscopy images.

## Technologies

The exact libraries and versions used should be documented alongside the implementation. The project is based on deep learning and computer vision methods.

## Repository Structure

The repository structure will depend on the final implementation. A suggested organization is:

```text
microplastic-polymer-identification/
│
├── data/
│   └── README.md
│
├── notebooks/
│   ├── data_exploration.ipynb
│   ├── model_training.ipynb
│   └── model_evaluation.ipynb
│
├── src/
│   ├── data_preprocessing/
│   ├── models/
│   ├── training/
│   ├── evaluation/
│   └── explainability/
│
├── results/
│   ├── figures/
│   └── tables/
│
├── requirements.txt
├── README.md
└── .gitignore
```

This is a suggested structure; adjust it to match the actual code.

## Reproducibility

To reproduce the experiments, users should:

1. Set up the required Python environment.
2. Obtain the dataset from its original source.
3. Apply the documented preprocessing and data-splitting procedure.
4. Train the selected models.
5. Evaluate the models using the reported metrics.
6. Generate explainability and uncertainty analyses where supported by the implementation.

Installation commands and exact execution instructions will be added after the project dependencies and scripts are finalized.

## Research Scope and Limitations

- The primary task is image-based microplastic polymer classification.
- Model performance depends on dataset quality, preprocessing, and data-splitting strategy.
- Explainability visualizations indicate model attention or influential regions; they are not proof of causal reasoning.
- Environmental harmfulness information is based on literature and polymer-level association, not direct toxicity prediction.
- Independent cross-dataset validation is important for assessing generalization.

## Citation

If you use this project in academic work, please cite the original dataset and the relevant research publications used in the implementation.

**Dataset reference:** Rermborirak et al. (2025), Microplastic Dataset.

Additional research references will be listed here after the final bibliography is confirmed.

## Author

**Fuadur Rahman Sojib**  
B.Sc. in Software Engineering  
Daffodil International University

GitHub: [github.com/mdfrsojib](https://github.com/mdfrsojib)

---

*This repository contains research code for academic and experimental purposes. Implementation details, dependencies, and reproducibility instructions should be updated to reflect the final code release.*
