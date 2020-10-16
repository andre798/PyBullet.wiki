# Captcha.solveCaptcha

`solveCaptcha(self, ss, test, data, name, log_id, timeout=120)`

Decodes a captcha using the 2Captcha API.

## Parameters
### ss : requests object  
A requests session to be used by the function. If ss is not a requests object, a new one will be started.
### test : {0, 1}
Toggles test mode. `0=off, 1=on`
### data : dict
The parameters to be passed to the 2Captcha API. More info at: https://2captcha.com/2captcha-api
### name : str
The name of the callee script.
### log_id : str
Used to uniquely identify the generated log.
### timeout : int, default 120
A timeout (in s) to be passed to the requests session.

## Returns: [status, req]
### 'status' : integer
0 if the captcha could not be solved, or 1 if successful. 
### 'req' : str
Contains either an error message or the captcha's solution/token.

## Remarks
This function is still in beta phase and has to be better developed.

In the 'data' parameter, the value of 'json' does not need to be set, since this will always be set to 1 by the function itself.