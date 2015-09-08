![Launcher Config Editor (v3.2)](http://i62.tinypic.com/v4atm1.png)

In order for the Log Viewer/Log Server to launch your server, you will need to tell it how to start your server.

# Configuration

**Java Executable:** The path to your your `java.exe` file. If java is registered in the system path, you can simply put `java` instead.

**Java Arguments:** These arguments are passed on to the Java VM.

**Server Directory:** The working directory for the Minecraft server. This can be an absolute or relative path.
Example: `./` for the directory as Log Viewer.jar

**Class Path:** The jar file used for your server. This can also be multiple jar files separated with your operating systems path separator.

- Windows: `;`
- Linux: `:`

**Main Class:** The main class for the files in the class path.

**Default Main Class?** If you only have 1 jar in the class path, do you want to use the main from the Jars manifest file?

**Server Arguments:** These arguments are passed on to your Minecraft server.

**Stop server on Close?** Do you want to stop Minecraft when you stop the Log Viewer/Log Server?

**Start server on Open?** Do you want to start Minecraft when you start the Log Viewer/Log Server?

**Stop Command:** The command used to stop your Minecraft server.
- Minecraft: `stop`
- BungeeCord `end`
