# Installation

### 1. Configure plugin repositories

If needed, add the Gradle Plugin Portal to your `settings.gradle` file:

```groovy
pluginManagement {
    repositories {
        gradlePluginPortal()
        mavenLocal()
        maven {
            url = uri("https://maven.azuredoom.com/mods")
        }
    }
}
```

### 2. Apply the plugin

Add the plugin to your `build.gradle` file:

```groovy
plugins {
    id 'com.azuredoom.hytalepublisher' version '1.1.6'
}
```

---

---

[Back to Home](Home)
