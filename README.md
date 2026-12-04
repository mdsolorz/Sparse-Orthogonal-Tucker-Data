# Sparse Orthogonal Tucker Decomposition – Research Dataset

## Overview

This repository contains the processed SCImago dataset used in the numerical experiments of the manuscript:

**Sparse Orthogonal Tucker Decomposition via Smoothed Minimax Concave Penalty and QR-Based Optimization**

## Dataset description

The dataset is organized as a three-way tensor with the following dimensions:

- Mode 1: 1,768 institutions.
- Mode 2: 19 indicators.
- Mode 3: 6 years (2020–2025).

The tensor contains a total of 201,552 numerical entries.

## Repository contents

| File | Description |
|---|---|
| tensor_scimago_preparado.rds | Processed tensor in native R format, including dimension labels and preprocessing parameters. |
| Tensor_Scimago_2020_2025.xlsx | Excel representation of the processed tensor, including annual matrices and preprocessing parameters. |

## Loading the dataset in R

```r
datos <- readRDS("tensor_scimago_preparado.rds")
X <- datos$X

dim(X)
dimnames(X)
```

## Data source

The dataset was derived from the SCImago Institutions Rankings.

Original source: https://www.scimagoir.com/

The files provided in this repository contain processed research data rather than the original raw database.

## Purpose

This repository supports the transparency and reproducibility of the numerical experiments reported in the manuscript.

## Data availability

The dataset is intended to support academic research, subject to the applicable terms and conditions of the original data source.
