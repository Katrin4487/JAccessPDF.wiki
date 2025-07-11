# Inline Elements

**Inline Elements** are the building blocks of content that exist *inside* of a block-level element, such as a `Paragraph`. They allow for rich text formatting by mixing different types of content within a single line or paragraph.

All inline elements are based on the `InlineElement` interface and share common properties like `styleClass` and `variant` through the `AbstractInlineElement` base class.

---
## Types of Inline Elements

The specific type of element is determined by the `"type"` field in the JSON.

### `TextRun`
This is the most fundamental inline element. It represents a simple, continuous string of text.

* **JSON Type**: `"text-run"`
* **Key Property**: `text` (The string content to display).

---
### `Hyperlink`
A `Hyperlink` is a specialized `TextRun` that also functions as a clickable link.

* **JSON Type**: `"hyperlink"`
* **Key Properties**:
    * `text`: The visible text of the link.
    * `href`: The URL or destination the link points to.

---
### `Footnote`
This represents a footnote reference in the text. It consists of two parts: the reference mark and the content that appears at the bottom of the page.

* **JSON Type**: `"footnote"`
* **Key Properties**:
    * `index`: The text for the reference mark (e.g., "1", "*"). Defaults to `*` if not provided.
    * `inline-elements`: A list of other inline elements that make up the content of the footnote itself.

---
### `PageNumber`
This is a special, empty marker element. During the PDF generation process, it is replaced with the current page number.

* **JSON Type**: `"page-number"`
* **Note**: This element has no text content of its own.

---
## Example Usage in JSON

Here is how these elements can be combined inside a `Paragraph`:

```json
{
  "type": "paragraph",
  "style-class": "normal-text",
  "inline-elements": [
    {
      "type": "text-run",
      "text": "For more information, see page "
    },
    {
      "type": "page-number"
    },
    {
      "type": "text-run",
      "text": ". You can also visit our "
    },
    {
      "type": "hyperlink",
      "text": "website",
      "href": "[https://example.com](https://example.com)"
    },
    {
      "type": "footnote",
      "index": "1",
      "inline-elements": [
        { "type": "text-run", "text": "This is the footnote content." }
      ]
    }
  ]
}
```

## Usage in Java

```java
import de.kaiser.model.structure.*;

TextRun textRun = new TextRun("This is a simple text run.", "normal-text-style", null);
Hyperlink link = new Hyperlink("Visit our website", "link-style", "https://example.com");
List<InlineElement> footnoteContent = List.of(
    textRun,link
);

Footnote footnote = new Footnote("1", "footnote-style", footnoteContent);
PageNumber pageNum = new PageNumber("page-number-style");
```