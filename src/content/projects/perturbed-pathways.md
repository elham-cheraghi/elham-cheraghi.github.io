---
title: Neural Ranking of Biological Pathways
description: Learning to rank perturbed biological pathways from gene-expression data, with an emphasis on consistency across sample sizes.
technologies: [PyTorch, R, limma, Contrastive learning]
category: Research
featured: true
visual: pathways
order: 1
---

This was my bachelor project at the University of Isfahan, done together with Hosna Soltanolkottabi and supervised by Dr. Fatemeh Mansoori. It asks a simple question: when a study has only a few samples, can we trust the biology it seems to show?

## The problem

A disease rarely changes one gene. It disturbs whole pathways, the groups of genes that work together on one job in the cell. Pathway analysis looks for the most disturbed, or *perturbed*, pathways in gene-expression data.

Many public studies have only a handful of samples. With so little data, the list of top pathways can change from one sample to the next. There is also no answer key, because nobody knows the true list for a disease.

## The idea

[Yu and colleagues (2017)](https://doi.org/10.1186/s12859-017-1866-7) proposed two ways to judge a method without an answer key:

- **Recall:** does a small part of a study find the same top pathways as the full study?
- **Discrimination:** do different studies get different top pathways?

We used these two questions to train a model, not only to test it.

## How it works

We worked with 42 public disease datasets from GEO and 320 KEGG pathways. An R and `limma` pipeline measures how much each gene changes, in the full studies and in small random parts of them. A small PyTorch network then reads these gene statistics, and every pathway gets a score.

The training is contrastive. A small part of a study should rank pathways like its own full study, and unlike the other studies.

## Why it is tricky

A high score is not enough. A model can look very consistent simply by giving every study the same answer. So the two questions have to be measured together, and the model has to be tested on studies it has never seen.

The code and detailed results are not public yet.
