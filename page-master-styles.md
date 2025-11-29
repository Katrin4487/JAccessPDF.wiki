# Page Master Styles

Page Master Styles define the physical layout of pages in your PDF document, including dimensions, margins, headers, footers, and column layouts. This corresponds to the `fo:simple-page-master` element in XSL-FO.

## Quick Start

### Simple A4 Page
```java
// Creates an A4 portrait page with standard margins
PageMasterStyle simplePage = new PageMasterStyle("main-page");
```

**Default values:**
- Page Size: A4 Portrait (21cm × 29.7cm)
- Margins: 2cm (top/bottom), 2.5cm (left/right)
- Header/Footer: 0cm (no header or footer space)
- Columns: Single column
- Auto-adjust margins: Enabled

### Custom Page Layout
```java
PageMasterStyle customPage = new PageMasterStyle(
    "custom-page",
    PageSize.A4_LANDSCAPE,
    "3cm",    // marginTop
    "3cm",    // marginBottom
    "2cm",    // marginLeft
    "2cm",    // marginRight
    "2cm",    // headerExtent
    "2cm",    // footerExtent
    "2",      // columnCount
    "1cm",    // columnGap
    true      // autoAdjustMargins
);
```

## Page Dimensions

### Using Predefined Sizes
```java
PageMasterStyle style = new PageMasterStyle("my-page");
style.setPageSize(PageSize.A3_LANDSCAPE);
```

**Available sizes:**
- `A4_PORTRAIT`: 21cm × 29.7cm
- `A4_LANDSCAPE`: 29.7cm × 21cm
- `A3_PORTRAIT`: 29.7cm × 42cm
- `A3_LANDSCAPE`: 42cm × 29.7cm
- `A5_PORTRAIT`: 14.8cm × 21cm
- `A5_LANDSCAPE`: 21cm × 14.8cm

### Custom Dimensions
```java
style.setPageWidth("25cm");
style.setPageHeight("35cm");
```

## Margins

### Individual Margins
```java
PageMasterStyle style = new PageMasterStyle("my-page");
style.setMarginTop("3cm");
style.setMarginBottom("2cm");
style.setMarginLeft("2.5cm");
style.setMarginRight("2.5cm");
```

### Shorthand Margin

Set all four margins at once:
```java
style.setMargin("2cm"); // Sets all margins to 2cm
```

## Headers and Footers

### Understanding Header/Footer Extent

The `headerExtent` and `footerExtent` define the **space reserved** for header and footer content.

**Important:** The margin must be at least as large as the extent to prevent overlap.
```
┌─────────────────────────┐
│                         │ ← Page top (0cm)
│   Header (3cm)          │ ← headerExtent = "3cm"
├─────────────────────────┤
│                         │
│   Spacing (2cm)         │ ← marginTop - headerExtent
│                         │
├─────────────────────────┤
│                         │ ← marginTop = "5cm" (3cm + 2cm)
│   Body Content          │
│                         │
```

### Basic Header/Footer Setup
```java
PageMasterStyle style = new PageMasterStyle("with-header");

// Header: 3cm tall with 2cm spacing below
style.setHeaderExtent("3cm");
style.setMarginTop("5cm");  // 3cm header + 2cm spacing

// Footer: 2cm tall with 1cm spacing above
style.setFooterExtent("2cm");
style.setMarginBottom("3cm"); // 2cm footer + 1cm spacing
```

### Automatic Margin Adjustment

By default, margins are **automatically adjusted** to prevent overlap:
```java
PageMasterStyle style = new PageMasterStyle("auto-adjust");
style.setHeaderExtent("3cm");
style.setMarginTop("1cm");

// marginTop is automatically increased to 3cm
// WARNING logged: "marginTop (1cm) is smaller than headerExtent (3cm)..."
```

**Disable auto-adjustment:**
```java
style.setAutoAdjustMargins(false);
style.setHeaderExtent("3cm");
style.setMarginTop("1cm"); // Stays at 1cm (will overlap!)
```

**Force overlap explicitly:**
```java
style.setHeaderExtent("3cm");
style.forceMarginTop("1cm"); // Explicitly allows overlap
// Auto-adjust is automatically disabled
```

## Multi-Column Layout

### Two-Column Layout
```java
PageMasterStyle style = new PageMasterStyle("two-column");
style.setColumnCount("2");
style.setColumnGap("1cm");
```

### Column Behavior

- **Single column (default):** `columnGap` is automatically set to `"0cm"`
- **Multiple columns:** `columnGap` defines spacing between columns
```java
// Setting columnCount to "1" automatically sets columnGap to "0cm"
style.setColumnCount("1");
System.out.println(style.getColumnGap()); // "0cm"

// Setting columnGap when columnCount is "1" is reset
style.setColumnCount("1");
style.setColumnGap("2cm");
System.out.println(style.getColumnGap()); // "0cm" (automatically reset)
```

## Supported Units

All dimension properties support the following units:

| Unit | Description | Example |
|------|-------------|---------|
| `cm` | Centimeters (default) | `"2.5cm"` |
| `mm` | Millimeters | `"25mm"` |
| `in` | Inches | `"1in"` |
| `pt` | Points | `"72pt"` |
| `px` | Pixels (96 DPI) | `"96px"` |

