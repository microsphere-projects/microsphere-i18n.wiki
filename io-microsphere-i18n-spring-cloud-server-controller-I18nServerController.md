# I18nServerController

**Type:** `Class` | **Module:** `microsphere-i18n-spring-cloud-server` | **Package:** `io.microsphere.i18n.spring.cloud.server.controller` | **Since:** `1.0.0`

> **Source:** [`microsphere-i18n-spring-cloud-server/src/main/java/io/microsphere/i18n/spring/cloud/server/controller/I18nServerController.java`](https://github.com/microsphere-projects/microsphere-i18n/blob/main/microsphere-i18n-spring-cloud-server/src/main/java/io/microsphere/i18n/spring/cloud/server/controller/I18nServerController.java)

## Overview

The REST Controller for I18n server that exposes a `/messages` endpoint
to retrieve all i18n messages.

### Example Usage
<pre>`// GET /messages
  // Returns a map of resource name -> message code -> message value
`</pre>

### Declaration

```java
public class I18nServerController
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
// GET /messages
  // Returns a map of resource name -> message code -> message value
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
import io.microsphere.i18n.spring.cloud.server.controller.I18nServerController;
```

## See Also

- `PropertySourcesServiceMessageSource`

---

*This documentation was auto-generated from the source code of [microsphere-i18n](https://github.com/microsphere-projects/microsphere-i18n).*
