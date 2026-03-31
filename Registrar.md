Registrar is Dotzip's streamlined registry system for registering all manner of things into minecraft. From Blocks to Villager professions, the Registrar class can register it.

## Setup
To begin using Registrar you must first make an instance of the registrar class, typed with the class of registry you want to use
```java
public class ItemInit {
    private static Registrar<Item> itemRegistrar = new Registrar<Block>(Main.MOD_ID, Registries.ITEM);
}
```
When making the registrar, the constructor takes in two parameters: one of `String` and the other of `Registry<T>` with `T` being the same as the type of the registrar instance

To then use the registrar, use the `.add(String id, T object)` method to add objects to the registrar instance
```java
public class ItemInit {
    private static Registrar<Item> itemRegistrar = new Registrar<Block>(Main.MOD_ID, Registries.ITEM);
    public static final Item MATCHSTICK = itemRegistrar.add("matchstick", new MatchstickItem(new Item.Settings().maxCount(1)));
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