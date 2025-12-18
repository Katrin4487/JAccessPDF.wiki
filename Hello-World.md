The following Code shows a  complete, self-contained example of how to use the "Core Model" layer to create a PDF with full programmatic control:

```java
 // Define constants for style and font names to avoid typos
    private static final String FONT_FAMILY_OPEN_SANS = "Open Sans";
    private static final String PAGE_MASTER_NAME = "simple-a4-portrait";

    private static final String STYLE_TEXT_DEFAULT = "text-default";
    private static final String STYLE_TEXT_H1 = "text-h1";

    private static final String STYLE_ELEMENT_DEFAULT = "para-default";
    private static final String STYLE_ELEMENT_H1 = "h1-default";


    public static void main(String[] args) {
        try {
            // 1. Define Resource Provider
            // We recommend using Constructor Injection for the Facade
            EResourceProvider provider = new EClasspathResourceProvider();
            PdfGenerationFacade facade = new PdfGenerationFacade(provider);

            // 2. Define Fonts (Required for PDF/UA)
            // Use the builder for a clean definition
             FontFamilyList fontFamilyList = FontFamilyList.builder()
                    .addFontFamily(FONT_FAMILY_OPEN_SANS)
                    .addFont("fonts/OpenSans-Regular.ttf", FontVariants.REGULAR.fontStyleValue(), FontVariants.REGULAR.fontWeight())
                    .addFont("fonts/OpenSans-Bold.ttf", FontVariants.BOLD.fontStyleValue(), FontVariants.BOLD.fontWeight())
                    .endFontFamily()
                    .build();

            // 3. Define Styles
            // We use the TextStyleFactory for easier, more readable style creation
            TextStyle.TextStyleFactory styleFactory = new TextStyle.TextStyleFactory(FONT_FAMILY_OPEN_SANS);

            TextStyle textDefault = styleFactory.normal(STYLE_TEXT_DEFAULT,12);
            TextStyle textHeading = styleFactory.bold(STYLE_TEXT_H1, 24);

            // Page Style (A4 Portrait with default margins)
            // We create a style with the *same name* as the PageSequence builder expects
            PageMasterStyle pageStyle = new PageMasterStyle(PAGE_MASTER_NAME);
            // You could customize it further here, e.g.:
            // pageStyle.setMargin("3cm");

            // Element Styles (linking text styles to paragraphs/headlines)
            // Use the static helper methods for cleaner code
            ElementStyle elementPara = ElementStyle.forParagraph(STYLE_ELEMENT_DEFAULT, textDefault);
            ElementStyle elementHeading = ElementStyle.forHeadline(STYLE_ELEMENT_H1, textHeading);

            // Build the StyleSheet
            StyleSheet styleSheet = StyleSheet.builder()
                    .addTextStyle(textDefault)
                    .addTextStyle(textHeading)
                    .addElementStyle(elementPara)
                    .addElementStyle(elementHeading)
                    .addPageMasterStyle(pageStyle)
                    .build();

            // 4. Define Content and Structure
            // Metadata (Title is required for PDF/UA)
            Metadata metadata = new Metadata("My Core Model PDF");
            metadata.setLanguage("en-US");

            // Content
            Headline heading = new Headline(STYLE_ELEMENT_H1, "My Core Model PDF", 1);
            Paragraph paragraph = new Paragraph(STYLE_ELEMENT_DEFAULT, "Hello World! This text uses " + FONT_FAMILY_OPEN_SANS + ".");

            ContentArea bodyContent = new ContentArea(List.of(heading, paragraph));

            // Page Sequence (refers to the PageMasterStyle by name)
            PageSequence sequence = PageSequence.builder(PAGE_MASTER_NAME)
                    .body(bodyContent)
                    .build();

            // The final Document (using the Document builder)
            Document document = Document.builder(metadata)
                    .addPageSequence(sequence)
                    .build();

            // 5. Generate the PDF
            // Note: We don't pass the provider here anymore, as it's in the facade
            ByteArrayOutputStream stream = facade.generatePDF(document, styleSheet, fontFamilyList);

            // 6. Save the file
            Path outputPath = Paths.get("my-core-model-example.pdf");
            Files.write(outputPath, stream.toByteArray());

            System.out.println("Successfully generated PDF: " + outputPath.toAbsolutePath());

        } catch (Exception e) {
            e.printStackTrace();
        }
    }
```

