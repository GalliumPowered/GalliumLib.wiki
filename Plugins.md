# Creating the project
Create a new Java project in an IDE like IntelliJ

## Gradle configuration
```groovy
repositories {
    mavenCentral()
    maven { url 'https://repo.zenoc.net/repository/' }
}

dependencies {
    testImplementation platform('org.junit:junit-bom:5.9.1')
    testImplementation 'org.junit.jupiter:junit-jupiter'
    implementation 'net.zenoc.gallium:gallium:1.0-SNAPSHOT'
    implementation 'org.apache.logging.log4j:log4j-core:2.19.0'
    implementation 'org.apache.logging.log4j:log4j-api:2.19.0'
    implementation 'org.apache.logging.log4j:log4j-slf4j2-impl:2.19.0'
    implementation 'org.slf4j:slf4j-api:2.0.1'
}

// Make sure the main class is set, this is where Gallium will find our plugin configuration
jar {
    manifest {
        attributes(
                "Main-Class": "net.zenoc.gallium.test.Main"
        )
    }
}
```

# The meat and potatoes
In the main class, we'll create a plugin
```java
package net.zenoc.gallium.test;

import net.zenoc.gallium.api.annotations.RegisterPlugin;
import net.zenoc.gallium.plugin.Plugin;
import net.zenoc.gallium.plugin.PluginBuilder;

public class Main {

    // This annotation is important
    @RegisterPlugin
    public static final Plugin plugin = new PluginBuilder()
            .setName("TestPlugin")
            .setId("testplugin")
            .setDescription("A gallium test plugin")
            .setVersion("1.0")
            .addAuthor("SlimeDiamond")
            .build();
}
```

Compile your plugin and put it into the `plugins/` directory of your Gallium Minecraft server. The `/plugins` command should show your plugin.