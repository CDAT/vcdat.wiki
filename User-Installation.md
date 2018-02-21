## Installing 

* If you don't already have Anaconda, download the Anaconda software package for your system: [Linux](https://conda.io/docs/user-guide/install/linux.html) or [Mac](https://conda.io/docs/user-guide/install/macos.html)
  * If you do have it, run `conda --version` and make sure the version is at least 4.3.11
  * You can run `conda install -n root "conda<4.3.13"` to update it if the version you have is too low. 

1. From your terminal, run ```conda create -n vcdat -c uvcdat/label/nightly -c conda-forge -c uvcdat vcdat```
   * This will make an environment named 'vcdat' and install vcdat inside of it.

2. Next, run ```source activate vcdat``` to use the environment that we created.

3. Lastly, run vCDAT itself. ```vcdat```

* When you wish to stop running vCDAT, just ```ctrl+c``` the terminal window.
* If you run other python programs, remember to run ```source deactivate``` to disable the conda environment.


## Uninstalling

0. If you are still inside the 'vcdat' environment, run ```source deactivate```
    * This will remove the ```(vcdat)``` text prepended to your terminal entries.

1. ```conda remove -n vcdat --all```
    * This will remove the vcdat environment that we installed vCDAT inside of.

2. ```conda clean --all```
    * This will clean up all of the files that were created during the install procedure. 

## Troubleshooting

* `unable to load driver: swrast_dri.so`
    * This can be fixed by exporting a variable containing the path to the missing file: `export LD_PRELOAD='/usr/lib/x86_64-linux-gnu/libstdc++.so.6'`

* `ImportError: No module named ____`
    * In the event that a dependency is not properly installed, please create a new [issue](https://github.com/UV-CDAT/vcdat/issues) with the following information:
        * The output of `conda -V`
        * The output of `conda list`
        * The output of the install process when you ran `conda create`
    * In order to work around the missing dependencies, simply run `pip install package` for each package found to be missing.(It may take several install and run cycles to find and install everything.)
    * This is problem is currently not reproducible in the development environment, so if you are willing to lend us some time to look into the problem with you, we would appreciate it. 
        



