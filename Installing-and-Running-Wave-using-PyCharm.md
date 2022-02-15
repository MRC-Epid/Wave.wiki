# PyCharm install for Wave
PyCharm is the chosen software within the MRC Epidemiology unit used for command line work. It is a free software which can be installed on Windows or Linux machines. For those not familiar with command line work, PyCharm simplifies the process. The following Steps need to be completed to install and run Wave using PyCharm:

- [Required Software](#required-software)
- [Downloading Wave](#downloading-wave)
- [Setting up virtual environment using PyCharm](#setting-up-virtual-environment-using-pycharm)
- [Installing Wave with PyCharm](#installing-wave-with-pycharm)
- [Running Wave from PyCharm](#running-wave-from-pycharm)

***

## Required Software
In order to install Wave (wave PyCharm) the computer will need both Python and PyCharm (community - free edition) already installed. If they are not installed, please click the links below to install them. Make sure to install the correct version for your operating system. It is recommended to download Python 3.6 or 3.7. Future versions may be incompatible, although will be tested as they are released. 
- [Python](https://www.python.org/downloads)
- [PyCharm - Community edition](https://www.jetbrains.com/pycharm/download/#section=windows)

***

## Downloading Wave
- Navigate to the Wave main page on Github [Click Here](https://github.com/MRC-Epid/Wave/)
- Click "Code" (in green) and the "Download Zip"
    * This should download Wave to your downloads folder
- move the zip file to the study folder that needs processing
- unzip the folder leaving it called "Wave-main"
   * Make sure when unzipping it does not leave a further "wave-main" folder as a sub folder (as the rest of the instructions are for just one level of subfolders)

***

## Setting up virtual environment using PyCharm
- Open PyCharm
- Create a new project passing it the top level folder path of the project

![Creating new environment image](https://github.com/MRC-Epid/Wave/blob/main/Images/SetUp_Images/PyCharm_NewProject1_1.JPG)

- Whilst creating the project make sure to follow the settings as shown in the image below (please note, your version of python my be different to that of the image).
- This will inherit the location of the main folder
- Create a new virtual environment (so all packages can be set to the requirements.txt file settings)
- Leave python version as default 
- Untick create a main.py

![Pycharm settings](https://github.com/MRC-Epid/Wave/blob/main/Images/SetUp_Images/PyCharm_NewProject2.JPG)

- Once done click "Create", then "create from existing sources" (may not be seen if brand new project) and choose "This window"
- This will take a few minutes for all to be set up to complete

![Pycharm existing settings](https://github.com/MRC-Epid/Wave/Wave/blob/main/Images/SetUp_Images/PyCharm_NewProject3.JPG)

- The new project is ready to run when the folder path can be seen on the left of PyCharm.

***

## Installing Wave with PyCharm

- Click Terminal (button left hand corner). This will open the project folder which has just been specified.

![Pycharm New Terminal](https://github.com/MRC-Epid/Wave/Wave/blob/main/Images/SetUp_Images/PyCharm_NewProject4.jpg)

- Change directory to the Wave_Software folder (which is found within wave-main folder)

```python
cd ./wave-main/Wave_Software
```

![Wave Folder](https://github.com/MRC-Epid/Wave/Wave/blob/main/Images/SetUp_Images/PyCharm_WaveInstall1.JPG)

- Type **"pip install -r requirements.txt"**.
    * This could take up to 20-30 minutes depending on your own PC.
    * The requirements file contains every package (including pampro) to be able to run Wave correctly. This is why the install can take a while to complete.

```python
pip install -r requirements.txt
```

![Requirements.txt](https://github.com/MRC-Epid/Wave/Wave/blob/main/Images/SetUp_Images/PyCharm_WaveInstall2.JPG)

- Everything is complete when the original line ending with ">" can be seen.

**At this point everything that needs installing has been installed and should not need to be run again for this project.**

***

## Running Wave from PyCharm

- Staying within the same folder, In the terminal type _python run.py_ and press enter

```python
python run.py
```

![RunWave](https://github.com/MRC-Epid/Wave/Wave/blob/main/Images/SetUp_Images/PyCharm_WaveInstall3.JPG)

- From this point, after 1-2 minutes, wave should open.
- See [User Guide](https://github.com/Cobine/Wave/wiki/User-Guide) on how to run wave

![WaveHomeScreen](https://github.com/MRC-Epid/Wave/Wave/blob/main/Images/SetUp_Images/RunWave_4.png)