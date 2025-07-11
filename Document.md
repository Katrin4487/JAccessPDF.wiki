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
      "type": "main-content",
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
       List<PageSequence> sequences = Collections.singletonList(new PageSequence("main"));
       Document document = new Document(metadata, sequences);

       return document;
   }
}
  
```
