The Windows Command Line is to only be used if you cannot run the exe or use PyCharm to install wave. If you need to try the exe file first, please [Click here](https://github.com/Cobine/Wave/wiki/Setup) to navigate to instructions on running the exe.

**If you are comfortable using windows command line for the install please continue.**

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

## Windows Command Line install for Wave

- Within Windows navigate to the study folder containing the previous download

![4.1_WndwCmdLine](https://github.com/MRC-Epid/Wave/blob/main/Images/SetUp_Images/WIN_Folder1.JPG)

- Type cmd into the address bar and press enter
    * This will open a command line at the study level folder

![4.2_WndwCmdLine_cmd](https://github.com/MRC-Epid/Wave/blob/main/Images/SetUp_Images/WIN_Folder2.JPG)

- Type **python -m venv env** and press enter to create a python virtual environment

```python
python -m venv env
```

![CreateVE](https://github.com/MRC-Epid/Wave/blob/main/Images/SetUp_Images/WIN_env1.JPG)

- Change directory to the newly created environment folder (env)  

```python
cd env
```

![ChaneToVE](https://github.com/MRC-Epid/Wave/blob/main/Images/SetUp_Images/WIN_env2.JPG)

- Once in type Scripts\activate to activate the virtual environment
    * **(env)** will appear before the folder path in the window once activated

```python
Scripts\activate
```

![ActivateVE](https://github.com/MRC-Epid/Wave/blob/main/Images/SetUp_Images/WIN_env3.JPG)

- Change directory to the downloaded Wave-main folder
    * As this has been placed within the main study folder (where the virtual environment has been set up), type **cd ..\wave-main\Wave_Software"**
    * Press enter

```
cd ..\wave-main\Wave_Software
```

![ChangeToWaveSoftware](https://github.com/MRC-Epid/Wave/blob/main/Images/SetUp_Images/WIN_env5.JPG)

- Install all the python packages to the virtual environment by typing **pip install –r requirements.txt**
   * All packages needed are detailed in the requirements text file which was downloaded in the wave zip
   * This should take up to 20-30 minutes to install the all the packages needed

```python
pip install –r requirements.txt
```

![InstallRequirements](https://github.com/MRC-Epid/Wave/blob/main/Images/SetUp_Images/WIN_env6.JPG)

- Once the line ending with the ">" re-appears Wave will be installed.

**At this point everything that needs installing has been installed and should not need to be run again.**

***

## Running Wave from Windows Command Line

- Staying within the same folder, In the windows command line type _python run.py_ and press enter

```python
python run.py
```
![RunningWindowsWave](https://github.com/Cobine/Wave/blob/main/Images/SetUp_Images/WIN_runpy.JPG)

- From this point, after 1-2 minutes, wave should open.
- See [User Guide](https://github.com/MRC-Epid/Wave/wiki/Setup) on how to run wave

![WaveHomeScreen](https://github.com/MRC-Epid/Wave/blob/main/Images/Basic_User_Screenshots/1.0_WaveHomeScreen.png)

***

## Deactivating the virtual environment

- Once finished in the running Wave in the command line, change directory back to the env folder and type **Scripts\deactivate** and press enter.
   * env will then disappear from the beginning of the folder path
- Once the input line appears with (env) removed from the beginning you have deactivated the virtual environment.  

```python
cd ..\..\env
Scripts\deactivate
```

![deactivate virtual env](https://github.com/MRC-Epid/Wave/blob/main/Images/SetUp_Images/WIN_deactivate.JPG)
