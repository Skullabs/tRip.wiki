To run a project with trip we will need to include tRip jars on classpath.
- trip-core: ( needed in runtime ) provide data for you as you need.
- trip-processor: it creates pre-cached data to make "dependency injection" fast and modular. You should have this jar available only in compilation time.

**The easiest way to configure a tRip project is through maven.** _tRip_ is already on maven central and you can just start a new project downloading this [boilerplate](https://github.com/Skullabs/tRip/archive/1.2.2-Boilerplate.zip). This project contains a simple pom file ( about 8 lines ), but it just provide you:
- JUnit and Mockito pre-configured
- Pre-defined life cycle for unit testing and integration test
- tRip dependencies setup
- Lombok as suggested (compile time only) dependency to improve your development productivity

More information in README file that goes along with your just downloaded boilerplate project.

But, if you prefer a manual maven configuration, just include the following repository and dependency configuration on its respecitve places at your pom.xml.

```xml
...
	<dependency>
		<groupId>io.skullabs.trip</groupId>
		<version>${version.trip}</version>
		<artifactId>trip-core</artifactId>
	</dependency>
	<!-- As explained before, only needed in compilation time. -->
	<dependency>
		<groupId>io.skullabs.trip</groupId>
		<version>${version.trip}</version>
		<artifactId>trip-processor</artifactId>
		<scope>provided</scope>
	</dependency>
...
```