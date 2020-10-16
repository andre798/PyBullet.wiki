# ChkUtils.slmToRqCookie

`slmToRqCookie(cklist)`

Converts a cookie dict from selenium to requests format.

## Parameters
### cklist : dict
The dict in selenium format.

## Returns: dict
The dict in a format that can be passed to requests' functions.

## Remarks:
Selenium cookie dicts also include values that are not relevant to requests' cookie dicts. Use this function to obtain the relevant part.