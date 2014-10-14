As mentioned before, is possible to provide data manually. The ```ServiceProvider``` class has helper methods that allows you to provide data or manage classes manually. Please consider the following sample classes for the bellow topics.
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
```
### Providing data _on_ non-managed classes
In many cases we have objects being constructed through factories, or we should handle objects created outside. The bellow example show us how we can inject ( provide ) data into a non-managed object.
```java
ServiceProvider provider = new ServiceProvider();
ConfigurationPrinter printer = new ConfigurationPrinter();
// here is the trick: all needed data will be provided thanks to provideOn method
provider.provideOn( printer );
printer.print();
```

### Providing data _for_ managed classes
If you took a deep look into the above example you noticed that ```ConfigurationPrinter``` will have no data injected into its ```config``` field once there is no service available for ```Config``` class. This, in fact, happens a lot when we are in a project that depends on third part libraries when we have no control over an object creation. The bellow example show us how we can inject ( provide ) data for a specific class and make it available in the _tRip Context_.
```java
ServiceProvider provider = new ServiceProvider();
ConfigurationPrinter printer = new ConfigurationPrinter();
// here is the trick: the provideFor method will made a new Config instance available in context
provider.provideFor( Config.class, new Config( "localhost", 8080 ) );
```

### Producing data orthogonally
As mentioned above, neither always we can handle a data creation or force a third-part class to use ```@Singleton``` annotation. As good as should look the above approach to provide dependencies on managed classes, it isn't the recommended way when you are looking for a modular approach to provide dependencies.

Consider the ```ConfigurationPrinter``` and ```Config``` is placed in a single jar called ```app-core.jar```. Also consider that your software configuration will be placed in a separated jar with customizations called ```app-extension.jar```. To ensure that the Config defined in app-extension.jar will work without change any line of code from the core implementation you could write a Manual Service Producer like done below.
```java
@Singleton
public class ConfigProducer {

    @Produce
    public Config produceConfig(){
        return new Config( "localhost", 8080 );
    }
}
```
In this example, every time ```ServiceProvider``` is requested to provide a ```Config``` it will call the ```ConfigProducer.produceConfig()```, making ```Config``` to act like an ```Stateless Service```. If you need that ```Config``` act like ```Singleton Services``` you could store an instance of it in an attribute inside ```ConfigProducer``` and return it every time ```ConfigProducer.produceConfig()``` is called.

You could also use this Manual Service Producer approach to override Stateless and Singleton services. Once Manual Service Producers have precedence over this kind of automatic defined services, you can create new behaviors for your existing Services on your customized module without change any line of code from your core implementation.