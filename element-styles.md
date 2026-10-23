# Element Styles

`ElementStyle` is the central connector in the styling system. It links a `TextStyle` (font appearance) with layout properties (alignment, spacing, borders) and gives this combination a unique name that document elements can reference.

Every element in your document references an `ElementStyle` by name:
```java
new Paragraph("body-text", "content...")
new Headline("h1", "title", 1)
```

## The ElementStyle Record
```java
public record ElementStyle(
    String name,                      // Unique identifier (e.g., "body-paragraph", "h1")
    ElementTargetType targetElement,  // Element type (e.g., ElementTargetType.PARAGRAPH)
    ElementStyleProperties properties // Style properties for this element type
) { }
```

- **name**: The unique ID used in your document content
- **targetElement**: Element type from the `ElementTargetType` enum (e.g., `ElementTargetType.PARAGRAPH`)
- **properties**: Polymorphic object holding style data (`ParagraphStyleProperties`, `HeadlineStyleProperties`, etc.)

## Creating Element Styles

### Simple Factory Methods (Basic Styles)

Use these when you only need to link a `TextStyle` without additional properties:
```java
// Paragraph style
ElementStyle bodyStyle = ElementStyle.forParagraph("body-text", textStyleBody);

// Headline style
ElementStyle h1Style = ElementStyle.forHeadline("h1", textStyleH1);

// Other factories:
// ElementStyle.forList("bullet-list", textStyle);
// ElementStyle.forTableCell("cell-style", textStyle);
// ElementStyle.forTextRun("highlight-text", textStyle);
```

### Builder Methods (Advanced Styles)

Use builders for complex styles with spacing, alignment, and other properties:

**Paragraph Example:**
```java
ElementStyle justifiedParagraph = ElementStyle.paragraphBuilder("body-justify", textStyleBody)
    .withTextAlign(TextAlign.JUSTIFY)
    .withTextIndent("1cm")
    .withSpaceBefore("5pt")
    .withSpaceAfter("10pt")
    .withHyphenation(true)
    .build();
```

**Headline Example:**
```java
ElementStyle h1KeepWithNext = ElementStyle.headlineBuilder("h1-keep", textStyleH1)
    .withSpaceBefore("12pt")
    .withSpaceAfter("6pt")
    .withKeepWithNext(true)  // Prevents page break after headline
    .build();
```

Currently implemented builders: `paragraphBuilder()`, `headlineBuilder()`, `imageBuilder()`, and `textRunBuilder()`

## Complete Styling Workflow

**1. Define Fonts**
```java
FontFamilyList fontList = FontFamilyList.builder()
    .addFontFamily("Roboto")
        .addFont("fonts/Roboto-Regular.ttf", FontVariants.REGULAR)
        .addFont("fonts/Roboto-Bold.ttf", FontVariants.BOLD)
        .endFontFamily()
    .build();
```

**2. Define Text Styles**
```java
TextStyle.TextStyleFactory factory = new TextStyle.TextStyleFactory("Roboto");
TextStyle textBody = factory.normal("text-body", 12);
TextStyle textH1 = factory.bold("text-h1", 24);
```

**3. Define Element Styles**
```java
ElementStyle bodyStyle = ElementStyle.forParagraph("body-paragraph", textBody);
ElementStyle h1Style = ElementStyle.forHeadline("h1-headline", textH1);
```

**4. Build StyleSheet**
```java
StyleSheet styleSheet = StyleSheet.builder()
    .addTextStyle(textBody)
    .addTextStyle(textH1)
    .addElementStyle(bodyStyle)
    .addElementStyle(h1Style)
    .addPageMasterStyle(pageStyle)
    .build();
```

**5. Use in Document**
```java
Headline heading = new Headline("h1-headline", "My Document Title", 1);
Paragraph paragraph = new Paragraph("body-paragraph", "Hello world...");
```

The library automatically finds and applies the corresponding `ElementStyle` from your `StyleSheet`.

## Related Documentation

- [Font Management](https://github.com/Katrin4487/JAccessPDF/wiki/Fonts) - Configure fonts
- [Text Styles](https://github.com/Katrin4487/JAccessPDF/wiki/text-styles) - Define text appearance
- [Page Master Styles](https://github.com/Katrin4487/JAccessPDF/wiki/page-master-styles) - Define page layout