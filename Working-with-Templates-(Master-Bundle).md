# Working with Templates (Master Bundle)

# What is a Master Bundle
It's possible to create a `MasterBundle`. Such a bundle contains the definitions for fonts, styles, and text content (paragraphs, headings, etc.).

Text content can contain placeholders, and paragraphs can have visibility conditions. This turns a `MasterBundle` into a reusable template: the same bundle can be rendered into a whole set of PDFs — e.g. for different customers, events, and so on — simply by supplying different data.

## Creating a MasterBundle from JSON

```java
MasterBundle template = MasterBundle.fromJson(documentJson, stylesJson, fontsJson, textJson, objectMapper);
````

Takes the four raw JSON strings and builds one MasterBundle object.

## Reading a MasterBundle from a ZIP

```java
MasterBundle template = pdfGenerationFacade.readTemplate(zipInputStream);
````

Unpacks a ZIP (document.json, styles.json, fonts.json, text.json + font files) into a MasterBundle. Useful when you want to inspect or validate a template before generating anything.

### Validating a template against data

```java
PlaceholderValidationResult result = pdfGenerationFacade.validateTemplate(template, data);
if (!result.isValid()) {
    // result.missingTextKeys() / result.missingDataKeys()
}
```

Checks all `${key}` and `{{key}}` placeholders at once — useful for showing a CMS user every missing field in one go, before attempting to generate a PDF.

### Generating a PDF from a MasterBundle

```java
ByteArrayOutputStream pdf = pdfGenerationFacade.generatePDF(template, visibility, data);
visibility (Map<String, Boolean>) controls which conditional blocks are shown; data (Map<String, String>) fills in the {{key}} placeholders.
````

### Generating a PDF directly from a ZIP

```java
ByteArrayOutputStream pdf = pdfGenerationFacade.generatePDF(zipInputStream, visibility, data);
````

Combines reading and generating in one call. Fonts bundled in the ZIP are used automatically, falling back to the facade's configured default font if one is missing.

### Exporting a MasterBundle back into a ZIP

``` java
byte[] zipBytes = BundleZipWriter.write(documentJson, stylesJson, fontsJson, textJson, fontFiles);
```

fontFiles is a `Map<String, byte[]>`, keyed by the exact path used in fonts.json. The reverse operation of `BundleZipReader/readTemplate`.