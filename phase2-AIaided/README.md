# Phase II — AI-aided Analysis

We investigate how DistilBERT responds internally to negation edits
in 40 original–edited sentence pairs from Phase I.

## Methods

1. Layer-wise cosine distances between original and edited [CLS] representations.
2. Integrated Gradients attribution of the positive-minus-negative logit margin.

## Run

Install the dependencies listed in requirements.txt.
Open Phase2_negation_internal_analysis.ipynb with this folder as
the working directory, and run the cells from top to bottom.
Keep negation_results.csv alongside the notebook.

## Visualizations

Download the HTML files and open them in a browser to explore
the interactive charts.
