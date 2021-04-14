A basic setup is straightforward:

1. Add the VanillaGradle plugin to your project
2. Declare a dependency on Minecraft
3. Add any desired run configurations or access wideners in the `minecraft` extension
4. If sources are desired, run the `decompile` task to prepare sources.

Example:

```gradle
plugins {
    `java-library`
    id("org.spongepowered.gradle.vanilla") version "0.2"
}

minecraft {
    runs {
        client()
        server()
    }

    accessWidener("src/main/resources/myproject.accesswidener")
}

dependencies {
    implementation("net.minecraft:joined:latest.release")
}
```

This prepares a workspace with Minecraft on the classpath, that will run a Vanilla client or server depending on the run configuration selected. For modding, customization will be needed depending on the project at hand.

## Using central repository declaration (Gradle 6.8+)

In Gradle 6.8+, repositories can be declared in the `settings.gradle`. To be compatible with this feature, VanillaGradle can be applied as a settings plugin, which will cause the necessary repositories to be exposed to every project.

The plugin ID is the same, but no configuration is available within the settings file.

Simply:

```gradle
plugins {
    id("org.spongepowered.gradle.vanilla") version "0.2"
    // ... anything else ...
}

dependencyResolutionManagement {
    repositoriesMode.set(RepositoriesMode.FAIL_ON_PROJECT_REPOS)
    // repositories declared
}
```
}