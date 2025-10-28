Proper font handling is crucial for creating accessible and compliant PDFs (PDF/UA). This library provides a flexible system for defining which fonts should be embedded in the generated PDF and how they map to different styles (like bold or italic).

# Why Font Configuration Matters

* **PDF/UA Compliance**: PDF/UA requires all fonts used in the document to be embedded within the PDF file. This ensures the document looks the same on all devices and can be correctly processed by assistive technologies.
* **Style Matching**: Apache FOP (the underlying PDF engine) needs to know which font file corresponds to specific styles (e.g., "Arial Bold"). The configuration links style names (like f`ont-family: Arial; font-weight: 700;`) to the correct font file.
* **Resource Loading**: Fonts are resources that need to be loaded by the library. The configuration specifies the path to these font files (e.g., .ttf, .otf), which are then loaded using the EResourceProvider.

# Core Architecture

The font system is built on a hierarchical structure:

1. `FontFamilyList`: The top-level container. It holds a list of all` FontFamily` objects that should be available in the PDF. This is the object you pass to the `PdfGenerationFacade`.
2. `FontFamily`: Represents a single font family (e.g., "Arial", "Roboto"). It groups together all variants (regular, bold, italic, etc.) of that typeface.
3. `FontType`: Represents a single font file (e.g., Roboto-Bold.ttf) and links it to its specific style (`FontStyleValue.NORMAL`) and weight ("700").

Two enums help simplify the configuration:

* `FontStyleValue`: Defines the standard styles: `NORMAL`, `ITALIC`, `OBLIQUE`.

* `FontVariants`: Provides convenient constants for common style/weight combinations (e.g., REGULAR, BOLD, ITALIC, BOLD_ITALIC), including helper methods.

# Defining Fonts (Usage Patterns)

You provide the font configuration by creating a `FontFamilyList` object and passing it to the `PdfGenerationFacade`. There are several ways to build this list:

## 1. Using the Builder (Recommended & Most Flexible)

The fluent builder API is the recommended way to configure fonts, especially when dealing with multiple families or variants.

```java
import de.fkkaiser.model.font.FontFamilyList;
import de.fkkaiser.model.font.FontVariants;
import de.fkkaiser.model.font.FontStyleValue; // Only needed for custom variants

// ...

FontFamilyList fontList = FontFamilyList.builder()
    // Define the "Roboto" family with standard variants
    .addFontFamily("Roboto")
        // Use FontVariants for common styles
        .addFont("fonts/Roboto-Regular.ttf", FontVariants.REGULAR) // Normal, 400
        .addFont("fonts/Roboto-Bold.ttf", FontVariants.BOLD)       // Normal, 700
        .addFont("fonts/Roboto-Italic.ttf", FontVariants.ITALIC)     // Italic, 400
        .addFont("fonts/Roboto-BoldItalic.ttf", FontVariants.BOLD_ITALIC) // Italic, 700
        .endFontFamily() // Finish the Roboto family

    // Define the "Open Sans" family with only regular
    .addFontFamily("Open Sans")
        .addFont("fonts/OpenSans-Regular.ttf", FontVariants.REGULAR)
        .endFontFamily() // Finish the Open Sans family

    // Define a custom family/variant if needed
    .addFontFamily("MySpecialFont")
        .addFont("fonts/MySpecial-LightOblique.ttf", FontStyleValue.OBLIQUE, "300") // Custom weight/style
        .endFontFamily()

    .build(); // Create the final FontFamilyList object

// Pass the configured list to the facade
// PdfGenerationFacade facade = new PdfGenerationFacade(provider);
// facade.generatePDF(document, styleSheet, fontList);
```

## 2. Using FontFamily Factory Methods

The `FontFamily` record provides static factory methods for common scenarios:

```java
import de.fkkaiser.model.font.FontFamily;
import de.fkkaiser.model.font.FontFamilyList;
import java.util.List;

// ...

// Simplest case: Only one font file
FontFamily simple = FontFamily.withSingleFont("MySimpleFont", "fonts/MySimpleFont.ttf");

// Standard four variants (Regular, Bold, Italic, Bold Italic)
FontFamily complete = FontFamily.withStandardVariants(
    "Arial",
    "fonts/Arial-Regular.ttf",
    "fonts/Arial-Bold.ttf",
    "fonts/Arial-Italic.ttf",
    "fonts/Arial-BoldItalic.ttf"
);

// Only Regular and Bold
FontFamily basic = FontFamily.withBoldVariant(
    "Helvetica",
    "fonts/Helvetica-Regular.ttf",
    "fonts/Helvetica-Bold.ttf"
);

// Add them to the list
FontFamilyList fontList = new FontFamilyList();
fontList.setFontFamilyList(List.of(simple, complete, basic));

// Pass to facade...
```

## 3. Direct Construction (Most Verbose)

You can also construct the objects manually. This is usually only needed if you are deserializing from JSON or have very specific requirements.

```java
import de.fkkaiser.model.font.FontFamily;
import de.fkkaiser.model.font.FontFamilyList;
import de.fkkaiser.model.font.FontType;
import de.fkkaiser.model.font.FontStyleValue;
import java.util.List;

// ...

// 1. Create FontType objects
FontType regular = new FontType("fonts/MyFont.ttf", FontStyleValue.NORMAL, "400");
FontType bold = new FontType("fonts/MyFont-Bold.ttf", FontStyleValue.NORMAL, "700");

// 2. Create FontFamily
FontFamily myFamily = new FontFamily("MyFont", List.of(regular, bold));

// 3. Create FontFamilyList
FontFamilyList fontList = new FontFamilyList();
fontList.setFontFamilyList(List.of(myFamily));

// Pass to facade...
```

# Default Font Fallback

To ensure PDF/UA compliance and prevent errors, the `PdfGenerationFacade` includes a fallback mechanism.

If you pass null or an empty `FontFamilyList` to the generatePDF method, the library will automatically: Log a warning message.

Add the _Open Sans Regular_ font (which is bundled with the library) as the default font family.

This ensures that the PDF generation can always proceed with at least one embedded font. However, it is strongly recommended to always define the specific fonts your document requires.

# Resource Loading

The font paths you provide (e.g., "fonts/OpenSans-Regular.ttf") are resolved using the `EResourceProvider` instance configured in the `PdfGenerationFacade`. For standard projects, the `EClasspathResourceProvider` will load these files from your s`rc/main/resources directory` (or the JAR file). See the [Resource Management]([https://github.com/Katrin4487/JAccessPDF/wiki/resource-management)) page for more details.

# Best Practices

Embed All Variants: Include at least Regular (400) and Bold (700) variants for professional-looking documents. Italic (400) and Bold Italic (700) are also highly recommended.

* **Use` FontVariants` / Builder:** Use the` FontVariants` enum and the `FontFamilyList.builder()` for cleaner and less error-prone configuration.
* **Organize Font Files:** Store your font files in a dedicated resource directory (e.g., src/main/resources/fonts/).
* **Match Family Names**: Ensure the fontFamilyName used in your `TextStyle` definitions exactly matches the fontFamily name in your `FontFamilyList`.
* **Check Licenses**: Verify that the licenses of your chosen fonts permit embedding in PDF documents, especially for commercial use.