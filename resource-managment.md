# Resource Management (EResourceProvider)

## Introduction

Apache FOP requires absolute paths to load resources like fonts and images, which creates problems in modern Java applications:
- Resources packaged in JAR files are not accessible via file paths
- Web applications and cloud deployments use different resource locations
- Multi-tenant systems need tenant-specific resources

This library solves these challenges with the `EResourceProvider` interface, giving you full control over resource loading.

## The Core Components

The resource system consists of three parts:

1. **`EResourceProvider`** (Interface) - Defines how to load a resource from a path
2. **`EClasspathResourceProvider`** (Default Implementation) - Loads resources from the Java classpath
3. **FOP Resolvers** (Internal) - You don't use these directly; they integrate your provider with Apache FOP

## The EResourceProvider Interface
```java
public interface EResourceProvider {
    /**
     * Loads a resource by its path.
     * @param name The resource path (e.g., "fonts/Roboto-Regular.ttf")
     * @return A URL to the resource, or null if not found
     * @throws IOException
     */
    URL getResource(String name) throws IOException;
}
```

## Default Usage: EClasspathResourceProvider

For standard Maven/Gradle projects, use the provided default implementation:
```java
EResourceProvider provider = new EClasspathResourceProvider();
PdfGenerationFacade facade = new PdfGenerationFacade(provider);
```

**Project Structure:**
```
src/main/resources/
├── fonts/
│   └── OpenSans-Regular.ttf
└── images/
    └── logo.png
```

The provider automatically finds:
- `fonts/OpenSans-Regular.ttf`
- `images/logo.png`

## When to Create a Custom Provider

Consider implementing your own `EResourceProvider` when:

- **Cloud Storage**: Resources stored in AWS S3, Azure Blob, or Google Cloud Storage
- **Database**: Fonts and images stored as BLOBs in a database
- **Multi-tenant Systems**: Each tenant has their own set of fonts and logos
- **External File System**: Resources in a specific directory structure outside your application
- **Hot Reload**: Resources that can be updated at runtime without redeployment

## Example: Custom Provider for External File System

Here's a practical example for loading resources from a configurable directory:
```java
import de.fkkaiser.api.utils.EResourceProvider;
import java.io.File;
import java.io.IOException;
import java.net.URL;

/**
 * Loads resources from a specific directory on the file system.
 * Useful for applications that need resources outside the JAR.
 */
public class FileSystemResourceProvider implements EResourceProvider {

    private final File resourceBaseDir;

    public FileSystemResourceProvider(String basePath) {
        this.resourceBaseDir = new File(basePath);
        if (!resourceBaseDir.isDirectory()) {
            throw new IllegalArgumentException("Not a valid directory: " + basePath);
        }
    }

    @Override
    public URL getResource(String name) throws IOException {
        // Sanitize path to prevent directory traversal attacks
        String safeName = name.replace("..", "").replaceAll("^[\\\\/]+", "");
        File resourceFile = new File(resourceBaseDir, safeName);

        if (resourceFile.exists() && resourceFile.isFile()) {
            return resourceFile.toURI().toURL();
        }
        
        System.err.println("Resource not found: " + resourceFile.getAbsolutePath());
        return null;
    }
}
```

**Usage:**
```java
// Point to your external resource directory
String resourcePath = "/var/app/pdf-resources/";
EResourceProvider provider = new FileSystemResourceProvider(resourcePath);

// Use it with the facade
PdfGenerationFacade facade = new PdfGenerationFacade(provider);

// All resource loading now uses your custom logic
ByteArrayOutputStream pdf = facade.generatePDF(document, styleSheet, fontFamilyList);
```

## Understanding InternalAddresses

When using the **Core Model** or **JSON Layer**, you'll encounter the `InternalAddresses` concept. This is **separate** from `EResourceProvider` but works together with it.

### What are InternalAddresses?

`InternalAddresses` define **base paths** (prefixes) for different resource types in your document:
```java
InternalAddresses addresses = InternalAddresses.builder()
    .fontDictionary("fonts/")
    .imageDictionary("images/")
    .build();
```

### How They Work Together

1. **You define** `InternalAddresses` with base paths
2. **You reference** resources with relative names: `new BlockImage("logo.png")`
3. **The library combines** them: `"images/" + "logo.png"` = `"images/logo.png"`
4. **EResourceProvider loads** the final path: `provider.getResource("images/logo.png")`

**Example:**
```java
// Step 1: Define base paths
InternalAddresses addresses = InternalAddresses.builder()
    .imageDictionary("images/")
    .build();

// Step 2: Create content with relative path
BlockImage image = new BlockImage("logo.png");

// Step 3: Library combines: "images/" + "logo.png" = "images/logo.png"
// Step 4: EResourceProvider receives: "images/logo.png"
```

### Why This Separation?

- **`InternalAddresses`**: High-level organization (where are my fonts/images?)
- **`EResourceProvider`**: Low-level loading (how do I load this specific file?)

This separation allows you to:
- Organize resources logically in your document structure
- Change the loading mechanism without touching your document code
- Use the same document with different resource providers (classpath, filesystem, cloud, etc.)

### Important: SimpleDocumentLayer

The `SimpleDocumentBuilder` handles `InternalAddresses` automatically. When you call:
```java
builder.addImage("logo.png")
```

It internally adds the `"images/"` prefix and passes `"images/logo.png"` to your `EResourceProvider`. You don't need to manage `InternalAddresses` explicitly with the Simple Layer.

## Summary

- Use **`EClasspathResourceProvider`** for standard Java projects
- Implement **custom providers** for cloud storage, databases, or external file systems
- **`EResourceProvider`** handles the "how to load" question
- **`InternalAddresses`** handles the "where to organize" question (Core/JSON Layer only)
- The two work together seamlessly, but serve different purposes