## **Clone vcdat**
  cd ~/projects/UV-CDAT

  git clone git@github.com:USERNAME/vcdat.git

  cd vcdat


## Conda Setup Delevoper
1.	In conda-recipe directory

2.	vi vcdat/meta.yaml 
(After opening this file type in the dependencies, which are all the conda packages vcdat needs) 

**PICTURE**

3.	vi vcdat/build.sh 
(If any changes are made to the recipe stick it in here otherwise your file should look like this)

**PICTURE**

4.	Verify you have the latest version of conda
•	which conda 

5.	conda config --set ssl_verify false (This is to bypass the lab firewall)

6.	make sure you have conda-build installed
•	conda install conda-build 

7.	conda build -c conda-forge vcdat

## Upload Conda Package to User Account
1.	binstar config --set verify_ssl False (This is to bypass lab firewall)

2.	anaconda upload --force **[path/to/conda/on/your/system]**/conda-bld/**[os]**/vcdat-**[version]**-py27_0.tar.bz2 -u **[CONDA_USERNAME]**

The following is an example of how it should look. Your path,os,version and username will be different

_anaconda upload --force /Users/samuel3/anaconda/conda-bld/osx-64/vcdat-0.1-py27_0.tar.bz2 -u samuel3_

## Testing Conda vcdat build 
1.	conda create -n vcdat_test -c uvcdat/label/nightly -c conda-forge -c uvcdat –c **CONDA_USERNAME** vcdat

2.	source activate vcdat_test

3.	vcdat


## End User Instruction
1.	conda create -n vcdat_test -c uvcdat/label/nightly -c conda-forge -c uvcdat -c samuel3 vcdat

2.	source activate vcdat_test

3.	vcdat