tRip has an internal context which is used to provide data on managed classes. Every contextual data stored by tRip is stored inside the ```ServiceProvider``` instances. It will stores all Singleton and Stateless services for later usage.

Said that, take care to not have two or more ServiceProvider instances on your project. If you have two ( or more ) contexts running inside your JVM application, you could have more than one singleton instance of a Service. This could lead you to undesired side-effects.

## Basic Usage
**Retrieving a service instance ( of MyService class, for a matter of example ) from context**:
```java
ServiceProvider provider = new ServiceProvider();
MyService service = provider.load( MyService.class );
service.doSomething();
```

**Retrieving all service instances ( of MyService class, for a matter of example ) from context**:
```java
ServiceProvider provider = new ServiceProvider();
Iterable<MyService> services = provider.loadAll( MyService.class );
for ( MyService service : services )
    service.doSomething();
```

For further information on providing services please refer to [Provinding Services](https://github.com/Skullabs/tRip/wiki/Providing-Services) chapter.

## Detailed ServiceProvider API
``` Not documented yet ```
