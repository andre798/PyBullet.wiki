# ChkUtils.getnlog

`getnlog(ss, lnk, filename, name, log_id, headers=None, cookies=None, timeout=120)`

Sends a GET request to a given link.

## Parameters
### ss : requests or selenium webdriver object
The session object.
### lnk : str
The link whose content should be requested. 
### filename : str
The name of the log file to be generated, with the content of 'lnk'.
### name : str
The name of the callee script.
### log_id : str
Used to uniquely identify the generated log.
### headers : dict, optional, default None
Additional HTTP headers to be added to the request.
### cookies : dict, optional, default None
Additional cookies to be added to the request.
### timeout : int, default 120
A timeout (in s) to for the request to be completed.

## Returns: requests' response object or str
The function will return a string if the session is a selenium webdriver object. It will return a blank string if 'ss' is not a supported object.