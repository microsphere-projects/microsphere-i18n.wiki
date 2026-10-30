# CompositeServiceMessageSource

**Type:** `Class` | **Module:** `microsphere-i18n-core` | **Package:** `io.microsphere.i18n` | **Since:** `1.0.0`

> **Source:** [`microsphere-i18n-core/src/main/java/io/microsphere/i18n/CompositeServiceMessageSource.java`](https://github.com/microsphere-projects/microsphere-i18n/blob/main/microsphere-i18n-core/src/main/java/io/microsphere/i18n/CompositeServiceMessageSource.java)

## Overview

The Composite `ServiceMessageSource` class, No thread safe.
Delegates to a list of child `ServiceMessageSource` instances.

### Example Usage
<pre>`DefaultServiceMessageSource source = new DefaultServiceMessageSource("test");
  CompositeServiceMessageSource composite = new CompositeServiceMessageSource(
      Arrays.asList(EmptyServiceMessageSource.INSTANCE, source));
  composite.init();
  String msg = composite.getMessage("a"); // "测试-a" (from the DefaultServiceMessageSource)
  composite.destroy();
`</pre>

### Declaration

```java
public class CompositeServiceMessageSource implements ReloadableResourceServiceMessageSource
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
DefaultServiceMessageSource source = new DefaultServiceMessageSource("test");
  CompositeServiceMessageSource composite = new CompositeServiceMessageSource(
      Arrays.asList(EmptyServiceMessageSource.INSTANCE, source));
  composite.init();
  String msg = composite.getMessage("a"); // "测试-a" (from the DefaultServiceMessageSource)
  composite.destroy();
```

### Method Examples

#### `getDefaultSupportedLocales`

```java
CompositeServiceMessageSource composite = new CompositeServiceMessageSource();
```

```java
CompositeServiceMessageSource composite = new CompositeServiceMessageSource(
      Arrays.asList(EmptyServiceMessageSource.INSTANCE, new DefaultServiceMessageSource("test")));
```

```java
CompositeServiceMessageSource composite = new CompositeServiceMessageSource();
  Set<Locale> locales = composite.getDefaultSupportedLocales();
  // returns [Simplified Chinese, English] by default
```

#### `setServiceMessageSources`

```java
composite.setServiceMessageSources(Arrays.asList(source1, source2));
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
import io.microsphere.i18n.CompositeServiceMessageSource;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `getDefaultSupportedLocales` | Constructs an empty `CompositeServiceMessageSource`. |
| `getSource` | Gets the source identifier of this composite message source. |
| `setServiceMessageSources` | Sets and sorts the list of composited `ServiceMessageSource` instances. |
| `reload` |  |
| `reload` |  |
| `canReload` |  |
| `canReload` |  |
| `initializeResource` |  |
| `initializeResources` |  |
| `getInitializedResources` |  |
| `getEncoding` |  |
| `getServiceMessageSources` | Get the read-only list of the composited `ServiceMessageSource` |
| `destroy` |  |

### Method Details

#### `getDefaultSupportedLocales`

```java
public Set<Locale> getDefaultSupportedLocales()
```

Constructs an empty `CompositeServiceMessageSource`.

### Example Usage
<pre>`CompositeServiceMessageSource composite = new CompositeServiceMessageSource();
`</pre>
/
public CompositeServiceMessageSource() {
this.serviceMessageSources = emptyList();
}

/**
Constructs a `CompositeServiceMessageSource` with the given list of message sources.

### Example Usage
<pre>`CompositeServiceMessageSource composite = new CompositeServiceMessageSource(
      Arrays.asList(EmptyServiceMessageSource.INSTANCE, new DefaultServiceMessageSource("test")));
`</pre>

#### `getSource`

```java
public String getSource()
```

Gets the source identifier of this composite message source.

#### `setServiceMessageSources`

```java
public void setServiceMessageSources(List<? extends ServiceMessageSource> serviceMessageSources)
```

Sets and sorts the list of composited `ServiceMessageSource` instances.

### Example Usage
<pre>`composite.setServiceMessageSources(Arrays.asList(source1, source2));
`</pre>

#### `getServiceMessageSources`

```java
public List<ServiceMessageSource> getServiceMessageSources()
```

Get the read-only list of the composited `ServiceMessageSource`

## See Also

- `AbstractServiceMessageSource`
- `ServiceMessageSource`
- `ResourceServiceMessageSource`
- `ReloadableResourceServiceMessageSource`

---

*This documentation was auto-generated from the source code of [microsphere-i18n](https://github.com/microsphere-projects/microsphere-i18n).*
