# I18nCloudAutoConfiguration

**Type:** `Class` | **Module:** `microsphere-i18n-spring-cloud` | **Package:** `io.microsphere.i18n.spring.cloud.autoconfigure` | **Since:** `1.0.0`

> **Source:** [`microsphere-i18n-spring-cloud/src/main/java/io/microsphere/i18n/spring/cloud/autoconfigure/I18nCloudAutoConfiguration.java`](https://github.com/microsphere-projects/microsphere-i18n/blob/main/microsphere-i18n-spring-cloud/src/main/java/io/microsphere/i18n/spring/cloud/autoconfigure/I18nCloudAutoConfiguration.java)

## Overview

I18n Auto-Configuration for Spring Cloud that enables dynamic reloading of
i18n messages when Spring Cloud environment changes occur.

### Example Usage
<pre>`// Auto-configured when spring-cloud-context is on classpath and i18n is enabled
  // Listens for EnvironmentChangeEvent to trigger message source reloading
`</pre>

### Declaration

```java
public class I18nCloudAutoConfiguration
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
// Auto-configured when spring-cloud-context is on classpath and i18n is enabled
  // Listens for EnvironmentChangeEvent to trigger message source reloading
```

## Usage

### Maven Dependency

Add the following dependency to your `pom.xml`:

```xml
<dependency>
    <groupId>io.github.microsphere-projects</groupId>
    <artifactId>microsphere-i18n-spring-cloud</artifactId>
    <version>${microsphere-i18n.version}</version>
</dependency>
```

> **Tip:** Use the BOM (`microsphere-i18n-dependencies`) for consistent version management. See the [Getting Started](https://github.com/microsphere-projects/microsphere-i18n#getting-started) guide.

### Import

```java
import io.microsphere.i18n.spring.cloud.autoconfigure.I18nCloudAutoConfiguration;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `reloadableResourceServiceMessageSourceListener` |  |

---

*This documentation was auto-generated from the source code of [microsphere-i18n](https://github.com/microsphere-projects/microsphere-i18n).*
