[WOOD](https://github.com/js-lib-com/wood/wiki) tasks for [Do CLI](https://github.com/js-lib-com/do/wiki).

Command line build tool scans project components and create site into build directory. In order to be processed by build tool every WOOD project should have [.wood.properties](https://github.com/js-lib-com/wood/wiki/Project#project-properties) file. This file contains local properties for WOOD tools and is not saved on VCS.

## WOOD Properties
Project properties is a Java properties file, mandatory for all WOOD projects that contains local development environment properties. File is hidden and is not pushed on VCS. It is used by WOOD tools.

Project properties file name is _.wood.properties_. Trailing dot is mandatory; it is a mark that file is intended to be hidden. And here is a sample: 

- .project.properties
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
