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

**2. jq**: jq is a command-line tool and programming language for JSON manipulation. It provides a range of operators and functions to filter, transform, and format JSON data. jq is widely used and known for its simplicity and power.

**3. JSONPath**: JSONPath is a query language for JSON, similar to XPath for XML. It allows you to navigate and extract data from JSON documents using a simple syntax. JSONPath can be used for basic transformation and data extraction tasks.

**4. Jackson**: Jackson is a popular Java library for JSON processing. While it primarily focuses on JSON serialization and deserialization, it also provides features for transforming JSON data using Java code. It offers a wide range of functionalities and flexibility for working with JSON in Java applications.

**5. Apache NiFi**: Apache NiFi is a data integration and processing framework that includes features for transforming and routing JSON data. It provides a visual interface for designing data flows and offers a wide range of processors for JSON manipulation, including transformation, enrichment, filtering, and routing.


### Drawbacks of using Jolt

* Jolt is not "stream" based, so if you have a very large Json document to transform you need to have enough memory to hold it.
* The transform process will create and discard a lot of objects, so the garbage collector will have work to do.

## Operations 

JOLT contains the following types of operation:
* **shift**
* **default**
* **remove**
* **sort**
* **cardinality**
* **modify-default-beta**
* **modify-overwrite-beta**


### shift

In Jolt, the "shift" operation is used to map fields from the input JSON to different field names in the output JSON. It allows you to rename fields or change their nesting level within the transformed JSON structure. The "shift" operation is defined using a JSON object that specifies the mapping rules for the fields.

Here's an example to illustrate the usage of the "shift" operation:


**Input Json:**
```json

{
  "name": "John",
  "age": 25,
  "address": {
    "street": "123 Main St",
    "city": "New York"
  }
}
``` 


**Jolt Specification:** 

```json

[
  {
    "operation": "shift",
    "spec": {
      "name": "firstName",
      "age": "personAge",
      "address": {
        "street": "location.street",
        "city": "location.city"
      }
    }
  }
]
```

**Output:**

```json

{
  "firstName": "John",
  "personAge": 25,
  "location": {
    "street": "123 Main St",
    "city": "New York"
  }
}

```

### default


It is used to add new fields or objects in a JSON if they do not already exist, also default operation is used to set default values for fields that are missing in the input JSON. It allows you to specify default values that will be assigned to fields in the output JSON if they are not present in the input JSON.

**Input JSON:**

```json
{
  "name": "John",
  "age": 25
}
```

**Jolt Specification:**

```json
[
  {
    "operation": "default",
    "spec": {
      "name": "Unknown",
      "age": 0,
      "gender": "Male"
    }
  }
]
```

**Output JSON:**

```json
{
  "name": "John",
  "age": 25,
  "gender": "Male"
}
```


### remove

Used to remove fields or objects from a JSON.
Its use consists in navigating the input JSON structure to the desired level and informing the field to be removed.

**Input JSON:**

```json
{
  "name": "John",
  "age": 25,
  "address": {
    "street": "123 Main St",
    "city": "New York"
  }
} 
```

**Transformation:**
```json
[
  {
    "operation": "remove",
    "spec": {
      "age": "",
      "address": {
        "street": ""
      }
    }
  }
]
```

**Output JSON:**
```json
{
  "name" : "John",
  "address" : {
    "city" : "New York"
  }
} 
```

### sort

The sort operation in Jolt can be used to sort the fields and objects in a JSON in alphabetical order. The ordering of fields and objects cannot be configured, therefore all JSON will be affected. Only the fields and objects' names are ordered and not their values.

**Input JSON:**
```json
{
    "name": "John Doe",
    "age": 30,
    "address": "123 Main Street, Anytown, USA"
  }
```
**Transformation:**

```json
[{
  "operation": "sort"
}]


```

**Output:**

```json
{
  "address" : "123 Main Street, Anytown, USA",
  "age" : 30,
  "name" : "John Doe"
}
```


### Cardinality

The cardinality operation in Jolt can be used to change the cardinality of a JSON element. The cardinality of an element is the number of times it appears in the JSON. The cardinality operation can be used to change the cardinality of an element to a single value or to an array.

**Input:**

```json
{
  "products": {
    "name": "Product A",
    "id": "123-A",
    "value": 10
  }
}
```

**Transformation:**

```json
[
  {
    "operation": "cardinality",
    "spec": {
      "products": "MANY"
    }
  }
]
```


**Output:**

```json
{
  "products" : [ {
    "name": "Product A",
    "id": "123-A",
    "value": 10
  } ]
}
```

### Modify-default-beta
The "modify-default-beta" operation is used to modify existing fields in the output JSON or add new fields with default values if they don't exist.

**Example:**

**Input:**
```json
{
  "products": [
    {
      "name": "Product A",
      "price": 10
    },
    {
      "name": "Product B",
      "price": 20
    }
  ]
}
```

**Transformation:**

```json
[
  {
    "operation": "modify-default-beta",
    "spec": {
      "products": {
        "*": {
          "manufacturer": "Manufacturer default"
        }
      }
    }
  }
]
```

**Output:**

```json

{
  "products" : [ {
    "name" : "Produto A",
    "price" : 10,
    "manufacturer": "Manufacturer default"
  }, {
    "name" : "Produto B",
    "price" : 20,
    "manufacturer": "Manufacturer default"
  } ]
}
```

### Modify-overwrite-beta

The "modify-overwrite-beta" operation is used to modify existing fields in the output JSON or add new fields, overwriting any existing values. It allows you to update fields regardless of their current values. The operation is defined using a JSON object that specifies the fields to modify or add along with their new values.

