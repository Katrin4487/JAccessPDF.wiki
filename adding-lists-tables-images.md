This section explains how to add lists, tables, and images using the SimpleDocumentLayer.

The SimpleDocumentLayer intentionally provides limited customization. For more complex layouts or full control over styling (e.g., custom table cell borders, specific list markers), you must use the library's Core Model.

# Adding Lists

You can add unordered (bullet point) and ordered (numbered) lists. The SimpleDocumentLayer automatically handles the correct semantic tagging (`<L>`, `<LI>`, etc.) for accessibility.

```java
import de.fkkaiser.api.simplelayer.SimpleDocumentBuilder;
import java.util.List;

// ...

SimpleDocumentBuilder.create("My Simple List Example")
        .addHeading("Lists in the Simple Layer")
        .addHeading("Unsorted List (with bullet points)", 2)
        .addUnorderedList(List.of("List Item 1", "List Item 2", "List Item 3"))
        .addHeading("Ordered List (with numeric counter)", 2)
        .addOrderedList(List.of("First Item", "Second Item", "Third Item"))
        .build()
        .saveAs("my-simple-list-example.pdf");
```

# Adding Images

You can add images as either decorative (skipped by screen readers) or informative (read aloud by screen readers) using the addImage method.

```java
import de.fkkaiser.api.simplelayer.SimpleDocumentBuilder;

//...

SimpleDocumentBuilder.create("My Image Example")
        .addHeading("Images")
        
        // 1. Add a DECORATIVE image (no alt text)
        // This is for images that provide no content, just style.
        .addHeading("Decorative Image", 2)
        .addImage("logo.png") // Assumes "logo.png" is in "resources/images/"

        // 2. Add an INFORMATIVE image (with alt text)
        // This is critical for PDF/UA compliance.
        .addHeading("Informative Image", 2)
        .addImage("diagram.png", "A chart showing company growth.")
        
        .build()
        .saveAs("my-image-example.pdf");
```


## A Note on Accessibility (Alt Text)

This is a critical topic for PDF/UA compliance. The SimpleDocumentLayer provides two methods for handling images:

`addImage(String path)`
This method inserts the image as decorative. It automatically sets an empty alt text (""), which causes screen readers to skip it. This is the correct behavior for images that do not provide meaningful content.

`addImage(String path, String altText)`
This method inserts the image as informative. The altText string you provide will be read aloud by screen readers. You must use this method for any image that conveys meaning (e.g., a chart, a diagram, or a photo).

# Adding Tables

To create tables, use the SimpleTable and SimpleTableCell helper classes. This structure allows you to build a table and then pass the final SimpleTable object to the builder.

This approach keeps the SimpleDocumentBuilder clean while still allowing for complex table structures, such as cells containing paragraphs or lists.

```java
import de.fkkaiser.api.simplelayer.SimpleDocumentBuilder;
import de.fkkaiser.api.simplelayer.SimpleTable;
import de.fkkaiser.api.simplelayer.SimpleTableCell;

//...

// 1. Define the table structure
SimpleTable table = new SimpleTable()
        // Define column widths (required for layout)
        .setColumns("50%", "50%") 
        
        // Add a header row
        .addHeaderRow("Header 1", "Header 2")
        
        // Add a simple body row
        .addBodyRow("Cell 1", "Cell 2")
        
        // Add a complex body row (cells can contain other elements)
        .addBodyRow(
                SimpleTableCell.of("Complex Cell")
                               .addParagraph("More text..."),
                SimpleTableCell.of("Cell 4")
        )
        
        // Add a row where one cell spans the entire table width
        .addBodyRow(
                SimpleTableCell.of("Spanned Cell").withColspan(2)
        );

// 2. Add the table to the document
SimpleDocumentBuilder.create("Table Example")
        .addHeading("My First Table")
        .addTable(table)
        .build()
        .saveAs("my-table-example.pdf");
```
## SimpleTable Details

The SimpleTable helper provides a fluent API to build your table step-by-step. Here are the key methods:

* `setColumns(String... widths)`: This is a mandatory step. You must define the widths for each column. You can use percentages ("50%"), points ("75pt"), or other standard units (e.g., "5cm").
* `addHeaderRow(String... cellContents)`: Adds a row to the table's header (<thead>). This is a shortcut for creating simple text-only cells.
* `addBodyRow(String... cellContents)`: Adds a row to the table's body (<tbody>). This is also a shortcut for simple text-only cells.
* `addBodyRow(SimpleTableCell... cells)`: This is the "advanced" method for adding a body row. It allows you to pass one or more SimpleTableCell objects.
* `SimpleTableCell.of(String text)`: Creates a new cell that contains a single, simple paragraph of text.
*` cell.withColspan(int count)` / `cell.withRowspan(int count)`: (Assuming withRowspan is available) Allows the cell to span multiple columns or rows.
* `cell.addParagraph(String text)` / `cell.addUnorderedList(...)`: The most powerful feature. A SimpleTableCell is a mini-document and can contain other simple elements like paragraphs, lists, or even images.

# Adding Markdown

If your content already exists as Markdown (e.g. from a CMS, a text field, or a file), you don't have to break it apart into individual `addHeading`/`addParagraph`/`addUnorderedList` calls. `addMarkdown(String)` converts a Markdown string directly into the corresponding document elements.

```java
import de.fkkaiser.api.simplelayer.SimpleDocumentBuilder;

//...

SimpleDocumentBuilder.create("Markdown Example")
        .addHeading("Markdown Example")
        .addMarkdown("""
                A paragraph with **bold**, *italic*, and `code` text, \
                plus a [link](https://example.com).

                ## A Sub-Heading

                - First point
                - Second point
                  - Nested point
                """)
        .build()
        .saveAs("my-markdown-example.pdf");
```

## What's Supported

* Headings (`#` through `######`)
* Paragraphs, including inline `**bold**`, `*italic*`, `` `code` ``, and `[links](url)`
* Bullet and ordered lists, including nesting
* An image on its own (`![alt text](path.png)`) is converted to a `BlockImage` - the same accessibility rule as `addImage` applies: an empty alt text (`![](path.png)`) marks the image as decorative.

## What's Not Supported (Yet)

Block quotes, fenced/indented code blocks, tables, raw HTML, and images mixed with other text in the same paragraph aren't converted yet. Using one of these throws a `MarkdownConversionException` with a message naming the exact construct, rather than silently dropping or misrendering it. If you need tables today, use `SimpleTable` as shown above.
