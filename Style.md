# The Style

The `de.kaiser.model.style package` is the core of the visual design in this library. It defines how documents and their individual elements (paragraphs, tables, etc.) are rendered. The central class that bundles all style information from the `style.json` file is the `StyleSheet`.

## 🏛️ Architectural Overview

The styling system is based on four central concepts, which are configured in `style.json` or the `StyleSheet` class:

* **Layout Definitions**: Establish the fundamental page format.
* **Text Styles**: Define reusable font properties.

* **Element Styles**: Assign a concrete appearance to content elements.

* **Style Resolution**: The internal mechanism that inherits and applies styles.

### 1. Layout Definitions

This section defines the fundamental layout properties of pages within the document. It is divided into master styles for single pages (page-master-styles) and sequences that determine how these master pages are used (page-sequence-masters). Second is not implemented yet. Temporary only one page-master-style is setable for all pages.

#### `PageMasterStyle` (`simple-page-master`)

A `PageMasterStyle` defines the layout for a single page template. This includes its physical dimensions (like size, margins or columns) and the space reserved for headers and footers.

#### JSON Example

The following example shows how a list of `PageMasterStyle` objects might be defined in the `.json` configuration file:

```json
"page-master-styles": [
    {
      "name": "main-content",
      "page-height": "29.7cm",
      "page-width": "21cm",
      "margin-right": "1cm",
      "margin-top": "1cm",
      "margin-left": "2cm",
      "margin-bottom": "2cm",
      "column-count": "2",
      "column-gap": "0.2cm",
      "header-extent": "2cm",
      "footer-extent": "9cm"
    }
  ]
```

#### Attribute Explanations

* **name (String):** A unique identifier for the page master style.
* **page-width (String):** The total width of the page. The value must include a unit (e.g., mm, cm, in).
* **page-height (String):** The total height of the page. The value must include a unit.
* **margin-top (String):** The size of the top margin. The value must include a unit (e.g., mm, cm, in).
* **margin-bottom (String):** The size of the bottom margin. The value must include a unit (e.g., mm, cm, in).
* **margin-left (String):** The size of the left margin. The value must include a unit (e.g., mm, cm, in).
* **margin-right (String):** The size of the right margin. The value must include a unit (e.g., mm, cm, in).
* **column-count (String):** Count of columns.
* **column-gap (String):** Space between the defined columns. The value must include a unit (e.g., mm, cm, in).
* **header-extent (String):** The amount of space reserved for the page header, measured from the top edge of the page. The value must include a unit (e.g., mm, cm, in).
* **footer-extent (String):** The amount of space reserved for the page footer, measured from the bottom edge of the page. The value must include a unit (e.g., mm, cm, in).

#### Java Example

You can create page styles by setting all values manually, or (recommended) by using the convenient `PageSize` enum.

```java
import de.kaiser.model.style.PageMasterStyle;
import de.kaiser.model.style.PageMasterStyle.PageSize; // Enum importieren
import java.util.List;

public class PageMasterCreator {

    /**
     * Creates a list of available page layouts.
     */
    public List<PageMasterStyle> createPageStyles() {

        // --- Option 1: Using the PageSize enum (Recommended) ---
        // Ideal for standard sizes like A4, A5 etc.
        PageMasterStyle a4Style = new PageMasterStyle(
                "Standard-A4",
                PageSize.A4_PORTRAIT,
                "2cm",      // marginTop
                "2cm",      // marginBottom
                "2.5cm",    // marginLeft
                "2.5cm",    // marginRight
                "1.5cm",    // headerExtent
                "1.5cm",    // footerExtent
                "1",        // columnCount
                "0cm"       // columnGap
        );

        // --- Option 2: Using the simple default constructor ---
        // This creates a default A4 Portrait page.
        PageMasterStyle defaultA4 = new PageMasterStyle("A4-Default");


        // --- Option 3: Defining all values manually ---
        // Useful for fully custom page sizes.
        PageMasterStyle customStyle = new PageMasterStyle(
                "Zweispaltig-Custom",
                "29.7cm",   // pageHeight
                "21cm",     // pageWidth
                "1cm",      // marginTop
                "2cm",      // marginBottom
                "2cm",      // marginLeft
                "1cm",      // marginRight
                "2cm",      // headerExtent
                "9cm",      // footerExtent
                "2",        // columnCount
                "0.5cm"     // columnGap
        );

        return List.of(a4Style, defaultA4, customStyle);
    }
}
```
### 2. Text Style Definitions

