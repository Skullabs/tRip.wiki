tRip has an internal context which is used to provide data on managed classes. Every contextual data stored by tRip is stored inside the ```ServiceProvider``` instances. It will stores all Singleton and Stateless services for later usage.

Said that, take care to not have two or more ServiceProvider instances on your project. If you have two ( or more ) contexts running inside your JVM application, you could have more than one singleton instance of a Service. This could lead you to undesired side-effects.

## Basic Concepts defined by ServiceProvider
* **Service**: The service it self available as a service in context. It could have two life-cycles defined: Stateless and Singleton.
* **Service Producer**: A managed class responsible for programatically produce a instance of a Service.
* **Service Consumer**: A managed class that have a service injected/provided, or a class that have [manually loaded](https://github.com/Skullabs/tRip/wiki/Undertanding-ServiceProvider#basic-usage) a service.

### Stateless Services
It is a managed service that every consumer will receive the same different instances of this service, no matter how much times a service is requested to ServiceProvider. Its simplier to handle by developers, once it is thread-safe by default ( except if this service is manually shared between threads ).

### Singleton Services
It is a managed service that appears once in the context. Every consumer will receive the same instance of this service. Is assigned to the developer the responsibility to keep the service consistent and, if is the case, thread-safe.

## Understanding _Managed Services_ Concept
Once a class instance is available in the context, its instance is considered a **managed** by _tRip Context_. Once a class is _managed_, either its life-cycle and its fields are managed by _tRip Context_:
* A singleton service will have only one instance in this context
* A stateless service will have no state saved between different service consumers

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
