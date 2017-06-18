# Configuration file

ensh can be customized through its configuration file. The configuration file currently holds
directories for an include path. These directories are what the shell will search for when looking for 
executables that correspond to an command that is supplied by the user.

## Default paths

The current default paths are:

```
/usr/bin
/usr/local/bin
/usr/local/sbin
/bin
/usr/sbin
```

## Format

The config file contains paths that are separated by line, as such:

```
[include path]
[include path]
...
```

It's a fairly simple format. The system will simply ignore nonexistent, invalid, or unreadable directories.

## Location

The default location for a config file is `~/.ensh_config`

If no config file is found at the argument supplied then the shell will search for a config file at the 
default location. If no config file is found at either the supplied parameter or the default location, then 
the shell will create a config file at the default location with the default filename and default paths.

Note that you can supply a custom config file/location with the optional command line argument `[config file]`
