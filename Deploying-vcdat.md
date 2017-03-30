The first thing I do is "**cd ~/projects/UV-CDAT**" then I cloned vcdat "**git clone git@github.com:USERNAME/vcdat.git**". After that I "**cd vcdat**" , then I ran the following script "**./scripts/setup_mac.sh**". Now that I have a built ready version of vcdat the next set of commands will show how to create a conda package and upload it to my user account. Still in vcdat

1.	mkdir conda-recipe  
2.	cd conda-recipe  
3.	mkdir vcdat  
4.	cd vcdat  
5.	vi meta.yaml  
6.	..  
7.	cd ..   
8.	which conda  
9.	conda install conda-build  
10.	conda config --set ssl_verify false (If you get an error do this then install again)    
11.	conda install conda-build  
12.	conda build -c conda-forge vcdat  
13.	vi vcdat/build.sh   
14.	conda build -c conda-forge vcdat  
15.	cp ../scripts/setup_mac.sh build.sh  
16.	vi build.sh   
17.	more ../backend/requirements.txt   
18.	vi vcdat/meta.yaml   
19.	mv build.sh vcdat  
20.	conda build -c conda-forge vcdat  
21.	vi vcdat/meta.yaml   
22.	conda build -c conda-forge -c vcdat  
23.	vi vcdat/meta.yaml   
24.	conda build -c conda-forge -c uvcdat vcdat  
25.	conda build -c uvcdat/label/nightly -c conda-forge -c uvcdat vcdat  
26.	vi vcdat/meta.yaml   
27.	conda build -c uvcdat/label/nightly -c conda-forge -c uvcdat vcdat  
28.	vi vcdat/build.sh   
29.	fg  
30.	vi vcdat/meta.yaml   
31.	vi vcdat/build.sh   
32.	conda build -c uvcdat/label/nightly -c conda-forge -c uvcdat vcdat  


The next two comands will show how to upload the conda package to my anaconda user account. My username is samuel3.

30.	binstar config --set verify_ssl False
31.	anaconda upload /Users/samuel3/anaconda/conda-bld/osx-64/vcdat-0.1-py27_0.tar.bz2 -u samuel3 


Next following commands test that I can create and use vCDAT build. 








