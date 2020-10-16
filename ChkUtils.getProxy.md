# ChkUtils.getProxy

`getProxy(ss)`

Gets the proxy configuration for a given session.

## Parameters
### ss : requests or selenium webdriver object
The session for which the proxy configuration should be queried.

## Returns: str
The proxy data (in format `<protocol>://<ip>:<port>`) if successful, otherwise a blank string.