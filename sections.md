# Sections

Sections are structural container elements that group related content and apply consistent styling to multiple child elements. They map to XSL-FO `fo:block` elements with appropriate PDF/UA structure roles.

## Quick Start

### Simple Section
```java
Section basicSection = new Section(
    "content-section",
    null,  // no variant (defaults to SECTION)
    List.of(
        new Paragraph("body", "This is grouped content."),
        new Paragraph("body", "All in one section.")
    )
);
```

### Warning Section
```java
Section warning = new Section(
    "notice-box",
    SectionVariant.NOTE,
    "Important safety information",  // alt-text for accessibility
    List.of(
        new Headline("h3", "⚠️ Warning", 3),
        new Paragraph("body", "Please read carefully!")
    )
);
```

## Section Variants

Sections support three semantic variants that determine both visual styling and PDF/UA structure roles:

| Variant | PDF/UA Role | Use Cases |
|---------|-------------|-----------|
| `SECTION` (default) | `Sect` | General content grouping, standard sections |
| `NOTE` | `Note` | Warnings, errors, important notices, tips, cautions |
| `ASIDE` | `Aside` | Examples, sidebars, supplementary information |

### Variant Examples
```java
// Standard section (role="Sect")
Section standard = new Section(
    "content-section",
    SectionVariant.SECTION,  // or null
    List.of(...)
);

// Warning/Notice (role="Note")
Section notice = new Section(
    "notice-box",
    SectionVariant.NOTE,
    List.of(...)
);

// Example/Sidebar (role="Aside")
Section example = new Section(
    "example-box",
    SectionVariant.ASIDE,
    List.of(...)
);
```

## Style Resolution

Section styles support variant-based styling through a naming convention:

**Pattern:** `styleClass.variant`
```json
{
  "element-styles": [
    {
      "name": "notice-box",
      "target": "section",
      "properties": {
        "padding": "1cm",
        "border": "1pt solid #cccccc"
      }
    },
    {
      "name": "notice-box.note",
      "target": "section",
      "properties": {
        "background-color": "#fff3cd",
        "border": "2pt solid #ff6b6b"
      }
    },
    {
      "name": "notice-box.aside",
      "target": "section",
      "properties": {
        "background-color": "#e7f3ff",
        "border": "2pt solid #0c5460"
      }
    }
  ]
}
```

When resolving styles:
- `Section("notice-box", SECTION, ...)` → looks up `"notice-box"`
- `Section("notice-box", NOTE, ...)` → looks up `"notice-box.note"`
- `Section("notice-box", ASIDE, ...)` → looks up `"notice-box.aside"`

## Accessibility (Alt-Text)

Sections support alternative text for screen readers and PDF/UA compliance:
```java
Section accessible = new Section(
    "warning-box",
    SectionVariant.NOTE,
    "Critical safety warning about electrical hazards",  // alt-text
    List.of(
        new Headline("h3", "⚠️ High Voltage", 3),
        new Paragraph("body", "Do not touch!")
    )
);
```

**Generated XSL-FO:**
```xml
<fo:block role="Note" fox:alt-text="Critical safety warning about electrical hazards">
  <!-- content -->
</fo:block>
```

## Section-Specific Style Properties

In addition to inherited properties (font, padding, border, background, spacing), sections support:

### Section Marker

Symbol or text displayed before the section content:
```json
{
  "name": "legal-section",
  "target": "section",
  "properties": {
    "section-marker": "§"
  }
}
```

**Result:** `§ This is the section content...`

**Common markers:**
- `"§"` - Legal paragraphs
- `"►"` - Emphasized sections
- `"⚠️"` - Warnings
- `"ℹ️"` - Information
- `"•"` - Bullet-style sections

### Keep Together

Prevents the section from breaking across pages:
```json
{
  "name": "warning-box",
  "target": "section",
  "properties": {
    "keep-together": true
  }
}
```

**Note:** Only works if the section fits on a single page.

### Page Breaks

Force page breaks before or after the section:
```json
{
  "name": "chapter-section",
  "target": "section",
  "properties": {
    "break-before": "page",
    "break-after": "auto"
  }
}
```

**Valid values:**
- `"auto"` - No forced break (default)
- `"page"` - New page
- `"column"` - New column (in multi-column layouts)
- `"even-page"` - Even-numbered page
- `"odd-page"` - Odd-numbered page

### Keep With Next

Keeps the section together with the next element (no page break between):
```json
{
  "name": "heading-section",
  "target": "section",
  "properties": {
    "keep-with-next": true
  }
}
```

Useful for keeping headings with their first paragraph.

### Orphans and Widows

Control minimum lines at page breaks (professional typography):
```json
{
  "name": "text-section",
  "target": "section",
  "properties": {
    "orphans": 2,
    "widows": 2
  }
}
```

- **Orphans:** Minimum lines at bottom of page
- **Widows:** Minimum lines at top of page

Prevents single lines from being stranded at page boundaries.

## Complete Example

### Java Code
```java
// Define sections with different variants
Section introduction = new Section(
    "chapter-intro",
    SectionVariant.SECTION,
    null,
    List.of(
        new Headline("h2", "Chapter 1: Introduction", 2),
        new Paragraph("body", "This chapter introduces the core concepts...")
    )
);

Section warning = new Section(
    "notice-box",
    SectionVariant.NOTE,
    "Safety warning about proper equipment usage",
    List.of(
        new Headline("h3", "⚠️ Safety Notice", 3),
        new Paragraph("body", "Always wear protective equipment when operating machinery.")
    )
);

Section example = new Section(
    "example-box",
    SectionVariant.ASIDE,
    "Code example demonstrating proper API usage",
    List.of(
        new Headline("h4", "Example: Creating a Document", 4),
        new Paragraph("code", "Document doc = new Document(...);")
    )
);

Section conclusion = new Section(
    "chapter-conclusion",
    SectionVariant.SECTION,
    null,
    List.of(
        new Paragraph("body", "In summary, we have learned...")
    )
);
```

