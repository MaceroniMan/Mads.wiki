Welcome to the Mads wiki!

# Installation Instructions

There are a few ways to use MaDS:

## From Source
To use MaDS from source, download the `mads_source_vX.X.zip`.
Then run it with `python3 <zip file>`.

**Note:** This requires Python 3.10 or higher.

## Use the Executable (currently only Linux)
To use the MaDS executable, find the correct version in the MaDS repository (a .zip file).
After downloading it, extract the zip into its two parts: `mads` and `_internal`.

Feel free to move these around, but they MUST be kept in the same locations.

## Build from Source
To build from source, install the `pyinstaller` module using Python's Pip.
Clone this git repo locally.
Then run `./build.sh` inside of the 'make' directory to start the build process.

The `build.sh` script has three default parameters, though these are all optional
 - `<python command>` is the python equivalent of the `pip` command used to install pyinstaller
 - `<architecture>` is the architecture of the system, this is only for naming purposes and does not have an effect on the output
 - `<operating system>` is the operating system of the machine, this is also only for naming purposes

Look in the new 'dist' folder, then follow instructions above.