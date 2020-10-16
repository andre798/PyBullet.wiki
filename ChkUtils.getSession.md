# ChkUtils.getSession

`getSession(lib, ss, test, agent, proxy)`

Creates a new session.

## Parameters
### lib : {'socks', 'requests', 'chrome'}
The library to be used.
### ss : PySocks, requests, selenium webdriver object, or None
A previous session object. This will be closed and replaced by a new session.
### test : {0, 1}
Toggles test mode. `0=off, 1=on`
### agent : str
The User-Agent to be used by the session object. Only applicable to requests' or webdriver objects. Can be a blank string if default should be used.
### proxy : str
The proxy address to be used by the session object. Can be a blank string if no proxy should be used.

## Returns: PySocks, requests, selenium webdriver object, or None
The new session object.