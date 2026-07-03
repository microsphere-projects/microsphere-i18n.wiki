# I18nServerConfiguration

**Type:** `Class` | **Module:** `microsphere-i18n-spring-cloud-server` | **Package:** `io.microsphere.i18n.spring.cloud.server.annotation` | **Since:** `1.0.0`

> **Source:** [`microsphere-i18n-spring-cloud-server/src/main/java/io/microsphere/i18n/spring/cloud/server/annotation/I18nServerConfiguration.java`](https://github.com/microsphere-projects/microsphere-i18n/blob/main/microsphere-i18n-spring-cloud-server/src/main/java/io/microsphere/i18n/spring/cloud/server/annotation/I18nServerConfiguration.java)

## Overview

The Configuration Class for I18n Server that discovers services via `DiscoveryClient`
and builds `PropertySourcesServiceMessageSource` instances for each service.

### Example Usage
<pre>`// Automatically imported via @EnableI18nServer
  // Creates a CompositeServiceMessageSource containing one
  // PropertySourcesServiceMessageSource per discovered service
`</pre>

### Declaration

```java
public class I18nServerConfiguration
```

**Author:** Mercy

## Version Information

- **Introduced in:** `1.0.0`
- **Current Project Version:** `0.2.16-SNAPSHOT`

## Version Compatibility

This component is tested and compatible with the following Java versions:

| Java Version | Status |
|:---:|:---:|
| Java 17 | ✅ Compatible |
| Java 21 | ✅ Compatible |
| Java 25 | ✅ Compatible |

## Examples

```java
// Automatically imported via @EnableI18nServer
  // Creates a CompositeServiceMessageSource containing one
  // PropertySourcesServiceMessageSource per discovered service
```

## Usage

### Maven Dependency

Add the following dependency to your `pom.xml`:

```xml
<dependency>
    <groupId>io.github.microsphere-projects</groupId>
    <artifactId>microsphere-i18n-spring-cloud-server</artifactId>
    <version>${microsphere-i18n.version}</version>
</dependency>
```

> **Tip:** Use the BOM (`microsphere-i18n-dependencies`) for consistent version management. See the [Getting Started](https://github.com/microsphere-projects/microsphere-i18n#getting-started) guide.

### Import

```java
import io.microsphere.i18n.spring.cloud.server.annotation.I18nServerConfiguration;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `lazyCompositeServiceMessageSource` | Creates a lazy `CompositeServiceMessageSource` bean populated on application start. |
| `onApplicationStartedEvent` |  |

### Method Details

#### `lazyCompositeServiceMessageSource`

```java
public CompositeServiceMessageSource lazyCompositeServiceMessageSource()
```

Creates a lazy `CompositeServiceMessageSource` bean populated on application start.

## See Also

- `PropertySourcesServiceMessageSource`

---

*This documentation was auto-generated from the source code of [microsphere-i18n](https://github.com/microsphere-projects/microsphere-i18n).*
