**Building and pushing vcs-widgets to NPM**

The vcs-widgets were built and pushed to the npm repo in the vcdat recipe build.sh file. 
This file is located in 
     projects/UV-CDAT/vcdat/vcdat
     vi conda-recipe/vcdat/build.sh
![](Screen Shot 2017-04-18 at 11.12.35 AM.png)


The following commands no longer have to be performed. 
    	       NPM 
1.	conda install –c conda-forge nodejs
2.	git clone git://github.com/GITHUB_USERNAME/vcs-widgets.git
3.	cd vcs-widgets
4.	npm install
5.	npm link
6.	npm publish (need npm admin)