The `TextStyle` record, defined in the `de.kaiser.model.style package`, represents a reusable, named font style within the application. It encapsulates all the necessary attributes to describe a specific text appearance, such as for a headline or body text. Using these styles ensures a consistent look and feel across the application.

### JSON Example

The text styles can be configured via a `.json` file. The following example shows a list of `TextStyle` objects as they might be defined in the configuration file:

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

#### Attribute Explanations

* **name (String):** A unique identifier for the text style. This name is used to reference the style elsewhere in the application.
* **font-size (String):** Defines the font size. The value should be specified with a unit, such as pt (points) or px (pixels).
* **font-family-name (String):** The name of the font family to be used (e.g., "Helvetica", "Times New Roman").
* **font-weight (String):** Specifies the weight of the font. A value of "400" corresponds to normal weight, while "700" is bold.
* **font-style (String):** Defines the font style, such as "normal" or "italic".

#### Font Mapping Constraint

It is crucial that for each `TextStyle`, the triplet of `font-family-name`, `font-weight`, and `font-style` has a direct counterpart in the `font-families` list (see section: Fonts).

The mapping works as follows:

* The `font-family-name` must match a parent name entry in the `font-families` list.
* Within that font family, there must be a `font-type` definition that has the exact same values for `font-weight` and `font-style`.
* These three values together act as the unique identifier that allows the system to map a specific font file to the text style.

#### Java Example

```java
import de.kaiser.model.style.TextStyle;

class TextStyleGenerator {

    TextStyle createTextStyle() {
      
        String name = "headline-font";
        String fontSize = "16px";
        String fontFamilyName = "Arial";
        String fontWeight = "bold";
        String fontStyle = "italic";

        TextStyle textStyle = new TextStyle(name, fontSize, fontFamilyName, fontWeight, fontStyle);
        return textStyle;
    }
}
```

### 3. Element Styles (element-styles)

The `element-styles` define the specific appearance and behavior of content elements such as headlines, paragraphs, or images. Each style is represented by an `ElementStyle` object, which is defined in the d`e.kaiser.model.style.ElementStyle` class.

Each `ElementStyle` is assigned to exactly one element type and determines its presentation properties.

#### JSON Example

The following example shows a list of `ElementStyle` objects in the `.json` configuration file.

```json
"element-styles": [
  {
    "name": "h1-style",
    "target-element": "headline",
    "properties": {
      "text-style-name": "headline",
      "space-before": "12pt",
      "space-after": "6pt"
    }
  },
  {
    "name": "standard-paragraph",
    "target-element": "paragraph",
    "properties": {
      "text-style-name": "normal-text",
      "text-align": "justify",
      "line-height": "1.5"
    }
  },
  {
    "name": "centered-image",
    "target-element": "image",
    "properties": {
      "width": "80mm",
      "horizontal-align": "center",
      "space-after": "10pt"
    }
  }
]
```

#### Attribute Explanations

* **name (String):** A unique identifier for the element style.
*  **target-element (String):** Defines which element type this style applies to. Each style can only be assigned to a single element type. The permissible values are defined as constants in` de.kaiser.model.style.StyleTargetTypes` and include:
   * headline
   * paragraph
   * list
   * table
   * table-cell
   * section
   * text-run
   * image
* **properties (Dictionary):** A key-value map that contains the specific style properties for the `target-element`.

**Important Note:** The allowed keys and values within the properties object depend on the `target-element`. For each element type, there is a dedicated Properties class that precisely specifies which parameters are valid for that element.

#### Java Example

```java
import de.kaiser.model.style.HeadlineStyleProperties;
import de.kaiser.model.style.ElementStyle;

class ElementStyleGenerator {

   public void generateElementStyle(){
      HeadlineStyleProperties properties = new HeadlineStyleProperties();
      ElementStyle elementStyle = new ElementStyle("main-headline", StyleTargetTypes.HEADLINE, properties);

      return elementStyle
   }     
}