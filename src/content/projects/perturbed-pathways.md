---
title: Neural Ranking of Biological Pathways
description: Learning to rank perturbed biological pathways from gene-expression data, with an emphasis on consistency across sample sizes.
technologies: [PyTorch, R, limma, Contrastive learning]
category: Research
featured: true
repository: https://github.com/elham-cheraghi/Perturbed-Pathways
visual: pathways
order: 1
---

This was my bachelor project at the University of Isfahan, supervised by Dr. Fatemeh Mansoori. It asks a simple question: when a study has only a few samples, can we trust the biology it seems to show?

## The problem

A disease rarely changes one gene. It disturbs whole pathways, the groups of genes that work together on one job in the cell. Pathway analysis looks for the most disturbed, or *perturbed*, pathways in gene-expression data.

Many public studies have only a handful of samples. With so little data, the list of top pathways can change from one sample to the next. There is also no answer key, because nobody knows the true list for a disease.

## The idea

[Yu and colleagues (2017)](https://doi.org/10.1186/s12859-017-1866-7) proposed two ways to judge a method without an answer key:

- **Recall:** does a small part of a study find the same top pathways as the full study?
- **Discrimination:** do different studies get different top pathways?

I used these two questions to train a model, not only to test it.

## How it works

I worked with 42 public disease datasets from GEO and 320 KEGG pathways. An R and `limma` pipeline measures how much each gene changes, in the full studies and in small random parts of them. A small PyTorch network then reads these gene statistics, and every pathway gets a score.

The training is contrastive. A small part of a study should rank pathways like its own full study, and unlike the other studies.

## The shortcut

An early version looked excellent, with a recall of 0.83. Then I compared the lists and saw why. The model was giving almost the same answer to everyone: unrelated studies shared 62% of their top 20 pathways.

So I changed the design. The final model uses one small network for all genes and has no setting for any single gene or pathway, so it cannot learn a favourite list.

## Results

These are the results on 18 datasets the model never saw in training, using only six samples at a time. "Before" is simple averaging, which is already a strong method. Recall is the share of the top 20 pathways that matches the full study. Discrimination is how often a small sample matches its own study better than every other study.

| | Before | After training |
| --- | --- | --- |
| Recall, more active pathways | 0.52 | **0.57** |
| Recall, less active pathways | 0.46 | **0.50** |
| Discrimination, more active pathways | 0.73 | **0.82** |
| Discrimination, less active pathways | 0.75 | **0.78** |

The improvement is modest, but both measures went up together at every sample size I tested.

## What is still open

More consistent does not always mean more correct. When I checked whether each disease's own pathway appeared in its top 20, the model did well for brain diseases such as Alzheimer's and Parkinson's. For the other diseases, mostly cancers, it did no better than chance. So the rankings are now more reproducible, and making them more correct is the next problem.
