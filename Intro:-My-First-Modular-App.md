This tutorial is a detailed guide to explain how tRip works. We will provide you a sample code and a step-by-step details to make easy to understand the main features of tRip.

## The One Screen Game App ( Game ) example
Imagine a cenario where we should implement a game window where the user could choose a player to play a game. Also considerate your should be tiny, and lets asssume you want write the game applying the best practices while develop your game because you want to provide some ( payed ) "expansion pack" to your customers. **Basically, it should be modular, easy to maintain and easy to fix ( when find a bug ).**

### So, what should you expect from modulariy?
We expects to customize our software without change any line of code from our core implementation.

### Initial version
So, consider the following initial implementation of our game.

```java
// Core players available on your core jar.
public interface AvailablePlayer {}
public class Robot implements AvailablePlayer { ... }
public class DunutsHunter implements AvailablePlayer { ... }
public class Alien implements AvailablePlayer { ... }
public class Predator implements AvailablePlayer { ... }

// A class responsible to write the players on your screen
public class PlayerChooserWriter {
    final List<AvailablePlayer> availablePlayers;

    public PlayerChooserWriter ( List<AvailablePlayer> availablePlayers ) {
        this.availablePlayers = availablePlayers;
    }

    public void writeOnUserScreen( CurrentScreen currentScreen ) {
        // please unconsider ciclic class dependency for now
        for ( AvailablePlayer player : availablePlayers )
            currentScreen.write( player );
    }
    // other methods here...
}

// The game implementation.
public class Game {
    public static void main( String[] args ) {
        // create the game screen
        final CurrentScreen screen = newGameScreen();
        // instantiate all players you want manually
        final List<AvailablePlayer> availablePlayers = instantiateGamePlayers();
        // once you have instantiated all players available on your game
        // you could write player characters at screen 
        final PlayerChooserWriter writer = new PlayerChooserWriter( availablePlayers );
        writer.writeOnUserScreen( screen );
        // wait user to choose a player
        waitUserToChooseAPlayer();
        // shutdown the game
        screen.close();
    }
    // the needed methods will be here
}
```
If you take a look at Game class, you will identify some manual work on instantiating all available players on the class path. If you want modularity, you can't manually instantiate your interface implementations. Once you don't know which is the implementations outside your core Jar, you can't instantiate those classes. 

### Improved version of our game
Here, tRip becomes your best friend. Let's see how could tRip provide an easy to understand API to provide implementations to your game.

```java
// Core players available on your core jar.
public interface AvailablePlayer {}

// players exposed as AvailablePlayer class as stateless services.
@Stateless( exposedAs=AvailablePlayer.class )
public class Robot implements AvailablePlayer { ... }

@Stateless( exposedAs=AvailablePlayer.class )
public class DunutsHunter implements AvailablePlayer { ... }

@Stateless( exposedAs=AvailablePlayer.class )
public class Alien implements AvailablePlayer { ... }

@Stateless( exposedAs=AvailablePlayer.class )
public class Predator implements AvailablePlayer { ... }

// A class responsible to write the players on your screen
public class PlayerChooserWriter {
    final Iterable<AvailablePlayer> availablePlayers;
    public PlayerChooserWriter ( Iterable<AvailablePlayer> availablePlayers ) {
        this.availablePlayers = availablePlayers;
    }

    public void writeOnUserScreen( CurrentScreen currentScreen ) {
        for ( AvailablePlayer player : availablePlayers )
            currentScreen.write( player );
    }
    // other methods here...
}

// The game implementation.
public class Game {
    final ServiceProvider provider = new ServiceProvider();

    public static void main( String[] args ) {
        final CurrentScreen screen = newGameScreen();
        // Here's the catch!!! It will retrieve all exposed players from your classpath
        final Iterable<AvailablePlayer> availablePlayers = provider.loadAll( AvailablePlayer.class );
        final PlayerChooserWriter writer = new PlayerChooserWriter( availablePlayers );
        writer.writeOnUserScreen( screen );
        waitUserToChooseAPlayer();
        screen.close();
    }
    // the needed methods will be here
}
```
As you can see, no configuration was needed to expose your players and have them available to your game. tRip annotation Stateless have exposed your players as AvailablePlayers. Once you call ```ServiceProvider.loadAll``` it returns all services implementating the class you passed as argument.

### Configuring a project with tRip
To run our game, we will need to include tRip jars on classpath.
- trip-core ( 27kb ): ( needed in runtime ) provide data for you as you need.
- trip-processor ( 20kb ): it creates pre-cached data to make "dependency injection" fast and modular. You should have this jar available only in compilation time.

**The easiest way to configure a tRip project is through maven.*** Just include the following repository and dependency configuration on its respecitve places at your pom.xml.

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
		<version.trip>1.0.1</version.trip>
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
### Exporting and Running our Game
Once we've finished our game its time to run and see it in action. The following command line show us how what is needed to run our game:

```console
$ java -cp game.jar:trip-core-1.0.1.jar Game
```

When you have your first expansion pack, you could run your app like bellow, no single line of code should be changed to accomplish this.
```console
$ java -cp game.jar:game-expansion-pack-1.jar:trip-core-1.0.1.jar Main
```
