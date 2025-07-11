# Overview
The de.k`aiser.model.structure` package contains the core data models that define the logical structure and content of a document. It forms the primary domain model for content intended for PDF generation and is designed for direct deserialization from a structure.json file using the Jackson library.

# Document Hierarchy
The package follows a clear, tree-like hierarchy to represent a document's structure:

* **`Document`:** The root object of the entire document. It contains metadata and a list of page sequences.
* **`PageSequence`:** Defines a sequence of pages that share a common layout (e.g., title pages, main body). Each sequence is composed of a header, footer, and body region.

* **`ContentArea`:** A simple container that holds a list of block-level elements for a header, body, or footer.

* **`Element`:** The central interface for all block-level elements, such as paragraphs (`Paragraph`), headlines (`Headline`), lists (`List`), or tables (`Table`).

* **`InlineElement`:** A specialized interface for all inline-level elements that can appear within a block element. Examples include simple text (`TextRun`), links (`Hyperlink`), or footnotes (`Footnote`).

## Key Concept: Jackson Polymorphism
The system makes extensive use of Jackson's polymorphism. A type field in the source JSON file (e.g., "type": "Paragraph") is used to determine which concrete Java class should be instantiated. These mappings are configured using `@JsonSubTypes` annotations on the `Element` and `InlineElement` interfaces.