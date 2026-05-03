`LuaSocket:send(String data) -> nil`<br>
Sends data, limited to strings due to how I wrote this mod. (working on changing that)

`LuaSocket:recv() -> string`<br>
Recieves data, also limited to strings. (see above)

`LuaSocket:hasData() -> boolean`<br>
Gets whether or not there is a message to be received, which can then be gotten by `LuaSocket:recv()`

`Luasocket:close() -> nil`<br>
Closes the socket, cleanly.<br>
**Sockets close automatically on avatar destroy/reload, but it's not a clean close.**

### LuaWebsocket
**Websockets are known to be buggy at this time.**

`LuaWebsocket:send(String data) -> nil`<br>
Sends data, limited to strings due to my understanding of Java.

`LuaWebsocket:recv() -> string`<br>
Recieves data, also limited to strings. (see above)

`LuaWebsocket:hasData() -> boolean`<br>
Gets whether or not there is a message to be received, which can then be gotten by `LuaWebsocket:recv()`

`LuaWebsocket:close(String reason) -> nil`<br>
Closes the socket, cleanly.<br>
**Sockets close automatically on avatar destroy/reload, but it's not a clean close.**