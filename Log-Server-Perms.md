![User Editor (v4.1.1)](http://i67.tinypic.com/vx28v9.png)

In order to do anything remotely with the Log Viewer, you will need an account on that server and optionally permission to do it.

The Log Server has a permission and grouping system that works similar to one for Bukkit although the Log Server does not use permission nodes.

The permission nodes are instead the commands themselves.


# Adding Users

Users will have a standard login combination, Username and Password.

Users can be added, modified, and deleted easily using the Log Server Config Generator.

You can also edit the `LogServerUsers.json` file.

*Note: I recommend setting random passwords for users.

As an added security measure, you can also specify the IP addresses a user is allowed to connect from.

If you are using permissions for your server, you may want to assign permissions to users.

You can set users specific permissions and group permissions.

So to give user CoolV1994 permission to kick, mute, and ban people I simply give the permissions kick, mute, and jail.

I can also give group OP to that user which has permissions start and stop the server.


# Permissions

With the Log Server, you are able to set 3 types of permissions:

- Positive
- Negative
- Star

As demonstrated above, positive permissions are just the command.

Negative permissions can be set to deny access to a specific command while allowing others.

This can be done by simply putting a minus sign (-) in front of the command. Example: `-op` and `-deop`

This is typically only useful when using star perms.

Star Perms (*) is giving a user permission to do everything.

To assign this permission simply put an asterisk (*) on its own line.


# Permission Checking

When assign permission, please keep mind of the order in which they will be processed.

If your server uses permissions, they will be checked in this order:

1. Does user have negative this permission?
2. Does user have all permissions?
3. Does user have this permission?
4. Does group have negative this permission?
5. Does group have all permissions?
6. Does group have this permission?
