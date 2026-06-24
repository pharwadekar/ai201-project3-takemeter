# TakeMeter Planning Document

## 1. Community
**Community:** World Cup Twitter
**Why this community:** World Cup Twitter discourse is highly active, heavily text-based, and highly varied in quality. During matches, the platform is flooded with a mix of detailed tactical analyses from pundits/fans, highly emotional immediate reactions to goals/fouls, and baseless hot takes to drive engagement. This creates a rich environment to distinguish between reasoning-based arguments and mere assertions or emotional outbursts.

## 2. Labels
**1. analysis**
*   **Definition:** A structured argument backed by specific tactical observations, statistics, or historical context where evidence is verifiable.
*   **Examples:**
    *   "Argentina's mid-block completely neutralized the wings today, forcing everything through the center where Enzo was waiting."
    *   "Mbappe's expected goals (xG) is lower in the first half because France is playing a low block, leaving him isolated against 3 defenders."

**2. hot_take**
*   **Definition:** A bold, confident opinion stated with little to no supporting evidence or cherry-picked stats, often accusatory or absolute in nature.
*   **Examples:**
    *   "Messi is completely washed, he hasn't done anything but walk around all game. Worst player on the pitch."
    *   "Southgate is the worst manager in international football history, period."

**3. reaction**
*   **Definition:** An immediate emotional response or exclamation to a specific event on the pitch with no underlying argument or claim being made.
*   **Examples:**
    *   "OMG WHAT A GOAL!!! I CAN'T BELIEVE HE JUST DID THAT!"
    *   "No way that's a penalty... VAR is ruining the game."

## 3. Hard Edge Cases
**Ambiguous Case:** A post that combines strong emotion/accusation with a specific statistic.
*   *Example:* "Ronaldo is finished. 0 shots on target against Morocco proves he shouldn't be starting anymore."
*   *Handling Strategy:* If the post provides specific, verifiable evidence that would support the claim even if the opinionated framing was removed, label it `analysis`. If the evidence is extremely narrow, cherry-picked, or just used as a decorative element to make a baseless assertion sound credible (as in the example above), label it `hot_take`. The example above is a `hot_take` because one match's stat is used to make a sweeping, absolute assertion about a player being "finished."

## 4. Data Collection Plan
*   **Source:** Twitter Advanced Search (using keywords like "World Cup", specific match hashtags like #ARGFRA, player names).
*   **Target Size:** 200+ examples. Aiming for ~33% per label, but accepting anything between 20%-50% per label.
*   **Mitigation for Imbalance:** If one label (e.g., `reaction`) is overrepresented, I will specifically search for longer-form tweets or threads using keywords like "tactics", "xG", or "midfield" to find more `analysis` examples.

## 5. Evaluation Metrics
*   **Metrics:** Overall Accuracy, Precision/Recall/F1-score per class, and a Confusion Matrix.
*   **Why these metrics:** Accuracy alone isn't enough because the dataset might have slight class imbalances. F1-score for the `analysis` and `hot_take` classes is particularly important, as the model's ability to distinguish between these two (which are both opinionated but differ in reasoning) is the core goal of the project. The confusion matrix will help identify if the model is constantly misclassifying `hot_take` as `reaction`.

## 6. Definition of Success
*   **Success Criteria:** The fine-tuned model should achieve an overall accuracy of >75% and outperform the zero-shot Groq baseline by at least 10 percentage points. Furthermore, the F1-score for the `hot_take` class should be >0.70, proving it can distinguish unsupported claims from emotional reactions and reasoned analysis. This level of performance would make the classifier useful for a tool that filters out low-effort engagement bait in sports discussions.

## 7. AI Tool Plan
*   **Label stress-testing:** I will provide the label definitions to an LLM and ask it to generate 5 edge-case tweets about a World Cup match. I will use these to refine my decision rules before annotating.
*   **Annotation assistance:** I will use an LLM to pre-label a batch of 50 examples, but I will manually review and correct every single pre-assigned label to ensure quality.
*   **Failure analysis:** After evaluation, I will feed the misclassified examples to an LLM to help identify underlying patterns in the errors (e.g., "the model struggles with sarcasm" or "it heavily weights the word 'worst' towards hot_take").
