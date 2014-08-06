This tutorial is a detailed guide to explain how tRip works. We will provide you a sample code and a step-by-step details to make easy to understand the main features of tRip.

## The Calculation App ( CalcApp ) example
Imagine a cenario where you should calculate the month payment. Also considerate your should be tiny, once it will be at least one instance of this app for each customer you have on your company.

Our calculation app ( CalcApp ) basically should read data from a source of data, process the data and persisted on a storage. The problem that come to you during development phase was that customers doesn't have standardardized  way to retrieve or storage data, but you know that calculation is always the same, no matter the source or storate implementation you use.

## A proposed design to develop CalcApp
To achieve this goal, we've defined the ```Storage``` and the ```SourceOfData``` interfaces and we will expect that will be at least one implementation for both interfaces for each customer will run this app. Also, we defined the ```MonthPaymentCalculationJob``` class that will be responsible for calculate the month payment after receive implementations of Storage and SourceOfData provided in runtime classpath. End the last, but not the least, we've created a class named Main that will run our application.

```java
// Storage.java
public interface Storage {
	void store( Object data );
}

// SourceOfData.java
public interface SourceOfData {
	List<Object> retrieve( Map<String, Object> filter );
}

// MonthPaymentCalculationJob.java
@Stateless
public class MonthPaymentCalculationJob {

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

// Main.java
public class Main {
	// main method
	public void main( String[] args ) {
		final ServiceProvider provider = new ServiceProvider();
		final MonthPaymentCalculationJob job = provider.load( MonthPaymentCalculationJob .class );
		job.run();
	}
}
```
Bellow we provide a sample Storage implementation that stores data into a java.util.List object. Note that the same approach could be also applied to the SourceOfData interface, but was ommited to keep the sample simple.
```java
@Singleton
public class ListStorage implements Storage {

	final List<Object> storage = new ArrayList<Object>();

	public void store( Object data ) {
		storage.add( data );
	}
}
```
It seems simple because it doesn't require you to manually provide who is implementing you interfaces. tRip has a **mechanism that analises your services implementations during compile time**, it makes your software warm-up fast, and requires no boilerplate lines of code to ensure your implementations will be injected ( a.k.a. provided ).

Note that, if you prefer, you are able to place the first above classes in a single jar and create an specific jar with your customers adapters for Storage and SourceOfData.
```console
$ java -cp calcapp.jar:adapter-customer-one.jar Main
```
### Configuring as maven project
Configuring a maven project is easy. Just include the following repository and dependency configuration on its respecitve places at your pom.xml.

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
		<version.trip>1.0.0</version.trip>
	</properties>
...
	<dependency>
		<groupId>io.skullabs.trip</groupId>
		<version>${version.trip}</version>
		<artifactId>trip-core</artifactId>
	</dependency>
	<!-- Only needed in compilation time. It scans your
		classes for Singletons and Stateless services
		and store a META INF for further usage in runtime
		making your warm-up faster. -->
	<dependency>
		<groupId>io.skullabs.trip</groupId>
		<version>${version.trip}</version>
		<artifactId>trip-processor</artifactId>
		<scope>provided</scope>
	</dependency>
...

```

## Provinding service classes
tRip has an internal context which is used to provide data on managed classes. Every contextual data stored by tRip is stored inside the ```ServiceProvider``` instances. There is two (simple) ways to provide tell _tRip Context_ that a class should be managed and provided by him:
- automatically, through ```@Singleton``` and ```@Stateless``` annotations
- or manually, through a programmatically API

Keep in mind that the intent of having services is to provide low coupling during the software developement. As we grow the usage of abstractions also grows the stability of code.

### Automatically providing service classes
The ```@Singleton``` annotation tells _tRip Context_ that the annotated class should have only one instance of it per context. If you store data at the class members it will be there the next time you ask for him to _tRip Context_. In other words, there will be only one instance of a Singleton managed class for a specific ```ServiceProvider``` instances.

The ```@Stateless``` annotation tells exactly opposed information to _tRip Context_: a fresh instance of this service class will be create the next time you ask for him.

In both mentioned annotation methods, tRip has a set of rules to identify which is the class ( or interface ) this service is providing, on the following order:

+ The class you defined as value for @Singleton or @Stateless annotation:
```java
@Singleton( Runnable.class )
public class MyJob implements Runnable {}

// sample usage:
ServiceProvider provider = new ServiceProvider()
Runnable job = provider.load( Runnable.class );
```
+ The interface you implements, if you have only one interface implementation on your class:
```java
@Singleton
public class MyJob implements Runnable {}

// sample usage:
ServiceProvider provider = new ServiceProvider()
Runnable job = provider.load( Runnable.class );
```
+ The class it self as a service:
```java
@Singleton
public class MyJob{}

// sample usage:
ServiceProvider provider = new ServiceProvider()
MyJob job = provider.load( MyJob.class );
```

While the third usage has less re-use, lowest abstraction and keep the coupling thight, it has the advantage to be a managed class, and will have all their provided fields filled with services. So, when adopting this approch, this third behavior will provide you less boilerplate codes, which is a nice benefit too.


### The Injection Process
Once a class is annotated with one of above described annotations, it is considered a **managed class** by _tRip Context_. While loading a managed class for a asked service implementation, _tRip Context_ searches for field annotated with ```@Provided``` and memorize it as **provided field**. For each provided field found, _tRip Context_ will look for another managed class ( provided service ) that match the field type.

This injection process is repeated recursively on every provided field it found on any managed class until no provided field is found or no managed class is available for a specific provided field.

### Loading provided services
Once you have provided a class as a service, you are able to ask ```ServiceProvider``` instances for a service. As you may have notice in the CalcApp, this was exactly what we did in our _Main_ class to load the calculation class as a service.
```java
	final ServiceProvider provider = new ServiceProvider();
	final Runnable job = provider.load( Runnable.class );
```

### Manually providing services classes
As mentioned before, is possible to provide data manually. The ```ServiceProvider``` class has helper methods that allows you to provide data or manage classes manually. Please consider the following sample classes.
```java
// Config.java
public class Config {
	final String host;
	final int port;

	public Config( String host, int port ) {
		this.host = host;
		this.port = port;
	}
}

// ConfigurationPrinter.java
public class ConfigurationPrinter {

	@Provided Config config;

	public void print(){
		System.out.println( config.host + ":" + config.port );
	}
}

// usage
final Config config = new Config( "localhost", 8080 );
final ServiceProvider provider = new ServiceProvider();
provider.providerFor( Config.class, config );
final ConfigurationPrinter printer = new ConfigurationPrinter();
provider.provideOn( printer );
printer.print();
```
The above example implementation show us two things:
- how is possible to provide data to a managed classes through ```ServiceProvider.providerFor``` method
- how is possible to manually manage an already created instance throught ```ServiceProvider.providerOn``` method.

Most of developers will prefer automatic injection over programmatically code the injection, but some library developers will see usefulness of these methods to automate some repetitive routines or create a lifecycle to a specific API.

### Measuring classes implementations
**_TODO_**

### Producing provided data
**_TODO_**
