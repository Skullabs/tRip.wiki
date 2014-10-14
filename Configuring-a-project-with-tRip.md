To run a project with trip we will need to include tRip jars on classpath.
- trip-core ( 27kb ): ( needed in runtime ) provide data for you as you need.
- trip-processor ( 20kb ): it creates pre-cached data to make "dependency injection" fast and modular. You should have this jar available only in compilation time.

**The easiest way to configure a tRip project is through maven.** Just include the following repository and dependency configuration on its respecitve places at your pom.xml.

```xml
...
	<repository>
		<id>skullabs-release-repository</id>
		<name>Texo Release Repository</name>
		<url>http://skullabs.io:8081/content/repositories/PublicRelease/</url>
		<releases><enabled>true</enabled></releases>
		<snapshots><enabled>false</enabled></snapshots>
	</repository>
...
	<properties>
		<version.trip>1.1.4</version.trip>
	</properties>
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