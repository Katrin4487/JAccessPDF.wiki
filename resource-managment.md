This library uses a flexible architecture to load resources like fonts and images. This is necessary because Apache FOP's default resource loading can be complex and unreliable, especially when loading from JAR files or custom application structures (like WebObjects).

To solve this, the library provides a central interface: `EResourceProvider`.

The entire resource loading system is built on three components:

`EResourceProvider` (The Interface): The core abstraction. This is the "contract" that defines how to load a resource from a given path (e.g., `"fonts/OpenSans.ttf"`).

`EClasspathResourceProvider` (The Default): The default implementation of the interface. It loads resources from the Java Classpath (e.g., `src/main/resources` in a Maven project).

The FOP Resolvers (The "Glue"): The `EFopResourceResolver` and `EFopURIResolver` are internal classes. You do not need to use them directly. They are configured by the `PdfGenerationFacade` to "tell" Apache FOP to use your provided EResourceProvider for all resource requests.

# The `EResourceProvider` Interface

This is the heart of the resource system. It has only one method:

```java
public interface EResourceProvider {
    /**
     * Loads a resource by its name/path.
     * @param name The name of the resource (e.g., "fonts/Roboto-Regular.ttf").
     * @return A URL to the resource, or null if not found.
     * @throws IOException
     */
    URL getResource(String name) throws IOException;
}
```

By passing an implementation of this interface to the `PdfGenerationFacade` constructor, you take full control over where the library searches for fonts and images.

# Default Usage (`EClasspathResourceProvider`)

For most standard Java/Maven projects, you don't need to do anything special. The library provides `EClasspathResourceProvider` as the default.

It loads all resources from the classpath root (e.g., `src/main/resources`).

Example:
If your project structure is:

src/main/resources/
├── fonts/
│   └── OpenSans-Regular.ttf
└── images/
    └── logo.png


You would initialize the facade like this:

```java
// EClasspathResourceProvider is the default implementation
EResourceProvider provider = new EClasspathResourceProvider();
PdfGenerationFacade facade = new PdfGenerationFacade(provider);

// The provider can now find these files:
// provider.getResource("fonts/OpenSans-Regular.ttf") -> (finds the font)
// provider.getResource("images/logo.png")           -> (finds the image)
```

# Advanced Usage (Creating a Custom Provider)

This is the "power-user" feature, ideal for environments where resources are not on the classpath (e.g., WebObjects, file systems, databases).

If your application (e.g., a WebObject project) serves resources from a specific directory like WebApp/Contents/Resources/, you can easily create your own provider.

## Step 1: Implement the interface

```java
import de.fkkaiser.api.EResourceProvider;
import java.io.File;
import java.io.IOException;
import java.net.URL;

/**
 * A custom provider that loads resources from a specific
 * "web-resources" directory on the file system.
 */
public class WebObjectResourceProvider implements EResourceProvider {

    private final File resourceBaseDir;

    public WebObjectResourceProvider(String basePath) {
        this.resourceBaseDir = new File(basePath);
        if (!this.resourceBaseDir.isDirectory()) {
            throw new IllegalArgumentException("Base path is not a valid directory: " + basePath);
        }
    }

    @Override
    public URL getResource(String name) throws IOException {
        // Ensure the path is relative and safe
        String safeName = name.replace("..", "").replaceAll("^[\\\\/]", "");
        File resourceFile = new File(resourceBaseDir, safeName);

        if (resourceFile.exists() && resourceFile.isFile()) {
            // Convert the file path to a URL
            return resourceFile.toURI().toURL();
        }
        
        System.err.println("WebObjectResourceProvider: Could not find resource: " + resourceFile.getAbsolutePath());
        return null;
    }
}
```

## Step 2: Use your custom provider

You simply pass your new provider to the `PdfGenerationFacade` constructor. The rest of your code (Core Model, SimpleDocumentLayer) remains unchanged.

```java
// Define the path to your web resources
String myResourcePath = "/Path/To/Your/WebApp/Contents/Resources/";

// Use your custom provider
EResourceProvider myProvider = new WebObjectResourceProvider(myResourcePath);

// The facade now uses YOUR logic to load fonts and images
PdfGenerationFacade facade = new PdfGenerationFacade(myProvider);

// ... (all your document generation code) ...
// facade.generatePDF(...);
```

## 4. Relationship to InternalAddresses (Core & JSON Layers)

It is important to understand the difference between the `EResourceProvider` and the `InternalAddresses` object (used in the Core Model and JSON Layer).

`EResourceProvider` (The "Loader"): This is the low-level mechanism. It answers the question: "Given the full path fonts/OpenSans.ttf, how do I load it?"

`InternalAddresses` (The "Prefix"): This is a high-level convenience feature for the Core and JSON layers. It answers the question: "What is the base folder for all my fonts?" (e.g., "fonts/").

How They Work Together (Core/JSON Layer):

Your `Document` (Core Model) defines `InternalAddresses` (e.g., imageDictionary = "images/").

Your `BlockImage` (in the Core Model) defines `path = "logo.png"`.

The library internally combines these two strings: `finalPath = "images/" + "logo.png"`.

The library then asks the `EResourceProvider` to load the combined path: `provider.getResource(finalPath)`.

The `EResourceProvider` does not know about `InternalAddresses`. It only ever receives the final, complete path.

**Note on SimpleDocumentLayer:**
The `SimpleDocumentBuilder` (e.g., addImage("logo.png")) bypasses the `InternalAddresses` object entirely. It automatically creates the full path (e.g., "images/logo.png") internally and passes that full path to the `EResourceProvider`.