# ChkUtils.parseProxyInfo

`parseProxyInfo(proxy)`

Parses a string containing proxy data and returns a list.

## Parameters
### proxy : str
A string containing the proxy in the format `<protocol>://<ip>:<port>`.

## Returns: [protocol, ip, port]
### 'protocol' : str
The proxy's protocol. Ideally either 'http', 'socks4' or 'socks5'.
### 'ip' : str
The proxy's IP.
### 'port' : int
The proxy's port.