## Step-by-Step Explanation

### Step 1: Initialize the Resource Provider and Facade
```java
// 1. Define Resource Provider
EResourceProvider provider = new EClasspathResourceProvider();
PdfGenerationFacade facade = new PdfGenerationFacade(provider);
```

To use the `PdfGenerationFacade`, you need to create an `EResourceProvider` instance first. This is necessary because Apache FOP requires absolute paths to load resources like fonts and images, but absolute paths are problematic in complex frameworks, JAR files, or web server environments. The `EResourceProvider` solves this by helping locate resources correctly in any context.

For simple Maven projects, you can use the `EClasspathResourceProvider`, which works seamlessly when your resources are organized in the standard `resources` folder with subfolders like `fonts` and `images`. For more details, see the [Resource Management](https://github.com/Katrin4487/JAccessPDF/wiki/resource-managment).

Once you've created your `EResourceProvider` instance, inject it into the `PdfGenerationFacade` constructor. This facade will be your main entry point for generating PDF files. We recommend using constructor injection for better testability and to follow dependency injection best practices.

Before you can create your PDFDocument you have to create:

1. a `FontFamilyList`: explained in Step 2
2. a `StyleSheet`: explained in Step 3
3- a `Document`: explained in Step 4


### Step 2: Define Fonts
```java
// 2. Define Fonts (Required for PDF/UA)
FontFamilyList fontFamilyList = FontFamilyList.builder()
    .addFontFamily(FONT_FAMILY_OPEN_SANS)
    .addFont("fonts/OpenSans-Regular.ttf", FontVariants.REGULAR.fontStyleValue(), FontVariants.REGULAR.fontWeight())
    .addFont("fonts/OpenSans-Bold.ttf", FontVariants.BOLD.fontStyleValue(), FontVariants.BOLD.fontWeight())
    .endFontFamily()
    .build();
```

PDF/UA compliance requires embedded fonts. The framework uses a three-level hierarchy to manage fonts:

1. **`FontType`**: Represents a single font file (`.ttf`) with its style (normal, italic) and weight (400, 700, etc.)
2. **`FontFamily`**: Groups multiple `FontType` objects under one family name (e.g., "Open Sans")
3. **`FontFamilyList`**: Contains all font families available in your document

**Using the Builder Pattern:**

The builder chain simplifies font definition:
* `addFontFamily("familyName")` starts a new font family (use this name later in your styles)
* `addFont(path, style, weight)` adds font variants to the current family
* `endFontFamily()` marks the end of a family definition (optional if you're done)
* `build()` creates the final `FontFamilyList`

The paths are relative to your `EResourceProvider` configuration. Only fonts registered in the `FontFamilyList` can be used in the PDF document.

For more details, see [Font Management](https://github.com/Katrin4487/JAccessPDF/wiki/font-management).

### Step 3: Define Styles
```java
// 3. Define Styles
TextStyle.TextStyleFactory styleFactory = new TextStyle.TextStyleFactory(FONT_FAMILY_OPEN_SANS);
TextStyle textDefault = styleFactory.normal(STYLE_TEXT_DEFAULT, 12);
TextStyle textHeading = styleFactory.bold(STYLE_TEXT_H1, 24);

// Page Style (A4 Portrait with default margins)
PageMasterStyle pageStyle = new PageMasterStyle(PAGE_MASTER_NAME);
// You could customize it further here, e.g.:
// pageStyle.setMargin("3cm");

// Element Styles (linking text styles to paragraphs/headlines)
ElementStyle elementPara = ElementStyle.forParagraph(STYLE_ELEMENT_DEFAULT, textDefault);
ElementStyle elementHeading = ElementStyle.forHeadline(STYLE_ELEMENT_H1, textHeading);

// Build the StyleSheet
StyleSheet styleSheet = StyleSheet.builder()
    .addTextStyle(textDefault)
    .addTextStyle(textHeading)
    .addElementStyle(elementPara)
    .addElementStyle(elementHeading)
    .addPageMasterStyle(pageStyle)
    .build();
```

The framework uses three types of styles that work together:

**1. TextStyle** - Controls text appearance (font family, size, weight, style)
- Use the `TextStyleFactory` for easier creation
- Required when you need different font sizes or variants
- Example: `styleFactory.bold(styleName, 24)` creates a 24pt bold text style
- See [Manage TextStyles](https://github.com/Katrin4487/JAccessPDF/wiki/TextStyles)

**2. ElementStyle** - Controls element formatting (paragraphs, headlines, list items, etc.)
- Links a `TextStyle` to a specific element type
- Elements inherit from parent if no style is specified
- Use static helpers like `ElementStyle.forParagraph(...)` for common elements
- See [Manage ElementStyles](https://github.com/Katrin4487/JAccessPDF/wiki/ElementStyles)

**3. PageMasterStyle** - Controls page layout (margins, dimensions, etc.)
- At least one page master style is required per document
- Multiple pages can share the same style, or use different styles
- Reference by name when creating page sequences
- See [Manage PageMasterStyle](https://github.com/Katrin4487/JAccessPDF/wiki/PageMasterStyle)

**Building the StyleSheet:**

The `StyleSheet` builder collects all styles:
- `addTextStyle(style)` - adds a text style
- `addElementStyle(style)` - adds an element style
- `addPageMasterStyle(style)` - adds a page master style
- `build()` - creates the final `StyleSheet`

For more information, see [Manage StyleSheet](https://github.com/Katrin4487/JAccessPDF/wiki/StyleSheet).

### Step 4: Create Document and Structure
```java
// 4. Define Content and Structure
// Metadata (Title is required for PDF/UA)
Metadata metadata = new Metadata("My Core Model PDF");
metadata.setLanguage("en-US");

// Content
Headline heading = new Headline(STYLE_ELEMENT_H1, "My Core Model PDF", 1);
Paragraph paragraph = new Paragraph(STYLE_ELEMENT_DEFAULT, "Hello World! This text uses " + FONT_FAMILY_OPEN_SANS + ".");
ContentArea bodyContent = new ContentArea(List.of(heading, paragraph));

// Page Sequence (refers to the PageMasterStyle by name)
PageSequence sequence = PageSequence.builder(PAGE_MASTER_NAME)
    .body(bodyContent)
    .build();

// The final Document (using the Document builder)
Document document = Document.builder(metadata)
    .addPageSequence(sequence)
    .build();
```

Now it's time to define the actual content of your PDF. The document structure follows this hierarchy:

**Document Structure:**

1. **Metadata** - Required document information
   - Title and language are mandatory for PDF/UA compliance
   - Example: `new Metadata("Title").setLanguage("en-US")`
   - Note: This library only generates BFSG-compliant PDFs

2. **PageSequence** - One or more pages that belong together
   - References a `PageMasterStyle` by name
   - Can contain body, header, and footer content
   - All sequences in a document can use the same or different page styles
   - Header and footer elements are automatically marked as artifacts

3. **ContentArea** - Container for page content
   - Holds the actual elements (headlines, paragraphs, lists, etc.)
   - Separate `ContentArea` objects for body, header, and footer
   - Elements reference `ElementStyle` names defined earlier

**Building the Document:**

Use the builder pattern to assemble your document:
```java
Document document = Document.builder(metadata)
    .addPageSequence(sequence1)
    .addPageSequence(sequence2)  // optional: multiple sequences
    .build();
```

Each element maps to a style name defined in Step 3, connecting content to its visual format.

It is also possible to configure default styles for standard elements. These defaults serve as a fallback and are used automatically if an element has no explicit style defined.