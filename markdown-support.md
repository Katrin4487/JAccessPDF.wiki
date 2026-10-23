# Markdown Support

The `markdown` module converts a Markdown string directly into the Core Model, without going through the `SimpleDocument` layer. Use this when you're building documents with `Document`/`Section`/`Paragraph` etc. directly (see [Hello World](Hello-World)) and want to drop Markdown-formatted content straight in - for the simpler, `SimpleDocumentBuilder`-based path, see [`addMarkdown`](adding-lists-tables-images) instead.

## Adding the Dependency

```xml
<dependency>
    <groupId>de.fkkaiser</groupId>
    <artifactId>markdown</artifactId>
    <version>1.0.0-SNAPSHOT</version>
</dependency>
```

There are two converters, matching the two things you'd want to insert Markdown-formatted content into: a single text block, or a whole area of content.

## Inline Markdown: `InlineMarkdownConverter`

Converts a single Markdown-formatted string into a `List<InlineElement>` - for use inside one `Paragraph`, `Headline`, or other `TextBlock`. Supports plain text, `*em*`, `**strong**`, `` `code` ``, and `[links](url "title")`.

```java
import de.fkkaiser.markdown.InlineMarkdownConverter;
import de.fkkaiser.model.structure.InlineElement;
import de.fkkaiser.model.structure.Paragraph;
import java.util.List;

List<InlineElement> inline = InlineMarkdownConverter.convert("Hello **world**!");
Paragraph paragraph = new Paragraph("p-default", inline);
```

Headings, lists, block quotes, code blocks, tables, images, and raw HTML are **not** valid here - they throw a `MarkdownConversionException`, since a flat list of inline elements can't represent them. Multiple paragraphs in the input are joined with a single space rather than rejected.

## Block Markdown: `BlockMarkdownConverter`

Converts a whole Markdown document (or fragment) into a `List<Element>` - for a `ContentArea`, a `Section`'s elements, or a `TableCell`.

```java
import de.fkkaiser.markdown.BlockMarkdownConverter;
import de.fkkaiser.model.structure.ContentArea;
import de.fkkaiser.model.structure.Element;
import java.util.List;

List<Element> elements = BlockMarkdownConverter.convert("""
        # Title

        A paragraph with **bold** text.

        - First item
        - Second item
        """);
ContentArea body = new ContentArea(elements);
```

**Supported:** headings, paragraphs (with the inline formatting above), bullet/ordered lists (including nesting), and an image standing alone in its own paragraph (`![alt](src)`, converted to a `BlockImage`).

**Not supported (yet):** block quotes, thematic breaks, code blocks, tables, raw HTML, and images mixed with other text in the same paragraph. Each throws a `MarkdownConversionException` naming the exact construct, rather than silently dropping or misrendering it.

## Styling

By default, both converters style `**strong**`/`*em*`/`` `code` `` using the `strong-default`/`em-default`/`code-default` styles that [`StandardElementStyles`](element-styles) registers, and headings/paragraphs/lists/links via those same standard styles' naming convention (e.g. a Markdown `## heading` resolves to the `h2-default` style with no `styleClass` needed).

If your `StyleSheet` uses different names for bold/italic/code text, pass a custom `MarkdownStyleMapping` to either converter:

```java
import de.fkkaiser.markdown.MarkdownStyleMapping;

MarkdownStyleMapping mapping = new MarkdownStyleMapping("my-strong", "my-em", "my-code");
List<Element> elements = BlockMarkdownConverter.convert(markdownText, mapping);
```
