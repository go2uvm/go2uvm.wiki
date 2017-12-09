It is important to appreciate that Go2UVM is not a simple script to generate skeleton code – while such a code generator is indeed part of Go2UVM (called “apps”), Go2UVM contains additional SystemVerilog code extended from standard UVM to add missing features, make existing features easy-to-adopt etc. 

Hence to extract the maximum productivity out of Go2UVM a quick installation (one-time) is necessary. 

Download the latest Go2UVM package from www.go2uvm.org 

Let’s say you’ve chosen to download the 2017.07 release as a file named: VW_GO2UVM_2017.07.tgz

UNIX/Linux systems:

•	Step1: First untar the package: Use command:

tar xvfz VW_GO2UVM_2017.07.tgz

The above command should create a directory named:

VW_GO2UVM_Pkg_2017.07

•	Step2: Change directory to VW_GO2UVM_2017.07

cd VW_GO2UVM_2017.07

•	Step3: Set ENV variable VW_GO2UVM_HOME  

CSH/TCSH:

Add the following line to $HOME/.tcshrc


	setenv VW_GO2UVM_HOME /home/srini/proj/VW_GO2UVM_2017.07 

You may use the setup.csh provided inside the package to verify the integrity and contents 



	source setup.csh 

KSH/Bourne-Shell: 



Add the following line to $HOME/.kshrc


	export VW_GO2UVM_HOME=/home/srini/proj/VW_GO2UVM_2017.07 

	You may use the setup.ksh provided inside the package to verify the integrity and contents 


	./setup.ksh


On a successful installation you should see message such as below:



