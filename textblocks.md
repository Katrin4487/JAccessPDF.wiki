# TextBlocks and TextBlockStyles

JAccessPDF provides two primary text block types: Paragraphs and Headlines. Both extend the concept of text blocks with inline content and share common styling properties.

## Shared Properties

Both Paragraph and Headline styles inherit these common text block properties:

* text-style-name: Reference to a TextStyle that defines font family, size, and weight
* text-color: Text color (hex code, color name, or RGB function)
* line-height: Line spacing (units: mm, cm, in, pt, pc, em, %)
* text-align: Text alignment (start, end, left, right, center, justify)
* span: Column span configuration for multi-column layouts
* linefeed-treatment: How line feeds are handled (e.g., preserve)

## Paragraph-Specific Properties
Paragraphs extend the shared properties with:

* text-indent: First-line indentation
* space-before / space-after: Vertical spacing around the paragraph
* hyphenate: Enable automatic word hyphenation
* language: Language code for hyphenation rules (BCP 47 format)
* background-color: Background color for the paragraph block

## Structure
Both text blocks consist of:

* Inline elements: Text runs, hyperlinks, and other inline content
* Style class: CSS-like identifier for applying styles
* Level (headlines only): Hierarchical level from 1 to 6

## Builders
### ParagraphBuilder
```java
Paragraph paragraph = Paragraph.builder("my-paragraph-style")
    .withStyleClassRegular("regular-text")
    .withStyleClassBold("bold-text")
    .withStyleClassItalic("italic-text")
    .withStyleClassHyperlink("link-style")
    .addInlineText("Regular text, ")
    .addInlineTextBold("bold text, ")
    .addInlineTextItalic("italic text, ")
    .addHyperlink("link text", "https://example.com")
    .build();
```
### HeadlineBuilder
```java
Headline headline = Headline.builder("my-headline-style")
    .setLevel(2)
    .addText("Chapter Title")
    .addInlineElement(customElement)
    .build();
```
### StyleBuilder
...