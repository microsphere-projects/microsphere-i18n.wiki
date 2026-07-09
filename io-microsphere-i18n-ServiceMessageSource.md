# ServiceMessageSource

**Type:** `Interface` | **Module:** `microsphere-i18n-core` | **Package:** `io.microsphere.i18n` | **Since:** `1.0.0`

> **Source:** [`microsphere-i18n-core/src/main/java/io/microsphere/i18n/ServiceMessageSource.java`](https://github.com/microsphere-projects/microsphere-i18n/blob/main/microsphere-i18n-core/src/main/java/io/microsphere/i18n/ServiceMessageSource.java)

## Overview

Service internationalization message source.

### Example Usage
<pre>`ServiceMessageSource source = new DefaultServiceMessageSource("test");
  source.init();
  // Get message in default locale (e.g. Simplified Chinese)
  String msg = source.getMessage("a"); // "测试-a"
  // Get message in a specific locale
  String engMsg = source.getMessage("hello", Locale.ENGLISH, "World"); // "Hello,World"
  source.destroy();
`</pre>

### Declaration

```java
public interface ServiceMessageSource extends Prioritized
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
ServiceMessageSource source = new DefaultServiceMessageSource("test");
  source.init();
  // Get message in default locale (e.g. Simplified Chinese)
  String msg = source.getMessage("a"); // "测试-a"
  // Get message in a specific locale
  String engMsg = source.getMessage("hello", Locale.ENGLISH, "World"); // "Hello,World"
  source.destroy();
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
import io.microsphere.i18n.ServiceMessageSource;
```

---

*This documentation was auto-generated from the source code of [microsphere-i18n](https://github.com/microsphere-projects/microsphere-i18n).*
