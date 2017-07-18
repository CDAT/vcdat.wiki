##### https://anaconda.org/uvcdat

##### https://www.npmjs.com/package/vcs-widgets

### Installing vCDAT Release

You need conda version 4.3.11

    conda --version
    conda install -n root "conda<4.3.13"
    

create conda env where `vcdat-version` is your name for the current build example `vcdat-YMD` or `vcdat-alpha`

    conda create -n vcdat-version vcdat -c conda-forge -c uvcdat
    source activate vcdat-version
    vcdat
