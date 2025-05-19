# 🌸 Guide to Visualizing Emotional Flowers with EmoAtlas

The **emotional flower** visualization in the EmoAtlas library is a powerful tool to interpret and communicate the emotional content of a text. It is based on Plutchik's wheel of emotions (Plutchik, 1982) and presents a structured and statistically grounded snapshot of which emotions are over- or under-represented in a given text.

This guide explains how to generate emotional flowers using the `draw_formamentis_flower()` function and interpret them based on z-score computations. It also provides two illustrative examples: one depicting negative emotions (anger and sadness), the other showing positive ones (joy and trust).

For methodological details, please refer to: [[Semeraro et al., 2025](https://doi.org/10.3758/s13428-024-02553-7)](https://doi.org/10.3758/s13428-024-02553-7).

---

## 📊 What is an Emotional Flower?

The emotional flower is a **visual representation of z-scores** computed over Plutchik’s eight core emotions:

* Joy, Trust, Fear, Surprise, Sadness, Disgust, Anger, Anticipation

Each petal in the flower represents one emotion. The petal size reflects the **standardized score (z-score)** of that emotion relative to a baseline derived from a normative lexicon or text corpus.

* **Positive z-scores** (greater than +1.96): Emotion is significantly over-represented.
* **Negative z-scores** (less than -1.96): Emotion is significantly under-represented.
* **Grey petals**: Emotions not significantly different from baseline.

This significance threshold reflects a 95% confidence level (p < 0.05) under a normal approximation. The flower thus acts as a statistical visualization tool that reveals deviations in emotional expression from a standard distribution.

---

## ✅ Setup and Initialization

Before generating emotional flowers, install the library and language models as outlined in the setup guide. Then:

```python
from emoatlas import EmoScores
emo = EmoScores(language="english")
```

This initializes the emotional lexicons, spaCy models, and other internal resources needed for textual analysis.

---

## 🔥 Example 1: Text Rich in Anger and Sadness

```python
text="I can't believe how horrible this day has been. Everything is wrong, unfair, and painful. I feel betrayed, lost, and deeply disappointed. Nothing ever gets better."

emo.draw_statistically_significant_emotions(text)

```
![Senza titolo](https://github.com/user-attachments/assets/b320fc1d-11f9-4adc-a8f6-9db8558b7faa)




### Interpretation:

* Large red and blue petals will indicate significantly elevated **anger** and **sadness** z-scores.
* Other emotions (e.g., joy, trust) will likely be suppressed and shown as grey or very small.
* This helps identify emotional bias or distress signals in expressive writing or mental health contexts.

---

## 🌞 Example 2: Text Rich in Joy and Trust

```python
positive_text = (
    "Today was absolutely wonderful. I am so grateful to have friends who care and support me. The sunshine, the laughter, the kindness—I feel inspired and full of hope."
)

emo.draw_formamentis_flower(
    text=positive_text,
    title="Emotional Flower - Joyful Text"
)
```
![Senza titolo](https://github.com/user-attachments/assets/da71cbd8-bbaa-400d-a739-694974764305)


### Interpretation:

* Large yellow and green petals will highlight elevated **joy** and **trust**.
* Negative emotions like anger or fear will be near zero, appearing grey or non-existent.
* This is useful in well-being evaluations, positive communication studies, or sentiment benchmarking.

---

## 🧠 Statistical Underpinnings

The z-scores used in emotional flowers are calculated as:

```math
z = (x - μ) / σ
```

Where:

* `x` is the observed emotion frequency in the target text
* `μ` is the mean emotion frequency in the baseline
* `σ` is the standard deviation of the baseline distribution

In EmoAtlas, the baseline is typically sampled 300 times from a reference lexicon to produce a distribution of expected emotional frequencies. This sampling approach ensures robustness and reduces the risk of skewed results due to small sample sizes.

The computed z-scores measure how far each observed emotion deviates from what would be expected by chance, normalized by variability. This allows meaningful comparisons across different texts, independent of their length or structure.

These pseudo z-scores can be obtained directly with the command:

```python
text="I can't believe how bad this day has been. I feel lost but still hopeful and vigilant."

emo.zscores(text)

```

---

## 🧾 References

For complete details on the emotion modeling, statistical testing, and validation:

Semeraro, A., Vilella, S., Improta, R. et al. (2025). EmoAtlas: An emotional network analyzer of texts that merges psychological lexicons, artificial intelligence, and network science. *Behavior Research Methods*, 57, 77. [https://doi.org/10.3758/s13428-024-02553-7](https://doi.org/10.3758/s13428-024-02553-7)

---

For further assistance, contact:
**Massimo Stella** – [[massimo.stella-1@unitn.it](mailto:massimo.stella-1@unitn.it)](mailto:massimo.stella-1@unitn.it)

© EmoAtlas – University of Trento / University of Turin. All rights reserved.