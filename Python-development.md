libvsmbr comes with Python-bindings named pyvsmbr.

Below are examples how use pyvsmbr.
They assume you have a working version of pyvsmbr on your system.
To build pyvsmbr see [Building](Building).

# Import

To be able to use pyvsmbr in your Python scripts add the following import:

```
import pyvsmbr
```

# Get version

The get_version() module function can be used to retrieve the version of the pyvsmbr.

```
pyvsmbr.get_version()
```

This will return a textual string (Unicode) that contains the libvsmbr version.
Since pyvsmbr is a wrapper around libvsmbr it does not have a separate version.

# Also see

```
import pyvsmbr

help(pyvsmbr)
help(pyvsmbr.None)
```

