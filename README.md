# AI and Visualization — Negation in Sentiment Classification

We investigate how DistilBERT responds to negation and contrast
in English movie-review sentiment classification.

## Model

`distilbert/distilbert-base-uncased-finetuned-sst-2-english`

We use the pretrained checkpoint without additional training.

## Data

- SST-2 validation split: 872 labeled sentences.
  https://huggingface.co/datasets/stanfordnlp/sst2
- 40 curated original–edited movie-review sentence pairs,
  including additions and removals of negation.

The curated pairs are exploratory examples, not an independently
validated benchmark of sentiment correctness.

## Repository Structure

| Phase | Role | Folder | Analysis |
|---|---|---|---|
| I | Human-only | [phase1-human](phase1-human/) | Input–output analysis of negation edits |
| I | AI-aided | [phase1-AIaided](phase1-AIaided/) | Sentiment errors, confidence, and contrastive “but” constructions |
| II | AI-aided | [phase2-AIaided](phase2-AIaided/) | Layer-wise [CLS] distances and Integrated Gradients |
| II | Human-only | [phase2-human](phase2-human/) | PCA of mean-pooled final-layer representations and attention heatmaps |

The pairs switched AI-aided and human-only roles between phases.

## Phase II Questions

1. Where across the model's layers do original and edited
   representations differ?
2. How do token contributions and attention patterns differ
   after edits, including cases with unchanged predictions?

Both Phase II investigations use the same 40 sentence pairs.
Predicted labels change in 28 pairs and remain unchanged in 12.
These groups describe model responses, not correctness.

## Running the Notebooks

Install the dependencies from the requirements.txt file in the
relevant analysis folder.

Launch Jupyter with that folder as the working directory.
Keep the input files alongside the notebook and run its cells
from top to bottom.

The first model download requires internet access.
The AI-aided notebook supports CUDA when available and otherwise
uses the CPU.

## Viewing Visualizations

Download the HTML visualizations and open them in a browser.
GitHub's file preview does not execute the interactive charts.

The Phase II human-only notebook contains saved static PCA and
attention-map outputs.

## AI Interaction Records and Reflection

- [AI interaction records](ai-interactions/): records for both
  phases, separated by phase.
- [Reflection](ai_reflection_midpoint.md): discussion of AI use,
  role switching, and comparison of the two pairs.
- [Team information](team-info.json)
- [Workload distribution](workload.json)

## Interpretation

The analyses provide descriptive evidence about representations,
attention, and gradient-based attributions. They do not establish
a unique causal mechanism or general negation understanding.
