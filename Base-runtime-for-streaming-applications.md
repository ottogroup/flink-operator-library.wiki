The [StreamingAppRuntime](https://github.com/ottogroup/flink-operator-library/blob/master/src/main/java/com/ottogroup/bi/streaming/runtime/StreamingAppRuntime.java) class provides a base runtime to serve as foundation for [Apache Flink](https://flink.apache.org) based streaming applications. The intention is to speed up development of pipelines simply by providing implementations for features that are required but do not directly contribute to the event processing itself. To achieve this the class follows the approach of [dropwizard.io](http://dropwizard.io).

The runtime currently provides features for

* parsing the command-line input
* reading, parsing and validating configurations
* configuring an execution environment

To leverage the runtime foundation the custom class must extend [StreamingAppRuntime](https://github.com/ottogroup/flink-operator-library/blob/master/src/main/java/com/ottogroup/bi/streaming/runtime/StreamingAppRuntime.java) and provide a configuration which is based on [StreamingAppConfiguration](https://github.com/ottogroup/flink-operator-library/blob/master/src/main/java/com/ottogroup/bi/streaming/runtime/StreamingAppConfiguration.java).

The latter may be annotated with constraints that are defined inside _javax.validation.constraints_. These instructions are validated by the underlying [XML/JSON library](https://github.com/FasterXML/jackson) and may produce error messages accordingly.

The application itself is required to provide an implementation for

```java
protected abstract void run(final T configuration) throws Exception;
```

which sets up and executes the flink pipeline. 

To execute the application it is required to provide a JSON formatted configuration file which follows the structure as defined by the configuration class structure described above.

# Example
The following example shows how to implement a processing pipeline based on the runtime foundation

```java
public class LogProcessing extends StreamingAppRuntime<LogProcessingConfiguration> {

  protected void run(LogProcessingConfiguration cfg) throws Exception {
    StreamExecutionEnvironment env = getExecutionEnvironment();
    env.enableCheckpointing();
    DataStream<JSONObject> kafkaStream = env.addSource(kafkaSource);
    DataStream<JSONObject> eventStream = kafkaStream.filter(new JsonContentFilter(cfg.getContentFilters()));
    eventStream.addSink(elasticsearchSink);
    env.execute(cfg.getApplicationName());
  }

  public static void main(String[] args) throws Exception {
    new LogProcessing().run(args, System.out, LogProcessingConfiguration.class);
  }
```