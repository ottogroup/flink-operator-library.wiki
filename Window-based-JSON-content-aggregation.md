The JSON content aggregator operates on windowed data streams and aggregates values read from selected document paths. Which [aggregation methods](https://github.com/ottogroup/flink-operator-library/blob/master/src/main/java/com/ottogroup/bi/streaming/operator/json/aggregate/ContentAggregator.java) (min, max, avg, sum, count) are applied depends on the expected [field type](https://github.com/ottogroup/flink-operator-library/blob/master/src/main/java/com/ottogroup/bi/streaming/operator/json/JsonContentType.java) (eg INTEGER, DOUBLE or STRING):

Content Type|Aggregation Methods
---|---
[string](https://github.com/ottogroup/flink-operator-library/blob/master/src/main/java/com/ottogroup/bi/streaming/operator/json/aggregate/functions/StringContentAggregateFunction.java)|count
[boolean](https://github.com/ottogroup/flink-operator-library/blob/master/src/main/java/com/ottogroup/bi/streaming/operator/json/aggregate/functions/BooleanContentAggregateFunction.java)|count
[int](https://github.com/ottogroup/flink-operator-library/blob/master/src/main/java/com/ottogroup/bi/streaming/operator/json/aggregate/functions/IntegerContentAggregateFunction.java)|sum, min, max, average, count
[double](https://github.com/ottogroup/flink-operator-library/blob/master/src/main/java/com/ottogroup/bi/streaming/operator/json/aggregate/functions/DoubleContentAggregateFunction.java)|sum, min, max, average, count
[timestamp](https://github.com/ottogroup/flink-operator-library/blob/master/src/main/java/com/ottogroup/bi/streaming/operator/json/aggregate/functions/TimestampContentAggregateFunction.java)|min, max, count


