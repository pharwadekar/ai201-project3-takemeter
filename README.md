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
*(To be completed after running the fine-tuning pipeline and Groq baseline. Includes accuracy, per-class metrics, confusion matrix, sample classifications, and error analysis)*

## Reflection
*(To be completed)*

## Spec Reflection
*(To be completed)*

## AI Usage
*(To be completed)*
