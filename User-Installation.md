## Installing
1. If you don't already have Anaconda, download the Anaconda software package for your system: [Linux](https://conda.io/docs/user-guide/install/linux.html) or [Mac](https://conda.io/docs/user-guide/install/macos.html)

2. From your terminal, run ```conda create -n vcdat -c uvcdat/label/nightly -c conda-forge -c uvcdat vcdat```
   * This will make an environment named 'vcdat' and install vcdat inside of it.

3. Next, run ```source activate vcdat``` to use the environment that we created.

4. Lastly, run vCDAT itself. ```vcdat```

* When you wish to stop running vCDAT, just ```ctrl+c``` the terminal window.
* If you run other python programs, remember to run ```source deactivate``` to disable the conda environment.


## Uninstalling

0. If you are still inside the 'vcdat' environment, run ```source deactivate```
    * This will remove the ```(vcdat)``` text prepended to your terminal entries.

1. ```conda remove -n vcdat --all```
    * This will remove the vcdat environment that we installed vCDAT inside of.

2. ```conda clean --all```
    * This will clean up all of the files that were created during the install procedure. 

