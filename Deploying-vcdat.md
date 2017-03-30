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
29.	vi vcdat/meta.yaml   
30.	vi vcdat/build.sh   
31.	conda build -c uvcdat/label/nightly -c conda-forge -c uvcdat vcdat  



The next two comands will show how to upload the conda package to my anaconda user account. My username is samuel3.

30.	binstar config --set verify_ssl False
31.	anaconda upload /Users/samuel3/anaconda/conda-bld/osx-64/vcdat-0.1-py27_0.tar.bz2 -u samuel3 



Next following commands test that I can create and use vCDAT build. 

30.	conda create -n vdat_test -c uvcdat/label/nightly -c conda-forge -c uvcdat -c samuel3 vcdat
31.	source activate vdat_test
32.	cd ..
33.	cd frontend/
34.	cd ..
35.	tar tvf ~/anaconda/pkgs/vcdat-0.1-py27_0.tar.bz2 
36.	ls
37.	cd ..
38.	ls
39.	cd UV-CDAT/
40.	npm -v
41.	ls
42.	cd vcs-widgets/
43.	cp -r ../vcdat/conda-recipe .
44.	git status
45.	cd conda-recipe/
46.	mv vcdat vcs-widgets
47.	cd vcs-widgets/
48.	vi meta.yaml 
49.	 ..
50.	cd ..
51.	conda build -c conda-forge vcs-widgets
52.	vi vcs-widgets/build.sh 
53.	conda build -c conda-forge vcs-widgets
54.	tar tvf  /Users/samuel3/anaconda/conda-bld/osx-64/vcs-widgets-0.1-py27_0.tar.bz2
55.	cd ..
56.	 ll
57.	cd ..
58.	ll
59.	cd vcdat
60.	ll
61.	conda create -n testit -c uvcdat/label/nightly -c conda-forge -c uvcdat vcs
62.	conda create -n testit -c uvcdat/label/nightly -c conda-forge  vcs
63.	conda create -n testit -c uvcdat/label/nightly -c conda-forge -c uvcdat  vcs
64.	conda create -n testit -c uvcdat/label/nightly -c conda-forge -c uvcdat  "vcs>2017"
65.	conda create -n testit -c uvcdat/label/nightly -c conda-forge -c uvcdat  "vcs >2017"
66.	conda create -n testit -c uvcdat/label/nightly -c conda-forge -c uvcdat  vcs
67.	source activate testit
68.	./conda-recipe/vcdat/build.sh 
69.	ll -rt
70.	4 vcdat
71.	which vcdat
72.	pwd
73.	./scripts/setup_mac.sh 
74.	ll -rt
75.	vcdat
76.	cd ..
77.	ll
78.	mkdir Sam
79.	cd Sam
80.	tar xvf ~/Downloads/vcdat-0.0.2-py_0.tar.bz2 
81.	more info/recipe/build.sh
82.	ll
83.	cd ..
84.	ll
85.	cd vcdat/conda-recipe/vcdat/
86.	vi build.sh 
87.	cd ..
88.	conda build  -c conda-forge  vcdat
89.	anaconda upload --force /Users/samuel3/anaconda/conda-bld/osx-64/vcdat-0.1-py27_0.tar.bz2 -u samuel3 
90.	conda create -n vcdat_test -c uvcdat/label/nightly -c conda-forge -c uvcdat -c samuel3 vcdat
91.	source activate vcdat_test
92.	vcdat
93.	bg
94.	 vcs_download_sample_data 









