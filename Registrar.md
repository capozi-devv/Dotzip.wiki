Registrar is Dotzip's streamlined registry system for registering all manner of things into minecraft. From Blocks to Villager professions, the Registrar class can register it.

## Setup
To begin using Registrar you must first make an instance of the registrar class, typed with the class of registry you want to use
```java
public class ItemInit {
    private static Registrar<Item> itemRegistrar = new Registrar<Block>(Main.MOD_ID, Registries.ITEM);
}
```
When making the registrar, the constructor takes in two parameters: one of `Identifier` and the other of `Registry<T>` with `T` being the same as the type of the registrar instance

To then use the registrar, use the `.add(Identifier id, T object)` method to add objects to the registrar instance
```java
public class ItemInit {
    private static Registrar<Item> itemRegistrar = new Registrar<Block>(Main.MOD_ID, Registries.ITEM);
    public static final Item MATCHSTICK = itemRegistrar.add(Identifier.of(Main.MOD_ID, "matchstick"), new MatchstickItem(new Item.Settings().maxCount(1)));
}
```
After adding all of your registry objects to the Registrar instance, call `itemRegistrar.setRegistries()` in your main class in `onInitialize()`

```java
public class ItemInit {
    private static Registrar<Item> itemRegistrar = new Registrar<Block>(Main.MOD_ID, Registries.ITEM);
    public static final Item MATCHSTICK = itemRegistrar.add("matchstick", new MatchstickItem(new Item.Settings().maxCount(1)));
    public static void init() {
        itemRegistrar.setRegistires();
    }
}

public class Mod implements ModInitializer {
    @Override
    public void onInitialize() {
        ItemInit.init();
    }
}
```

Additionally, Registrar can be single call instantiated through the `of()` method. This will cause all objects passed into the `of()` method to be registered immediately and allows the Registrar instance to be final

```java
public static final Registrar<Item> itemRegistries = Registrar.of(Main.MOD_ID, Registries.ITEM, new String[] {...}, new Item[] {...});
```