# Introduction
The [flink-spector project](https://github.com/ottogroup/flink-spector) provides a library to ease testing of [Apache Flink](https://flink.apache.org) based operators and even complete processing pipelines. Next to straight forward message orders it offers support for out-of-order flows.

As flink-spector tries to stay as close to the framework as possible it actually supports atomic types as well as tuples defined by flink itself. To integrate the operator library with flink-spector an extension was required to support the widely used JSON objects. 

# Example
A complete example is included in [MatchJSONContentFlinkSpectorTest](https://github.com/ottogroup/flink-operator-library/blob/master/src/test/java/com/ottogroup/bi/streaming/testing/MatchJSONContentFlinkSpectorTest.java) and an excerpt is shown below

```java

 DataStream<JSONObject> jsonStream = 
  createTestStreamWith(new JSONObject("{\"key1\":123}"))
   .emit(new JSONObject("{\"key2\":\"test\"}"))
   .emit(new JSONObject("{\"key3\":{\"key4\":0.122}}"))
   .close();
		
 OutputMatcher<JSONObject> matcher = 
  new MatchJSONContent()
   .assertInteger("key1", Matchers.is(123))
   .assertString("key2", Matchers.isIn(new String[]{"test","test1"}))
   .assertDouble("key3.key4", Matchers.greaterThan(0.12))
   .atLeastNOfThem(1)
   .onAnyRecord();
		
 assertStream(jsonStream, matcher);
```

The test inserts three JSON objects into a stream and applies a set of matchers to ensure that the input is contained as defined. It defines three matchers (see down below for a complete list of all implemented matchers):

* assertInteger
* assertString
* assertDouble

whereas at least one of them is expected to evaluate to true for each message. The matchers are applied to all messages inside the stream. 

To learn more on how to use flink-spector see the [project wiki](https://github.com/ottogroup/flink-spector/wiki) which provides in-depth documentation and tutorials.

# Matchers

## assertString
Applies a string assertion on a referenced content field 

in/out/ex|Type|Description
---|---|---
in|String|Path to element whose content must be validated
in|Matcher|Validation description
out|MatchJSONContent|Reference to the current matcher instance
ex|IllegalArgumentException|Thrown in case required input is missing

## assertInteger
Applies an integer assertion on a referenced content field 

in/out/ex|Type|Description
---|---|---
in|String|Path to element whose content must be validated
in|Matcher|Validation description
out|MatchJSONContent|Reference to the current matcher instance
ex|IllegalArgumentException|Thrown in case required input is missing

## assertBoolean
Applies a boolean assertion on a referenced content field 

in/out/ex|Type|Description
---|---|---
in|String|Path to element whose content must be validated
in|Matcher|Validation description
out|MatchJSONContent|Reference to the current matcher instance
ex|IllegalArgumentException|Thrown in case required input is missing

## assertDouble
Applies a double assertion on a referenced content field 

in/out/ex|Type|Description
---|---|---
in|String|Path to element whose content must be validated
in|Matcher|Validation description
out|MatchJSONContent|Reference to the current matcher instance
ex|IllegalArgumentException|Thrown in case required input is missing

## assertTimestamp
Applies a timestamp/[date](https://docs.oracle.com/javase/8/docs/api/java/util/Date.html) assertion on a referenced content field 

in/out/ex|Type|Description
---|---|---
in|String|Path to element whose content must be validated
in|Matcher|Validation description
out|MatchJSONContent|Reference to the current matcher instance
ex|IllegalArgumentException|Thrown in case required input is missing
