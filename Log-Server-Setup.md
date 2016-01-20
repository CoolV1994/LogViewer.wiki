![Log Server Config Editor (v4.1.1)](http://i66.tinypic.com/dweu55.png)

To make things easier, the Log Viewer includes a configuration editor for the Log Server.

It is recommended that you create the configuration first before trying to start a Log Server.

Please take note, there are 2 methods to start a Log Server:

1. Launch Minecraft server with Log Server
2. Run Log Server as Bukkit/Bungee plugin


# Configuration

**Bind to IP:** The IP address of the network interface to bind connections to. Leave `0.0.0.0` for all interfaces.

**Port:** The port number to bind the Log Server to. Make sure this port is open on your network or that your host allows connections on this port.

**Accept Commands?** Do you want Log Viewer clients to be able to send commands to the server?
Note: Commands are run as Console.

**Check user permissions?** If you allow remote commands, do you want to restrict the commands that can be sent remotely?
Note: The Log Server uses it's own permission system.

**Cache Log?** Do you want the server to keep log in memory while you are not connected so that when you next log in, you don't miss any data.
Not available with plugin method. 

**Clear cache on server start?** If you are keeping log cached, do you want that cache cleared when the Minecraft server starts? This is useful so you can read the log of you server stopping until your server boots back up.
Not available with plugin method. 

**Allow remote startup?** Should remote users be allowed to start the Minecraft server if it gets shutdown?
Not available with plugin method.

**Encrypt connections?** Do you want to encrypt the connections between Log Server and Log Viewer?

**Encryption Passphrase:** The pass phrase used to encrypt the connection between the client and the server.

**Blocked IPs:** IP Bans. These IP addresses will instantly get kicked as soon as they try to connect.

For info about configuring the Launcher, [click here](Server-Launcher).

For info about setting up groups and permissions, [click here](Log-Server-Perms).

Once, the values are set to your liking, click save and this will create a file named `LogServerConfig.json`.

After you upload this file to your server make sure to open it up and change the **logServer** option to **true**.
This setting is false by default so you can reopen you configuration in the editor without having your Log Viewer starting up as a Log Server.

## Config Files

You will now want to upload the configuration to your server.

Once fully configured, you should have these files:

- `LogServerConfig.json`
- `LogServerGroups.json`
- `LogServerUsers.json`
- `LauncherConfig.json` - If launching server

If you are launching your server with the Log Server, you will need to upload the config files to the folder containing `Log Viewer.jar`, for most setups this will probably be the same folder as your `minecraft_server.jar`.

If you are using as a plugin, upload the files to `plugins/LogServer`.

# Starting the Server

If you are using the plugin method, then just start your server normally.

If you are using the launching method, you will need to change your server startup script to launch `Log Viewer.jar` instead of your `minecraft_server.jar`.