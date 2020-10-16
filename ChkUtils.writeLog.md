# ChkUtils.writeLog

`writeLog(filename, name, log_id, data, mode)`

Writes a log file.

## Parameters 
### filename : str
The name of the log file.
### name : str
The name of the callee script.
### log_id : str
Used to uniquely identify the generated log.
### data : str
The data to be written into the file.
### mode : str
The write mode to be used. More info at: https://docs.python.org/3/library/functions.html#open

## Returns: int
The number of bytes written into the file.

## Remarks
Log files are saved at the path `logs/<name>/<log_id>`. The path is automatically created if it does not previously exist.