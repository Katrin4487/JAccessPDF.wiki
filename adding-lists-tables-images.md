In diesem Abschnitt wird erklärt, wie Listen, Tabellen und Bilder bei Nutzung des SimpleDocumentLayers eingefügt werden.
Der SimpleDocumentLayer hat in allen Fällen einen nur eingeschränkten Gestaltungsspielraum. Für komplexere Layouts solltest du das Core-Model der Bibliothek nutzen.

# Listen hinzufügen
Es ist möglich unsortierte Listen (mit Bullet-Points) und sortierte Listen (nummeriert) einzufügen:

```java
import de.fkkaiser.api.simplelayer.SimpleDocumentBuilder;

// ...

 SimpleDocumentBuilder.create("My Simple List Example")
                .addHeading("Lists")
                .addHeading("Unsorted List (with bullet points)")
                .addUnorderedList(List.of("ListItem1","ListItem 2","ListItem3"))
                .addHeading("Sorted List (with numeric counter)")
                .addOrderedList(List.of("ListItem1","ListItem2","ListItem3"))
                .build()
                .saveAs("my-simple-list-example.pdf");

// ...
```

# Bilder hinzufügen
Ein einfaches, zentriertes Bild kann wie folgt eingepflegt werden:

```java
import de.fkkaiser.api.simplelayer.SimpleDocumentBuilder;

//...

  SimpleDocumentBuilder.create("My Image Example")
                .addHeading("Default Image")
                .addImage("images/logo.png") //path should be in resources/images/logo.png if the default provider is in use
                .build()
                .saveAs("my-image-example.pdf");

// ...
```

Das obige Beispiel setzt **keinen alternative Text für das Bild** sondern setzt dieses Attribut auf einen leeren String. Dies hat zur Folge, dass das Bild von Screenreadern als "dekoratives Element" ohne inhaltlichen Wert interpretiert wird.
Wenn diese Interpretation nicht zutrifft, **muss** ein Alternativtext gesetzt werden. Die funktioniert wie folgt:


```java
import de.fkkaiser.api.simplelayer.SimpleDocumentBuilder;

//...

  SimpleDocumentBuilder.create("My Image Example")
                .addHeading("Default Image")
                .addImage("images/logo.png", "This descripes the image (alt text).") //path should be in resources/images/logo.png if the default provider is in use
                .build()
                .saveAs("my-image-example.pdf");

// ...
```
