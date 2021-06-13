## JsonUtil class
- Everything returns [MayuJson](https://github.com/lilmayu/MayusJsonUtilities/wiki/Basic-Usage:-MayuJson) if nothing is thrown.
### Creating JSON files
You can create JSON file using #createOrLoadJsonFromFile() method. 
```java
JsonUtil.createOrLoadJsonFromFile("foo.json");
```
As a parameter, you can specify the name of file, folders, use Path or File object
```java
JsonUtil.createOrLoadJsonFromFile("baz/folder/foo.json"); // Automatically creates all missing folders
JsonUtil.createOrLoadJsonFromFile(Paths.get("../nonExistingFolder/baz.json")); // With path
JsonUtil.createOrLoadJsonFromFile(new File("./data.json")); // With file
```
This method can throw IOException if something bad occurred.

### Loading JSON files
You can load JSON file using #loadJson()
```java
JsonUtil.loadJson("foo.json");
```
As a parameter, you can also use the name of file, folders, Path or File object

### Saving JSON file
If you have already JsonObject, you can quickly save it with #saveJson()
```java
JsonUtil.saveJson(jsonObject, "foo.json", true)
```
This method can also throw IOException. As a parameter, it takes the JsonObject object, file path and boolean. Boolean specify if it should pretty-save JSON nad it is not required.