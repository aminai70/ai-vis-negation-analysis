# AI Reflection — Phases I and II

## AI-aided Pair Identification

### Phase I

- Elham Nohrouzian — K12453731
- Ali Akbar Talebi — K12552507

### Phase II

- Seyed Amin Hosseini Langeroudi — 12542266

The pairs switched roles between phases. The Phase I human-only pair became the AI-aided pair in Phase II, while the Phase I AI-aided pair became the human-only pair.

## 1. Project Context

We investigated how a pretrained DistilBERT sentiment classifier responds to movie-review language, including negation and contrast. We used `distilbert/distilbert-base-uncased-finetuned-sst-2-english` without additional training.

Phase I examined observable predictions, confidence scores, and errors. Phase II examined internal representations, attention patterns, and token attributions.

Our aim was to describe model behavior and investigate specific examples, rather than establish general negation accuracy or prove a unique internal mechanism.

## 2. Phase I — How We Used AI

The AI-aided pair used ChatGPT to support planning, coding, exploratory analysis, visualization, interpretation, and documentation.

The investigation used the SST-2 validation split, containing 872 labeled English sentences. A central question was whether prediction errors differed between sentences containing the standalone word `but` and sentences without it.

AI assistance included:

- Suggesting notebook steps for loading data, running batch inference, and organizing predictions in Pandas.
- Suggesting comparisons of error rates, confidence scores, sentence length, and sentiment classes.
- Helping interpret Fisher's exact test, odds ratios, confidence intervals, and logistic regression.
- Suggesting interactive Plotly visualizations and helping correct a predictor-label mapping in a forest plot.
- Proposing initial linguistic annotations for a 30-example review set.
- Helping organize findings and document the analysis.

The Phase I interaction record is stored in `ai-interactions/interaction_log.md`. It is a reconstructed summary of representative interactions, rather than a verbatim transcript of every prompt.

## 3. Phase I — Human Review and Findings

We accepted suggestions that made the analysis reproducible and inspectable, including batch inference, comparisons with ground-truth labels, descriptive summaries, and interactive visualizations.

We reviewed AI-generated linguistic interpretations instead of treating them as ground truth. Sentence context sometimes required changes to the proposed annotations.

For example, in ID 440, human review changed the interpretation of the second clause from mixed to positive: the description could express a surreal artistic style rather than criticism. In ID 553, we identified `can't help but` as a fixed expression rather than an adversative contrast. Expressions such as `nothing but` and `anything but` also showed why searching for the word `but` does not reliably identify one linguistic function.

The classifier achieved 91.06% accuracy on the validation split: 794 correct and 78 incorrect predictions.

Among 108 sentences containing standalone `but`, 15 predictions were incorrect, compared with 63 errors among 764 sentences without it. Fisher's exact test gave an odds ratio of approximately 1.80 and a p-value of approximately 0.070. The adjusted logistic-regression estimate was also not statistically significant at the 5% level.

These results describe an exploratory association. They do not establish that `but` causes errors. The deliberately balanced 30-example annotation sample also cannot estimate category-specific error rates in the full dataset.

AI helped generate analysis options and explain statistical outputs. Human judgment remained essential for linguistic annotation, checking code against outputs, and limiting the conclusions to what the evidence supported.

## 4. Phase II — Questions and AI Assistance

The Phase II AI-aided pair investigated 40 curated original–edited sentence pairs from Phase I. Predictions changed in 28 pairs and remained unchanged in 12.

We asked:

1. Where do original and edited sentence representations differ across model layers?
2. How do token contributions change after negation edits, including when the predicted label remains unchanged?

ChatGPT supported the implementation of two complementary methods:

- Layer-wise cosine distances between original and edited `[CLS]` representations.
- Integrated Gradients attribution of the positive-minus-negative logit margin.

AI also helped refine visualizations, investigate display problems, implement numerical checks, compare the methods, and prepare explanations of the findings.

Important Phase II interactions are documented separately from the Phase I record in `ai-interactions/phase2_interaction_log.md`.

## 5. Phase II — Visualization Development and Human Decisions

The representation analysis covered all 40 pairs. A heatmap displayed individual pairs across layers, while a group plot summarized medians and interquartile ranges for changed and unchanged predictions.

During development, a combined visualization had display and clipping problems. We used separate heatmap and group-summary views so that the measurements and group differences could be inspected more clearly.

The Integrated Gradients explorer also required visual inspection after execution. Separate figures for Pairs 10 and 12 provided focused comparisons on a shared vertical scale within each pair.

We selected these cases because they demonstrate different responses despite unchanged predicted labels:

- Pair 10 remained negative, but its positive probability decreased substantially.
- Pair 12 remained positive, while the contribution of the edited adjective changed sign.

