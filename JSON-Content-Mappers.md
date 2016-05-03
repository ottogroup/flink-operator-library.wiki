The library provides mappers to convert JSON documents from and to different formats. 

## String-To-Json
The [string-to-json mapper](https://github.com/ottogroup/flink-operator-library/blob/master/src/main/java/com/ottogroup/bi/streaming/operator/json/converter/StringToJsonObject.java) takes incoming strings which are assumed to hold a validly formatted JSON document and converts them into their [object representation](https://sling.apache.org/apidocs/sling5/org/apache/sling/commons/json/JSONObject.html). This mapper is typically used after reading content from a Kafka source and before applying any further processing.

## Json-To-String
The [json-to-string mapper](https://github.com/ottogroup/flink-operator-library/blob/master/src/main/java/com/ottogroup/bi/streaming/operator/json/converter/JsonObjectToString.java) takes incoming [JSON object](https://sling.apache.org/apidocs/sling5/org/apache/sling/commons/json/JSONObject.html) and converts them into their string representation. This mapper is typically used before sending data to a Kafka sink.

## Json-To-Byte-Array
The [json-to-byte-array mapper](https://github.com/ottogroup/flink-operator-library/blob/master/src/main/java/com/ottogroup/bi/streaming/operator/json/converter/JsonObjectToByteArray.java) takes incoming [JSON object](https://sling.apache.org/apidocs/sling5/org/apache/sling/commons/json/JSONObject.html) and converts them into their byte array representation. 