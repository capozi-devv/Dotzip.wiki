# Welcome to the Dotzip wiki

This page contains installation Instructions for mod developers, and all other pages can be quickly navigated to via this list:
> [Registrar](https://github.com/capozi-devv/Dotzip/wiki/Registrar)

> [Datagen Utilities:](https://github.com/capozi-devv/Dotzip/wiki/Datagen-Utilities)

  * Configured Features

*   Loot Tables

*   Placed Features

*   Recipes

> [Expanded Jigsaw Structure](https://github.com/capozi-devv/Dotzip/wiki/Expanded-Jigsaw)

> Utils:

  *  Colour

*   Text

*   Math

## Gradle Setup
To install Dotzip into your developer environment create 
a `dotzip_version` object in `gradle.propertires`

**gradle.properties**

```groovy
dotzip_version = x.x.x.xA-y.y.y
```

Make sure to replace the x's and y's with the proper versions with
x being the numbered version, and y being the game version

## Buildscript
In your `repositiories` block within `build.gradle` add the 
dependency for the modrinth maven

```groovy
repositiories {
      maven {
        name "Modrinth"
        url "https://api.modrinth.com/maven"
        content {
            includeGroup "maven.modrinth"
        }
    }
}
``` 

After adding the modrinth maven, add the dependency to the `dependencies` block

```groovy
dependencies {
     modImplementation "maven.modrinth:dotzip:${project.dotzip_version}"
}
```

After this is done, refresh gradle and your dependency should work