Human review was necessary to check chart rendering, select examples, and connect explanations to visible evidence. Code execution alone did not guarantee that an interactive visualization displayed correctly or communicated its finding clearly.

## 6. Phase II — Verification and Interpretation

Recomputed probabilities differed from the Phase I values by at most approximately 0.00000641, and the number of changed predictions was reproduced.

For Integrated Gradients, the baseline replaced ordinary token embeddings with PAD embeddings while preserving special tokens, positions, and the original attention mask. This is an artificial reference, and the resulting attributions depend on that choice.

All 80 sentence explanations met the chosen numerical completeness tolerance:

`absolute residual <= 0.05 + 0.01 × absolute margin difference`

The maximum absolute residual was approximately 0.094.

For Pair 12, increasing the integration steps from 64 to 128 changed the attribution vectors by approximately 0.15% in relative L1 distance for both versions. This supported numerical stability for that example. It did not validate the baseline or establish causal faithfulness.

The largest representation differences appeared in layers five and six. At the final layer, median cosine distance was approximately 1.424 for changed-label pairs and 0.195 for unchanged-label pairs.

Pair 10 showed why a stable label can conceal a substantial output change: its positive probability decreased from approximately 0.3720 to 0.0004, while both predictions remained negative.

In Pair 12, `extraordinary` changed from a positive to a negative attribution after negation. Other parts of the sentence retained positive contributions, and the prediction remained positive. We therefore avoided interpreting every unchanged label as evidence that the model ignored negation.

Across pairs, final-layer distance and mean matched-token attribution change had a Spearman correlation of approximately 0.579. However, matched-token count and mean attribution change had a strong negative association of approximately -0.770.

This additional check materially qualified the interpretation: sentence length and token alignment may influence the cross-pair comparison, so the attribution summary cannot isolate a pure negation effect.

## 7. Comparison of the Two Pairs

### Phase I

The human-only investigation examined responses to controlled sentence edits. The AI-aided investigation examined errors, confidence, and linguistic patterns in the validation data, including sentences containing `but`.

These directions were complementary: one investigated particular interventions, while the other explored broader observational patterns.

### Phase II

The human-only pair used PCA of mean-pooled final-layer sentence representations and attention heatmaps for two contrasting examples.

The AI-aided pair used layer-wise `[CLS]` distances and Integrated Gradients token attributions.

| Aspect | Human-only investigation | AI-aided investigation |
|---|---|---|
| Representation analysis | PCA of mean-pooled final-layer vectors | Cosine distances between `[CLS]` vectors across layers |
| Token-level inspection | Final-layer attention averaged across heads | Integrated Gradients of the sentiment logit margin |
| Coverage | PCA across all 40 pairs; attention for two examples | Representation distances and IG across all 40 pairs |
| Main limitations | Projection loses information; attention examples are qualitative | Attributions depend on the baseline; matching and length affect comparisons |

The numerical results are not directly interchangeable because the methods measure different properties.

Nevertheless, both investigations showed that an unchanged predicted label can coexist with changes inside the model. The AI-aided analysis located the strongest representation differences in the final layers and examined contextual token contributions. The human-only analysis provided an overall representation projection and examples of differing attention patterns.

Neither investigation established a causal explanation of the model's decisions or a general rule for understanding negation.

## 8. Strengths and Limitations of AI Assistance

AI was useful for translating questions into executable analyses, suggesting visualization alternatives, explaining unfamiliar methods, and proposing numerical diagnostics.

Its suggestions still required review. A plausible interpretation could exceed the evidence, and working code could produce a poorly displayed or difficult-to-interpret chart.

Human intervention was particularly important for:

- Reviewing linguistic annotations in Phase I.
- Checking visual outputs and choosing clear presentation examples.
- Distinguishing label changes from correctness.
- Accounting for baseline dependence and token alignment in Phase II.
- Avoiding causal claims from representation distances, attention, or attribution plots.

We did not record comparable development times, so we cannot quantify how much time AI saved. Differences between the pairs also cannot be attributed solely to AI: the students selected different questions, methods, and examples.

## 9. Lessons Across Both Phases

Our most useful workflow was to ask a focused question, implement a small step, inspect the output, and revise the analysis before continuing.

We learned to distinguish three forms of evidence:

- A successful execution shows that code ran.
- A numerical check supports a particular computational property.
- A meaningful visualization must make a finding visible and support its interpretation.

These are related, but one does not automatically establish the others.

AI also supported post-analysis review and presentation wording for the human-only results. This later communication assistance should be distinguished from the development of the human-only analysis.

Overall, AI expanded the implementation and design options available to us, while human review remained responsible for selecting methods, checking outputs, and deciding which conclusions were justified.

Our conclusions apply to the analyzed dataset and the 40 curated sentence pairs. They do not establish general negation performance, independently validated sentiment labels for the edited sentences, or a unique causal mechanism inside the model.
