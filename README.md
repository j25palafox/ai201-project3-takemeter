# TakeMeter: Discourse Classification in Film Communities

## Project Overview

TakeMeter is a discourse-quality classifier built on posts from online film communities. Rather than classifying posts by topic or movie title, the goal is to classify posts according to how the author communicates.

The classifier assigns each post to one of four labels:

* analysis
* hot_take
* reaction
* discussion

This makes film community posts a strong classification task because posts frequently discuss the same subject matter while differing significantly in discourse style. The classifier must therefore learn how people communicate rather than simply what movie they are talking about.

---

# Community

For this project I chose to study literature from the film community.

Film communities contain a wide variety of discussion styles. Some users write detailed analytical essays, others post strong opinions, some share emotional reactions after watching a film, and many create discussion prompts seeking recommendations or debate.

Because these posts often discuss the same films while differing significantly in discourse style, they provide a useful environment for testing whether a classifier can distinguish between different forms of communication.

---

# Label Definitions

## analysis

A post that presents an evidence-backed interpretation, argument, or critique.

Example characteristics:

* Explains why a conclusion is being made
* Uses examples or supporting evidence
* Interprets themes, characters, or filmmaking choices

---

## hot_take

A post that presents a strong opinion with little or no supporting evidence.

Example characteristics:

* Bold claim
* Limited justification
* Assertive tone

---

## reaction

A post that primarily expresses a personal or emotional response to a film.

Example characteristics:

* Emotional language
* Recent viewing experience
* Focus on feelings rather than argumentation

---

## discussion

A post whose primary purpose is inviting responses, recommendations, or debate.

Example characteristics:

* Open-ended questions
* Requests for recommendations
* Invitations for discussion

---

# Hard Edge Cases

The most difficult boundaries identified during planning were:

* analysis vs hot_take
* analysis vs reaction
* hot_take vs reaction

Many film posts contain emotional language, personal opinions, and supporting evidence simultaneously. Distinguishing which feature is dominant often requires interpretation rather than simple keyword matching.

---

# Data Collection

Examples were collected from publicly available film related Reddit posts.

Target dataset size:

* 200 examples

Target distribution:

* analysis: 50
* hot_take: 50
* reaction: 50
* discussion: 50

Posts were manually reviewed and assigned labels according to the taxonomy above.

---

# Evaluation Plan

The following metrics were used:

* Accuracy
* Precision
* Recall
* F1 Score
* Confusion Matrix

Accuracy alone was considered insufficient because multiple models can achieve similar accuracy while making very different mistakes.

---

## Success Criteria

Before training, I defined the following success criteria:

* Test accuracy exceeds 75%
* No label has an F1 score below 0.65
* Fine-tuned model outperforms the baseline
* Confusion matrix demonstrates meaningful separation between all four labels

---

## Baseline Classifier

The baseline classifier used Groq's Llama 3.3 70B model with a prompt containing:

* Label definitions
* Example posts
* Tie-breaking instructions
* Output formatting constraints

## Baseline Accuracy

| Model         | Accuracy |
| ------------- | -------- |
| Groq Baseline | 60.0%    |

The baseline achieved 60.0% accuracy on the held-out test set.

## Baseline Per-Class Metrics

| Label | Precision | Recall | F1 |
|---------|---------|---------|---------|
| analysis | 0.45 | 0.62 | 0.53 |
| hot_take | 1.00 | 0.43 | 0.60 |
| reaction | 0.50 | 0.38 | 0.43 |
| discussion | 0.70 | 1.00 | 0.82 |

---

## Fine-Tuned Model

Base model:

* distilbert-base-uncased

Training environment:

* Google Colab
* T4 GPU

The model was fine-tuned on the labeled dataset and evaluated on the same test set used for the baseline.

## Fine-Tuned Accuracy

| Model                 | Accuracy |
| --------------------- | -------- |
| Fine-Tuned DistilBERT | 36.7%    |

## Fine-Tuned Per-Class Metrics

| Label | Precision | Recall | F1 |
|---------|---------|---------|---------|
| analysis | 0.00 | 0.00 | 0.00 |
| hot_take | 0.45 | 0.71 | 0.56 |
| reaction | 0.20 | 0.25 | 0.22 |
| discussion | 0.44 | 0.57 | 0.50 |

---

### Key Observation

The fine-tuned model did not fail uniformly across all labels. The strongest label was hot_take (F1 = 0.56), while analysis completely collapsed (F1 = 0.00). The model never predicted analysis on the test set, suggesting it struggled to distinguish evidence-backed arguments from emotional reactions and unsupported opinions.

---

## Comparison

| Model                 | Accuracy |
| --------------------- | -------- |
| Groq Baseline         | 60.0%    |
| Fine-Tuned DistilBERT | 36.7%    |

Improvement:

-23.3 percentage points

Contrary to expectations, the fine-tuned model performed substantially worse than the baseline.

---

## Confusion Matrix

| True \ Predicted | analysis | hot_take | reaction | discussion |
| ---------------- | -------- | -------- | -------- | ---------- |
| analysis         | 0        | 2        | 5        | 1          |
| hot_take         | 0        | 5        | 1        | 1          |
| reaction         | 0        | 3        | 2        | 3          |
| discussion       | 0        | 1        | 2        | 4          |

