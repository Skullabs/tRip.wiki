The ```@Singleton``` annotation tells _tRip Context_ that the annotated class should have only one instance of it per context. If you store data at the class members it will be there the next time you ask for him to _tRip Context_. In other words, there will be only one instance of a Singleton managed class for a specific ```ServiceProvider``` instances.

The ```@Stateless``` annotation tells exactly opposed information to _tRip Context_: a fresh instance of this service class will be create the next time you ask for him.

For example, you could expose a Runnable ```Singleton Service``` as done next:
```java
@Singleton( exposedAs=Runnable.class )
public class MyJob implements Runnable {}
```

You also could expose it as a Runnable ```Stateless Service``` as done next:
```java
@Stateless( exposedAs=Runnable.class )
public class MyJob implements Runnable {}
```

In both cases, you could use the same implementation to consume those services:
```java
// sample usage:
ServiceProvider provider = new ServiceProvider()
Runnable job = provider.load( Runnable.class );
job.run();
```

You also could the class it self as a Singleton ( or Stateless ) Service:
```java
@Singleton
public class MyJob{}

// sample usage:
ServiceProvider provider = new ServiceProvider()
MyJob job = provider.load( MyJob.class );
```