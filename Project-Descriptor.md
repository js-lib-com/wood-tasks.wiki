Project descriptor is a XML file that contains global project properties similar in structure with [component descriptor](Component-Descriptor). In fact there may be properties present on both project and component descriptor, in which case component takes precedence.

Project descriptor file name is _project.xml_ and is located on project root.

```xml
<project>
	<name>tiny-strore</name>
	<operators>XMLNS</operators>

	<asset-dir>asset</asset-dir>
	<theme-dir>theme</theme-dir>
	<build-dir>target/site</build-dir>
	<exclude-dirs>target/</exclude-dirs>

	<locale>en-US</locale>
	...
	<media-queries>
		<media-query alias="portrait" expression="orientation: portrait" />
		...
	</media-queries>

	<head>
		<meta http-equiv="X-UA-Compatible" content="IE=9; IE=8; IE=7; IE=EDGE"></meta>
		<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0"></meta>
		...
	</head>
</project>
```