### Style Definitions
```json
{
  "element-styles": [
    {
      "name": "chapter-intro",
      "target": "section",
      "properties": {
        "break-before": "page",
        "space-after": "1cm",
        "keep-with-next": true
      }
    },
    {
      "name": "notice-box",
      "target": "section",
      "properties": {
        "padding": "1cm",
        "border": "1pt solid #cccccc",
        "keep-together": true
      }
    },
    {
      "name": "notice-box.note",
      "target": "section",
      "properties": {
        "background-color": "#fff3cd",
        "border": "2pt solid #ff6b6b",
        "section-marker": "⚠️"
      }
    },
    {
      "name": "example-box.aside",
      "target": "section",
      "properties": {
        "background-color": "#f0f0f0",
        "border": "1pt solid #666666",
        "padding": "0.8cm",
        "font-family": "Courier New",
        "space-before": "0.5cm",
        "space-after": "0.5cm"
      }
    },
    {
      "name": "chapter-conclusion",
      "target": "section",
      "properties": {
        "space-before": "1cm",
        "break-after": "page"
      }
    }
  ]
}
```

## Nested Sections

Sections can contain other sections, creating hierarchical document structures:
```java
Section outerSection = new Section(
    "main-section",
    SectionVariant.SECTION,
    List.of(
        new Headline("h2", "Main Topic", 2),
        new Paragraph("body", "Introduction to the topic..."),
        
        // Nested subsection 1
        new Section(
            "sub-section",
            SectionVariant.SECTION,
            List.of(
                new Headline("h3", "Subsection A", 3),
                new Paragraph("body", "Details about A...")
            )
        ),
        
        // Nested subsection 2
        new Section(
            "sub-section",
            SectionVariant.SECTION,
            List.of(
                new Headline("h3", "Subsection B", 3),
                new Paragraph("body", "Details about B...")
            )
        )
    )
);
```

## Common Patterns

### Warning Box
```java
Section warning = new Section(
    "alert-box",
    SectionVariant.NOTE,
    "Important warning message",
    List.of(
        new Headline("h3", "⚠️ Warning", 3),
        new Paragraph("warning-text", "Critical information here.")
    )
);
```

### Info Box
```java
Section info = new Section(
    "info-box",
    SectionVariant.NOTE,
    "Helpful information for readers",
    List.of(
        new Headline("h4", "ℹ️ Info", 4),
        new Paragraph("info-text", "Useful tip or information.")
    )
);
```

### Code Example
```java
Section codeExample = new Section(
    "code-block",
    SectionVariant.ASIDE,
    "Java code example",
    List.of(
        new Headline("h4", "Example", 4),
        new Paragraph("code", "public static void main(String[] args) { ... }")
    )
);
```

### Chapter Introduction (with page break)
```java
Section chapter = new Section(
    "chapter",
    SectionVariant.SECTION,
    null,
    List.of(
        new Headline("h1", "Chapter 1", 1),
        new Paragraph("intro", "Chapter introduction...")
    )
);

// In styles JSON:
{
  "name": "chapter",
  "target": "section",
  "properties": {
    "break-before": "page",
    "space-after": "2cm"
  }
}
```

## Best Practices

### ✅ Do

- **Use variants semantically** - `NOTE` for important information, `ASIDE` for supplementary content
- **Provide alt-text** for accessibility when content has specific meaning
- **Use `keep-together`** for short, important sections (warnings, notices)
- **Set `break-before="page"`** for major sections (chapters, appendices)
- **Nest sections** to create clear document hierarchy
- **Apply consistent styling** through variant-based styles

### ❌ Don't

- **Don't use `keep-together`** on large sections (they won't fit on one page)
- **Don't overuse page breaks** - only for major structural divisions
- **Don't nest sections too deeply** - keep hierarchy readable (max 3-4 levels)
- **Don't forget alt-text** for semantically important sections
- **Don't use empty sections** - sections should contain meaningful content

## Troubleshooting

### Section Breaks Across Pages Despite `keep-together`

**Problem:** Section with `keep-together: true` still breaks across pages

**Solution:** Section is too large to fit on one page. Either:
- Reduce section content
- Remove `keep-together`
- Split into smaller sections

### Variant Styles Not Applied

**Problem:** Section with variant doesn't get expected styling

**Solution:** Check style naming convention:
```json
// Correct
"name": "notice-box.note"

// Wrong
"name": "notice-box-note"
```

Style key must be `styleClass.variant` (with dot).

### Page Breaks Not Working

**Problem:** `break-before: "page"` doesn't create page break

**Solution:** Ensure:
- Value is lowercase: `"page"` not `"PAGE"`
- No typos in property name: `"break-before"` not `"breakBefore"`
- Style is properly linked to section via `styleClass`

## Related Documentation

- [Section Styles](SectionStyles.md) - Detailed style properties
- [Section Variants](SectionVariant.md) - Semantic variant types
- [Element Styles](ElementStyles.md) - General element styling
- [PDF/UA Structure](PDFUA.md) - Accessibility and structure roles
- [Page Master Styles](PageMasterStyles.md) - Page layout configuration