The MacOS Command Line is to only be used if you cannot run the exe or use PyCharm to install wave. If you need to try the exe file first, please [Click here](https://github.com/Cobine/Wave/wiki/Setup) to navigate to instructions on running the exe.

**If you are comfortable using MacOS command line for the install please continue.**

- [Required Software](#required-software)
- [Downloading Wave](#downloading-wave)
- [MacOS Command Line install for Wave](#macos-command-line-install-for-wave)
- [Running Wave from MacOS Command Line](#running-wave-from-macos-command-line)
- [Deactivating the virtual environment](#deactivating-the-virtual-environment)

***

## Required Software
In order to install wave, the computer will need Python already installed. If it is not installed, please click the link below to install Python. Make sure to install the correct version for your operating system. 
- [Python](https://www.python.org/downloads)

***

## Downloading Wave
- Navigate to the Wave main page on Github [Click Here](https://github.com/Cobine/Wave)
- Click "Code" (in green) and the "Download Zip"
    * This should download Wave to your downloads folder
- move the zip file to the main study folder
- unzip the folder leaving it called "Wave-main"
   * Make sure when unzipping it does not leave a further "wave-main" folder as a sub folder (as the rest of the instructions are for just one level of subfolders)

***

## MacOS Command Line install for Wave

- Within MacOS navigate to the study folder containing the previous download

- Open up a new terminal at the folder level
    * Select the project folder, right click on it and go to services
    * within services, click "New Terminal at Folder" to open a new terminal window
    * This will open a a new terminal at the study level folder (to save a lot of navigation)

- Install the python package 'virtualenv' to allow creation of a virtual environment
    * pip install virtualenv
    * This with some Mac machines this might not work first time round due to a pip issue. If that is the case try running the line "sudo pip3 install --upgrade pip"
        + This will force the machine to install the latest version of pip.
        + Once this is complete, try running the pip install virtualenv command again.

```python
pip install virtualenv
```

![MacVEInstall](https://github.com/Cobine/Wave/blob/main/Images/SetUp_Images/Mac_PipVEInstall.png)

```python
sudo pip3 install --upgrade pip
```

![MacSudoPip](https://github.com/Cobine/Wave/blob/main/Images/SetUp_Images/Mac_SudoPipInstall.png)

- Create a virtual environment by typing "virtualenv venv" and pressing enter
```python
virtualenv venv
```

![MacVECreate](https://github.com/Cobine/Wave/blob/main/Images/SetUp_Images/Mac_CreateVE.png)

- activate the virtual environment by typing "source venv/bin/activate" and pressing enter
```python
source venv/bin/activate
```
- This will display (venv) before the next entry line

![MacVEActivate](https://github.com/Cobine/Wave/blob/main/Images/SetUp_Images/Mac_ActivateVE.png)

- Change directory to the downloaded Wave folder in the main study directory
    * If following these instructions this should you should already be in the main study folder so can run the line "cd Wave-main/Wave_Software"

```python
cd Wave-main/Wave_Software
```

![MacCdToSoftware](https://github.com/Cobine/Wave/blob/main/Images/SetUp_Images/Mac_CdToSoftware.png)

- All packages needed are noted within a requirements text file that was downloaded in the wave folders. To install these packages type "pip install –r requirements.txt"
    * This could take up to 20-30 minutes to install the all the packages needed

```python
pip install –r requirements.txt
```

![MacInstallRequirments](https://github.com/Cobine/Wave/blob/main/Images/SetUp_Images/Mac_PipInstallRequirements.png)

- Once the line ending with the ">" re-appears Wave will be installed.

**At this point everything that needs installing has been installed and should not need to be run again.**

*** 

## Running Wave from MacOS Command Line

- Staying within the same folder, In the command line type _python run.py_ and press enter

```python
python run.py
```

![RunningMacWave](https://github.com/Cobine/Wave/blob/main/Images/SetUp_Images/Mac_RunWave.png)

- From this point, after 1-2 minutes, wave should open.
- See [User Guide](https://github.com/Cobine/Wave/wiki/Setup) on how to run wave

![MacWaveHomeScreen](https://github.com/Cobine/Wave/blob/main/Images/SetUp_Images/Mac_WaveSoftware.png)

***

## Deactivating the virtual environment

- Once finished in the running Wave in the command line, change directory back to the venv folder and type **source venv/bin/deactivate** and press enter.
   * venv will then disappear from the beginning of the folder path
- Once the input line appears with (venv) removed from the beginning you have deactivated the virtual environment.  

```python
cd ..\..\venv
source venv/bin/deactivate
```
