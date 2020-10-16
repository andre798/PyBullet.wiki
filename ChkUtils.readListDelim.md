# ChkUtils.readListDelim

`readListDelim(filename, delim, align, m_data)`

Reads a list file using delimeters.

## Parameters
### filename : str
The name of the list file.
### delim : str
The delimeter to be used.
### align : integer
Sets a fixed number of elements for the resulting list. If the list item contains less elements than it, it will automatically be rounded to the value of 'align'.
### m_data : list of str
The formatted list.

## Returns: int
The number of elements in the list.   