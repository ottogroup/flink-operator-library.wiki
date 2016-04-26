# Description
The [JSON processing utilities](https://github.com/ottogroup/flink-operator-library/blob/master/src/main/java/com/ottogroup/bi/streaming/operator/json/JsonProcessingUtils.java) provide a set of features for interacting with JSON documents, eg. reading or modifying content.

The class is widely used throughout the operator library and uses the [Apache Sling](https://sling.apache.org/) project as well to represent JSON documents.

# Usage
To apply the utilities inside an implementation it is sufficient to create an instance and use it accordingly.
```java
JsonProcessingUtils utils = new JsonProcessingUtils();
utils.getTextFieldValue(jsonObject, new String[]{"path","to","content"});
```

# Methods

## getTextFieldValue
Extracts the value of a referenced field from a provided JSON object. The returned value is represented as string.

### in: JSONObject
The JSON object to read text content from

### in: String[]
The path pointing into the JSON object referencing the element to read the text content from

### out: String
The value found at the referenced location represented as string

### ex: JSONException
Thrown in case anything fails while accessing the JSON object

### ex: IllegalArgumentException
Thrown in case a required parameter value is missing

### ex: NoSuchElementException
Thrown in case the path does not point to an existing location
