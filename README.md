# Member : 
1. Syahla Setia Pratiwi (1103220028)
2. Auldy Ranayu (1103223216)
# TensorFlow-in-Action

## Code Reproduction and Concept Notes
This repository contains chapter-by-chapter Jupyter notebooks based on *TensorFlow in Action* by Thushan Ganegedara.

The goal is twofold:
- reproduce key workflows and experiments in runnable form, and
- document the core ideas in plain, practical language directly inside the notebooks.

## Repository Overview
Each chapter lives in its own folder and is documented as a notebook-first “lab book”: brief theory sections, small code snippets, and implementation patterns that reflect the chapter’s main points.

This work was prepared as an enrichment task for a Deep Learning class (group of 2 persons), with emphasis on strengthening both conceptual understanding and implementation discipline.

## Main Objectives
- Deepen understanding and practical skills in implementing core deep learning concepts through code reproduction and structured theoretical explanations
- Practice implementing models with modern TensorFlow/Keras workflows
- Maintain structured notes per chapter (definitions, trade-offs, failure modes)
- Keep the project easy to navigate and reuse as a study reference

## Chapter Overview

### Part 1 — Foundations of TensorFlow 2 and Deep Learning

| Chapter | Title | What you’ll cover (brief) |
|---:|---|---|
| 1 | [The amazing world of TensorFlow](chapter-01-the-amazing-world-of-tensorflow/chapter-01.ipnyb) | TensorFlow in practice, core ideas, workflow mindset, what to expect. |
| 2 | [TensorFlow 2](chapter-02-tensorflow-2/chapter-02.ipnyb) | Eager execution, tensors, autograd, basic ops, TF2 idioms. |
| 3 | [Keras and data retrieval in TensorFlow 2](chapter-03-keras-and-data-retrieval-in-tensorflow-2/chapter-03.ipnyb) | Keras workflow template + data ingestion patterns (`tf.data`, datasets). |
| 4 | [Dipping toes in deep learning](chapter-04-dipping-toes-in-deep-learning/chapter-04.ipnyb) | First neural nets: training loop intuition, metrics, overfitting basics. |
| 5 | [State-of-the-art in deep learning: Transformers](chapter-05-state-of-the-art-in-deep-learning-transformers/chapter-05.ipnyb) | Transformer overview, attention intuition, why it dominates modern DL. |

### Part 2 — Look Ma, No Hands! Deep Networks in the Real World

| Chapter | Title | What you’ll cover (brief) |
|---:|---|---|
| 6 | [Teaching machines to see: Image classification with CNNs](chapter-06-teaching-machines-to-see-image-classification-with-cnns/chapter-06.ipnyb) | CNN building blocks, image classification pipeline, evaluation patterns. |
| 7 | [Teaching machines to see better: Improving CNNs and making them confess](chapter-07-teaching-machines-to-see-better-improving-cnns-and-making-them-confess/chapter-07.ipnyb) | Better CNNs: augmentation/regularization + interpretability and debugging. |
| 8 | [Telling things apart: Image segmentation](chapter-08-telling-things-apart-image-segmentation/chapter-08.ipnyb) | Segmentation tasks, architectures and losses, metrics, dataset handling. |
| 9 | [Natural language processing with TensorFlow: Sentiment analysis](chapter-09-natural-language-processing-with-tensorflow-sentiment-analysis/chapter-09.ipnyb) | Text preprocessing, embeddings, sentiment models, evaluation pitfalls. |
| 10 | [Natural language processing with TensorFlow: Language modeling](chapter-10-natural-language-processing-with-tensorflow-language-modeling/chapter-10.ipnyb) | Language modeling setup, next-token prediction, sampling/decoding basics. |

### Part 3 — Advanced Deep Networks for Complex Problems

| Chapter | Title | What you’ll cover (brief) |
|---:|---|---|
| 11 | [Sequence-to-sequence learning: Part 1](chapter-11-sequence-to-sequence-learning-part-1/chapter-11.ipnyb) | Encoder–decoder fundamentals, training setup, teacher forcing intuition. |
| 12 | [Sequence-to-sequence learning: Part 2](chapter-12-sequence-to-sequence-learning-part-2/chapter-12.ipnyb) | Seq2seq extensions: attention, improved decoding, practical caveats. |
| 13 | [Transformers](chapter-13-transformers/chapter-13.ipnyb) | Transformer implementation patterns, multi-head attention, training notes. |
| 14 | [TensorBoard: Big brother of TensorFlow](chapter-14-tensorboard-big-brother-of-tensorflow/chapter-14.ipnyb) | Experiment tracking: scalars, graphs, profiling, debugging training. |
| 15 | [TFX: MLOps and deploying models with TensorFlow](chapter-15-tfx-mlops-and-deploying-models-with-tensorflow/chapter-15.ipnyb) | TFX pipeline mindset: components, validation, serving, productionization. |

## Tools and Technologies
- Python
- NumPy
- Pandas
- Matplotlib
- TensorFlow 2 / Keras
- Jupyter Notebook

## Reference
Thushan Ganegedara. *TensorFlow in Action.*
