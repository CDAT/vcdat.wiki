## Troubleshooting

* vCDAT seems to be running but no browser opens.
    * This is often due to a missing dependency. Open the log file listed in the terminal and follow the troubleshooting steps below.

* `unable to load driver: swrast_dri.so`
    * This can be fixed by exporting a variable containing the path to the missing file: `export LD_PRELOAD='/usr/lib/x86_64-linux-gnu/libstdc++.so.6'`

* `X Error of failed request:  BadValue (integer parameter out of range for operation)`
    * First, try the above step and set the LD_PRELOAD to a valid path.
    * If you are on a mac and vCDAT is running on a remote machine, copy the following into a bash terminal: `defaults write org.macosforge.xquartz.X11 enable_iglx -bool true`
    * After running that command, __restart your computer, or the change will not take effect__. 

* `ImportError: No module named ____`
    * In order to work around the missing dependencies, simply run `pip install package` for each package found to be missing.(It may take several install and run cycles to find and install everything.)
    * In the event that a dependency is not properly installed, please let us know by creating a new [issue](https://github.com/UV-CDAT/vcdat/issues) with the following information:
        * The output of `conda -V`
        * The output of `conda list`
        * The output of the install process when you ran `conda create`
        * The full error text from the vCDAT log file

* Plots are much larger than they should be
    * This is generally caused by a missing graphics driver
    * Install or upgrade your graphics driver by following the generalized steps below.
    * First, determine the brand of graphics card your computer has. (Intel, Nvidia, AMD, etc.)
    * _Before proceeding to the next step ensure that all critical files are backed up. Installing an incorrect or corrupt driver can cause the OS to become unable to render a graphical user interface. This can often be fixed by entering the OS's recovery mode and uninstalling the faulty driver, but this can be a tedious process._
    * Then install an up to date driver for that platform from a reliable source, such as your operating system's package manager.