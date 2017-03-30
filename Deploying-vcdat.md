The first thing I do is "**cd ~/projects/UV-CDAT**" then I cloned vcdat "**git clone git@github.com:USERNAME/vcdat.git**". After that I "**cd vcdat**" , then I ran the following script "**./scripts/setup_mac.sh**". Now that I have a built ready version of vcdat the next set of commands will show how to create a conda package and upload it to my user account. Still in vcdat

1.	mkdir conda-recipe  
2.	cd conda-recipe  
3.	mkdir vcdat  
4.	cd vcdat  
5.	vi meta.yaml  
6.	..  
7.	cd ..  
8.	conda build -c conda-forge vcdat  
9.	which conda  
10.	conda install conda-build  
11.	conda config --set ssl_verify false  
12.	conda install conda-build  
13.	conda build -c conda-forge vcdat  
14.	vi vcdat/build.sh   
15.	conda build -c conda-forge vcdat  
16.	cp ../scripts/setup_mac.sh build.sh  
17.	vi build.sh   
18.	more ../backend/requirements.txt   
19.	vi vcdat/meta.yaml   
20.	mv build.sh vcdat  
21.	conda build -c conda-forge vcdat  
22.	vi vcdat/meta.yaml   
23.	conda build -c conda-forge -c vcdat  
24.	vi vcdat/meta.yaml   
25.	conda build -c conda-forge -c uvcdat vcdat  
26.	conda build -c uvcdat/label/nightly -c conda-forge -c uvcdat vcdat  
27.	vi vcdat/meta.yaml   
28.	conda build -c uvcdat/label/nightly -c conda-forge -c uvcdat vcdat  
29.	vi vcdat/build.sh   
30.	fg  


