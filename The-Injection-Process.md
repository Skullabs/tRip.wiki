Once you have a **managed class** by _tRip Context_, it is possible to inject another data ( services ) into its fields.

### Providable Fields
Are threated as providable fields by _tRip Context_ any field present in a managed service class annotated with ```@trip.spi.Provided``` or ```@trip.spi.ProvidedServices```.

### Single Element Providable Field
Are fields which is annotated with ```@trip.spi.Provided```. Usually used to receive a reference of a service managed by _tRip Context_. The _tRip Context_ uses the field type to determine which service it should retrieve. If there is more than one service for a given field type, it will return the first service available in the context. See an example:
```java
@Singleton
class MyService {

    @Provided DatabaseService dbService;
}
```

It is possible to use a name to avoid ambiguations. In the bellow exemple it will inject only the first ```DatabaseService``` available in classpath which name is set to "mysql".
```java
@Singleton
class MyService {

    @Provided( name="mysql" )
    DatabaseService dbService;
}
```
It is also possible to inject a specific service exposed as a given type..
```java
@Singleton
class MyService {

    @Provided( exposedAs=DatabaseService.class )
    MySQLDatabaseService dbService;
}
```

### All Element Providable Field
Are fields which is annotated with ```@trip.spi.ProvidedService```. It is used to receive all services present in _tRip Context_ for a given type. Unlike to above described behavior, this one should inform which type _tRip Context_ should retrieve all instances.
```java
@Singleton
class MyService {

    @ProvidedServices( exposedAs=DatabaseService.class )
    Iterable<DatabaseService> dbServices;
}
```
You could always define a name to one or many services and retrieve them all the same way above mentioned.
```java
@Singleton
class MyService {

    // will retrieve all services exposed as DatabaseService which name is "out-of-box-service"
    @ProvidedServices( name="out-of-box-service", exposedAs=DatabaseService.class )
    Iterable<DatabaseService> dbServices;
}
```