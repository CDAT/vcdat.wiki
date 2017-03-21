    cd ~/vcdat
    git fetch --all
    git pull upstream master
    ./scripts/setup_mac.sh

    cd ~/vcs-widgets
    git fetch --all
    git pull upstream master
    
    source activate vcdat
    npm install

    cd ~/vcdat
    npm link vcs-widgets
    ./scritps/autorun.sh



    
