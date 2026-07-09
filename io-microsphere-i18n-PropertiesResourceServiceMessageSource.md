# PropertiesResourceServiceMessageSource

**Type:** `Class` | **Module:** `microsphere-i18n-core` | **Package:** `io.microsphere.i18n` | **Since:** `1.0.0`

> **Source:** [`microsphere-i18n-core/src/main/java/io/microsphere/i18n/PropertiesResourceServiceMessageSource.java`](https://github.com/microsphere-projects/microsphere-i18n/blob/main/microsphere-i18n-core/src/main/java/io/microsphere/i18n/PropertiesResourceServiceMessageSource.java)

## Overview

`Properties` Resource `ServiceMessageSource` Class that loads messages
from Java `Properties` files.

### Example Usage
<pre>`// Typically used via DefaultServiceMessageSource
  DefaultServiceMessageSource source = new DefaultServiceMessageSource("test");
  source.init();
  Properties props = source.loadAllProperties(Locale.ENGLISH);
  // props contains {"test.a": "test-a", "test.hello": "Hello,{`"}
}</pre>

### Declaration

```java
public abstract class PropertiesResourceServiceMessageSource extends AbstractResourceServiceMessageSource
```

**Author:** Mercy

## Version Information

- **Introduced in:** `1.0.0`
- **Current Project Version:** `0.2.17-SNAPSHOT`

## Version Compatibility

This component is tested and compatible with the following Java versions:

| Java Version | Status |
|:---:|:---:|
| Java 17 | ✅ Compatible |
| Java 21 | ✅ Compatible |
| Java 25 | ✅ Compatible |

## Examples

```java
// Typically used via DefaultServiceMessageSource
  DefaultServiceMessageSource source = new DefaultServiceMessageSource("test");
  source.init();
  Properties props = source.loadAllProperties(Locale.ENGLISH);
  // props contains {"test.a": "test-a", "test.hello": "Hello,{}"}
```

### Method Examples

#### `loadAllProperties`

```java
Properties props = source.loadAllProperties(Locale.ENGLISH);
```

## Usage

### Maven Dependency

Add the following dependency to your `pom.xml`:

```xml
<dependency>
    <groupId>io.github.microsphere-projects</groupId>
    <artifactId>microsphere-i18n-core</artifactId>
    <version>${microsphere-i18n.version}</version>
</dependency>
```

> **Tip:** Use the BOM (`microsphere-i18n-dependencies`) for consistent version management. See the [Getting Started](https://github.com/microsphere-projects/microsphere-i18n#getting-started) guide.

### Import

```java
import io.microsphere.i18n.PropertiesResourceServiceMessageSource;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `loadAllProperties` | Constructs with the given source identifier. |
| `loadAllProperties` | Loads all properties from the specified resource. |

---

*This documentation was auto-generated from the source code of [microsphere-i18n](https://github.com/microsphere-projects/microsphere-i18n).*
