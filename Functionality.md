The MEDSN Client runs entirely in the Windows Command Prompt, allowing the user to write and read messages to and from a server.

***
When starting the MEDSN Client program (referred to as the Client), it start off not connected to a server (referred to as being _offline_).
At all times, the user interacts the Client by typing strings into the Command Line. Plain text can be typed, and when connected to a server (referred to as being _online_), the text will be sent to the server as a message, and it will be relayed to every Client (included the user's own Client) with the chosen username next to it.

If you connect to a server with the username Zelda and type `Hello world!`, the server will send the following string to each connected Client `Zelda: Hello world!`.

Aside from typing messages, the user has access to Commands which are typed starting with a "/" slash followed by the command name (followed by arguments/parameters depending on the command). Some commands can be executed when the Client is:
1. Not connected to a server (referred to as _Client-side commands_)
2. Connected to a server (referred to as _Server-side commands_)
3. Connected to a server and the Client has admin privileges (referred to as _Admin commands_).

***
Client-side commands:
These commands do not require feedback from a Server, and most of them work when offline as well as online.
* **/help**: Displays a list of the Client-side commands.
* **/exit** or **/quit**: Used to quit the Client and close the program. This is used instead of clicking the "close window" button at the top right of the window frame, as otherwise the Server may not be properly informed that the Client has left the Server (if connected).
* **/connect** <IP> <Username> <AdminPass>: Used to connect to a server given an IP address (or "localhost"), a username, and optionally an admin password, which, if matching the Server's admin password, will enable Admin Privileges for the Client. This command can only be used when the Client is offline.
* **/disconnect**: Used to disconnect from a server without quitting the Client itself. This command can only be used when the Client is online.

***
Server-side commands:
These commands will only work when connected to a Server, as they are sent to the Server and will depend on the Server to send back the "command result" to the Client that called them (or to the rest of the Server, depending on the client).
* **/serverhelp**: Displays a list of the Server-side commands for the Client that called the command.
* **/listclients**: Returns a list of all the Clients (by username) that are currently connected to the server for the Client that called the command.
* **/say**: Used to express a feeling or state of being. For example, with an username Zelda, typing `/say feels triumphant` will display the message as `Zelda feels triumphant` to all Clients on the Server.

***
Admin commands:
These commands are only accessible if the Client that calls them is connected to the Server as an admin (by having connected with the correct admin password). The commands are used to police the Server, for example by being able to disconnect certain Clients (kicking them) or banning them from the server entirely (which will reject them from reconnecting to the Server)
* **/kickname**: Used to kick a Client from the Server (granted the given Client is connected to the server) by providing their username.
* **/kickip**: Used to kick a Client from the Server (granted the given Client is connected to the server) by providing their IP address.
* **/banname**: Used to ban a Client from the Server by providing their username. The resulting username is then banned from appearing on the Server.
* **/banip**: Used to ban a Client from the Server by providing their IP address. The resulting IP address is then banned from appearing on the Server.
* **/pardonname**: Used to pardon (unban) a Client from the Server by providing their username.
* **/pardonip**: Used to pardon (unban) a Client from the Server by providing their IP address.
* **/clientip**: Used to acquire the IP address of a connected Client by providing their username.

