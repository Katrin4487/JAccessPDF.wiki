`ElementStyle` is the central "glue" of the styling system. It connects a `TextStyle` (the font's appearance) to a set of layout properties (like alignment, spacing, or borders) and gives this combination a unique name that document elements (like `Paragraph` or `Headline`) can reference.

Every element you add to your document (e.g., `new Paragraph("style-name", ...)` or `new Headline("style-name", ...)` refers to the name of an `ElementStyle` you define here.

# The ElementStyle Record

The `ElementStyle` record holds three key pieces of information:

```java
public record ElementStyle(
    String name,           // Unique identifier (e.g., "body-paragraph", "h1")
    String targetElement,  // The type of element this targets (e.g., "paragraph", "headline")
    ElementStyleProperties properties // A polymorphic object holding specific properties
) { ... }
```

* **name:** The unique ID you use to apply this style in your document content.
* `targetElement:` A string (from `StyleTargetTypes`) that tells the library what kind of properties to expect (e.g., `StyleTargetTypes.PARAGRAPH`).
* **properties**: The polymorphic object holding the actual style data. This will be an instance of `ParagraphStyleProperties`, `HeadlineStyleProperties`, `ListStyleProperties`, `TableCellStyleProperties`, etc., depending on the `targetElement`.

# Creating Element Styles (Core Model)

Manually creating an `ElementStyle` object (using `new ElementStyle(...)`) is verbose, as you must first create and populate the correct properties object (e.g., `new ParagraphStyleProperties()`).

To simplify this, the ElementStyle record provides two powerful sets of factory methods: simple factories (for basic styles) and builders (for advanced styles).

## 1. Simple Factory Methods (for Basic Styles)

Use these when you only need to link a TextStyle to an element, without adding other properties (like spacing or alignment).

```java
import de.fkkaiser.model.style.ElementStyle;
import de.fkkaiser.model.style.TextStyle;
// ... assume textStyleBody and textStyleH1 exist ...

// Create an ElementStyle for paragraphs
ElementStyle bodyStyle = ElementStyle.forParagraph(
    "body-text",    // The name we will use in new Paragraph("body-text", ...)
    textStyleBody   // The TextStyle object to use
);

// Create an ElementStyle for headlines
ElementStyle h1Style = ElementStyle.forHeadline(
    "h1",           // The name we will use in new Headline("h1", ...)
    textStyleH1     // The TextStyle object to use
);

// Other simple factories include:
// ElementStyle.forList("bullet-list", textStyleBody);
// ElementStyle.forTableCell("cell-style", textStyleBody);
// ElementStyle.forTextRun("highlight-text", textStyleHighlight);
// ...and so on.
```

## 2. Builder Methods (for Advanced Styles)

This is the recommended approach for creating complex, reusable styles. The builder provides a fluent API to set all available properties for a specific element type.

Currently, `paragraphBuilder(...)` and `headlineBuilder(...)` are implemented.

Advanced Paragraph Style Example:

```java
import de.fkkaiser.model.style.ElementStyle;
import de.fkkaiser.model.style.TextStyle;
// ... assume textStyleBody exists ...

// Use the paragraphBuilder for detailed control
ElementStyle justifiedParagraph = ElementStyle.paragraphBuilder(
    "body-justify", // The name of this new style
    textStyleBody     // The base text style to use
)
    .withTextAlign("justify")  // Justify the text
    .withTextIndent("1cm")     // Indent the first line
    .withSpaceBefore("5pt")    // Add 5pt spacing above the paragraph
    .withSpaceAfter("10pt")    // Add 10pt spacing below the paragraph
    .withHyphenation(true)     // Enable automatic hyphenation
    .build();                  // Build the final ElementStyle
```

Advanced Headline Style Example:

```java
import de.fkkaiser.model.style.ElementStyle;
import de.fkkaiser.model.style.TextStyle;
// ... assume textStyleH1 exists ...

// Use the headlineBuilder
ElementStyle h1KeepWithNext = ElementStyle.headlineBuilder(
    "h1-keep",    // The name of this new style
    textStyleH1     // The base text style to use
)
    .withSpaceBefore("12pt")   // Add space above the headline
    .withSpaceAfter("6pt")     // Add space below the headline
    .withKeepWithNext(true)  // Prevents a page break after this headline
    .build();
```

## How Element Styles are Used (Full Workflow)

1. **Define Fonts:** Create a `FontFamilyList` (see [Font Configuration](https://www.google.com/search?q=Fonts.md)).
2. **Define Text Styles:** Create `TextStyle` objects (e.g., "body-text", "h1-text") using the `TextStyleFactory` (see [Defining Text Styles (TextStyle)](https://www.google.com/search?q=TextStyles.md)).
3. **Define Element Styles:** Create `ElementStyle` objects (e.g., "main-paragraph", "main-heading") using the factory methods or builders shown above. This links your `TextStyle` (from step 2) to layout properties.
4. **Build StyleSheet:** Add your `TextStyle` objects and your` ElementStyle` objects to the `StyleSheet.builder()`.

```java
StyleSheet styleSheet = StyleSheet.builder()
    .addTextStyle(textStyleBody)
    .addTextStyle(textStyleH1)
    .addElementStyle(bodyStyle)
    .addElementStyle(h1Style)
    // ... add PageMasterStyle, etc.
    .build();
```

5. **Use in Document:** In your Document model, create elements using the name of the ElementStyle you defined in step 3.
 
```java
Headline heading = new Headline("h1", "My Document Title", 1);
Paragraph paragraph = new Paragraph("body-text", "Hello world, this is my paragraph...");

// The library will automatically find the "h1" and "body-text" ElementStyles
// in the StyleSheet and apply all their properties.
```