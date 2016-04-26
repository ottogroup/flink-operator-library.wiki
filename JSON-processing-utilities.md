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
