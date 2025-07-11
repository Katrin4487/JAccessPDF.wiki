# Content Areas (`ContentArea`)

A `ContentArea` is a simple container that holds a list of block-level `Element` objects. It's used as the building block for the `header`, `body`, and `footer` regions within a `PageSequence`.

---
## Properties

| Property (`.json`) | Java Type      | Description                                                                    |
| ------------------ | -------------- | ------------------------------------------------------------------------------ |
| `elements`         | `List<Element>` | A list of block-level elements like `Paragraph` or `Table`. Defaults to an empty list if omitted. |

---
## Usage

The `ContentArea` acts as a wrapper for a list of content elements.

### From JSON (`structure.json`)

In your JSON structure, a `ContentArea` is an object with a single key, `elements`, which contains an array of element objects.

```json
"body": {
  "elements": [
    {
      "type": "paragraph",
      "style-class": "simple-paragraph",
      "inline-elements": []
    },
    {
      "type": "paragraph",
      "style-class": "simple-paragraph",
      "inline-elements": []
    }
  ]
}
```

### In Java
You can create an empty ContentArea or provide an existing list of Element objects.

```java

// Create an empty content area
ContentArea emptyArea = new ContentArea();

// Create a content area with a predefined list of elements
List<Element> myElements = List.of(new Paragraph(...), new Headline(...));
ContentArea filledArea = new ContentArea(myElements);
```

# The Element Structure (Overview)

The **`Element`** is the fundamental building block for all content within a document. Every piece of content, whether it's a paragraph, a headline, a table, or just a single word, is represented by a class that implements the `Element` interface.

---
## Block vs. Inline Elements

The architecture makes a clear distinction between two main categories of elements, which mirrors standards like HTML and XSL-FO.

### 1. Block-Level Elements (`Element` interface)
These are the major structural components of a document. They typically occupy their own space and define the main content flow.

* **Interface:** `de.kaiser.model.structure.Element`
* **Examples:** Paragraphs, headlines, lists, tables, and sections.
* **JSON Types:** Defined in the `ElementTypes` class (e.g., `"paragraph"`, `"headline"`).

### 2. Inline-Level Elements (`InlineElement` interface)
These elements exist **inside** a block-level element and represent a segment of its content, such as a formatted piece of text or an interactive component.

* **Interface:** `de.kaiser.model.structure.InlineElement`
* **Examples:** A run of text (`TextRun`), a page number reference, a hyperlink, or a footnote.
* **JSON Types:** Defined in the `InlineElementTypes` class (e.g., `"text-run"`, `"hyperlink"`).

---
## How it Works: Polymorphism with JSON

The system uses the Jackson library to automatically create the correct Java object based on a **`"type"`** field in the JSON.

This is achieved using the `@JsonTypeInfo` and `@JsonSubTypes` annotations on the `Element` and `InlineElement` interfaces. When Jackson deserializes the JSON, it reads the `"type"` field and instantiates the corresponding class defined in the annotations.

**Example `structure.json`:**
```json
{
  "elements": [
    {
      "type": "paragraph",
      "style-class": "normal-text",
      "inline-elements": [
        {
          "type": "text-run",
          "text": "This is a sentence with a "
        },
        {
          "type": "hyperlink",
          "href": "https://example.com",
          "text": "link"
        }
      ]
    }
  ]
}
```