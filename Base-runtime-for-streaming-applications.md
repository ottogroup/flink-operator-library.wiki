The [StreamingAppRuntime](https://github.com/ottogroup/flink-operator-library/blob/master/src/main/java/com/ottogroup/bi/streaming/runtime/StreamingAppRuntime.java) class provides a base runtime to serve as foundation for [Apache Flink](https://flink.apache.org) based streaming applications. The intention is to speed up development of pipelines simply by providing implementations for features that are required but do not directly contribute to the event processing itself. To achieve this the class follows the approach of [dropwizard.io](http://dropwizard.io).

The runtime currently provides features for

* parsing the command-line input
* reading, parsing and validating configurations
* configuring an execution environment

To leverage the runtime foundation the custom class must extend [StreamingAppRuntime](https://github.com/ottogroup/flink-operator-library/blob/master/src/main/java/com/ottogroup/bi/streaming/runtime/StreamingAppRuntime.java) and provide a configuration which is based on [StreamingAppConfiguration](https://github.com/ottogroup/flink-operator-library/blob/master/src/main/java/com/ottogroup/bi/streaming/runtime/StreamingAppConfiguration.java).

