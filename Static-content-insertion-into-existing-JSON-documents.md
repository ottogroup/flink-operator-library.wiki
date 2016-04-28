This operator inserts static values into existing JSON documents. Its behavior is configured during instantiation where it receives a list of key/value pairs holding paths along with values to insert at the referenced locations.

```java
  List<Pair<JsonContentReference, Serializable>> values = new ArrayList<>();
  values.add(new ImmutablePair<JsonContentReference, Serializable>(
       new JsonContentReference(
          new String[]{"valid"}, JsonContentType.STRING), "test"));		
  JsonStaticContentInsertion inserter = new JsonStaticContentInsertion(values);

  dataStream.map(inserter);
```