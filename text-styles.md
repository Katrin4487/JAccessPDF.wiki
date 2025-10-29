Once you have configured your fonts using the `FontFamilyList` (see [Font Configuration](https://github.com/Katrin4487/JAccessPDF/wiki/Fonts.md)), the next step is to define reusable text styles using the `TextStyle` record.

A `TextStyle` acts as a named template for how text should look. It combines font properties (family, size, weight, style) into a single definition that can be referenced throughout your document.

# Why Use Text Styles?

* **Consistency**: Ensures that all headings, body text, captions, etc., look uniform throughout the PDF.
* **Maintainability**: Instead of setting font properties on every paragraph, you reference a named style. Changing the style (e.g., making all body text slightly larger) only requires modifying the `TextStyle` definition in one place.
* **Separation of Concerns**: Separates the visual appearance (defined in `TextStyle` and `ElementStyle`) from the content (defined in `Paragraph`, `Headline`, etc.).

# The `TextStyle` Record

The `TextStyle` record encapsulates the core properties of text appearance:

```java
public record TextStyle(
    String name,           // Unique identifier (e.g., "body-text", "heading1")
    String fontSize,       // Size with unit (e.g., "12pt", "16px")
    String fontFamilyName, // Must match a name in FontFamilyList (e.g., "Roboto")
    String fontWeight,     // Weight (e.g., "400", "700", "bold")
    String fontStyle       // Style ("normal", "italic", "oblique")
) { ... }
```

**Key Points:**

* `name`: A unique string you choose to identify the style (e.g., "paragraph-style", "caption-italic"). This name is used later to link this text style to specific document elements (like paragraphs or table cells) via `ElementStyle`.
* `fontFamilyName`: Crucially, this must exactly match the name of a FontFamily you defined in your `FontFamilyList`. If the names don't match, FOP won't find the correct font, potentially falling back to a default like Helvetica and causing PDF/UA validation errors. The library performs a validation check for this during PDF generation (see [Validation](https://github.com/Katrin4487/JAccessPDF/wiki/text-styles#validation) below).
* `fontWeight` & `fontStyle`: Use standard CSS/FOP values. The `DefaultFontStyles` enum provides helpers for common weights ("400", "700") and retrieving the correct style strings ("normal", "italic", "oblique"). See the [Font Configuration](https://github.com/Katrin4487/JAccessPDF/wiki/Fonts.md) page for details on weights.

# Creating Text Styles

You add `TextStyle` objects to your `StyleSheet` (usually via the StyleSheet.builder()). There are two main ways to create them:

## 1. Using the TextStyleFactory (Recommended)

The `TextStyleFactory` simplifies creating multiple styles that share the same font family. This is the cleanest and least error-prone method.

**Steps:**

Create a `TextStyleFactory` instance for a specific font family name.

Use its convenient methods (`normal()`, `bold()`, `italic()`, etc.) to generate styles. These methods automatically use the correct font weight and style strings based on the `DefaultFontStyles` enum.

```java
import de.fkkaiser.model.style.TextStyle;
import de.fkkaiser.model.style.StyleSheet;

// ... assume 'styleSheetBuilder' is an instance of StyleSheet.Builder ...

// 1. Create a factory for the "Roboto" font family
TextStyle.TextStyleFactory robotoFactory = new TextStyle.TextStyleFactory("Roboto");

// 2. Create various styles using the factory
TextStyle heading1 = robotoFactory.bold("h1-text", 24);         // 24pt bold, normal style
TextStyle bodyText = robotoFactory.normal("body-text", 12);    // 12pt normal, normal style
TextStyle emphasis = robotoFactory.italic("emphasis-text", 12); // 12pt normal weight, italic style
TextStyle strong   = robotoFactory.boldItalic("strong-text", 12); // 12pt bold weight, italic style
TextStyle quote    = robotoFactory.oblique("quote-text", 11);   // 11pt normal weight, oblique style

// 3. Add the created styles to the StyleSheet
styleSheetBuilder.addTextStyle(heading1);
styleSheetBuilder.addTextStyle(bodyText);
styleSheetBuilder.addTextStyle(emphasis);
styleSheetBuilder.addTextStyle(strong);
styleSheetBuilder.addTextStyle(quote);

// StyleSheet styleSheet = styleSheetBuilder.build();
```

The factory methods take the font size as an int (in points) and automatically append "pt". If you provide a size less than 1, it defaults to 12pt.

## 2. Direct Construction (Verbose)

You can also create `TextStyle` objects directly using the constructor. This is more verbose and requires you to manage the weight and style strings manually. It's generally only needed for non-standard styles (e.g., custom font weights like "300") or when deserializing from JSON.

```java
import de.fkkaiser.model.style.TextStyle;
import de.fkkaiser.model.style.StyleSheet;
import de.fkkaiser.model.font.DefaultFontStyles; // Helper for style string

// ... assume 'styleSheetBuilder' is an instance of StyleSheet.Builder ...

TextStyle customStyle = new TextStyle(
    "custom-light",          // name
    "10px",                  // fontSize (note the unit 'px')
    "Open Sans",             // fontFamilyName
    "300",                   // fontWeight (Light - non-standard)
    FontVariants.REGULAR.toString() // fontStyle 
);

styleSheetBuilder.addTextStyle(customStyle);

// StyleSheet styleSheet = styleSheetBuilder.build();
```
# Validation

Before generating the PDF, the PdfGenerationFacade performs checks to ensure your font configuration is valid:

* **Font Family Existence:** It verifies that every fontFamilyName used in a `TextStyle` actually exists in the provided `FontFamilyList`. If a referenced family is missing, an `IllegalArgumentException` is thrown.
* **Font Variant Existence:** It also checks if the specific combination of `fontWeight` and `fontStyle` defined in the `TextStyle` exists as a `FontType` within the referenced `FontFamily`. If the exact variant (e.g., "Roboto Bold Italic") is not defined in the `FontFamilyList`, an `IllegalArgumentException` is thrown.

This "fail-fast" approach helps catch configuration errors early.

# How Text Styles are Used

`TextStyle` objects define how text looks, but they don't directly style document elements like paragraphs or table cells. They serve as named definitions that are referenced by `ElementStyle` objects.

Specifically, style properties classes like `ParagraphStyleProperties`, `TableCellStyleProperties`, etc. (which extend `TextBlockStyleProperties`) have a `setTextStyleName(String name)` method. This method creates the crucial link: it tells an element style (e.g., the style for a specific paragraph type) which `TextStyle` definition to use for its text rendering.

See the documentation on [Defining Element Styles](https://github.com/Katrin4487/JAccessPDF/wiki/ElementStyles.md) for the next step in the styling process.