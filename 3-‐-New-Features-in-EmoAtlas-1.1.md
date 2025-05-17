# EmoAtlas 1.1 Documentation: Mindset Stream Plotting and Network Export

This documentation outlines the functionality and usage of two advanced features available in the `EmoScores` class of the `emoatlas` 1.1 library:

* `plot_mindset_stream()` – for visualizing shortest conceptual pathways within textual forma mentis networks.
* `export_whole_fmnt()` – for structured export of textual forma mentis networks including their emotional classifications.

These functions support structured exploration, visualization, and export of semantic-emotional representations derived from text data. 📊🧠 They allow users to intuitively understand the underlying affective structures in language and cognition.

---

## 🌐 `plot_mindset_stream()`

### Description

The `plot_mindset_stream()` function generates a horizontal graph layout that visualizes the shortest semantic paths between two nodes (words/concepts) in a textual forma mentis network. Nodes are color-coded by emotional valence and laid out to highlight conceptual progression.

This function is ideal for identifying bridges and detours in conceptual flow. 🔍 It can help highlight how different emotional constructs are linked through specific language usage.

### Function Signature

```python
def plot_mindset_stream(
    self,
    graph,
    start_node,
    end_node,
    shortest_paths=None,
    top_quantile=None,
    figsize=(12, 8),
    title=" ",
    custom_font=10,
    marginset=0.3
):
```

### Parameters

* **graph** (list or FormamentisNetwork): A textual forma mentis network or compatible edgelist.
* **start\_node** (str): The initial node in the shortest path(s).
* **end\_node** (str): The final node in the shortest path(s).
* **shortest\_paths** (list of lists, optional): Precomputed shortest paths. If None, the function computes them.
* **top\_quantile** (float, optional): Quantile filter to retain only the highest-weight shortest paths.
* **figsize** (tuple): Size of the matplotlib figure.
* **title** (str): Title of the visualization.
* **custom\_font** (int): Base font size for node labels.
* **marginset** (float): Horizontal margins, both on the left and right sides, for avoiding that start/end nodes get clipped.

These parameters allow for flexible visual customization depending on the analytical focus. 🎯 Adjusting `figsize` and font size improves clarity in dense networks.

### Behavior

* Computes or accepts shortest paths.
* Scales horizontal node positions between the start and end node.
* Applies fixed padding to reduce clipping.
* Categorizes nodes using internal valence dictionaries (`positive`, `negative`, `neutral`).
* Node and edge attributes are visualized to reflect structure and semantics.

The layout ensures that emotional and structural distinctions are visually discernible. 💡 This is useful for spotting clusters or isolated transitions in meaning.

### Example Usage

```python
fmn = emos.formamentis_network("Joy connects to peace. The absence of peace can link to sadness. Sadness links to fear.")

# Visualize mindset stream between 'joy' and 'fear'
emos.plot_mindset_stream(
    graph=fmn,
    start_node='joy',
    end_node='fear',
    title='Conceptual Path: Joy to Fear',
    custom_font=30,
    figsize=(12, 8),
    marginset=0.25
)
```

![Senza titolo](https://github.com/user-attachments/assets/9100d505-26e8-49fb-9cf5-6708f4271580)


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