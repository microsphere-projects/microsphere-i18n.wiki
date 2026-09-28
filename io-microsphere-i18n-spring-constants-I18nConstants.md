# I18nConstants

**Type:** `Interface` | **Module:** `microsphere-i18n-spring` | **Package:** `io.microsphere.i18n.spring.constants` | **Since:** `1.0.0`

> **Source:** [`microsphere-i18n-spring/src/main/java/io/microsphere/i18n/spring/constants/I18nConstants.java`](https://github.com/microsphere-projects/microsphere-i18n/blob/main/microsphere-i18n-spring/src/main/java/io/microsphere/i18n/spring/constants/I18nConstants.java)

## Overview

Internationalization property constants used for Spring configuration properties.

### Example Usage
<pre>`// In application.properties:
  // microsphere.i18n.enabled=true
  // microsphere.i18n.sources=common,myapp
  // microsphere.i18n.default-locale=zh_CN
  // microsphere.i18n.supported-locales=zh_CN,en
`</pre>

### Declaration

```java
public interface I18nConstants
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
// In application.properties:
  // microsphere.i18n.enabled=true
  // microsphere.i18n.sources=common,myapp
  // microsphere.i18n.default-locale=zh_CN
  // microsphere.i18n.supported-locales=zh_CN,en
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
import io.microsphere.i18n.spring.constants.I18nConstants;
```

---

*This documentation was auto-generated from the source code of [microsphere-i18n](https://github.com/microsphere-projects/microsphere-i18n).*
