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


This network captures the syntactic and semantic relationships between all relevant words in the text. We also see that the **font size** of 'failure' is larger than other words. This is because in EmoAtlas font size is proportional to word closeness, which has been used in past works to capture concept salience, i.e. how important a given concept is for a given piece of language. Here the text is about failure and failure has higher closeness centrality/salience/larger font size.

---

## 🔎 Extracting a Word's Semantic Frame

To extract the semantic frame of the word **"love"**, use:

```python
fmnt_love = emos.extract_word_from_formamentis(fmnt, 'love')
```

This will return a new forma mentis network centered on the word "love", containing only the edges and nodes directly linked to it.

---

## 🎨 Visualizing the Semantic Frame

Now you can visualize this word-centric network using:

```python
emos.draw_formamentis(
    fmn=fmnt_love,
    highlight='love',
    alpha_syntactic=0.4,
    alpha_hypernyms=0,
    alpha_synonyms=0
)
```

### Explanation of Parameters:

* `highlight='love'`: Emphasizes the word "love" visually.
* `alpha_syntactic=0.4`: Sets the transparency of syntactic links.
* `alpha_hypernyms=0`: Hides hypernym links for clarity.
* `alpha_synonyms=0`: Hides synonym links for focused analysis.

This renders a simplified and clean network showing only syntactic relationships relevant to the word "love". The central concept is highlighted, and its neighbors reveal its contextual framing.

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