### Unit Normalization

**Missing unit** - defaults to centimeters:
```java
style.setMarginTop("5"); 
// WARNING: Dimension '5' has no unit. Using default 'cm' → '5cm'
```

**Unsupported unit** - converted to centimeters:
```java
style.setPageHeight("11inches");
// WARNING: Unsupported unit 'inches'... Using default 'cm' → '11cm'
```

**Invalid format** - throws exception:
```java
style.setMarginTop("abc");
// IllegalArgumentException: Invalid dimension format: 'abc'
```

## Validation

### Required Fields

Only the `name` field is required:
```java
PageMasterStyle style = new PageMasterStyle();
style.validate();
// IllegalStateException: PageMasterStyle 'name' is required
```

### Automatic Validation

Validation occurs automatically:
- When calling `styleSheet.validate()` before PDF generation
- After JSON deserialization (Jackson)
```java
StyleSheet sheet = StyleSheet.builder()
    .addPageMasterStyle(new PageMasterStyle("valid"))
    .build();

sheet.validate(); // Validates all PageMasterStyles
```

## Complete Example
```java
// Create a professional letter layout
PageMasterStyle letterStyle = new PageMasterStyle(
    "business-letter",
    PageSize.A4_PORTRAIT,
    "5cm",    // Top margin (includes 3cm header + 2cm spacing)
    "3cm",    // Bottom margin (includes 2cm footer + 1cm spacing)
    "2.5cm",  // Left margin
    "2.5cm",  // Right margin
    "3cm",    // Header extent
    "2cm",    // Footer extent
    "1",      // Single column
    "0cm",    // No column gap
    true      // Auto-adjust margins
);

// Add to stylesheet
StyleSheet styleSheet = StyleSheet.builder()
    .addPageMasterStyle(letterStyle)
    // ... add text styles and element styles ...
    .build();

// Reference in document
PageSequence sequence = PageSequence.builder("business-letter")
    .body(bodyContent)
    .header(headerContent)
    .footer(footerContent)
    .build();
```

## Best Practices

### ✅ Do

- **Use predefined PageSize enums** for standard formats
- **Enable auto-adjust margins** for header/footer layouts (default)
- **Use consistent units** throughout your document (prefer `cm`)
- **Provide meaningful names** that describe the layout purpose

### ❌ Don't

- **Don't use units without values** (e.g., `"cm"` instead of `"2cm"`)
- **Don't set columnGap for single-column layouts** (automatically handled)
- **Don't force overlap** unless you have a specific reason
- **Don't forget to validate** before PDF generation

## Common Patterns

### Standard Document
```java
PageMasterStyle standard = new PageMasterStyle("standard");
// Uses A4 portrait with 2cm margins
```

### Document with Header and Footer
```java
PageMasterStyle withHeaderFooter = new PageMasterStyle("header-footer");
withHeaderFooter.setHeaderExtent("2cm");
withHeaderFooter.setFooterExtent("2cm");
withHeaderFooter.setMarginTop("4cm");    // 2cm header + 2cm spacing
withHeaderFooter.setMarginBottom("4cm"); // 2cm footer + 2cm spacing
```

### Two-Column Newsletter
```java
PageMasterStyle newsletter = new PageMasterStyle("newsletter");
newsletter.setColumnCount("2");
newsletter.setColumnGap("1cm");
newsletter.setMarginTop("2cm");
newsletter.setMarginBottom("2cm");
```

### Landscape Presentation
```java
PageMasterStyle presentation = new PageMasterStyle(
    "presentation",
    PageSize.A4_LANDSCAPE,
    "1.5cm", "1.5cm", "2cm", "2cm",
    "0cm", "0cm", "1", "0cm", true
);
```

## Troubleshooting

### Content Overlaps with Header

**Problem:** Body content appears over the header

**Solution:** Ensure `marginTop >= headerExtent + desired spacing`
```java
// Wrong:
style.setHeaderExtent("3cm");
style.setMarginTop("2cm"); // Too small!

// Correct:
style.setHeaderExtent("3cm");
style.setMarginTop("5cm"); // 3cm header + 2cm spacing
```

### Column Gap Not Working

**Problem:** `columnGap` doesn't seem to apply

**Solution:** Ensure `columnCount > 1`
```java
// Won't work (single column):
style.setColumnCount("1");
style.setColumnGap("1cm"); // Automatically reset to "0cm"

// Works (two columns):
style.setColumnCount("2");
style.setColumnGap("1cm"); // Gap applied
```

### Validation Fails

**Problem:** `IllegalStateException` during validation

**Solution:** Ensure all PageMasterStyles have a name
```java
// Wrong:
PageMasterStyle style = new PageMasterStyle();
styleSheet.addPageMasterStyle(style);

// Correct:
PageMasterStyle style = new PageMasterStyle("my-page");
styleSheet.addPageMasterStyle(style);
```

## Related Documentation

- [StyleSheet](StyleSheet.md) - Managing all styles together
- [PageSequence](PageSequence.md) - Using page master styles in documents
- [Text Styles](TextStyles.md) - Styling text content
- [Element Styles](ElementStyles.md) - Styling document elements