**Example**

**Input:**

```json
{
  "data": {
    "firstName": "John",
    "lastName": "Smith"
  }
}
```

**Transformation:**
```json
[
  {
    "operation": "modify-overwrite-beta",
    "spec": {
      "data": {
        "fullName": "=concat(@(1,firstName),' ',@(1,lastName))"
      }
    }
  }
]
```

**Output:**
```json
{
  "data" : {
    "firstName" : "John",
    "lastName" : "Smith",
    "fullName" : "John Smith"
  }
}
```

## Wildcards

Following are the commonly used wildcards in Jolt

* Asterisk `*`
* Ampersand `&`
* At the `@`
* Hash `#`
* Pipe `|`
* Dollar `$`


### Asterisk `*` 

In Jolt, the * operator, also known as the "star" operator or the "wildcard" operator, is used to perform transformations on multiple fields or elements in a JSON structure. It allows you to apply a specific operation to all fields or elements that match a given pattern or criteria.

**Usage in** : **LHS**

Here's an example to illustrate the usage of the * operator in Jolt transformations:

**Input JSON:**
```json
{
  "person": {
    "firstName": "John",
    "lastName": "Doe",
    "age": 30
  },
  "address": {
    "street": "123 Main St",
    "city": "New York",
    "postalCode": "10001"
  }
}
```

**Transformation JSON:**
```json
[
  {
    "operation": "modify-overwrite-beta",
    "spec": {
      "person": {
        "*": "Unknown"
      },
      "address": {
        "*": "USA"
      }
    }
  }
]
```

**Output JSON:**
```json
{
  "person" : {
    "firstName" : "Unknown",
    "lastName" : "Unknown",
    "age" : "Unknown"
  },
  "address" : {
    "street" : "USA",
    "city" : "USA",
    "postalCode" : "USA"
  }
}
```


### Ampersand `&`

It uses the content of what is declared in the LHS to compose the structure of the output JSON, without the need to make this content explicit in the transformation. This wildcard is based on the navigation made during the transformation.

**Usage: RHS**

**Example**

**Input:**
```json
{
  "name": "Client Example",
  "email": "client-example@email.com"
}
```

**Transformation:**
```json
[
  {
    "operation": "shift",
    "spec": {
      "name": "client.&",
      "email": "client.&"
    }
  }
]
```

**Output:**
```json
{
  "client": {
    "name": "Client Example",
    "email": "client-example@email.com"
  }
}
```

###  `@`

References the value of a field or object contained in the input JSON, but has different effects depending on its usage.

**Usage: LHS & RHS**

**Example**


**Input:**
```json

{  
    "key": "code",  
    "value": "123-ABC"
}
```


** Transformation:**
```json
{  
    "key": "code",  
    "value": "123-ABC"
}
```

**Output**
```json
{  
    "product": {    
        "code": "123-ABC"  
    }
}
````


**LHS Example:**

**Input:**
```json

{
  "products": [
    {
      "key": "code",
      "value": "123-ABC"
    },
    {
      "key2": "code",
      "value2": "123-ABC"
    }
  ]
}
```

**Transformation:**

```json
[
  {
    "operation": "shift",
    "spec": {
      "products": {
        "value": "product.@(1,key)",
        "@(2,products)": "newproducts"
      }
    }
  }
]
```
**Output:**
```json
{
  "newproducts" : [ {
    "key" : "code",
    "value" : "123-ABC"
  }, {
    "key2" : "code",
    "value2" : "123-ABC"
  } ]
}
```



### $

References the name of a field or object contained in the input JSON to be used as the value of a field or object in the output JSON.
**Usage: LHS**

**Input:**

```json

{
  "product": {
    "name": "Product Example",
    "value": 10,
    "category": "CATEG-1",
    "weight": 25
  }
}
```

**Output:**

```json

{
  "product": [
    "name",
    "value",
    "category",
    "weight"
  ]
}
```

**Transformation:**

```json
[
  {
    "operation": "shift",
    "spec": {
      "product": {
        "*": {
          "$": "product[]"
        }
      }
    }
  }
]
```

### `#`

If used in LHS, it has the function of entering values ​​manually in the output JSON.

In RHS, on the other hand, it is applicable only to create lists and has the function of grouping certain content of the input JSON within the list to be created.

**Usage: LHS & RHS**

**Input:**

```json
{ 
  "product": { 
    "name": "Product Example", 
    "value": 10, 
    "weight": 25 
  } 
}
```

**Transformation:**
```
[
  {
    "operation": "shift",
    "spec": {
      "product": {
        "*": "product.&",
        "#DEFAULT-CATEGORY": "product.category"
      }
    }
  }
]
```

**Output:**
```json
{
  "product" : {
    "category" : "DEFAULT-CATEGORY",
    "name" : "Product Example",
    "value" : 10,
    "weight" : 25
  }
}
```

### pipe `|`
It allows referencing multiple fields or objects of an input JSON so that, regardless of the name of the field or object, its value is allocated to the same destination in the output JSON.

**Usage: LHS**

**Input:**

```json
{
  "customer": {
    "fullName": "Customer Example",
    "email": "customer-example@email.com"
  }
}
```

**Output:**
```json
{
  "customer": {
    "name": "Customer Example",
    "email": "customer-example@email.com"
  }
}
```

**Transformation**
```json
[
  {
    "operation": "shift",
    "spec": {
      "customer": {
        "fullName|customerName": "customer.nome",
        "email": "customer.&"
      }
    }
  }
]
```















