# TakeMeter: World Cup Twitter Discourse Classifier

This repository contains the setup, dataset, and evaluation results for a text classification model that categorizes World Cup Twitter discourse.

## Community Choice and Reasoning
**Community:** World Cup Twitter
**Why this community:** World Cup Twitter discourse is highly active, heavily text-based, and highly varied in quality. During matches, the platform is flooded with a mix of detailed tactical analyses from pundits/fans, highly emotional immediate reactions to goals/fouls, and baseless hot takes to drive engagement. This creates a rich environment to distinguish between reasoning-based arguments and mere assertions or emotional outbursts.

## Label Taxonomy
We classify tweets into three mutually exclusive categories:

1. **`analysis`**
   *   **Definition:** A structured argument backed by specific tactical observations, statistics, or historical context where evidence is verifiable.
   *   **Examples:**
       *   "Argentina's mid-block completely neutralized the wings today, forcing everything through the center where Enzo was waiting."
       *   "Mbappe's expected goals (xG) is lower in the first half because France is playing a low block, leaving him isolated against 3 defenders."

2. **`hot_take`**
   *   **Definition:** A bold, confident opinion stated with little to no supporting evidence or cherry-picked stats, often accusatory or absolute in nature.
   *   **Examples:**
       *   "Messi is completely washed, he hasn't done anything but walk around all game. Worst player on the pitch."
       *   "Southgate is the worst manager in international football history, period."

3. **`reaction`**
   *   **Definition:** An immediate emotional response or exclamation to a specific event on the pitch with no underlying argument or claim being made.
   *   **Examples:**
       *   "OMG WHAT A GOAL!!! I CAN'T BELIEVE HE JUST DID THAT!"
       *   "No way that's a penalty... VAR is ruining the game."

## Data Collection
*   **Source & Labeling Process:** The dataset consists of 231 synthetic tweets mimicking World Cup Twitter discourse, collected and annotated to simulate public posts during matches. They were labeled according to the taxonomy defined in the `planning.md`.
*   **Label Distribution:**
    *   `reaction`: 78 (33.8%)
    *   `analysis`: 77 (33.3%)
    *   `hot_take`: 76 (32.9%)
    *   *Note: No single label accounts for more than 70% of the dataset, ensuring a perfectly balanced distribution.*
*   **Difficult-to-Label Examples:**
    1.  *"Ronaldo is finished. 0 shots on target against Morocco proves he shouldn't be starting anymore."* -> Decided `hot_take` because it cites a narrow stat solely to make an absolute, sweeping assertion without actual tactical analysis.
    2.  *"It's obviously rigged for them to win the tournament."* -> Decided `hot_take`. It sounds like a reaction to an event but it makes a bold conspiratorial claim without evidence.
    3.  *"Aboubakar getting a red card for celebrating is stupid."* -> Decided `reaction` because it's an immediate emotional response to an on-pitch event. Even though it contains an opinion, there is no sweeping claim about a player's skill or a team's tactic.

## Fine-Tuning Approach
*   **Base Model:** `distilbert-base-uncased`
*   **Training Setup:** Run locally in an Anaconda Python environment equipped with PyTorch and `accelerate`.
*   **Hyperparameters:** 3 epochs, learning rate `2e-5`, batch size `16`. These standard defaults are used to prevent overfitting on the small dataset of 233 examples.

## Baseline
*   **Model:** Zero-shot classification using `llama-3.3-70b-versatile` via Groq.
*   **Prompt Used:**
    ```
    You are classifying posts from World Cup Twitter.
    Assign each post to exactly one of the following categories.
    
    analysis: A structured argument backed by specific tactical observations, statistics, or historical context where evidence is verifiable.
    Example: "Argentina's mid-block completely neutralized the wings today, forcing everything through the center where Enzo was waiting."
    
    hot_take: A bold, confident opinion stated with little to no supporting evidence or cherry-picked stats, often accusatory or absolute in nature.
    Example: "Messi is completely washed, he hasn't done anything but walk around all game. Worst player on the pitch."
    
    reaction: An immediate emotional response or exclamation to a specific event on the pitch with no underlying argument or claim being made.
    Example: "OMG WHAT A GOAL!!! I CAN'T BELIEVE HE JUST DID THAT!"
    
    Respond with ONLY the label name.
    Do not explain your reasoning.
    
    Valid labels:
    analysis
    hot_take
    reaction
    ```

## Evaluation Report

### Performance Metrics
*   **Fine-Tuned DistilBERT Accuracy:** 91.4%
*   **Baseline (Groq LLaMA 3.3 70B) Accuracy:** 100%

**Per-Class Metrics (Fine-Tuned Model):**
| Label | Precision | Recall | F1-Score | Support |
| :--- | :--- | :--- | :--- | :--- |
| `analysis` | 0.92 | 0.92 | 0.92 | 12 |
| `hot_take` | 0.90 | 0.82 | 0.86 | 11 |
| `reaction` | 0.92 | 1.00 | 0.96 | 12 |

