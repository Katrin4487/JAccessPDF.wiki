# The Document
The `Document` record is the root object of the entire document structure. It serves as the top-level container that holds all other parts of the document.

## Properties
* **Metadata(`metadata`):** An object containing metadata for the document, such as the title, author, and creation date.
* **page-sequences (`List<PageSequence>`)**: A list of one or more `PageSequence` objects. Each sequence defines a section of the document with a specific layout (e.g., a title page sequence, a main content sequence).

## Usage
This record directly maps to the root of the structure.json file. When the JSON is deserialized, this is the first object to be created. Of course you can use the record class directly.

### Example structure.json:

```json
{
  "metadata": {
    "title": "My Document Title",
    "author": "Katrin Kaiser"
  },
  "page-sequences": [
    {
      "style-class": "main-content",
      "header": {  },
      "body": {  },
      "footer": {  }
    }
  ]
}
```

### Example Java

```java
import de.kaiser.model.structure.Metadata;
import de.kaiser.model.structure.PageSequence;
import de.kaiser.model.structure.Document;

import java.util.Collections;
import java.util.List;

class DocumentCreator {

   public Document createDocument(){
       Metadata metadata = new Metadata("A title");
       List<PageSequence> sequences = Collections.singletonList(PageSequence.builder("main-style").build());
       Document document = new Document(metadata, sequences);

       return document;
   }
}
  
```

# The Metadata

The `Metadata` class holds all metadata for a document, such as its title, author, and accessibility settings. It is designed to be robust, applying sensible defaults for any properties that are not explicitly provided.

---
## Properties

| Property (`.json`)    | Java Type         | Description                                                                                              |
| --------------------- | ----------------- | -------------------------------------------------------------------------------------------------------- |
| `title`               | `String`          | The document title. **Required**. Defaults to "PDF Dokument" if null.                                    |
| `author`              | `String`          | The name of the document author.                                                                         |
| `subject`             | `String`          | The subject of the document.                                                                             |
| `keywords`            | `List<String>`    | A list of keywords. Defaults to an empty list.                                                           |
| `language`            | `String`          | The document language (e.g., "en-US"). Defaults to "de-DE".                                              |
| `producer`            | `String`          | The PDF producer. **Always set** to "de.kaiser.JAccessPDF v1.0".                                         |
| `creation-date`       | `LocalDateTime`   | The creation timestamp. Defaults to the current time (`LocalDateTime.now()`).                            |
| `display-doc-title`   | `Boolean`         | A flag to instruct the PDF viewer to display the document title. Defaults to `true`.                     |

---
## Usage

This class can be used in two primary ways: by deserializing from a JSON file or by creating it programmatically in Java using its builder.

### 1. From JSON (`structure.json`)

When defining the document structure in JSON, you only need to specify the properties you want to set. Any omitted properties will automatically receive their default values.

```json
{
  "metadata": {
    "title": "Annual Report 2025",
    "author": "Katrin Kaiser",
    "keywords": ["finance", "report", "q4"],
    "display-doc-title": false
  },
  "page-sequences": [ ]
}
```

In this example, language will default to "de-DE" and creation-date will be set to the time of processing.

### 2. In Java (Builder Pattern)
The recommended way to create Metadata objects in code is with the fluent builder pattern. The title is required to start the builder.

Example:

```java

import de.kaiser.model.structure.Metadata;
import java.util.List;

// ---

Metadata metadata = Metadata.builder("My Programmatic Document")
                            .author("A. Developer")
                            .language("en-US")
                            .keywords(List.of("java", "pdf"))
                            .build();

// The resulting object will have displayDocTitle=true and a current creationDate.
```

# The Page Sequence(s)

A `PageSequence` represents a section of the document that shares a common layout and styling. For example, a document might have one sequence for the title page and another for the main body content, each with its own header, footer, and page master defined by its style class.

---
## Properties

| Property (`.json`)    | Java Type       | Description                                                                                               |
| --------------------- | --------------- | --------------------------------------------------------------------------------------------------------- |
| `style-class`         | `String`        | **Required.** The name of the style class that defines the page layout (page master, margins, etc.).        |
| `body`                | `ContentArea`   | The main content area of the pages in this sequence.                                                      |
| `header`              | `ContentArea`   | The content for the page header region. Can be null.                                                      |
| `footer`              | `ContentArea`   | The content for the page footer region. Can be null.                                                      |

---
## Usage

Instances of `PageSequence` are created programmatically using the builder pattern. The `styleClass` is mandatory and must be provided to the builder's constructor.

### In Java (Builder Pattern)

The builder allows for a flexible and readable way to construct a `PageSequence` with any combination of a body, header, or footer.

```java
// A sequence with a header, body, and footer
PageSequence mainContent = PageSequence.builder("main-body-style")
                                         .header(myHeader)
                                         .body(myBody)
                                         .footer(myFooter)
                                         .build();

// A simple sequence with only a body
PageSequence titlePage = PageSequence.builder("title-page-style")
                                     .body(titleBody)
                                     .build();