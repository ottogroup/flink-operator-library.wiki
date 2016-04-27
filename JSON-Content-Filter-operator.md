# Introduction
The [JSON content filter](https://github.com/ottogroup/flink-operator-library/blob/master/src/main/java/com/ottogroup/bi/streaming/operator/json/filter/JsonContentFilter.java) provides an operator to filter an incoming JSON object for specific content. All non-matching messages are rejected, all messages that evaluate to true are passed on to the next Function for further processing. 

Internally the filter is based on Hamcrest matchers http://hamcrest.org which allow to create pretty complex matcher hierarchies. The implementation tries to cover this complexity and provide features for creating filters like

* messages must match **AT LEAST** two conditions of (A, B, C, D)
* messages must match **AT MOST** two conditions of (A, B, C, D)
* messages must match **EXACTLY** two conditions of (A, B, C, D)
* messages must match **ALL** conditions of (A, B, C, D)
* messages must match **ANY** conditions of (A, B, C, D) (similar to must match at least one)
* any **AND** combined conditions of the examples shown above ((AT LEAST one of (A, B, C)) AND (AT MOST two of (C, D, E)))

Conditions are bound to selected fields referenced by a [Json Content Reference](https://github.com/ottogroup/flink-operator-library/blob/master/src/main/java/com/ottogroup/bi/streaming/operator/json/JsonContentReference.java) located inside the [FieldConditionConfiguration](https://github.com/ottogroup/flink-operator-library/blob/master/src/main/java/com/ottogroup/bi/streaming/operator/json/filter/cfg/FieldConditionConfiguration.java).

The filter configuration is split into two parts: field conditions and condition combiners. The first section lists conditions to be applied per field:
```json
 { 
   "fieldConditions" : {
    "f1" : {
      "contentRef" : {
        "path" : [ "path", "to", "element" ],
        "contentType" : "STRING",
        "conversionPattern" : null,
        "required" : true
      },
      "operator" : "IS",
      "value" : "test"
    }   
   }
 }
```

The example defines a condition to be applied on field path.to.element where it expects to find the value test. For example, the following JSON would evaluate to true
```json
 {
   "path": {
     "to": {
       "element": "test"
     }
   }
 }
```
 
If a simple list of field conditions is provided, the filter assumes that all of them must hold for an incoming message in order to return true. 

For further refinement the filter allows to combine a sub-set of conditions and assign specific requirements to that list, eg. all conditions must hold or at least three of them (see above for more examples). The following JSON shows an example configuration:
```json
 {
   "fieldConditions" : {
     "f1" : {
       "contentRef" : {
         "path" : [ "path", "to", "element" ],
         "contentType" : "STRING",
         "conversionPattern" : null,
         "required" : true
       },
       "operator" : "IS",
       "value" : "test"
     },
     "f2" : {
       "contentRef" : {
         "path" : [ "another", "path", "into", "structure" ],
         "contentType" : "INTEGER",
         "conversionPattern" : null,
         "required" : true
       },
       "operator" : "LESS_THAN",
       "value" : "10"
     }
   },
   "fieldConditionCombiners" : [ 
     {
       "fieldConditionRefs" : [ "f1", "f2" ],
       "combiner" : "AT_LEAST",
       "n" : 1
     }, {
       "fieldConditionRefs" : [ "f1" ],
       "combiner" : "ANY",
       "n" : 1
     } 
   ]
 }
```

If any field condition combiner is provided, the filter does not require all field conditions to hold for each message any more (see above). Instead some field conditions are combined (_fieldConditionRefs_) by referencing them inside a combiner element. For each combined set of conditions a type must be specified: **AT_LEAST**, **AT_MOST** or **ALL**. The type defines the circumstances under which the combined conditions return true for an incoming message. The _n_ parameter provides further information when selecting a combiner like **AT_LEAST** which requires the number of conditions that must hold at minimum. Supported types are:

Type|Definition
---|---
**ALL**|all conditions must hold in order to return true on an incoming message
**ANY**|any/at least one condition must hold in order to return true on an incoming message
**AT_LEAST**|at least n conditions must hold in order to return true on an incoming message
**AT_MOST**|at most n conditions must hold in order to return true on an incoming message
**EXACTLY**|exactly n conditions must hold in order to return true on an incoming message

Each incoming message is provided to all combined field conditions. The filter implementation requires all combined field conditions to hold in order to return true for a message:
```
(AT LEAST one of (A, B, C)) AND (AT MOST two of (C, D, E)) must hold
```
