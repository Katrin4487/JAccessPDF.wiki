# Element Properties

The rules within the properties object of an `ElementStyle `are structured by a hierarchy of Java classes. This section details that hierarchy and the common properties available.

## Class Hierarchy of Block Style Properties

The foundation for block-level elements (like paragraphs or images) is the `ElementBlockStyleProperties` class. This class is indirectly abstract; its package-private constructor prevents it from being instantiated directly from outside its package. It consolidates all the common properties shared by block-level elements.

Specific property classes inherit from this base class:

* `ImageStyleProperties` and `SectionStyleProperties` inherit directly. (second is not implemented yet)
* `TextBlockStyleProperties` also inherits and serves as the parent class for further text-based blocks:
* `ParagraphStyleProperties` and `HeadlineProperties` are its child classes.

## Common Properties for Block-Level Elements

The following properties are defined in the base class `ElementBlockStyleProperties` and are available for most block-level elements:

### Spacing & Indentation

* **`space-before` / `space-after` (String):** Defines the vertical space before or after the element.
* **`start-indent` / `end-indent` (String):** Sets the indentation from the left and right edges.

### Padding

* `padding` (String): A shorthand to set the padding on all four sides simultaneously.
* **`padding-top` / `padding-bottom` / `padding-left` / `padding-right` (String):** Sets the padding for each side individually.

### Border

* **`border`(String):** A shorthand to define the border on all four sides.
* **`border-top` / `border-bottom` / `border-left` / `border-right` (String):** Defines the border for each side individually.

### Background

* **`background-color` (String):** Sets the background color (e.g., #FFFFFF or a color name).

### Layout & Break Control

* **`keep-with-next` (Boolean)**: When true, it attempts to keep the element on the same page as the following element.

* **`page-break-before` (Boolean)**: When true, it forces a page break before the element.

### Common Properties For Inline Elements
The class `InlineElementStyleProperties` holds the style properties of inline elements. Every inline element style has the property `backgroundColor` (`background-color`).


#### Inline Text Element Styles
`InlineTextElementStyleProperties` (abstract) is a direct chilf or `InlineElementStyleProperties`. Every Child has the following properties:

* **`textStyleName`:** (`text-style-name`) (unique) name of the `TextStyle` as `String`,
* **`textColor`:** (`text-color`) color of the text (e.g. green or #ffff ...) as `String`,
* **`textDecoration`:** (`text-decoration`) decoration attribute (underline, overline, line-through, blink) as `String`.

A child on InlineTextElementStyleProperties is the class TextRunStyleProperties. This class holds the Properties of TextRun objects but also for Hyperlinks. It has the following additional properties:
* **`baselineShift`:** (`baseline-shift`) shift attribute or height (super, sup, 3pt, 10%, -5pt...)