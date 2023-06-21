# The command
The `@Command` annotation is used to indicate that there is a command
```java
package net.zenoc.gallium.test.commands;

import net.zenoc.gallium.api.annotations.Command;
import net.zenoc.gallium.api.chat.ChatMessage;
import net.zenoc.gallium.commandsys.CommandContext;

public class TestCommand {
    @Command(aliases = {"test"}, description = "A test command for testing")
    public void testCommand(CommandContext ctx) {
        ctx.getCaller().sendMessage(ChatMessage.from("Hey"));
    }
}
```
# Registering in the plugin
Commands have to be registered in your plugin!

```java
@RegisterPlugin
public static final Plugin plugin = new PluginBuilder()
        .setName("TestPlugin")
        .setId("testplugin")
        .setDescription("A gallium test plugin")
        .setVersion("1.0")
        .addAuthor("SlimeDiamond")
        .addCommand(new TestCommand())
        .build();
```

# ifPlayer and ifConsole
```java
@Command(aliases = {"whatami"}, description = "Find out what type of command caller you are")
public void whatamiCommand(CommandContext ctx) {
    ctx.ifPlayer(player -> {
        player.sendMessage(ChatMessage.from("Hello, you're a player!"));
    }).ifConsole(caller -> {
        caller.sendMessage(ChatMessage.from("Hello, you're the console!"));
    });
}
```