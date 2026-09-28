# ServiceMessageException

**Type:** `Class` | **Module:** `microsphere-i18n-core` | **Package:** `io.microsphere.i18n` | **Since:** `1.0.0`

> **Source:** [`microsphere-i18n-core/src/main/java/io/microsphere/i18n/ServiceMessageException.java`](https://github.com/microsphere-projects/microsphere-i18n/blob/main/microsphere-i18n-core/src/main/java/io/microsphere/i18n/ServiceMessageException.java)

## Overview

Service Message Exception that resolves localized messages using `MessageUtils`.

### Example Usage
<pre>`ServiceMessageException e = new ServiceMessageException("{hello`", "World");
  assertEquals("{hello}", e.getMessage());
  assertEquals("您好,World", e.getLocalizedMessage()); // when Simplified Chinese is default
}</pre>

### Declaration

```java
public class ServiceMessageException extends RuntimeException
```

**Author:** Mercy

## Version Information

- **Introduced in:** `1.0.0`
- **Current Project Version:** `0.2.22-SNAPSHOT`

## Version Compatibility

This component is tested and compatible with the following Java versions:

| Java Version | Status |
|:---:|:---:|
| Java 17 | ✅ Compatible |
| Java 21 | ✅ Compatible |
| Java 25 | ✅ Compatible |

## Examples

```java
ServiceMessageException e = new ServiceMessageException("{hello}", "World");
  assertEquals("{hello}", e.getMessage());
  assertEquals("您好,World", e.getLocalizedMessage()); // when Simplified Chinese is default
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
import io.microsphere.i18n.ServiceMessageException;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `getMessage` |  |
| `getLocalizedMessage` |  |

---

*This documentation was auto-generated from the source code of [microsphere-i18n](https://github.com/microsphere-projects/microsphere-i18n).*
