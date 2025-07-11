# Text Elements (`TextBlock`)

Text Elements are the primary components for displaying textual content in the document. They are all built upon the abstract base class **`TextBlock`**, which provides a foundation of shared properties and behavior for any block-level element that contains text.

---
# Common Properties & Behavior

All classes that extend `TextBlock` share the following core features:

* **`style-class`** (`String`): **Required.** A mandatory reference to a style definition. The system will throw an `IllegalArgumentException` if this is null or empty.
* **`inline-elements`** (`List<InlineElement>`): This list holds the actual content of the text block. It can contain a mix of different inline elements like `TextRun`, `Hyperlink`, etc.
* **`variant`** (`String`): An optional property used to specify a semantic variation of the element (e.g., "warning", "note") which can be used for special styling.
* **Style Resolution**: Every `TextBlock` uses a sophisticated `resolveStyles()` method to calculate its final appearance. It automatically inherits styles from its parent container and merges them with the specific style defined by its `styleClass`.

---
## Concrete Implementations

While all text elements share the common `TextBlock` structure, they are distinguished in the JSON by their `type`.

### `Paragraph`
This is the standard element for a block of continuous text.

* **JSON Type**: `"paragraph"`
* **Usage**: It directly uses the functionality of `TextBlock` without adding new properties.

### `Headline`
This element is used for document, chapter, or section titles.

* **JSON Type**: `"headline"`
* **Unique Property**: It adds a mandatory `level` property (`int`) to define its hierarchy (corresponding to h1-h6 in HTML). If the level is not specified in the JSON, it defaults to `1`.

---
### Example Usage in JSON

Here is how a `Paragraph` and a `Headline` would look inside an `elements` array:

```json
{
  "elements": [
    {
      "type": "headline",
      "style-class": "h1-style",
      "level": 1,
      "inline-elements": [
        { "type": "text-run", "text": "My Document Title" }
      ]
    },
    {
      "type": "paragraph",
      "style-class": "normal-text",
      "inline-elements": [
        { "type": "text-run", "text": "This is the first paragraph of the document." }
      ]
    }
  ]
}
```
### Example Using Java

```java
import de.kaiser.model.structure.Paragraph;
import de.kaiser.model.structure.Headline;
import de.kaiser.model.structure.InlineElement;
import de.kaiser.model.structure.TextRun;
import java.util.List;

// ---

List<InlineElement> myContent = List.of(
    new TextRun("This is a simple text")
);

Paragraph paragraph = new Paragraph("normal-text", myContent);
Headline headline = new Headline("headline-text", myContent);
```
