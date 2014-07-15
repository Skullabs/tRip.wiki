# Getting started
To explain how tRip works we will need a sample running it and take a step-by-step tour to understand its main features.

## The Calculation App ( CalcApp ) example
Imagine a cenario where you should calculate the month payment. Also considerate your should be tiny, once it will be at least one instance of this app for each customer you have on your company.

Our calculation app ( CalcApp ) basically should read data from a source of data, process the data and persisted on a storage. The problem that come to you during development phase was that customers doesn't have standardardized  way to retrieve or storage data, but you know that calculation is always the same, no matter the source or storate implementation you use.

## A proposed design to develop CalcApp
To achieve this goal, we've defined the ```Storage``` and the ```SourceOfData``` interfaces and we will expect that will be at least one implementation for both interfaces for each customer will run this app.

```java
public interface Storage {
	void store( Object data );
}

public interface SourceOfData {
	List<Object> retrieve( Map<String, Object> filter );
}

@Stateless
public class MonthPaymentCalculationJob implements Runnable {

	@Provided
	Storage storage;

	@Provided
	SourceOfData source;

	public void run() {
		Map<String, Object> filter = createFilter();
		List<Object> data = source.retrieve( filter );
		applyValidations( data );
		storage.store( data );
	}

	// another methods
}
```
You could note the ```MonthPaymentCalculationJob``` class implementation above that depends on ```Storage``` and ```SourceOfData``` interface implementations. We've annotated both fields with ```@Provided``` annotation. This allows _tRip Context_ to provide ( inject ) data into a managed class. 

Another important annotation included on this class was ```@Stateless```. It is responsible to inform _tRip Context_ to manage this class keeping no state for the next usage.

Bellow we provide a sample Storage implementation that stores data into a java.util.List object. We expects that will be only one instance of _this_ ```Storage``` implementation managed by the _tRip Context_. That is the reason we've annotated the ```ListStorage``` class with ```@Singleton``` annotation, that will notify tRip to keep a single instance of this implementation on its context.

Note that the same approach could be also applied to the SourceOfData interface, but was ommited to keep the sample simple.
```java
@Singleton
public class ListStorage implements Storage {

	final List<Object> storage = new ArrayList<Object>();

	public void store( Object data ) {
		storage.add( data );
	}
}
```
Let's see how we could make a totally decoupled calculation job.
```


public class Main {
	// main method
	public void main( String[] args ) {
		final ServiceProvider provider = new ServiceProvider();
		final Runnable job = provider.load( Runnable.class );
		new Thread( job ).start();
	}
}
```
That's it, the ServiceProvider is able to find the interface implementations and inject the needed data into your services.

## Configuring project for maven
Configuring a maven project is easy. Just include the following repository and dependency configuration on its respecitve places on your pom.xml.

```xml
...
	<repository>
		<id>skullabs-release-repository</id>
		<name>Texo Release Repository</name>
		<url>http://skullabs.io:8081/content/repositories/PublicRelease/</url>
	</repository>
...
	<dependency>
		<groupId>io.skullabs.trip</groupId>
		<version>1.0-SNAPSHOT</version>
		<artifactId>trip-core</artifactId>
	</dependency>
	<!-- Only needed in compilation time. It scans your
		classes for Singletons and Stateless services
		and store a META INF for further usage in runtime
		making your warm-up faster. -->
	<dependency>
		<groupId>io.skullabs.trip</groupId>
		<version>1.0-SNAPSHOT</version>
		<artifactId>trip-processor</artifactId>
		<scope>provided</scope>
	</dependency>
...
```

