# I18nUtils

**Type:** `Class` | **Module:** `microsphere-i18n-core` | **Package:** `io.microsphere.i18n.util` | **Since:** `1.0.0`

> **Source:** [`microsphere-i18n-core/src/main/java/io/microsphere/i18n/util/I18nUtils.java`](https://github.com/microsphere-projects/microsphere-i18n/blob/main/microsphere-i18n-core/src/main/java/io/microsphere/i18n/util/I18nUtils.java)

## Overview

Internationalization Utilities class providing global access to the
`ServiceMessageSource` and utility methods for service message source discovery.

### Example Usage
<pre>`// Set the global ServiceMessageSource
  DefaultServiceMessageSource source = new DefaultServiceMessageSource("test");
  I18nUtils.setServiceMessageSource(source);
  assertSame(source, I18nUtils.serviceMessageSource());

  // Find all leaf ServiceMessageSources in a composite
  CompositeServiceMessageSource composite = new CompositeServiceMessageSource(
      Arrays.asList(EmptyServiceMessageSource.INSTANCE));
  List all = I18nUtils.findAllServiceMessageSources(composite);

  I18nUtils.destroyServiceMessageSource();
`</pre>

### Declaration

```java
public abstract class I18nUtils
```

**Author:** Mercy

## Version Information

- **Introduced in:** `1.0.0`
- **Current Project Version:** `0.2.14-SNAPSHOT`

## Version Compatibility

This component is tested and compatible with the following Java versions:

| Java Version | Status |
|:---:|:---:|
| Java 17 | ✅ Compatible |
| Java 21 | ✅ Compatible |
| Java 25 | ✅ Compatible |

## Examples

```java
// Set the global ServiceMessageSource
  DefaultServiceMessageSource source = new DefaultServiceMessageSource("test");
  I18nUtils.setServiceMessageSource(source);
  assertSame(source, I18nUtils.serviceMessageSource());

  // Find all leaf ServiceMessageSources in a composite
  CompositeServiceMessageSource composite = new CompositeServiceMessageSource(
      Arrays.asList(EmptyServiceMessageSource.INSTANCE));
  List<ServiceMessageSource> all = I18nUtils.findAllServiceMessageSources(composite);

  I18nUtils.destroyServiceMessageSource();
```

### Method Examples

#### `serviceMessageSource`

```java
ServiceMessageSource source = I18nUtils.serviceMessageSource();
```

#### `setServiceMessageSource`

```java
I18nUtils.setServiceMessageSource(new DefaultServiceMessageSource("test"));
```

#### `destroyServiceMessageSource`

```java
I18nUtils.destroyServiceMessageSource();
```

#### `findAllServiceMessageSources`

```java
CompositeServiceMessageSource composite = new CompositeServiceMessageSource(
      Arrays.asList(EmptyServiceMessageSource.INSTANCE));
  List<ServiceMessageSource> all = I18nUtils.findAllServiceMessageSources(composite);
  // returns [EmptyServiceMessageSource.INSTANCE]
```

#### `findAllServiceMessageSources`

```java
List<EmptyServiceMessageSource> sources =
      I18nUtils.findAllServiceMessageSources(composite, EmptyServiceMessageSource.class);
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
import io.microsphere.i18n.util.I18nUtils;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `serviceMessageSource` | Returns the global `ServiceMessageSource`, or `EmptyServiceMessageSource#INSTANCE` |
| `setServiceMessageSource` | Sets the global `ServiceMessageSource`. |
| `destroyServiceMessageSource` | Destroys (nullifies) the global `ServiceMessageSource`. |
| `findAllServiceMessageSources` | Recursively finds all leaf `ServiceMessageSource` instances within a composite hierarchy. |
| `findAllServiceMessageSources` | Recursively finds all leaf `ServiceMessageSource` instances of a specific type. |

### Method Details

#### `serviceMessageSource`

```java
public static ServiceMessageSource serviceMessageSource()
```

Returns the global `ServiceMessageSource`, or `EmptyServiceMessageSource#INSTANCE`
if not initialized.

### Example Usage
<pre>`ServiceMessageSource source = I18nUtils.serviceMessageSource();
`</pre>

#### `setServiceMessageSource`

```java
public static void setServiceMessageSource(ServiceMessageSource serviceMessageSource)
```

Sets the global `ServiceMessageSource`.

### Example Usage
<pre>`I18nUtils.setServiceMessageSource(new DefaultServiceMessageSource("test"));
`</pre>

#### `destroyServiceMessageSource`

```java
public static void destroyServiceMessageSource()
```

Destroys (nullifies) the global `ServiceMessageSource`.

### Example Usage
<pre>`I18nUtils.destroyServiceMessageSource();
`</pre>

#### `findAllServiceMessageSources`

```java
public static List<ServiceMessageSource> findAllServiceMessageSources(ServiceMessageSource serviceMessageSource)
```

Recursively finds all leaf `ServiceMessageSource` instances within a composite hierarchy.

### Example Usage
<pre>`CompositeServiceMessageSource composite = new CompositeServiceMessageSource(
      Arrays.asList(EmptyServiceMessageSource.INSTANCE));
  List all = I18nUtils.findAllServiceMessageSources(composite);
  // returns [EmptyServiceMessageSource.INSTANCE]
`</pre>

#### `findAllServiceMessageSources`

```java
public static <S extends ServiceMessageSource> List<S> findAllServiceMessageSources(ServiceMessageSource serviceMessageSource, Class<S> serviceMessageSourceType)
```

Recursively finds all leaf `ServiceMessageSource` instances of a specific type.

### Example Usage
<pre>`List sources =
      I18nUtils.findAllServiceMessageSources(composite, EmptyServiceMessageSource.class);
`</pre>

---

*This documentation was auto-generated from the source code of [microsphere-i18n](https://github.com/microsphere-projects/microsphere-i18n).*
