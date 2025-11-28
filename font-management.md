# Font Management

Proper font handling is crucial for creating accessible and compliant PDFs. This library provides a flexible system for defining which fonts should be embedded in your PDF and how they map to different styles.

## Why Font Configuration Matters

**PDF/UA Compliance**: PDF/UA requires all fonts to be embedded within the PDF file. This ensures the document looks the same on all devices and can be correctly processed by assistive technologies.

**Style Matching**: Apache FOP needs to know which font file corresponds to specific styles (e.g., "Arial Bold"). The configuration links style properties (`font-family: Arial; font-weight: 700;`) to the correct font file.

**Resource Loading**: Font files (`.ttf`, `.otf`) are loaded using your configured `EResourceProvider`. See [Resource Management](https://github.com/Katrin4487/JAccessPDF/wiki/resource-management) for details.

## Architecture

The font system uses a three-level hierarchy:

1. **`FontFamilyList`**: Top-level container holding all font families for your PDF
2. **`FontFamily`**: Represents one font family (e.g., "Arial", "Roboto") with all its variants
3. **`FontType`**: Represents a single font file with its style and weight

**Helper Enums:**
- `FontStyleValue`: Standard styles (`NORMAL`, `ITALIC`, `OBLIQUE`)
- `FontVariants`: Common combinations (e.g., `REGULAR`, `BOLD`, `ITALIC`, `BOLD_ITALIC`) with convenient methods like `.fontStyleValue()` and `.fontWeight()`

## Defining Fonts

### Recommended: Using the Builder

The fluent builder API is the cleanest way to configure fonts:
```java