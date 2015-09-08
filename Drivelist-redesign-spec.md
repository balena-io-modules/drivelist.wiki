# Drivelist redesign spec

## Current situation

We're running a set of different commands for each operating system from NodeJS as child processes, and manually parsing the output of each to retrieve the necessary information.

This leads to a lot of parsing code, makes the implementation of new features and time consuming to fix and test bugs.

## Future plans

We will have scripts for each operating system we support (written in bash, vbs, or anything that the operating system supports out of the box) that retrieve the necessary information and print it in a predefined layout.

Each operating system will call the corresponding script and we will have a single parsing function that understands the predefined output.

### Output layout

The output will be a vertical table containing key value pairs. A space determines that the following pairs belong to a different device.

- The keys must be in lowercase, and they will be used to determine the name of the property when building the final object.
- Everything after a colon and a space is considered part of the value.

For example, the OS X script is expected to output something like this:

```sh
device: /dev/disk1
description: Macintosh HD
size: 249.8 GB
mountpoint: /

device: /dev/disk2
description: elementary OS
size: 15.7 GB
mountpoint: /Volumes/Elementary
```

