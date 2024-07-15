# What are `Components`?
`Components` are extensions for the `TeamFive-Base` that add new functions. Examples of this would be a `Component` that adds a MOTD or a tablist. These `Components` are separately packed `.jar` files that you put in the `components/` folder.

In this entry in the documentation you will learn how to create such `Components`. We also try to attach simple examples.

# develop a component
## Let's get started!

First you have to add the `TeamFive-Base` as a dependency. This is not yet available on Maven Central, but this will happen soon. It is important that you set the `scope` to `provided` in Maven and use `compileOnly` in Gradle so that the `TeamFive-Base` is not packed into the jar if you use shadowJar.

### Example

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