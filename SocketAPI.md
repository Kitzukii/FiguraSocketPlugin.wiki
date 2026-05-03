`SocketAPI:newSocket(String host, Number port) -> LuaSocket`<br>
Opens a new socket, will print errors in log or throw vm error.<br>

***

`SocketAPI:newWebsocket(String host, Number port) -> LuaWebsocket`<br>
Opens a new websocket, will print errors in log or throw vm error.<br>

***

`SocketAPI:closeAllSocket()`
Close all sockets on the current avatar

***

`SocketAPI:closeAllWebsocket()`
Close all websockets on the current avatar

***

`SocketAPI:closeAll() -> nil`<br>
Closes all sockets and/or websockets on the current avatar