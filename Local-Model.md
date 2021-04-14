**Applies to VanillaGradle 0.2 and up**

Because Minecraft is not published in a standard repository format, VanillaGradle has to populate its own metadata for Minecraft jars.

When the VanillaGradle plugin is applied, Minecraft is presented as a standard Maven artifact.

**Group ID**: `net.minecraft`

**Artifact ID**: `client`, `joined`, or `server`, depending on the distribution desired

**Version**: A specific release, or `latest.<status>`, where `<status>` is one of `release` or `snapshot`. Rich versions in any Gradle-supported format should be handleable as well.
 

The `joined` artifact provides both `client` and `server` capabilities. This means that any dependency on a project that requests a `joined` distribution will mean the downstream project receives a `joined` distribution.



## On-disk

**Caution: This information is provided for reference only and is subject to change at any time**

Internally, VanillaGradle uses two Ivy repositories to hold processed Minecraft artifacts.

These are:


| Repository name             | Purpose              | Disk location |
| --------------------------- | -------------------- | -------------|
| VanillaGradle Global Cache  | Standard shared resources (remapped jars, downloaded mappings, etc) | $GRADLE_HOME/caches/VanillaGradle/v1/
| VanillaGradle Project Cache | Access-widened jars  | ${project.rootDir}/.gradle/.caches/VanillaGradle/v1/

When a configuration is resolved, the appropriate Minecraft jar is produced based on the requested dependency.

The extension points provided in an Ivy repository are used to inject the appropriate metadata -- which versions are available, their dependencies, and extra attributes such as JVM version and active mapping set.