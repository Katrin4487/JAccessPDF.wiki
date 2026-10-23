This library is designed with a modular structure, offering different API layers for interacting with PDF documents.

The quickest way to get started is by using the SimpleDocument API. This high-level layer abstracts away most of the complexity, allowing you to create a document in just a few lines.

If you are looking for a way to create more complex documents we recommend to use the core model layer.

# Create and Build the Document

The following example demonstrates how to create a new document, add a heading and a paragraph, and then finalize the document structure.

```java
import de.fkkaiser.api.simplelayer.SimpleDocumentBuilder;
import de.fkkaiser.api.simplelayer.SimpleDocument;
import java.io.ByteArrayOutputStream;
import java.io.IOException;
import java.nio.file.Path;
import java.nio.file.Paths;

/**
 * A simple "Hello World" example for the accessible PDF library.
 */
public class HelloWorldPdf {

    public static void main(String[] args) {
        try {
            // 1. Create and build the document
            // SimpleDocumentBuilder and SimpleDocument provides a fluent API for quick PDF generation.
            // The string "My First Document" is used for the document's title metadata.
            SimpleDocument doc= SimpleDocumentBuilder.create("My First Document")
                    .addHeading("My Simple PDF")      // Adds a top-level heading
                    .addParagraph("Hello World!")   // Adds a standard paragraph
                    .build();

            System.out.println("SimpleDocument created in memory.");

            // 2. Export to a byte stream
            // You can get the PDF as a ByteArrayOutputStream for further processing
            // (e.g., sending it as an HTTP response).
            ByteArrayOutputStream stream = doc.toStream();
            System.out.println("PDF generated as byte stream. Size: " + stream.size() + " bytes");

            // 3. Save the document to a file
            // Define the output path for the new PDF.
            Path outputPath = Paths.get("hello-world.pdf");
            doc.saveAs(outputPath.toString());

            System.out.println("PDF successfully saved to: " + outputPath.toAbsolutePath());

        } catch (IOException e) {
            // Handle exceptions that might occur during file saving
            System.err.println("Error saving the PDF file: " + e.getMessage());
            e.printStackTrace();
        } catch (Exception e) {
            // Handle any other exceptions during document creation
            System.err.println("Error creating the PDF: " + e.getMessage());
            e.printStackTrace();
        }
    }
}
```
# Accessibility & Navigation Out-of-the-Box

You just created your first accessible PDF. The SimpleDocument API handles the complex PDF tagging and navigation structure for you.

`.addParagraph("Hello World!")` creates a standard paragraph tag (tagged as `<P>`).

`.addHeading("My Simple PDF")` automatically creates two things:

1. A semantically correct top-level heading (tagged as `<H1>`).
2. A corresponding PDF bookmark, which builds the document's navigation outline.

This ensures your document is structured logically and is immediately understandable by assistive technologies like screen readers, while also being easy to navigate for all users.

You can also control the heading hierarchy (which also controls the bookmark nesting):

```java
// This creates an <H2> and a nested bookmark
.addHeading("My Subheading", 2)

// This creates an <H3> and a further nested bookmark
.addHeading("A Deeper Topic", 3)
```

The library enforces a correct heading order (e.g., you cannot add an H2 before an H1 has been added) to maintain a valid and accessible document outline.

This code will create a file named `hello-world.pdf` in the root directory of your project.

# What's Next?

Now that you've created your first document, you can explore more features:

* [Adding more content](https://github.com/Katrin4487/JAccessPDF/wiki/adding-lists-tables-images): Learn how to add lists, tables, and images 
* [Getting more individuality](https://github.com/Katrin4487/JAccessPDF/wiki/Hello-World): Learn how to use the Core Model 
