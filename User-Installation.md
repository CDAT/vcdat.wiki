## Installing 

* If you don't already have Anaconda, download the Anaconda software package for your system: [Linux](https://conda.io/docs/user-guide/install/linux.html) or [Mac](https://conda.io/docs/user-guide/install/macos.html)
  * If you do have it, run `conda --version` and make sure the version is at least 4.3.11
  * You can run `conda install -n root "conda<4.3.13"` to update it if the version you have is too low. 

1. From your terminal, run ```conda create -n vcdat -c cdat -c conda-forge vcdat```
   * This will make an environment named 'vcdat' and install vcdat inside of it.

2. Next, run ```source activate vcdat``` to use the environment that we created.

3. Lastly, run vCDAT itself. ```vcdat```
    * After a few seconds, your browser should open and load vCDAT. _If no browser opens, open the log file listed in the terminal and run through the troubleshooting steps below._  


* When you wish to stop running vCDAT, just ```ctrl+c``` the terminal window.
* If you run other python programs, remember to run ```source deactivate``` to disable the conda environment.

## Updating

Run the following command in your terminal: `check_vcdat_update.py`
The script will let you know if an update is available, and will offer to install it for you. 

## Uninstalling

0. If you are still inside the 'vcdat' environment, run ```source deactivate```
    * This will remove the ```(vcdat)``` text prepended to your terminal entries.

1. ```conda remove -n vcdat --all```
    * This will remove the vcdat environment that we installed vCDAT inside of.

2. ```conda clean --all```
    * This will clean up all of the files that were created during the install procedure. 

## Troubleshooting

* vCDAT seems to be running but no browser opens.
    * This is often due to a missing dependency. Open the log file listed in the terminal and follow the troubleshooting steps below.

* `unable to load driver: swrast_dri.so`
    * This can be fixed by exporting a variable containing the path to the missing file: `export LD_PRELOAD='/usr/lib/x86_64-linux-gnu/libstdc++.so.6'`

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
