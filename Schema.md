I need to start from afar to describe the schema concept. Let's start with an example of methods. Look at this string:

```java
"Lnet/minecraft/world/entity/player/Player;crit(Lnet/minecraft/world/entity/Entity;)V"
```

This is a long, magical string that's required for the Mixin but completely unreadable and would be an anti-pattern in modern Kotlin development. My goal was to come up with some kind of entity that would contain information from which this string could be deduced during compilation, but at the same time, make it so that the modder would never have to write it manually. The most elegant solution for this in Kotlin is [callable references](https://kotlinlang.org/docs/reflection.html#callable-references):

```kotlin
val crit = Player::crit
```

If the method is overloaded, then we need to clarify which one we mean. For this purpose, Kotlin provides us [function types](https://kotlinlang.org/docs/lambdas.html#function-types):

```kotlin
val crit: Player.(attackedEntity: Entity) -> Unit = Player::crit
```

By using both features together on a consistent basis, we force the compiler to check that the `crit` is actually non-static method, exists in the `Player` class, takes single parameter of type `Entity`, and returns `void`. Naming function type parameters is optional, but it's a good idea to have a "cheat sheet" for future (what if later you forget that the `entity` mean?). Also, parameter names are not checked for matching, so you can change the name from your mappings to something you like better.