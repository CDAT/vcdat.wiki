* Basics
    
      apt update
      apt upgrade
      apt install git openssl gcc libglu1-mesa mesa-utils libsm6 x11-apps
    
* [Set up Github ssh key](https://help.github.com/articles/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent)
* [Download and install anaconda](https://www.continuum.io/downloads)
* [Fork vcdat repo](https://github.com/CDAT/vcdat)

      cd Downloads/
      bash Anaconda2-44.4.0-OSYSTEM-x86_64.sh
      conda config --set ssl_verify false
      cd ~/Path/To/Projects
      git clone git@github.com:USERNAME/vcdat.git
      cd vcdat
      ./scripts/setup.sh
    
* Turn on/off uvcdat tracking permanently:

      source activate nightly
      export UVCDAT_ANONYMOUS_LOG=no

* download data

      vcs_download_sample_data

* start the development server

      ./scripts/autorun.sh

* open browser to `localhost:5000`  
* click the round `+` next to Variables in the upper left
* click add
* navigate to `anaconda2/envs/nightly/share/uvcdat/sample/data/ctl.nc`
* click `ctl.nv`
* click `ctl`
* drag `ctl` on to the canvas

![](https://user-images.githubusercontent.com/438922/28264342-61465538-6a9f-11e7-9795-e798857a8ee3.png)

### Developing a Feature

When developing a feature for vCDAT, please follow the process listed [on the home page](https://github.com/CDAT/vcdat/wiki)

### Important Links
* https://anaconda.org/cdat
* https://www.npmjs.com/package/vcs-widgets  


### Updating vCDAT Packages

    cd vcdat
    git pull
    ./scripts/setup.sh
    cd frontend
    npm install
    