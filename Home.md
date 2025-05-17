📦 EmoAtlas: Setup and First Steps Guide

Welcome to EmoAtlas, a library for extracting and analyzing emotion-based knowledge structures from natural language using textual forma mentis networks.

This guide walks you through setting up EmoAtlas from scratch, including installation and language model configuration. It also provides a sample usage to help you get started quickly with practical applications.

✅ 1. Install EmoAtlas

You can install EmoAtlas via pip:

pip install git+https://github.com/MassimoStel/emoatlas

Make sure you are using Python 3.7 or higher. We recommend setting up a virtual environment:

python -m venv emo_env
source emo_env/bin/activate  # On Windows use: emo_env\Scripts\activate

Then install EmoAtlas within the virtual environment. Installing in a clean environment helps avoid conflicts with other packages. This approach ensures reproducibility and cleaner dependency management.

🌍 2. Install spaCy Language Models

EmoAtlas relies on spaCy for tokenization and syntactic parsing. After installation, download the appropriate spaCy model depending on the language you intend to use.

English (default):

python -m spacy download en_core_web_sm

Italian:

python -m spacy download it_core_news_sm

Once installed, the library will auto-detect the language when you initialize the EmoScores class. You only need to do this once unless you're switching between multiple languages frequently. Language models are critical for correct word parsing and dependency recognition.

📚 3. Download Stopwords and WordNet

Some functionalities may require additional linguistic resources from the nltk package. For example, stopwords and synonyms from WordNet.

Install and configure them with:

pip install nltk
python -m nltk.downloader wordnet stopwords

This ensures semantic enrichment features like synonym mapping work properly. These resources are essential for deeper cognitive and lexical analysis tasks within EmoAtlas.

🧠 4. Basic Initialization

Here is a minimal Python snippet to get started:

from emoatlas import EmoScores

# Initialize the emotion model in English
emo = EmoScores(language="english")

This prepares the environment for emotion extraction, network building, and visualization. Initialization automatically loads the relevant lexicons and models for the specified language.

🌀 5. Example: Building and Visualizing a Textual Forma Mentis Network

Below is a complete example using EmoAtlas on a quirky text snippet.

from emoatlas import EmoScores
import emoatlas

# Initialize the analyzer
emo = EmoScores(language="english")

# Define a quirky text
text = "My unicorn giggles when it reads philosophy under moonlight."

# Build the textual forma mentis network
fmnt = emo.formamentis_network(text)

# Draw the emotional flower
emo.draw_formamentis_flower(text, title="Emotional Bloom of a Unicorn")

This example showcases how EmoAtlas turns creative language into structured emotional insight. The draw_formamentis_flower function automatically processes the text, computes emotion z-scores, and visualizes them using Plutchik’s flower model.

📈 Optional: Upgrade spaCy or EmoAtlas

If needed, you can upgrade dependencies to the latest versions:

pip install --upgrade spacy emoatlas

Keeping dependencies up to date ensures compatibility with new features and models. It is good practice to check for updates periodically if you're working on a long-term project.

🚀 Next Steps

Explore emotions with: emo.emotions(text)

Build networks: emo.formamentis_network(text)

Visualize: emo.plot_mindset_stream(...) or emo.draw_formamentis_flower(...)

These are the core building blocks of cognitive-emotional analysis in EmoAtlas. They allow you to scale from single sentence insights to large-scale narrative profiling.

📬 Maintainer Contact

For questions, updates, or contributions to this module, please contact:

Curator: Massimo StellaEmail: massimo.stella-1@unitn.it

This ensures centralized feedback and ongoing improvements. For publication or project use, proper citation is encouraged. Feedback helps the library evolve based on research and real-world use cases.

© EmoAtlas – University of Trento / University of Turin. All rights reserved. 🧪📚

The layout ensures that emotional and structural distinctions are visually discernible. 💡 This is useful for spotting clusters or isolated transitions in meaning.

### Example Usage

```python
# Build a network from text
fmn = emo.formamentis_network("Joy connects to peace and sadness links to fear.")

# Visualize mindset stream between 'joy' and 'fear'
emo.plot_mindset_stream(
    graph=fmn,
    start_node='joy',
    end_node='fear',
    title='Conceptual Path: Joy to Fear'
)
```

This example demonstrates how to create and visualize a path from a positive to a negative emotional domain. 🔄 It shows practical application in emotional trajectory analysis.

### Remarks

Use this function to examine emotional and conceptual bridges within text-derived networks. Useful in cognitive network science and psycholinguistic analyses.

Its intuitive output supports both qualitative and quantitative interpretations. 📚 Researchers can employ this for comparing texts, characters, or time-evolving networks.

---

## 📤 `export_whole_fmnt()`

### Description

The `export_whole_fmnt()` function saves the full content of a textual forma mentis network to a `.txt` file, including the list of edges and nodes grouped by emotional valence.

This enables easy sharing, inspection, and documentation of network data. 💾 It also facilitates interoperability with non-Python software environments.

### Function Signature

```python
def export_whole_fmnt(self, fmnt, filename):
```

### Parameters

* **fmnt**: A valid textual forma mentis network.
* **filename** (str): Name of the output text file (should include `.txt`).

With these arguments, you can preserve and distribute network structures. 🗂️ The file can serve as input for human analysis or further algorithmic processing.

### Output Structure

```txt
# Forma Mentis Network Export

## Edges
node1 -- node2
...

## Positive Nodes
joy
peace
...

## Negative Nodes
fear
sadness
...

## Neutral Nodes
sky
memory
...
```

This file format is readable and self-explanatory. 📄 It supports reproducibility by clearly separating emotion categories and connection structures.

### Example Usage

```python
# Export network to a file
emo.export_whole_fmnt(fmn, "network_output.txt")
```

The function can be used after any formamentis extraction pipeline. ✍️ Exported data ensures documentation compliance and project continuity.

### Remarks

This export is suitable for documentation, manual inspection, and use in external software. All nodes are automatically categorized using the valence database corresponding to the loaded language.

Exported networks can support meta-analyses, teaching materials, or collaborative modeling. 🔬 It is particularly valuable in interdisciplinary research.

---

## 🔁 Recommended Workflow

1. **Build** a textual forma mentis network from text using `formamentis_network()`.
2. **Visualize** semantic/emotional relationships with `plot_mindset_stream()`.
3. **Export** your network for archiving or further analysis with `export_whole_fmnt()`.

This sequence supports structured exploration and reporting of semantic-emotional relationships in natural language. 🧩 It is applicable across NLP, cognitive psychology, and computational humanities.

---

## 📬 Contact

For questions, updates, or contributions to this module, please contact:

**Curator:** Massimo Stella
**Email:** [[massimo.stella-1@unitn.it](mailto:massimo.stella-1@unitn.it)](mailto:massimo.stella-1@unitn.it)

This ensures centralized feedback and ongoing improvements. 💼 For publication or project use, proper citation is encouraged.

---

© EmoAtlas – University of Trento / University of Turin. All rights reserved. 🧪📚