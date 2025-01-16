The CLI of Mads is how the Mads compiler is run. Below is the same menu that is obtained with the `--help` command.

```
usage: mads -i INPUT -o OUTPUT [-h] [-L] [-S] [-p] [-Q] [-B] [-f {json, xml}] [-l {0, 1, 2, 3}] [-t {windows, linux}] [key:value ...] [flag=value ...]

mads, a dialouge script

required arguments:
  -i, --input INPUT .... define the entrypoint for the compiler (a .mds file)
  -o, --output OUTPUT .. define the output file

optional arguments
  -h, --help ........................ show this help menu and exit
  -v, --version ..................... show version information and exit
  -L, --loader ...................... tell mads to create a loading bar
  -S, --segment ..................... split up the output files by primary scene
  -p, --pretty ...................... pretty-print the output json or xml file
  -Q, --quiet ....................... suppress all output (except loading bar)
  -B, --boring ...................... suppress all colors and fancy characters
  -f, --format {json, xml} .......... tell the compiler what the output format should be (default is json)
  -l, --level {0, 1, 2, 3} .......... define the logging level (default is 1)
  -t, --target-os {windows, linux} .. tell mads what operating system to compile for (default is current)

positional arguments:
  key:value ... will add a key-value pair to the replacement map
  flag=value .. will set a preprocesser flag to value, defines a flag
```

### Notes

#### Logging Levels
Logging levels will 'waterfall' so 2 means "2 and everything below".

| Level | Description                        |
| ----- | ---------------------------------- |
| `0`   | Only Errors                        |
| `1`   | Warning Messages & Internal Status |
| `2`   | Switching File Messages            |
| `3`   | Low Level Messages (debug)         |

#### Target OS
The target OS is currently only used for filling in the value of the `COS` flag, but it may be used for more in the future.
Please use the `--target-os <value>` option in place of `COS=<value>` for setting the operating system as `--target-os` stores the value differently.

#### Segment
Segmenting will split up the output file into one file per **primary scene id**. Mads will do its best to find the correct spot to insert the primary id in the output file.