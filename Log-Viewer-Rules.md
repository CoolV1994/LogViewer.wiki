![Log Viewer Rule Generator (v3.2)](http://i60.tinypic.com/99dkc6.png)

In order for the Log Viewer to read your log, you will need to tell it what to look for.

# Setting up Rules

Using the Rule Generator, we can easily get a rule template to start with.

The **Banned Message** and **White-List Message** are used to determine the content that shows up on the **Restricted Access** tab.

The **Server Mod** is used to determine which thread name chat was processed on. This varies between Vanilla (Server Thread), CraftBukkit (Netty Server IO), and Spigot (Async Chat Thread).

The **Name Prefix and Suffix** is used to separate the usernames from the rest of the line of chat.

This is the part that will vary the most, depending on your chat formatting and plugins.

You can also set rules to ignore messages sent by ClearLagg and messages from Dynmap rendering tiles.

**PowerTool Commands** is used to determine if your server uses Essentials PowerTool commands.

This will affect users on the Commands tab.

Finally, the **Live Viewing Rules** option. This will significantly affect the rules.

It is important to keep mind that there are 2 sets of rules necessary for Log Viewing.

The server logs vary between log files and live viewing of the log, so for accurate results you need accurate rules.

By default when configured, you will have 2 rule files. `LogViewerRules.json` and `LogViewerRulesLive.json`.

The Log Viewer will use `LogViewerRules.json` when reading log files.

The Log Viewer will use `LogViewerRulesLive.json` when launching a local server, and as a default when connecting to a remote server.

You can specify custom rules and tabs per server.

The Rule Generator should work fine for most cases, but sometimes you need more.

[Click here](Log-Viewer-Rules-Advanced) for advanced rule and tab configuration.