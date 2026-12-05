# CsvUtils

`guru.nicks.commons.utils.text.CsvUtils` — module `commons-utils`.

Static utility that converts a CSV input stream into typed objects via Jackson's CSV data format. Reach for it when importing spreadsheets or CSV uploads (product lists, user rows, etc.) directly into Java beans or records — no manual splitting or type conversion needed.

## Overview

- `parseCsv(InputStream, Class<T>)` maps each CSV row to an instance of the given class; the first line must be a header.
- Header matching is case-insensitive (`URL` = `Url` = `url`) and column reordering is enabled, so header order may differ from field declaration order.
- Lenient parsing: leading/trailing spaces are trimmed, empty lines are skipped, and CSV columns unknown to the class are ignored.
- Java 8 date/time columns (`LocalDate`, `Instant`, ...) are supported out of the box (`JavaTimeModule` is registered).
- Header schemas are derived once per class and cached (Caffeine), so repeated parses of the same item class skip bean introspection.

## Quick Start

```java
import com.fasterxml.jackson.dataformat.csv.MappingIterator;
import guru.nicks.commons.utils.text.CsvUtils;

import java.io.ByteArrayInputStream;
import java.io.InputStream;
import java.nio.charset.StandardCharsets;
import java.util.List;

record Person(String firstName, String lastName, int age) {
}

String csv = """
        firstName,lastName,age
        Test1,Tester1,31
        Test2,Tester2,32
        """;

InputStream is = new ByteArrayInputStream(csv.getBytes(StandardCharsets.UTF_8));

try (MappingIterator<Person> iterator = CsvUtils.parseCsv(is, Person.class)) {
    List<Person> people = iterator.readAll();
    // -> [Person[firstName=Test1, lastName=Tester1, age=31],
    //     Person[firstName=Test2, lastName=Tester2, age=32]]
}
```

## Examples

### Basic parsing into a list

`readAll()` collects every row into a `List<T>`. Headers are matched against bean property names case-insensitively.

```java
import com.fasterxml.jackson.dataformat.csv.MappingIterator;
import guru.nicks.commons.utils.text.CsvUtils;

import java.io.InputStream;
import java.util.ArrayList;
import java.util.List;

try (MappingIterator<Person> iterator = CsvUtils.parseCsv(csvInputStream, Person.class)) {
    List<Person> people = iterator.readAll();
    people.forEach(System.out::println);
}
```

### Streaming rows one by one (large files)

For big uploads, iterate instead of materializing the whole list — rows are parsed lazily as the stream is consumed.

```java
import com.fasterxml.jackson.dataformat.csv.MappingIterator;
import guru.nicks.commons.utils.text.CsvUtils;

import java.io.InputStream;

try (MappingIterator<Person> iterator = CsvUtils.parseCsv(csvInputStream, Person.class)) {
    while (iterator.hasNext()) {
        Person person = iterator.next();
        process(person);
    }
}
```

### Column order, missing and extra columns

Column reordering is on: the header may list columns in any order. Empty cells map to `null` (for object properties), columns absent from the bean are ignored, and blank lines between rows are skipped.

```java
// header order differs from the record's component order - still parsed correctly
String csv = """
        age,lastName,firstName
        31,Tester1,Test1
        32,Tester2,Test2
        """;
// -> same Person values as the Quick Start example
```

### Date/time columns

`JavaTimeModule` is pre-registered, so ISO-8601 date/time columns map directly to `java.time` types.

```java
import com.fasterxml.jackson.dataformat.csv.MappingIterator;
import guru.nicks.commons.utils.text.CsvUtils;

import java.io.InputStream;
import java.time.LocalDate;
import java.util.List;

record Employee(String name, LocalDate hiredOn) {
}

// name,hiredOn
// Test1,2020-01-15
try (MappingIterator<Employee> iterator = CsvUtils.parseCsv(csvInputStream, Employee.class)) {
    List<Employee> employees = iterator.readAll();
}
```

## Notes

- **Header row required:** the first line must contain headers matching the class property names (case-insensitive); there is no "no-header" mode.
- **Error handling:** any `IOException` during parsing is rethrown as `IllegalArgumentException` (cause preserved).
- **Empty cells:** map to `null` for object properties; primitives get their default values.
- **Thread-safety:** static methods backed by an immutable `CsvMapper` and a per-class schema cache — safe for concurrent use.
- The internal schema cache is a Caffeine cache keyed by item class, so there is nothing to configure or clean up on the caller side.

## See Also

- [TextUtils](TextUtils.md) — generic text helpers
- [JsonUtils](../json/JsonUtils.md) — JSON counterpart built on the same Jackson family
- [Module README](../../../../../../README.md)
- Cucumber tests: [CsvUtils.feature](../../../../../../src/test/resources/cucumber/text/CsvUtils.feature)
