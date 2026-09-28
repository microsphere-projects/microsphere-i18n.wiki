# I18nApplicationListener

**Type:** `Class` | **Module:** `microsphere-i18n-spring` | **Package:** `io.microsphere.i18n.spring.context` | **Since:** `1.0.0`

> **Source:** [`microsphere-i18n-spring/src/main/java/io/microsphere/i18n/spring/context/I18nApplicationListener.java`](https://github.com/microsphere-projects/microsphere-i18n/blob/main/microsphere-i18n-spring/src/main/java/io/microsphere/i18n/spring/context/I18nApplicationListener.java)

## Overview

Internationalization `ApplicationListener` that initializes the global
`ServiceMessageSource` on context refresh and destroys it on context close.

### Example Usage
<pre>{@code
  // Automatically registered via @EnableI18n
  // Listens for ContextRefreshedEvent, ContextClosedEvent, and PropertySourcesChangedEvent

### Declaration

```java
public class I18nApplicationListener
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
// Automatically registered via @EnableI18n
  // Listens for ContextRefreshedEvent, ContextClosedEvent, and PropertySourcesChangedEvent
  @EnableI18n
  @Configuration
  public class AppConfig { }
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
import io.microsphere.i18n.spring.context.I18nApplicationListener;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `onContextRefreshedEvent` |  |
| `onContextClosedEvent` |  |
| `onPropertySourcesChangedEvent` |  |

## See Also

- `SmartApplicationListener`
- `AcceptHeaderLocaleResolver`
- `EnableI18n`

---

*This documentation was auto-generated from the source code of [microsphere-i18n](https://github.com/microsphere-projects/microsphere-i18n).*
