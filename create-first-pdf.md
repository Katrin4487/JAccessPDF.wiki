Das Modul stellt verschiedene Layer zur Verfügung, mit denen das Programm genutzt werden kann. 
Der schnellste Weg ist die Nutzung des SimpleDocumentLayers:

```java 
import de.kaiser.api.SimpleDocument;

 SimpleDocument doc = SimpleDocument.create("Test")
                .addHeading("My Simple PDF")
                .addParagraph("Hello World!") 
                .build();

// ...
```

Das SimpleDocument kann ohne Weiteres in einen `ByteArrayOutputStream` verwandelt werden und kann dann entsprechend verarbeitet oder gespeichert werden:

```java
// ...
ByteArrayOutputStream stream = doc.toStream();

Path outputPath = tempDir.resolve("output.pdf");
doc.saveAs(outputPath.toString());

```