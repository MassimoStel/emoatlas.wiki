# 📦 EmoAtlas Setup Guide

Welcome to **EmoAtlas**, a library for extracting and analyzing emotion-based knowledge structures from natural language using textual forma mentis networks.

This guide walks you through setting up EmoAtlas from scratch, including installation and language model configuration. It also provides a sample usage to help you get started quickly with practical applications.

---

## ✅ 1. Install EmoAtlas

You can install EmoAtlas via `pip`:

```bash
pip install git+https://github.com/MassimoStel/emoatlas
```

If you are working on Google Colab, then your installation command will be:

```bash
!pip install git+https://github.com/MassimoStel/emoatlas
```

Make sure you are using Python 3.7 or higher. We recommend setting up a virtual environment:

```bash
python -m venv emo_env
source emo_env/bin/activate  # On Windows use: emo_env\Scripts\activate
```

Then install EmoAtlas within the virtual environment. Installing in a clean environment helps avoid conflicts with other packages. This approach ensures reproducibility and cleaner dependency management.

---

## 🌍 2. Install spaCy Language Models

EmoAtlas relies on spaCy for tokenization and syntactic parsing. After installation, download the appropriate spaCy model depending on the language you intend to use.

### English (default):

```bash
python -m spacy download en_core_web_lg
```

### Italian:

```bash
python -m spacy download it_core_news_lg
```
These models perform syntactic parsing and are key to building textual forma mentis networks. Once installed, the library will auto-detect the language when you initialize the `EmoScores` class. You only need to do this once unless you're switching between multiple languages frequently. Language models are critical for correct word parsing and dependency recognition.

Remember that in Google Colab you should prepend ! to any shell command, e.g. !python -m spacy download en_core_web_sm could be correct in Google Colab.

---

## 📚 3. Download Stopwords and WordNet

Some functionalities may require additional linguistic resources from the `nltk` package. For example, stopwords and synonyms from WordNet.

Install and configure them with:

```bash
pip install nltk
import nltk
nltk.download('wordnet') #This is for using EmoAtlas in English
# nltk.download('omw-1.4') #This is for EmoAtlas in Italian
```

Wordnet ensures semantic enrichment features like synonym mapping work properly. These resources are essential for deeper cognitive and lexical analysis tasks within EmoAtlas.

---

## 🧠 4. Basic Initialization

Here is a minimal Python snippet to get started:

```python
from emoatlas import EmoScores

# Initialize the emotion model in English
emo = EmoScores(language="english")
```

This prepares the environment for emotion extraction, network building, and visualization. Initialization automatically loads the relevant lexicons and models for the specified language.

---

## 🌀 5. Example: Building and Visualizing a Textual Forma Mentis Network

Below is a complete example using EmoAtlas to build a textual forma mentis network:

```python
from emoatlas import EmoScores
import emoatlas

# Initialize the analyzer
emo = EmoScores(language="english")

# Define a quirky text
text = "Today we are going to talk about how the human brain works. The human brain is a fascinating and complex system, whose neuronal circuitry gives rise to cognition in ways that are only partially known and explored. We ignore many of its fascinating mechanisms."

# Build the textual forma mentis network
fmnt = emo.formamentis_network(text)
emo.draw_formamentis(fmnt)
```

![immagine](https://github.com/user-attachments/assets/e959ef4a-7abb-45bd-ad0f-72900efef616)


This example showcases how EmoAtlas turns creative language into structured conceptual associations. 

---

## 📈 Optional: Upgrade spaCy or EmoAtlas

If needed, you can upgrade dependencies to the latest versions:

```bash
pip install --upgrade spacy emoatlas
```

Keeping dependencies up to date ensures compatibility with new features and models. It is good practice to check for updates periodically if you're working on a long-term project.

---

## 🚀 Next Steps

* Explore emotions with: `emo.emotions(text)`
* Build networks: `emo.formamentis_network(text)`
* Visualize: `emo.plot_mindset_stream(...)` or `emo.draw_formamentis_flower(...)`

These are the core building blocks of cognitive-emotional analysis in EmoAtlas. They allow you to scale from single sentence insights to large-scale narrative profiling.

---

## 📬 Maintainer Contact

For questions, updates, or contributions to this module, please contact:

**Curator:** Massimo Stella
**Email:** [[massimo.stella-1@unitn.it](mailto:massimo.stella-1@unitn.it)](mailto:massimo.stella-1@unitn.it)

This ensures centralized feedback and ongoing improvements. For publication or project use, proper citation is encouraged. Feedback helps the library evolve based on research and real-world use cases.

---

© EmoAtlas – University of Trento / University of Turin. All rights reserved. 🧪📚