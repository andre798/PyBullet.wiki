# ChkUtils.postnlog

`postnlog(ss, lnk, filename, name, log_id, headers=None, data=None, json=None, cookies=None, timeout=120)`

Sends a POST request to a given link.

## Parameters
### ss : requests object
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
### data : dict, optional, default None
Additional POST data to be added to the request.
### json : dict, optional, default None
Same as 'data', but the dict data is sent in JSON format. 
### timeout : int, default 120
A timeout (in s) to for the request to be completed.

## Returns: requests' response object or str
The function will return a blank string if 'ss' is not a supported object.

## Remarks
POST requests are only supported for the requests library. The function will always fail if 'ss' is not a requests object.