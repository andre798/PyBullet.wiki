# ChkUtils.findExecNWait

`findExecNWait(ss, target, find=None, cmd=None, timeout=120, wait=3)`

Locates an HTML element, performs an operation and waits until it has resumed.

## Parameters
### ss : selenium webdriver object
The browser session at which the operation should be performed.
### target : str
The name of the element.
### find : {'id', 'class', 'name', 'tagname', 'linktxt'}, default None
The search method to be used.
### cmd : {'click'}, default None
The command to be executed.
### timeout : int, default 120
A timeout (in s) for the operation to resume.
### wait : int, default 3
The time (in s) to wait between every operation completion check. 

## Returns: selenium element object or None
The HTML element if successful, otherwise None. 

## Remarks
This function is still experimental and needs to be better developed.