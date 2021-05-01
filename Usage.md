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
    version("1.16.5")
    // or: injectedVersion("path to json file")
    // or: latestRelease()
    // or: latestSnapshot()

    platform(org.spongepowered.gradle.vanilla.repository.MinecraftPlatform.JOINED)

    runs {
        // VanillaGradle provides two presets, for a Minecraft client and server
        // These settings gather information based on the Mojang launcher manifest
        client()
        server()

        // A customized run configuration
        server("integrationTestServer") {
            mainClass("org.example.test.IntegrationTestMain")
        }
    }

     // optional
    // accessWideners("src/main/resources/myproject.accesswidener")
}
```

This prepares a workspace with Minecraft on the classpath, that will run a Vanilla client or server depending on the run configuration selected. For modding, customization will be needed depending on the project at hand.

## Using central repository declaration (Gradle 6.8+)

In Gradle 6.8+, repositories can be declared in the `settings.gradle`. To be compatible with this feature, VanillaGradle can be applied as a settings plugin, which will cause the necessary repositories to be exposed to every project.

The plugin ID is the same, but minimal configuration is available within the settings file.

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