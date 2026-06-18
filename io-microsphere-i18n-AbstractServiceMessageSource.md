# AbstractServiceMessageSource

**Type:** `Class` | **Module:** `microsphere-i18n-core` | **Package:** `io.microsphere.i18n` | **Since:** `1.0.0`

> **Source:** [`microsphere-i18n-core/src/main/java/io/microsphere/i18n/AbstractServiceMessageSource.java`](https://github.com/microsphere-projects/microsphere-i18n/blob/main/microsphere-i18n-core/src/main/java/io/microsphere/i18n/AbstractServiceMessageSource.java)

## Overview

Abstract `ServiceMessageSource` providing base implementation for message resolution,
locale management, and message code resolution.

### Example Usage
<pre>`// Typically used via concrete subclass such as DefaultServiceMessageSource
  DefaultServiceMessageSource source = new DefaultServiceMessageSource("test");
  source.setSupportedLocales(Arrays.asList(Locale.SIMPLIFIED_CHINESE, Locale.ENGLISH));
  source.init();
  String msg = source.getMessage("hello", Locale.ENGLISH, "World"); // "Hello,World"
`</pre>

### Declaration

```java
public abstract class AbstractServiceMessageSource implements ServiceMessageSource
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
// Typically used via concrete subclass such as DefaultServiceMessageSource
  DefaultServiceMessageSource source = new DefaultServiceMessageSource("test");
  source.setSupportedLocales(Arrays.asList(Locale.SIMPLIFIED_CHINESE, Locale.ENGLISH));
  source.init();
  String msg = source.getMessage("hello", Locale.ENGLISH, "World"); // "Hello,World"
```

### Method Examples

#### `setDefaultLocale`

```java
DefaultServiceMessageSource source = new DefaultServiceMessageSource("test");
```

```java
source.setDefaultLocale(Locale.SIMPLIFIED_CHINESE);
```

#### `setSupportedLocales`

```java
source.setSupportedLocales(Arrays.asList(Locale.SIMPLIFIED_CHINESE, Locale.ENGLISH));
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
import io.microsphere.i18n.AbstractServiceMessageSource;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `setDefaultLocale` | Constructs an `AbstractServiceMessageSource` with the given source name. |
| `setSupportedLocales` | Sets the supported `Locale locales` for this message source. |

### Method Details

#### `setDefaultLocale`

```java
public final void setDefaultLocale(Locale defaultLocale)
```

Constructs an `AbstractServiceMessageSource` with the given source name.

### Example Usage
<pre>`DefaultServiceMessageSource source = new DefaultServiceMessageSource("test");
`</pre>

#### `setSupportedLocales`

```java
public final void setSupportedLocales(Collection<Locale> supportedLocales)
```

Sets the supported `Locale locales` for this message source.

### Example Usage
<pre>`source.setSupportedLocales(Arrays.asList(Locale.SIMPLIFIED_CHINESE, Locale.ENGLISH));
`</pre>

---

*This documentation was auto-generated from the source code of [microsphere-i18n](https://github.com/microsphere-projects/microsphere-i18n).*
