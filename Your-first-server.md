# getting started

## requirements
- A working `component` is required.
- A working `base` is required.

## creating a server
To create a `GameServer`, you first need to create a Kotlin class. To simplify the passing of the `id` and the `displayName` later, I recommend adding these parameters to the constructor of the class.

```kotlin
class MyFirstGameServer(
    id: String, 
    displayName: String
)
```

Now you need to inherit from the class `GameServer`. This requires an `id` and a `displayName`. These two requirements can be easily filled by using the parameters from the constructor of the class.

There are a few methods you have to implement:
| Function           | Description                                      | Parameters                                  |
| ------------------ | ------------------------------------------------ | ------------------------------------------- |
| enable             | Called when the server starts.                   | No parameters required.                     |
| disable            | Called when the server stops.                    | No parameters required.                     |
| initializePlayer   | Called when a player joins.                      | `GamePlayer`: The player attempting to connect to the server. |
| uninitializePlayer | Called when a player quits.                      | `GamePlayer`: The player leaving the server. |

### Example server
```kotlin
import de.airblocks.teamfive.base.player.GamePlayer
import de.airblocks.teamfive.base.server.GameServer

class MyFirstGameServer(
    id: String,
    displayName: String
): GameServer(id, displayName) {

    override fun enable() {
        TODO("Not yet implemented")
    }

    override fun disable() {
        TODO("Not yet implemented")
    }

    override fun initializePlayer(player: GamePlayer) {
        TODO("Not yet implemented")
    }

    override fun uninitializePlayer(player: GamePlayer) {
        TODO("Not yet implemented")
    }
}
```

### Fallback
By default, the server is set to NoFallback, which means that when a player joins or kicks from another server, he is **not** directed to this server. If this server is a lobby server, you must set the `FallbackStrategy` to `Fallback`.

```kotlin
override val fallbackStrategy = FallbackStrategy.Fallback { asyncPlayerConfigurationEvent ->
    // set asyncPlayerConfigurationEvent.spawningInstance here
}
```

### real working example
```kotlin
import de.airblocks.teamfive.base.player.GamePlayer
import de.airblocks.teamfive.base.server.GameServer
import net.minestom.server.MinecraftServer
import net.minestom.server.coordinate.Pos
import net.minestom.server.instance.block.Block
import net.minestom.server.instance.generator.GenerationUnit

class YourFirstServer(id: String, displayName: String): GameServer(id, displayName) {

    companion object {
        val INSTANCE = MinecraftServer.getInstanceManager().createInstanceContainer()
    }

    override fun enable() {
        INSTANCE.setGenerator { unit: GenerationUnit ->
            unit.modifier().fillHeight(0, 40, Block.STONE)
        }
    }

    override fun disable() {
    }

    override fun initializePlayer(player: GamePlayer) {
        player.instance = INSTANCE
        player.teleport(Pos(0.0, 42.0, 0.0))

        player.sendMessage("Welcome to the Dummy Game!")
    }

    override fun uninitializePlayer(player: GamePlayer) = Unit
}
```

# starting a server
To start a server, you must first register it in the [`GameServerFactory`](https://github.com/DinoMarlir/teamfive/blob/master/base/src/main/kotlin/de/airblocks/teamfive/base/server/GameServerFactory.kt). Then you can start it in the [`GameServerFactory`](https://github.com/DinoMarlir/teamfive/blob/master/base/src/main/kotlin/de/airblocks/teamfive/base/server/GameServerFactory.kt).

```kotlin
val exampleServer = ExampleServer(UUID.randomUUID().toString(), "Example")
GameServerFactory.registerServer(exampleServer)
GameServerFactory.startServer(exampleServer)
```