# What are `Components`?
`Components` are extensions for the `TeamFive-Base` that add new functions. Examples of this would be a `Component` that adds a MOTD or a tablist. These `Components` are separately packed `.jar` files that you put in the `components/` folder.

In this entry in the documentation you will learn how to create such `Components`. We also try to attach simple examples.

# develop a component
## Let's get started!

First you have to add the `TeamFive-Base` as a dependency. This is not yet available on Maven Central, but this will happen soon. It is important that you set the `scope` to `provided` in Maven and use `compileOnly` in Gradle so that the `TeamFive-Base` is not packed into the jar if you use shadowJar.

### Dependency Example

**Gradle**
```kotlin
dependencies {
    compileOnly("de.airblocks.teamfive", "base", teamFiveVersion")
}
```

**Maven**
```xml
<dependency>
    <groupId>de.airblocks.teamfive</groupId>
    <artifactId>base</artifactId>
    <version>$VERSION</version>
    <scope>provided</scope>
</dependency>
```

## Component Entrypoint
The next step is to create an `Entrypoint` for the component. To do this, you first need to create a Kotlin class that inherits from [`BaseComponent`](https://github.com/DinoMarlir/teamfive/blob/master/base/src/main/kotlin/de/airblocks/teamfive/base/component/BaseComponent.kt).

```kotlin
import de.airblocks.teamfive.base.component.BaseComponent

class ComponentEntrypoint: BaseComponent()
```

From this point you can implement two methods:

| Method  | Function                   |
| ------- | -------------------------- |
| enable  | calls when the base starts |
| disable | calls when the base stops  |

### Example Component
```kotlin
import de.airblocks.teamfive.base.component.BaseComponent

class ComponentEntrypoint: BaseComponent() {
    
    override fun enable() {
        println("Hello from my first component!")
    }
    
    override fun disable() {
        println("Goodbye from my first component!")
    }
}
```

### Entrypoint Manifest
So that the TeamFive Base knows where the Entrypoint class is located, you now have to create a manifest file. This is done by simply creating a `component.json` file in the `resources` folder. It should have the following content:

```json
{
  "name": "myfirstcomponent",
  "authors": [
    "Me"
  ],
  "version": "0.1",
  "mainClass": "de.airblocks.teamfive.myfirstcomponent.ComponentEntrypoint"
}

```
| Field       | Value                           |
|-------------|---------------------------------|
| name        | the name of the component       |
| authors     | the authors of the component    |
| version     | the version of the component    |
| mainClass   | the Entrypoint of the component |


## Dealing with dependencies
Currently, there is **no** dependency loader available for components. It's still
 work in progress, however, you can shade dependencies into your jar and relocate them.