# 🔍 Guide to Semantic Frame Analysis with EmoAtlas

Semantic frame analysis allows users to isolate and explore the immediate cognitive-emotional context of a specific word within a textual forma mentis network. EmoAtlas provides a streamlined way to extract and visualize these semantic frames, making it ideal for psycholinguistic investigations, metaphor analysis, or emotion-driven semantic mapping.

This guide explains how to extract the semantic frame of a word and visualize its immediate conceptual neighbors with customized focus and valence highlighting.

---

## 🧠 What is a Semantic Frame?

A **semantic frame** refers to the set of words and concepts directly connected to a target word in a forma mentis network. These connections can be syntactic (based on co-occurrence), or semantic (based on lexical relations like synonyms or hypernyms).

Visualizing a word's semantic frame helps:

* Reveal its cognitive and emotional associations.
* Understand how meaning is shaped by context.
* Explore emotional tones connected to a focal concept.

This technique is especially useful in analyzing metaphorical language, narrative roles, or psychological associations in text.

---

## ✅ Setup and Prerequisites

Before using the semantic frame functions, make sure the following are installed (see first page in this Wiki):

```bash
pip install emoatlas
python -m spacy download en_core_web_sm
```

Initialize the EmoScores object:

```python
from emoatlas import EmoScores
emos = EmoScores(language="english")
```

---

## 📝 Example Text and Network Generation

Let’s define a short passage and generate its textual forma mentis network:

```python

from emoatlas import EmoScores

# Initialize the emotional analyzer
emo = EmoScores(language="english")

# Positive framing of failure in education
text = (
    "Failure can be a powerful opportunity to learn and grow. "
    "Failure encourages people to grow and become better, while developing "
    "a deeper bond with life. Even though it can be hard to accept it,"
    "failure can enhance ambition, strength and progress. Without failure, would we be human? "
    "Maybe winning or succeeding always, in any occasion, would make us more brittle and fragile."
)

# 🧠 Extract and visualize the semantic frame of 'failure'
fmnt = emo.formamentis_network(text)
emo.draw_formamentis(
    fmn=fmnt,
    alpha_syntactic=0.4,
    alpha_hypernyms=0,
    alpha_synonyms=0,
    thickness=2
)
```
![Senza titolo](https://github.com/user-attachments/assets/35f9cf30-f7cb-45a6-8284-9ec90f1e80ab)


This network captures the syntactic and semantic relationships between all relevant words in the text. We also see that the **font size** of 'failure' is larger than other words. This is because in EmoAtlas font size is proportional to network closeness centrality, which has been used in past works to capture concept salience, i.e. how important a given concept is for a given piece of language. Here the text is about failure and 'failure' has higher closeness centrality/salience/larger font size.

However, we see that failure is not linked to all other words in the network. This means we could focus our attention on the semantic frame of 'failure'.

---

## 🔎 Extracting a Word's Semantic Frame

To extract the semantic frame of the word **"love"**, use:

```python
fmnt_failure = emo.extract_word_from_formamentis(fmnt, "failure")
emo.draw_formamentis(
    fmn=fmnt_failure,
    highlight="failure",
    alpha_syntactic=0.4,
    alpha_hypernyms=0,
    alpha_synonyms=0,
    thickness=2
)
```

This will return a new forma mentis network centered on the word 'failure', containing only the edges and nodes directly linked to it. This code can also visualize this word-centric network.

### Explanation of Parameters:

* `highlight='love'`: Emphasizes the word "love" visually.
* `alpha_syntactic=0.4`: Sets the transparency of syntactic links.
* `alpha_hypernyms=0`: Hides hypernym links for clarity.
* `alpha_synonyms=0`: Hides synonym links for focused analysis.

This renders a simplified and clean network showing only syntactic relationships relevant to the word 'failure'. The central concept is highlighted, and its neighbors reveal its contextual framing. Despite 'failure' being a negative word when considered in isolation, in the text is linked mostly with other positive words, i.e. its semantic frame is mostly negative. Notice the colour of the links: purple indicates contrastive associations between positive and negative words, links with neutral words inherit the colour of the other endpoint (e.g. red links bridge neutral and negative words).

![Senza titolo](https://github.com/user-attachments/assets/3ad6758d-0a9d-4ccd-9b19-924041365e67)


We can also check the specific emotions elicited by words in a given semantic frame using emotional flowers:

```python
sem_frame_failure = " ".join(fmnt_failure.vertices)
# 🌸 Visualize the emotional profile
emo.draw_formamentis_flower(sem_frame_failure, title="Emotional Flower: Failure as Growth")
```

![Senza titolo](https://github.com/user-attachments/assets/8478d012-4021-43c0-b25f-a6face30698f)


---

## 🧾 Recommended Use Cases

* **Emotion analysis**: Track affective framing around emotion-rich words.
* **Narrative profiling**: Study roles and attitudes attached to protagonists (e.g., love, war, freedom).
* **Metaphor detection**: Observe semantic incongruities and poetic structure.
* **Language learning**: Visualize how meaning clusters around key vocabulary.

---

## 📬 Contact

For feedback, questions, or academic collaboration, contact:

**Curator:** Massimo Stella
**Email:** [[massimo.stella-1@unitn.it](mailto:massimo.stella-1@unitn.it)](mailto:massimo.stella-1@unitn.it)

For methodological references, see:
Semeraro, A., Vilella, S., Improta, R. et al. (2025). *EmoAtlas: An emotional network analyzer of texts that merges psychological lexicons, artificial intelligence, and network science*. Behavior Research Methods, 57, 77. [https://doi.org/10.3758/s13428-024-02553-7](https://doi.org/10.3758/s13428-024-02553-7)

---

© EmoAtlas – University of Trento / University of Turin. All rights reserved.