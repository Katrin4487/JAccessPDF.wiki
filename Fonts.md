# Font Management System

Managing fonts consistently across a large application can be a challenge. This document outlines the architecture of our font management system, a framework designed to simplify the definition, configuration, and use of fonts.

## 🏛️ Architectural Overview

The main purpose of this system is to decouple abstract font styles from physical font files. It allows developers to:

* Declare font families (e.g., "Open Sans") and their available types (bold, italic, etc.).
* Provide named, reusable font styles (e.g., "headline-font").
* Link these styles for use in the StyleSheet.

The architecture is based on three central components: `FontFamily` and `FontType`.

## 🧩 Core Components

The main data models of the font system are described below.

### `FontFamily` (`font-family`)
A `FontFamily` represents a complete font family, such as "Roboto" or "Open Sans". Its main purpose is to act as a container that bundles a list of related `FontType` objects.

* **Defines:** A logical group for different font types.
* **Contains:** A collection of FontType instances.

### `FontType` (`font-type`)

A `FontType` represents a single, specific font file and its properties. It is the bridge between a logical style and the physical `.ttf` file.

* **Links:** A physical font file (e.g., OpenSans-Bold.ttf).
* **Maps to:** A specific font-weight (e.g., 700) and font-style (e.g., italic).


### 🎨 Usage Examples

#### Configuration in JSON

A configuration file describing the font system could look like this. This structure can be directly deserialized into Java objects.

```json
{
  "font-families": [
    {
      "name": "Open Sans",
      "types": [
        { "path": "fonts/OpenSans-Regular.ttf", "font-weight": 400, "font-style": "normal" },
        { "path": "fonts/OpenSans-Bold.ttf", "font-weight": 700, "font-style": "normal" },
        { "path": "fonts/OpenSans-Italic.ttf", "font-weight": 400, "font-style": "italic" }
      ]
    },
    {
      "name": "Roboto",
      "types": [
        { "path": "fonts/Roboto-Regular.ttf", "font-weight": 400, "font-style": "normal" }
      ]
    }
  ]
}

```

#### Implementation Example in Java

This is how the configuration could be created programmatically in Java code.

```java
import java.util.List;
import de.kaiser.model.font.FontStyleValue;


public class FontConfigurationLoader {

    public List<FontFamily> createFontFamilies() {
        // --- Open Sans Family ---
        FontType openSansRegular = new FontType("fonts/OpenSans-Regular.ttf", 400, FontStyleValue.NORMAL);
        FontType openSansBold = new FontType("OpenSans-Bold.ttf", 700, FontStyleValue.NORMAL);
        FontType openSansItalic = new FontType("OpenSans-Italic.ttf", 400, FontStyleValue.ITALIC);

        FontFamily openSansFamily = new FontFamily("Open Sans", List.of(
            openSansRegular, openSansBold, openSansItalic
        ));

        // --- Roboto Family ---
        FontType robotoRegular = new FontType("fonts/Roboto-Regular.ttf", 400, FontStyleValue.NORMAL);
        FontFamily robotoFamily = new FontFamily("Roboto", List.of(robotoRegular));

        return List.of(openSansFamily, robotoFamily);
    }

}
```


