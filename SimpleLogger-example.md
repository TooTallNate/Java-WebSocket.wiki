# Example on how to use SLF4J with this project

## Documentation

Please take a look at the offical documentation of [SLF4J](https://www.slf4j.org/manual.html).

## Example

### Add the simple logger to your project

Maven:
```xml
<dependency>
  <groupId>org.slf4j</groupId>
  <artifactId>slf4j-simple</artifactId>
  <version>1.7.25</version>
</dependency>
```
Gradle:
```gradle
implementation group: 'org.slf4j', name: 'slf4j-simple', version: '1.7.25'
```

### Use the example configuration

You can find the example configuration [here](https://github.com/TooTallNate/Java-WebSocket/blob/master/src/main/example/simplelogger.properties).

To debug the network communication, you need to set the LogLevel to `TRACE`.

### Include the configuration file in your jar

### Done :)
