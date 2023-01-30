# Installation through `pip`. 

The easiest way to install this package of python programs is through pip. In any command prompt terminal (this is a terminal package) type,

`pip install EclipsingBinaries`

This will auto install all dependencies without worrying if you got the right versions or everything needed. Once installed using pip, to run the actual package type,

`EclipsingBinaries`

This script was automatically installed when you ran the `pip` command above.

## Errors
The package `llvmlite` seems to be causing issues from the numba package. If you experience an issue removing version `0.38.0` from `llvmlite` when installing through `pip`. Type the following

`pip install EclipsingBinaries --ignore-installed llvmlite`,

and this will ignore removing the last version that was installed.