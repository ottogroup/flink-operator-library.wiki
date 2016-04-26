# Description
As most operators deal with content inside JSON documents the library provides a unified way to describe references towards into these entities. The implementation is located inside  [JsonContentReference](https://github.com/ottogroup/flink-operator-library/blob/master/src/main/java/com/ottogroup/bi/streaming/operator/json/JsonContentReference.java) and is pretty forward to integrate.

# Attributes
The class provides four attributes to describe a content reference:

1. String[] path
2. JsonContentType contentType
3. String conversionPattern
4. boolean required

The first attribute holds the path which points towards the desired field inside a JSON document. It is provided as an array of strings where each element is a reference towards a JSON attribute. The attribute in turn may hold an atomic value or a sub-structure.

The second attribute defines the expected [content type](https://github.com/ottogroup/flink-operator-library/blob/master/src/main/java/com/ottogroup/bi/streaming/operator/json/JsonContentType.java). Supported types are

* STRING
* INTEGER
* DOUBLE
* TIMESTAMP 
* BOOLEAN 

The third attribute provides a conversion pattern which is applied to values after their extraction. This is currently used only in conjunction with content type _boolean_.

The last attribute determines if an element is expected to exist at the referenced location.

# Example

```java
new JSONContentReference(new String[]{"path","to","element"}, 
     JsonContentType.INTEGER, true);
```

```json
{
  "path": {
     "to": {
        "element": 123
     }
  }
}
```


	