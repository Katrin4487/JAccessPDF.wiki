# The Style

The `de.kaiser.model.style package` is the core of the visual design in this library. It defines how documents and their individual elements (paragraphs, tables, etc.) are rendered. The central class that bundles all style information from the `style.json` file is the `StyleSheet`.

## Architectural Overview

The styling system is based on four central concepts, which are configured in `style.json` or the `StyleSheet` class:

* **Layout Definitions**: Establish the fundamental page format.
* **Text Styles**: Define reusable font properties.

* **Element Styles**: Assign a concrete appearance to content elements.

* **Style Resolution**: The internal mechanism that inherits and applies styles.

### 1. Layout Definitions (page-master-styles & page-sequence-masters)

This is where the basic layout of each page is defined.

#### PageMasterStyle (simple-page-master)

Defines the layout of a single page template (e.g., size, margins, header/footer regions).

**JSON Example:**

```json

"page-master-styles": [
  {
    "name": "default-page",
    "page-width": "210mm",
    "page-height": "297mm",
    "margin-top": "2cm",
    "margin-bottom": "2cm",
    "margin-left": "2.5cm",
    "margin-right": "2.5cm",
    "header-extent": "1cm",
    "footer-extent": "1cm"
  }
]

```

#### EPageSequenceMaster (page-sequence-master)

Defines the sequence of page layouts. This can be used, for example, to specify that the first page has a different layout than all subsequent pages.

**JSON Example:**

```json

"page-sequence-masters": [
  {
    "name": "first-page-sequence",
 "page-width": "210mm",
    "page-height": "297mm",
    "margin-top": "2cm",
    "margin-bottom": "2cm",
    "margin-left": "2.5cm",
    "margin-right": "2.5cm",
    "header-extent": "1cm",
    "footer-extent": "1cm"
    
  },
{
    "name": "default-sequence",
    "page-width": "210mm",
    "page-height": "297mm",
    "margin-top": "2cm",
    "margin-bottom": "2cm",
    "margin-left": "2.5cm",
    "margin-right": "2.5cm",
    "header-extent": "1cm",
    "footer-extent": "1cm"
    
  },
{
    "name": "last-sequence",
    "page-width": "210mm",
    "page-height": "297mm",
    "margin-top": "2cm",
    "margin-bottom": "2cm",
    "margin-left": "2.5cm",
    "margin-right": "2.5cm",
    "header-extent": "1cm",
    "footer-extent": "1cm"
    
  }
]

```

An example in Java is:

```java

public class PageMasterCreator {

public List<PageMasterSequence> pageMasterSequenceList = new pageMasterSequenceList();
}

```
