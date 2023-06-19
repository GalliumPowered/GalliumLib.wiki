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
        .setDescription("A gallium test plugin")
        .setVersion("1.0")
        .addAuthor("SlimeDiamond")
        .addCommand(new TestCommand())
        .build();
```