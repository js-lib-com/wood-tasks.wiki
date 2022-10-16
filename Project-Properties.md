Project properties is a Java properties file, mandatory for all WOOD projects that contains local development environment properties. Remember that Java properties API requires escaping for equal (=) and colon (:) characters. File is hidden and is not pushed on VCS. It is used by WOOD tools.

Project properties file name is _.wood.properties_. Trailing dot is mandatory; it is a mark that file is intended to be hidden. And here is a sample: 

- .wood.properties
```properties
runtime.home=D\:/runtime/
runtime.port=8080
runtime.name=tiny-store
```

Here is an excerpt of some common properties. A particular WOOD task may or may not need properties; see task manual for required properties description. 

| Property | Description |
|----------|-------------|
| dev.server | |
| imagick.convert.path | |
| repository.dir | |
| repository.url | |
| runtime.context | |
| runtime.home | Local runtime directory, e.g. Tomcat server base. |
| runtime.name | |
| runtime.port | Local runtime listening port. |