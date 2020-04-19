Installing the project using composer is hands down the easiest way to get started. This method will download the project from GitHub
and automatically install its dependencies for you. Presuming you installed composer (step 1) execute the following commands on the command-line.

```bash
$ composer create-project johnnymast/mysql_websocket_chat chat
$ cd chat
```

<em>In the above example I am using a mac so my prompt will display different then you if you are on windows.</em>

## Websocket configuration

This project can be split into two different components. The WebSocket server is the <code>server.php</code> in the root directory. The second part
is the frontend part located in <code>public/index.php</code>. For the WebSocket server, there are two configuration options that you can configure in <code>includes/config.php</code>.

| Flag | Description |
| --- | --- |
| xx | This flag allows you to configure the WebSocket server's IP-address. By default, the value 127.0.0.1 has been set. |
