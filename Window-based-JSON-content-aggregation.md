The JSON content aggregator operates on windowed data streams and aggregates values read from selected document paths. Which [aggregation methods](https://github.com/ottogroup/flink-operator-library/blob/master/src/main/java/com/ottogroup/bi/streaming/operator/json/aggregate/ContentAggregator.java) (min, max, avg, sum, count) may be applied depends on the expected [field type](https://github.com/ottogroup/flink-operator-library/blob/master/src/main/java/com/ottogroup/bi/streaming/operator/json/JsonContentType.java) (eg integer, double or string). 

Content Type|Aggregation Methods
---|---
[string](https://github.com/ottogroup/flink-operator-library/blob/master/src/main/java/com/ottogroup/bi/streaming/operator/json/aggregate/functions/StringContentAggregateFunction.java)|count
[boolean](https://github.com/ottogroup/flink-operator-library/blob/master/src/main/java/com/ottogroup/bi/streaming/operator/json/aggregate/functions/BooleanContentAggregateFunction.java)|count
[int](https://github.com/ottogroup/flink-operator-library/blob/master/src/main/java/com/ottogroup/bi/streaming/operator/json/aggregate/functions/IntegerContentAggregateFunction.java)|sum, min, max, average, count
[double](https://github.com/ottogroup/flink-operator-library/blob/master/src/main/java/com/ottogroup/bi/streaming/operator/json/aggregate/functions/DoubleContentAggregateFunction.java)|sum, min, max, average, count
[timestamp](https://github.com/ottogroup/flink-operator-library/blob/master/src/main/java/com/ottogroup/bi/streaming/operator/json/aggregate/functions/TimestampContentAggregateFunction.java)|min, max, count

To add further ordering the results may be grouped by values found inside the referenced document paths. If configured another sub-level is added to the output:

```json
{
   "aggregatedField": {
      "value-1": {
         "min": 10,
         "max": 20,
         "avg": 12,
         "sum": 55,
         "count": 5
      }
      "value-2": {
         
      }
   }
}
```

If no grouping is requested the output is formatted as follows:

```json
{
   "aggregatedField": {
      "min": 10,
      "max": 30,
      "avg": 23,
      "sum": 110,
      "count": 9
   }
}
```
Finally the operator supports adding static content on any path to its output. Except for two reserved values (_timestamp_ and _totalCount_) arbitrary content is allowed. The result may look as follows:

```json
{
   "aggregatedField": {
      "min": 10,
      "max": 30,
      "avg": 23,
      "sum": 110,
      "count": 9
   },
   "static": "configured const value"
}
```
A possible configuration for examples shown above may look like:
```json
{
  "outputElement" : "aggregatedField",
  "groupByFields" : [ {
    "path" : [ "path", "to", "field" ],
    "contentType" : "INTEGER",
    "conversionPattern" : null,
    "required" : false
  } ],
  "fieldAggregations" : [ {
    "outputElement" : "aggregatedField",
    "aggregateField" : {
      "path" : [ "path", "to", "field" ],
      "contentType" : "INTEGER",
      "conversionPattern" : null,
      "required" : false
    },
    "methods" : [ "MIN", "MAX", "SUM", "AVG", "COUNT" ]
  } ],
  "optionalFields" : {
    "staticContent" : "staticValue",
    "ts" : "timestamp",
    "count": "totalCount"
  },
  "raw" : true,
  "timestampPattern" : "yyyy-MM-dd"
}
```
