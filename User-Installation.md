**This documentation is deprecated and no longer maintained. Check out the new and improved documentation [here](https://cdat.github.io/vcdat/docs/html/index.html)**.
## Installing 

* If you don't already have Anaconda, download the Anaconda software package for your system: [Linux](https://conda.io/docs/user-guide/install/linux.html) or [Mac](https://conda.io/docs/user-guide/install/macos.html)
  * If you do have it, run `conda --version` and make sure the version is at least 4.3.11
  * You can run `conda install -n root "conda>4.3.13"` to update it if the version you have is too low. 

### Desktop Installation

1. From your terminal, run ```conda create -n vcdat -c cdat -c conda-forge vcdat```
   * This will make an environment named 'vcdat' and install vcdat inside of it.

2. Next, run ```source activate vcdat``` to use the environment that we created.

3. Lastly, run vCDAT itself. ```vcdat```
    * After a few seconds, your browser should open and load vCDAT. _If no browser opens, open the log file listed in the terminal and run through the troubleshooting steps below._  


* When you wish to stop running vCDAT, just ```ctrl+c``` the terminal window.
* If you run other python programs, remember to run ```source deactivate``` to disable the conda environment.

### Server Installation

_Please note that vCDAT is still under development. While it is is capable of running on a remote server, the installation process often requires a few extra steps depending on the environment. Please consult our [troubleshooting](https://github.com/CDAT/vcdat/wiki/Troubleshooting) and [contact](https://github.com/CDAT/vcdat/wiki/Contact-Us) pages for additional help._

1. SSH into the remote server and run ```conda create -n vcdat -c cdat -c conda-forge vcdat```
   * This will make an environment named 'vcdat' and install vcdat inside of it.

2. Run ```source activate vcdat``` to use the environment that we created.

3. Run the following command to start up vcdat: `vcdat --print --no-browser`

4. vCDAT will output a variety of log information. Note down the two port numbers that it bound to. In general these will be 5000 and 8000, but they might change slightly if those ports are not available. 

4. Keep that terminal window open and running. In a new window (on your local machine), type this command with the following modifications: `ssh -Y -N -L 5000:SERVER:5000 -L 8000:SERVER:8000 SERVER`
    * Replace 'SERVER' with your remote server address/name.
    * Replace 5000 with the VCDAT_PORT that you noted down previously
    * Replace 8000 with the VCSJS_PORT that you noted down previously
    * Then run the command, and enter your credentials. __Your terminal window will appear to freeze. This is normal.__
    * Now, all network traffic that would normally be sent to _your_ port 5000 will now be sent to the _server's_ port 5000. The same is also true of port 8000. The -N option tells ssh to not start up a remote terminal, which is why it seems to hang. We do this to help keep track of which terminal is making the tunnel. 

5. You should now have two terminals open. One for running vcdat, and the other for setting up a way to connect to it. Keep both open while using vcdat.

6. Open your browser and navigate to the address `localhost:5000`
    * If vcdat gave a different port than 5000, use that number instead. (E.g. 5001, or 5002)
    * This should be the same number that we used to set up the ssh command.

7. If vCDAT loads and no errors appear, then it should be ready to use. If vCDAT does not load, please visit the [troubleshooting](https://github.com/CDAT/vcdat/wiki/Troubleshooting) page for common solutions.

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

If you are having issues with vCDAT, please check the [Troubleshooting](https://github.com/CDAT/vcdat/wiki/Troubleshooting) page for solutions to common issues.

If your problems persist, please do not hesitate to [Contact Us](https://github.com/CDAT/vcdat/wiki/Contact-Us)