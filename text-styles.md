# Text Styles

Once you've configured your fonts (see [Font Management](https://github.com/Katrin4487/JAccessPDF/wiki/Fonts)), define reusable text styles using the `TextStyle` record.

A `TextStyle` is a named template that combines font properties (family, size, weight, style) into a single definition that can be referenced throughout your document.

## Why Use Text Styles?

**Consistency**: Ensures uniform appearance for headings, body text, captions, etc.

**Maintainability**: Change all instances by modifying one style definition

**Separation of Concerns**: Separates visual appearance from content structure

## The TextStyle Record
```java
public record TextStyle(
    String name,           // Unique identifier (e.g., "body-text", "heading1")
    String fontSize,       // Size with unit (e.g., "12pt", "16px")
    String fontFamilyName, // Must match a FontFamily name (e.g., "Roboto")
    String fontWeight,     // Weight (e.g., "400", "700")
    String fontStyle       // Style ("normal", "italic", "oblique")
) { }
```

**Critical:** The `fontFamilyName` must exactly match a name from your `FontFamilyList`. Mismatches cause PDF/UA validation errors. The library validates this during PDF generation.

## Creating Text Styles

### Recommended: Using TextStyleFactory

The `TextStyleFactory` is the cleanest way to create multiple styles sharing the same font family:
```java
// 1. Create a factory for your font family
TextStyle.TextStyleFactory factory = new TextStyle.TextStyleFactory("Roboto");

// 2. Create styles with convenient methods
TextStyle heading1 = factory.bold("h1-text", 24);           // 24pt bold
TextStyle bodyText = factory.normal("body-text", 12);       // 12pt regular
TextStyle emphasis = factory.italic("emphasis-text", 12);   // 12pt italic
TextStyle strong = factory.boldItalic("strong-text", 12);   // 12pt bold italic
TextStyle quote = factory.oblique("quote-text", 11);        // 11pt oblique

// 3. Add to StyleSheet
StyleSheet styleSheet = StyleSheet.builder()
    .addTextStyle(heading1)
    .addTextStyle(bodyText)
    .addTextStyle(emphasis)
    .addTextStyle(strong)
    .addTextStyle(quote)
    .build();
```

**Factory Methods:**
- `normal(name, size)` - Regular weight, normal style
- `bold(name, size)` - Bold weight (700), normal style
- `italic(name, size)` - Regular weight, italic style
- `boldItalic(name, size)` - Bold weight, italic style
- `oblique(name, size)` - Regular weight, oblique style

Font size is in points (pt). Sizes less than 1 default to 12pt.

### Alternative: Direct Construction

For custom font weights or JSON deserialization:
```java
TextStyle customStyle = new TextStyle(
    "custom-light",          // name
    "10px",                  // fontSize (note the unit)
    "Open Sans",             // fontFamilyName
    "300",                   // fontWeight (custom)
    "normal"                 // fontStyle
);
```

Use the factory when possible—it's less error-prone.

## Validation

The `PdfGenerationFacade` validates your configuration before generating PDFs:

✅ **Font Family Exists**: Every `fontFamilyName` must exist in your `FontFamilyList`

✅ **Font Variant Exists**: The specific combination of `fontWeight` and `fontStyle` must be defined as a `FontType`

If validation fails, an `IllegalArgumentException` is thrown with details about the missing font or variant.

## Using Text Styles in Your Document

`TextStyle` objects are referenced by `ElementStyle` objects, which apply them to document elements:
```java
// Define text style
TextStyle bodyTextStyle = factory.normal("body-text", 12);

// Link it to an element style
ElementStyle paragraphStyle = ElementStyle.forParagraph("para-default", bodyTextStyle);

// Use in document
Paragraph para = new Paragraph("para-default", "Your content here");
```

The `name` you assign to a `TextStyle` is how you reference it in element style definitions.

For more details on styling elements, see [Element Styles](https://github.com/Katrin4487/JAccessPDF/wiki/ElementStyles).