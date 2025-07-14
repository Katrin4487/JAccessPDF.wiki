# ListStyleProperties

The `de.kaiser.model.style.ListStyleProperties` class defines the style properties for list objects of the class `de.kaiser.model.structure.SimpleList`. These lists can be ordered (`<ol>`), unordered (`<ul>`), or definition lists (`<dl>`).

This class extends `TextBlockStyleProperties` and adds specific properties for rendering list item markers and their indentation.

---

## Styling Possibilities

`ListStyleProperties` can be set either directly on the Java object or through a JSON structure. The following table describes the available properties, their corresponding JSON keys, and their functions.

| JSON Property | Java Method | Description | Example Values |
| :--- | :--- | :--- | :--- |
| `list-style-type` | `setListStyleType(String)` | Defines the type of the list item marker. | **Unordered:** `"disc"`, `"circle"`, `"square"`, `"none"`<br>**Ordered:** `"decimal"`, `"lower-alpha"`, `"upper-alpha"`, `"lower-roman"`, `"upper-roman"` |
| `list-style-image` | `setListStyleImage(String)` | Uses an image as the list item marker. Expects a URL to the image. If set, this property overrides `list-style-type`. | `"url('path/to/image.png')"` |
| `list-style-position` | `setListStylePosition(String)` | Determines the position of the marker relative to the list item's text. | `"inside"` (indented with text), `"outside"` (default) |
| `provisional-distance-between-starts` | `setProvDistBetweenStarts(String)` | *Provisional:* Defines the horizontal distance between the start points of consecutive list items (useful for indentation). | `"1.5em"`, `"20px"` |
| `provisional-label-separation` | `setProvLabelSeparation(String)` | *Provisional:* Defines the separation between the list marker and the item's text. | `"0.5em"`, `"10px"` |

---

## How to Apply Styles

### Example in JSON

```json
{
  "style": {
    "target": "list",
    "list-style-type": "disc",
    "list-style-position": "outside",
    "provisional-label-separation": "0.5em",
    "color": "#333333",
    "font-size": "16px"
  }
}
```

### Example in Java (Builder Pattern)

You can create an instance of `ListStyleProperties`, set the desired properties, and then assign it to the list object.

```java
// Create a list object
SimpleList myList = new SimpleList();
myList.setOrdered(true); // Make it an ordered list

// Create and configure the style properties
ListStyleProperties styles = new ListStyleProperties();
styles.setListStyleType("upper-roman"); // I, II, III, ...
styles.setMarginLeft("2em"); // Inherited from TextBlockStyleProperties
styles.setListStylePosition("inside");

// Assign the styles to the list
myList.setStyle(styles);