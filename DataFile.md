## DataFile class

### Starting with DataFile
```java
DataFile dataFile = new DataFile("some_data_file.json"); // Declares DataFile object
dataFile.reloadDataFile(); // Creates / loads json from specified file
```

### Saving DataFile
You can simply save DataFile via #saveDataFile() method
```java
dataFile.saveDataFile();
```

### #getOrNull() method
This method returns `JsonElement` if specified member exists, otherwise it returns null
```java
JsonElement element = dataFile.getOrNull("server_port");
```
You can then work with `JsonElement` object (ex. `#getAsInt()`, etc.)

### #getOrCreate() method
This method returns `JsonElement` if specified member exists, otherwise, it creates new member, with specified name and returns it's value (same as parameter)
```java
JsonElement element = dataFile.getOrCreate("server_port", new JsonPrimitive(8889));
```

### Real implementation
```java
DataFile configFile = new DataFile("data/config.json");
configFile.reloadDataFile();

String botToken = configFile.getOrNull("bot_token");
if (botToken == null) {
    throw new RuntimeException("Bot token is not declared in config file!");
}

int port = configFile.getOrCreate("server_port", new JsonPrimitive(8889));
```