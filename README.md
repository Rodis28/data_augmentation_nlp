# Data Augmentation for Low-Resource Language Models

This repository contains the implementation of our NLP project exploring data augmentation techniques for low-resource machine translation, focusing on Bribri→Spanish.

## Contents
- `implementation.ipynb` — Full Colab notebook with data preprocessing, augmentation (noise, LLM paraphrasing, back-translation), model training, and evaluation.

## Techniques Implemented
- Noise-based augmentation (dropout, deletion, swap, character noise)
- Back-translation (Spanish→Bribri synthetic data)
- LLM paraphrasing (limited due to output quality constraints)
- Bucketed training (500, 1000, 1352 samples)

## Models Used
- ByT5-small
- mT5-small

## Evaluation
- BLEU and SacreBLEU scores across augmentation strategies and data buckets.
