# bzip2recover command
![](https://github.com/AmrutaRH/Unix-and-shell-programming-16CS33/blob/master/command.PNG)
## -q --quiet
Suppress non-essential warning messages. Messages pertaining to I/O errors and other critical events will not be suppressed.
![](https://github.com/AmrutaRH/Unix-and-shell-programming-16CS33/blob/master/qcommand.PNG)

## -v --verbose
Verbose mode -- show the compression ratio for each file processed. Further -v's increase the verbosity level, spewing out lots of information which is primarily of interest for diagnostic purposes.
![](https://github.com/AmrutaRH/Unix-and-shell-programming-16CS33/blob/master/vcommand.PNG)
## -h --help
Print a help message and exit.

## -L --license -V --version
Display the software version, license terms and conditions.

## -1 (or --fast) to -9 (or --best)
Set the block size to 100 k, 200 k ... 900 k when compressing. Has no effect when decompressing. See MEMORY MANAGEMENT below. The --fast and --best aliases are primarily for GNU gzip compatibility. In particular, --fast doesn't make things significantly faster. And --best merely selects the default behaviour.
## --
Treats all subsequent arguments as file names, even if they start with a dash. This is so you can handle files with names beginning with a dash, for example: bzip2 -- -myfilename.
![](https://github.com/AmrutaRH/Unix-and-shell-programming-16CS33/blob/master/lcommand.PNG)



