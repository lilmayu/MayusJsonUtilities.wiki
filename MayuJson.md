## MayuJson class

### Realoding JSON
You can simply reload JSON from disk via #reloadJson() method
```java
mayuJson.reloadJson();
```

### Saving JSON
You can simply save JSON to disk via #saveJson() method
```java
mayuJson.saveJson();
```
You can also pass a boolean parameter, which specifies if JSON should be pretty-saved

### Setting JsonObject
You can also set current JsonObject via #setJsonObject() method
```java
mayuJson.setJsonObject(anotherJsonObject);
```
