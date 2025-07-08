# The Style

The `de.kaiser.model.style package` is the core of the visual design in this library. It defines how documents and their individual elements (paragraphs, tables, etc.) are rendered. The central class that bundles all style information from the `style.json` file is the `StyleSheet`.

## 🏛️ Architectural Overview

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


An example in Java is:

```java

public class PageMasterCreator {

   List<PageMasterSequence> pageMasterSequenceList(){
      PageMasterStyle style = new PageMasterStyle(
                "Standard Layout",
                "29.7cm",
                "21cm",
                "2cm",
                "2cm",
                "2.5cm",
                "2.5cm",
                "1.5cm",
                "1.5cm"
        );
     PageMasterStyle style2 = new PageMasterStyle(
                "Standard Layout 2",
                "29.7cm",
                "21cm",
                "2cm",
                "2cm",
                "2.5cm",
                "2.5cm",
                "1cm",
                "1cm"
        );
     return List.of(style1,style2);

   }
}

```

### 2. Text Style Definitions

The `TextStyle` record is defined in the` package de.kaiser.model.style` and defines a reusable, named font style within the application. It encapsulates all the necessary attributes to describe a specific text appearance, such as for a headline or body text.


#### Json Example

Here is an example of how a list of TextStyle objects might look in a `.json` file:

```json

[
  {
    "name": "headline",
    "font-size": "18pt",
    "font-family-name": "Helvetica",
    "font-weight": "400",
    "font-style": "normal"
  },
  {
    "name": "normal-text",
    "font-size": "11pt",
    "font-family-name": "Times New Roman",
    "font-weight": "400",
    "font-style": "normal"
  },
  {
    "name": "emphasis",
    "font-size": "11pt",
    "font-family-name": "Times New Roman",
    "font-weight": "400",
    "font-style": "italic"
  }
]
```
