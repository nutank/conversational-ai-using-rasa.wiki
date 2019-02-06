# 1. Install Python 3.6 
## Windows 

Download and install the executable for **version 3.6.5** from official website https://www.python.org/downloads/ . 
Please make sure tick the checkbox to “Add Python 3.6 to PATH” at the time of installing
Verify if python 3.6 got installed by going to command prompt and type


`> python --version `

Make sure this shows version 3.6.5

In case there was already a previous version of python on the system, the above would return a different version. 

To get python 3.6 working,
* Make sure that the newly installed python 3.6 was added in the PATH variable as follows. To check Hit Start, type “Advanced system settings,” and then select the “View advanced system settings” option. 
* In the “System Properties” window that opens, on the “Advanced” tab, click the “Environment Variables” button. * * Check if the newly installed path is present in the PATH variable. 

To start using the the new version of python, 
* fire up File Manager and head to the folder where you installed Python 3 (C:\Users\[username]\AppData\Local\Programs\Python\Python36 by default). 
* Make a copy of the “python.exe” file, and rename that copy (not the original) to “python3.exe”. 
* Open a new command prompt (the environmental variables refresh with each new command prompt you open), and type 


`> python3 --version`


## Linux

Reference - https://www.tecmint.com/install-python-in-ubuntu/ 

Install python using apt as shown below


$ sudo apt update
$ sudo apt install python3.6

To use/verify Python 3.6 installation, invoke the following command.

`$ python3.6`


# 2. Install pip 
## Windows 

Refer - https://programwithus.com/learn-to-code/Pip-and-virtualenv-on-Windows/ 

Usually Python3 comes with pip preinstalled. Check by typing in command prompt
`> pip --version`

If it does not point to python 3.6.5 version (due to multiple versions of python installed on the system) then uninstall existing pip. In command prompt type
> pip uninstall pip 

Now verify the install by checking the pip version
`> pip --version`



If it still doesn’t point to the correct version of python 3.6.5 then download get-pip.py bootstrapper from https://bootstrap.pypa.io/get-pip.py  and run

`> python3 get-pip.py`

Once you have pip installed,make sure it is upgraded to the latest version by running the following command

	`> python -m pip install --upgrade pip`

	OR in case you have multiple versions of python then run using python3 

	`> python3 -m pip install --upgrade pip` 




## Linux

Refer - https://gist.github.com/frfahim/73c0fad6350332cef7a653bcd762f08d 

Usually Python3 comes with pip preinstalled. Check by typing in command prompt

`$ pip --version`

If it doesn’t point to python 3.6.5 version (due to multiple versions of python installed on the system) then install pip for version 3 by running following command

`$ sudo apt-get install python3-pip`

Verify pip installation by checking version. It  would be pointing to python 3.6

`$ pip --version`





# 3. Install Virtualenv 
Refer - https://programwithus.com/learn-to-code/Pip-and-virtualenv-on-Windows 

virtualenv is a tool to create isolated Python environments. Virtualenv creates a folder which contains all the necessary executables to use the packages that a Python project would need.

## Windows 

Install virtualenv, In your Command Prompt enter:

`> pip install virtualenv`

Create a new folder where you would be setting up the project (In below example our folder is named “rasa” and is located at the Desktop). 

`> mkdir c:\Users\[username]\Desktop\rasa`

Go to that folder on the command prompt and create a virtual environment having the name “rasaenv” (or anything of your choice)

`> cd c:\Users\[username]\Desktop\rasa`


`> python3 -m venv rasaenv `

Activate the virtual environment by running following command (Assuming you are inside project folder “rasa”)

`> rasaenv\Scripts\activate.bat`

Once you have the virtual environment activated, you can go ahead and install any python dependencies for this project inside it.


To de-activate a virtual environment,

`> deactivate`

## Linux

Reference link - https://gist.github.com/frfahim/73c0fad6350332cef7a653bcd762f08d 

Install virtualenv using pip3 by running following shell command

`$ sudo pip3 install virtualenv`

Create a new folder where you would be setting up the project. Go to that folder on the terminal and create a virtual environment having the name “rasaenv” (or anything of your choice)

`$ python3.6 -m venv rasaenv`

 
Activate the virtual environment by running following command (Assuming you are inside project folder)

`$ source rasaenv/bin/activate`

Once you have the virtual environment activated, you can go ahead and install any python dependencies for this project inside it.

To de-activate a virtual environment,

`$ deactivate`




# 4. Install RASA stack

## Windows and Linux

Download this text file and place it inside the project folder where the virtual environment “rasaenv” is created.
Make sure virtual environment is activated before installing RASA dependencies. 
To activate the virtual environment, Go to the project folder in the command prompt/ terminal and activate the virtual environment “rasaenv” created previously.

For windows
`     > rasaenv\Scripts\activate.bat`

For Linux 
`     $ source rasaenv/bin/activate`


Once inside the virtualenv, run the following to install RASA dependencies

`> pip install -r requirements.txt`

This will install RASA nlu, RASA core and some other python dependencies.

 Install a spaCy English language model 

`> python -m spacy download en`

### Please note: _You may face issues installing RASA core or RASA NLU if you don’t have C++ compiler installed. _

_In case of **Windows**, this can be installed by installing C++ compiler tools and Windows SDK via Visual Studio. 

Simplest way to do so will be to:_
_Open Visual Studio._
_Choose File | New | Project | C++ and you will be prompted to install the necessary components._

_In case of **Ubuntu**, GCC is already installed. In case it is not you can do so by running following shell command:_
`sudo apt-get install gcc g++`

In case of **Mac**, 
`xcode-select --install` 

# 6. Install Git 
Reference - https://www.atlassian.com/git/tutorials/install-git 

## Windows 
Reference - https://www.atlassian.com/git/tutorials/install-git#windows 

1. Download the executable from the official site - https://git-scm.com/download/win 
2. Install from the downloaded executable


## Linux (Debian/Ubuntu) 
Reference -  https://www.atlassian.com/git/tutorials/install-git#linux 

1. From your shell, install Git using apt-get:

`$ sudo apt-get update`
`$ sudo apt-get install git`





# 5. Install nvm
## Windows 
Download NVM for windows from the following link: https://github.com/coreybutler/nvm-windows/releases/download/1.1.6/nvm-setup.zip
Extract the nvm-setup.exe file and run the setup
Change destination location to "C:\Program Files\nvm"
Click Next & Finish to complete the setup
Open cmd and type "nvm" to verify installation.If you get an output, the program is successfully installed.
If you get an error add the nvm path to environment variables. To do so:
 right click on the "Start", goto "system", click on "Advanced system settings" from the left pane, click on "Environment Variables...", under "System variables" double click on "Path" and Add ";c:\Program Files\nvm" to the end of the Variable value
Deleting the existing values of path can stop many programs from working. PLease do not delete the existing value. Add the path to the end of the value.
Start a new command prompt and type in "nvm" to check if it is working


## Linux

Open terminal and type

$ "wget -qO- https://raw.githubusercontent.com/creationix/nvm/v0.33.8/install.sh | bash"




# 6. Install NPM and Node.js

## Windows 

Close the cmd prompt, right click on the start and open "Command Prompt (Admin)"
Type in "nvm install latest" to install node.js and npm
Verify the installation by typing "npm" on the command prompt
Note: if you have a 64bit machine, u will have to go to the directory where node is installed and rename it from "node64" to "node"


## Linux

Type "nvm install node" on your terminal
Verify installation by typing “nvm”