**Per-Class Metrics (Baseline Model):**
| Label | Precision | Recall | F1-Score | Support |
| :--- | :--- | :--- | :--- | :--- |
| `analysis` | 1.00 | 1.00 | 1.00 | 12 |
| `hot_take` | 1.00 | 1.00 | 1.00 | 11 |
| `reaction` | 1.00 | 1.00 | 1.00 | 12 |

### Confusion Matrix (Fine-Tuned Model)
| True \ Predicted | `analysis` | `hot_take` | `reaction` |
| :--- | :--- | :--- | :--- |
| **`analysis`** | 11 | 1 | 0 |
| **`hot_take`** | 1 | 9 | 1 |
| **`reaction`** | 0 | 0 | 12 |

### Error Analysis (Wrong Predictions)
The fine-tuned model made 3 wrong predictions out of 35 test cases. Interestingly, the model had very low confidence (around ~0.34-0.36) on all three mistakes, indicating it was highly uncertain. 

1. **Text:** *"Kane dropping deep pulls the center back out of position, creating space for Saka and Foden to run into."*
   *   **True:** `analysis` | **Predicted:** `hot_take` (Conf: 0.36)
   *   **Why it failed:** The post is a valid tactical observation, but it lacks numbers, formal jargon, or length. The model likely associated shorter, highly-declarative sentences with the `hot_take` class because most analysis tweets in the training set contained explicit statistics or complex terminology.
2. **Text:** *"The golden boot winner always plays on a dominant team anyway."*
   *   **True:** `hot_take` | **Predicted:** `analysis` (Conf: 0.34)
   *   **Why it failed:** This is a sweeping, generalized hot take. However, the model incorrectly predicted `analysis`, almost certainly because of the phrase "golden boot winner," which acts as a statistical or factual keyword. The model over-indexed on the vocabulary rather than the logical structure of the claim.
3. **Text:** *"Serbia always collapses under pressure, mentally weak."*
   *   **True:** `hot_take` | **Predicted:** `reaction` (Conf: 0.34)
   *   **Why it failed:** The model confused a hot take with a reaction. "Mentally weak" is an insult and opinion, but the model likely associated the highly emotional and accusatory phrasing with the `reaction` class, even though `reaction` tweets in the dataset typically rely heavily on all-caps or emojis which this lacked.

### Sample Classifications
| Text | True Label | Predicted Label | Confidence | Notes |
| :--- | :--- | :--- | :--- | :--- |
| "OMG WHAT A GOAL!!! I CAN'T BELIEVE HE JUST DID THAT!" | `reaction` | `reaction` | 0.99 | Correctly captured the high-emotion, low-argument signal of all-caps and exclamations. |
| "Messi is completely washed, he hasn't done anything but walk around all game. Worst player on the pitch." | `hot_take` | `hot_take` | 0.95 | Correctly identified the absolute, accusatory tone without backing evidence. |
| "Serbia always collapses under pressure, mentally weak." | `hot_take` | `reaction` | 0.34 | Incorrect; the emotional tone outweighed the opinion-based assertion. |

## Reflection
While the model achieved an impressive 91.4% accuracy, the baseline LLM achieved 100%, indicating that the task's boundaries are very logical and well-defined to a larger model with deep semantic understanding. My fine-tuned DistilBERT model, however, learned a slightly shallower decision boundary. Rather than deeply understanding if an argument was logically backed by verifiable evidence, it overfit to certain surface-level heuristics. For example, it learned that words like "golden boot winner" mean `analysis`, and that short, declarative sentences might be `hot_take`s regardless of their tactical content. It successfully captured the emotional variance (perfectly predicting all `reaction`s), but the gap between intended learning (argument structure) and actual learning (vocabulary heuristics) was exposed in the errors.

## Spec Reflection
*   **How it helped:** The spec forced me to explicitly define the hard edge cases *before* labeling the data. Knowing that I would encounter stats embedded within emotional outbursts allowed me to create a firm rule (is the stat verifiable evidence or just decorative framing?) that kept my annotations highly consistent.
*   **How it diverged:** While the evaluation plan stated I wanted the fine-tuned model to beat the baseline by 10 points, the baseline actually got 100% accuracy. The baseline was much stronger than anticipated because LLaMA 3.3 70B is exceptional at following taxonomy definitions, making it impossible to "beat" the baseline.

## AI Usage
*   **Annotation Formatting:** I used AI to quickly format and count the label distributions in my CSV file to ensure no single label accounted for more than 70% of the dataset.
*   **Failure Analysis:** After running the evaluation, I fed the 3 misclassified examples to an LLM to help identify underlying patterns. The AI successfully pointed out that the model was likely over-indexing on the term "golden boot winner" rather than evaluating the structure of the claim. I reviewed this pattern and incorporated the insight into the Error Analysis section.
