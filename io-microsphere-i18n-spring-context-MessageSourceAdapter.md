# MessageSourceAdapter

**Type:** `Class` | **Module:** `microsphere-i18n-spring` | **Package:** `io.microsphere.i18n.spring.context` | **Since:** `1.0.0`

> **Source:** [`microsphere-i18n-spring/src/main/java/io/microsphere/i18n/spring/context/MessageSourceAdapter.java`](https://github.com/microsphere-projects/microsphere-i18n/blob/main/microsphere-i18n-spring/src/main/java/io/microsphere/i18n/spring/context/MessageSourceAdapter.java)

## Overview

Spring `MessageSource` Adapter that delegates message resolution to the
underlying `ServiceMessageSource`, falling back to other `MessageSource` beans.

### Example Usage
<pre>{@code
  // Automatically registered when @EnableI18n(exposeMessageSource = true)

### Declaration

```java
public class MessageSourceAdapter implements MessageSource, SmartInitializingSingleton, BeanFactoryAware
```

**Author:** Mercy

## Version Information

- **Introduced in:** `1.0.0`
- **Current Project Version:** `0.2.12-SNAPSHOT`

## Version Compatibility

This component is tested and compatible with the following Java versions:

| Java Version | Status |
|:---:|:---:|
| Java 17 | ✅ Compatible |
| Java 21 | ✅ Compatible |
| Java 25 | ✅ Compatible |

## Examples

```java
// Automatically registered when @EnableI18n(exposeMessageSource = true)
  @Autowired
  private MessageSource messageSource; // This is the MessageSourceAdapter
  String msg = messageSource.getMessage("hello", new Object[]{"World"}, Locale.ENGLISH);
```

## Usage

### Maven Dependency

Add the following dependency to your `pom.xml`:

```xml
<dependency>
    <groupId>io.github.microsphere-projects</groupId>
    <artifactId>microsphere-i18n-spring</artifactId>
    <version>${microsphere-i18n.version}</version>
</dependency>
```

> **Tip:** Use the BOM (`microsphere-i18n-dependencies`) for consistent version management. See the [Getting Started](https://github.com/microsphere-projects/microsphere-i18n#getting-started) guide.

### Import

```java
import io.microsphere.i18n.spring.context.MessageSourceAdapter;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `getMessage` |  |
| `getMessage` |  |
| `getMessage` |  |
| `afterSingletonsInstantiated` |  |
| `setBeanFactory` |  |

## See Also

- `EnableI18n#exposeMessageSource()`

---

*This documentation was auto-generated from the source code of [microsphere-i18n](https://github.com/microsphere-projects/microsphere-i18n).*
