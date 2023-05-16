## Overview

### What is Jolt?

Jolt is an open-source JSON-to-JSON transformation library written in Java. It provides a set of transformations to deal with the JSON-to-JSON conversion. Jolt transforms the structure of the JSON data, It uses a JSON file for transformation.

Jolt provides a way to define transformation specifications using JSON documents called "Jolt specifications." These specifications describe the desired structure of the output JSON and how to map and transform the input JSON data into that structure.

The transformations can include operations such as renaming fields, removing fields, modifying field values, nesting or unnesting fields, and more.


### Features of Jolt

* **JSON to JSON transformation**: Jolt is primarily used for transforming JSON data into a different JSON structure, allowing you to reshape and modify the data according to your requirements.

* **Declarative transformation specifications**: Jolt transformations are defined using JSON documents called Jolt specifications. These specifications describe the desired structure of the output JSON and the rules for transforming the input JSON.

* **Predefined operations**: Jolt provides a set of predefined transformation operations, known as Jolt transforms, that can be used to perform common data manipulations. These transforms include shifting fields, renaming fields, removing fields, sorting arrays, handling array cardinality, and more.

* **Flexible and composable transformations**: Jolt allows you to combine multiple transformations in a sequence to achieve complex transformations. 

* **JSON-compatible data types**: Jolt supports common JSON data types such as strings, numbers, booleans, arrays, and objects. It provides mechanisms to handle and transform these data types during the transformation process.

* **Integration with Java**: Jolt is a Java-based library, which means it can be easily integrated into Java applications. It provides Java APIs for loading and executing Jolt specifications, making it straightforward to incorporate Jolt transformations into your Java codebase.

* **Open-source and community-driven**: Jolt is an open-source library, and its development is driven by the community. This means that you can contribute to its development, report issues, and access community resources for support and guidance.


### Jolt alternatives 

There are several alternatives to Jolt for JSON transformation. Here are some popular ones:

**1. JSONata**: JSONata is a lightweight query and transformation language specifically designed for JSON data. It allows you to perform complex transformations, filtering, and extraction of data using a concise and expressive syntax.

**2. jq**:: jq is a command-line tool and programming language for JSON manipulation. It provides a range of operators and functions to filter, transform, and format JSON data. jq is widely used and known for its simplicity and power.

**3. JSONPath**: JSONPath is a query language for JSON, similar to XPath for XML. It allows you to navigate and extract data from JSON documents using a simple syntax. JSONPath can be used for basic transformation and data extraction tasks.

**4. Jackson**: Jackson is a popular Java library for JSON processing. While it primarily focuses on JSON serialization and deserialization, it also provides features for transforming JSON data using Java code. It offers a wide range of functionalities and flexibility for working with JSON in Java applications.

**5. Apache NiFi**: Apache NiFi is a data integration and processing framework that includes features for transforming and routing JSON data. It provides a visual interface for designing data flows and offers a wide range of processors for JSON manipulation, including transformation, enrichment, filtering, and routing.


## Operations 

JOLT contains the following types of operation:
* **shift**
* **default**
* **remove**
* **sort**
* **cardinality**
* **modify-default-beta**
* **modify-overwrite-beta**



