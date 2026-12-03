# Multimodal-Fake-news-Detection
A deep learning-based multimodal fake news detection framework designed to classify social media posts as real or fake using textual and visual information. The system combines transformer-based language models, convolutional neural networks and ensemble learning techniques.

## Key Features

- Semantic text representation using SBERT.
- Contextual text representation using DeBERTa.
- Visual feature extraction using ResNet-50.
- Hard voting and soft voting ensemble classification.
- Dataset-specific preprocessing and training strategies.
- Image augmentation and normalization.
- Chinese-to-English translation for multilingual text processing.

## Model Architecture

| Model | Functionality |
|-------|---------------|
| SBERT | Semantic text representation |
| DeBERTa | Contextual text representation |
| ResNet-50 | Visual feature extraction |
| Ensemble Voting | Fake/Real news classification |

## Datasets

### MediaEval
- English-language social media posts.
- Text and image preprocessing.
- Dataset-specific training optimizations.

### Weibo
- Chinese-language social media posts.
- Chinese-to-English text translation.
- Multimodal ensemble classification.

## Tech Stack

- Python
- PyTorch
- Hugging Face Transformers
- Sentence Transformers
- Torchvision
- Scikit-learn
- NumPy
- Pandas
- Matplotlib

## Methodology

1. Dataset loading and preprocessing.
2. Text representation using SBERT and DeBERTa.
3. Image feature extraction using ResNet-50.
4. Individual model training.
5. Ensemble classification using hard and soft voting.
6. Performance evaluation.

## Evaluation Metrics

- Accuracy
- Precision
- Recall
- F1-score

## Repository Structure

- `mediaeval-git.ipynb` - MediaEval implementation
- `weibo-git.ipynb` - Weibo implementation
- `README.md` - Project documentation

## Getting Started

1. Clone the repository.
2. Obtain the respective datasets.
3. Open the notebooks in Kaggle or Jupyter Notebook.
4. Install the required dependencies.
5. Configure the dataset paths.
6. Execute the notebook cells sequentially.

GPU acceleration is recommended for model training.