![Confusion Matrix](confusion_matrix.png)

---

# Failure Analysis

The confusion matrix revealed a very specific failure mode.

The model never predicted the analysis label.

### Failure Example #1

True Label: analysis

Predicted Label: hot_take (0.26 confidence)

Post:

"Luca Brasi: A case that never sat right with me..."

Analysis:

This post was labeled analysis because it examines a specific character and supports its interpretation using evidence from the film. However, the model classified it as hot_take, likely because the title and opening language resemble an opinion piece. The model appears to have focused on the author's viewpoint rather than the supporting evidence contained in the body of the post.

### Failure Example #2

True Label: analysis

Predicted Label: discussion (0.26 confidence)

Post:

"Obsession [2026], a masterclass in manufactured hype..."

Analysis:

The post presents a critique of the film and explains why the author believes the hype was undeserved. This makes it analysis rather than discussion. The model may have been influenced by the review-like structure and interpreted the post as an invitation for debate rather than an argument supported by reasoning.

### Failure Example #3

True Label: analysis

Predicted Label: reaction (0.26 confidence)

Post:

"A Separation: A discussion..."

Analysis:

Although the post contains personal reactions and praise, it also discusses the film's structure, themes, and execution. The model appears to have focused on the emotional language ("one of the best movies I have watched") rather than the analytical observations that follow. This supports the broader pattern seen in the confusion matrix, where analysis posts are frequently mistaken for reactions.

---

Out of eight analysis examples:

* 5 were predicted as reaction
* 2 were predicted as hot_take
* 1 was predicted as discussion
* 0 were predicted as analysis

This suggests the model failed to learn what separates evidence-backed reasoning from emotional responses or unsupported opinions.

The strongest confusion pattern was:

analysis → reaction

This indicates that many analytical posts contained emotional language or personal experiences, causing the model to focus on those surface-level features instead of the underlying argument structure.

Interestingly, this failure mode closely matched the concerns identified during project planning. Before collecting data, analysis, reaction, and hot_take were identified as the most difficult boundaries in the taxonomy. The final model struggled precisely on those boundaries.

---

## Sample Classifications

| Post                                                                                                | Predicted Label |
| --------------------------------------------------------------------------------------------------- | --------------- |
| "Nolan's obsession with exposition is the biggest weakness in his entire filmography."                     | hot_take |
| "Why do so many people consider There Will Be Blood one of the greatest films ever made?"                | discussion |
| "After rewatching Blade Runner 2049 last night, I appreciated the pacing much more than I did on release." | reaction |

Example:

"Nolan's obsession with exposition is the biggest weakness in his entire filmography."

Predicted: hot_take

Reason:
The post makes a strong evaluative claim but provides no supporting evidence, matching the definition of hot_take.

---

# Evaluation Against Success Criteria

| Criterion                       | Result     |
| ------------------------------- | ---------- |
| Accuracy > 75%                  | No (36.7%) |
| No F1 below 0.65                | No         |
| Fine-tuned model beats baseline | No         |
| Meaningful label separation     | No         |

The project did not meet the predefined success criteria.

---

# Reflection

One of the most interesting outcomes of this project is that the model failed in the exact area predicted during planning.

During taxonomy design, the distinction between analysis, reaction, and hot_take was identified as the most difficult part of the task. The final confusion matrix confirmed this prediction. The model learned discussion reasonably well and learned portions of the hot_take category, but completely failed to learn analysis.

This suggests that evidence-backed reasoning is a more subtle discourse feature than emotional language, opinions, or discussion prompts. With a relatively small dataset, the model appears to have learned surface-level cues rather than the deeper concept of argumentative structure.

The results also demonstrate that fine-tuning does not automatically outperform prompt-based classification. In this case, the prompt-engineered Groq baseline substantially outperformed the fine-tuned DistilBERT model.

---

# AI Usage

## Label Stress Testing

AI was used to generate boundary-case examples between labels before annotation began.

Examples included:

* analysis vs hot_take
* reaction vs discussion
* hot_take vs reaction

These examples helped identify ambiguity in the taxonomy before data collection.

## Annotation Assistance

AI-generated preliminary labels were used during dataset creation.

All labels were manually reviewed before inclusion in the final dataset.

The final dataset reflects human-reviewed labels rather than raw AI output.

## Failure Analysis

After evaluation, AI assistance was used to help identify patterns in model errors.

Suggested patterns were manually verified against the confusion matrix and prediction results before being included in this report.

---

# Conclusion

TakeMeter explored whether discourse style in film communities can be classified into four categories: analysis, hot_take, reaction, and discussion.

Although the fine-tuned DistilBERT model underperformed the baseline, the project produced a clear and interpretable failure mode. The model failed to learn the analysis category and consistently confused evidence-backed arguments with reactions and opinions.

A possible contributor was dataset size. With only 200 labeled examples across four nuanced discourse categories, the model may not have had enough examples to learn reliable distinctions between analysis, reaction, and hot_take.

The outcome highlights the difficulty of modeling discourse quality and suggests that future versions would benefit from additional training data, clearer annotation guidelines, or a model architecture better suited to learning nuanced argumentative structure.
