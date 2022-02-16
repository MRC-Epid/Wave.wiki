# [User guide for Wave](#user-guide-for-wave)
  * [1. Opening the Software](#1-opening-the-software)
  * [2. Home Screen](#2-home-screen)
  * [3. Loading Files](#3-loading-files)
  * [4. Load Output folder](#4-load-output-folder)
  * [5. Output Settings](#5-output-settings)
  * [6. Additional Settings](#6-additional-settings)
  * [7. Selecting files](#7-selecting-files)
  * [8. Processing files](#8-processing-files)
  * [9. Data Dictionary](#9-data-dictionary)

---

## 1. Opening the Software    
To open the software, double click the Wave.exe file if downloaded from [here](https://github.com/MRC-Epid/Wave/releases). It may take a couple of minutes before it opens.   
Alternatively, to install and run Wave using Pycharm, click [here](https://github.com/Cobine/Wave/wiki/Installing-and-Running-Wave-using-PyCharm) for instructions. 
  
Once the software is open for the first time, it is advised to run a test file to check the software is working on your machine. Please see information on the [Example files](https://github.com/Cobine/Wave/wiki/Examples) page to download the test files.   

***
   
## 2. Home Screen
The home screen can be broken down into 3 sections:  
**1. Files:** section for loading files and setting the output folder  
**2. Output Settings:** section to toggle between file types and edit the settings for the results  
**3. Processing:** section to display the loaded files, select files, submit the processing and display the status of processing files  

![](https://github.com/MRC-Epid/Wave/blob/main/Images/Basic_User_Screenshots/UserGuide_NewImages_V1.1.0/1.0_WaveHomeScreen.png)

***
  
## 3. Loading Files   
Files can be loaded by two methods; 1) browsing that allows for single and multiple file selection (preferred method) and 2) entering the path and filename allowing single file selection.     
  
**Method 1: Browse (single and multiple file selection)**     

![](https://github.com/Cobine/Wave/blob/main/Images/Basic_User_Screenshots/2.0_Loadfiles.png)   
- Use the 'Browse' button to open a dialog box and select either one or multiple files so they appear in the 'File name:' box.  

![](https://github.com/Cobine/Wave/blob/main/Images/Basic_User_Screenshots/2.1_Loadfiles.png)   
- Click 'Open' to confirm the file selection. This will populate the file list under the Processing > Data tab.  

![](https://github.com/Cobine/Wave/blob/main/Images/Basic_User_Screenshots/2.2_Loadfiles.png)   
  
**Method 2: Entering path and filename (single file selection)**  
If you cannot browse for the data files, you can type the following in:   
- Enter the full path, including filename and extension (e.g. .cwa or .bin), into the Data Files: dialog box and click submit.  
- This will populate the file under the Processing > Data tab. Only one file at a time may be accepted using this method.  
   
***
  
## 4. Load Output folder    
- Select the Output Folder browse button.
      
![](https://github.com/Cobine/Wave/blob/main/Images/Basic_User_Screenshots/3.0_Output_Folder.png) 
  
- Navigate to the desired folder and click 'Select folder'
 
![](https://github.com/Cobine/Wave/blob/main/Images/Basic_User_Screenshots/3.1_Output_Folder.png)  
  
- This will populate the 'Output Folder' box at the top of the screen with the selected folder. In order to save the folder as the output location click 'Submit' and 'OK' in the pop up window.
       
![](https://github.com/Cobine/Wave/blob/main/Images/Basic_User_Screenshots/3.2_Output_Folder_Head.png)   

- A pop up box will open to confirm the location. Ensure this is where you want to just double check the output location is correct.

![](https://github.com/Cobine/Wave/blob/main/Images/Basic_User_Screenshots/3.3_Output_Folder_Confirm.png)    

- The output folder will then appear at the bottom of the software, beneath the processing box

![](https://github.com/MRC-Epid/Wave/blob/main/Images/Basic_User_Screenshots/UserGuide_NewImages_V1.1.0/3.4_Output_Folder_Bottom.png)   

***   
   
##  5. Output Settings
There are three areas to the output settings in Wave; Monitor type, Output Resolution and Output Variables. Each can be edited as outlined below.   

- **Monitor Type**
   * The initial configuration is for Axivity, but this can toggled easily between to set the file type for processing.
  
- **Output Resolution (in minutes)**  
    * More resolutions are supported and can be added by double clicking in the resolution box and typing the desired resolution for the output (in minutes).
    * Resolutions can also be removed by double clicking on the specific resolution until you can type to remove the number of minutes.
  
- **Output Variables**
    * These can be toggled with a checkbox if you wish to edit which variables are included in the output.    
    * Use the scroll bar to view all options.
  
![](https://github.com/Cobine/Wave/blob/main/Images/Basic_User_Screenshots/6.0a_Settings_Statistics.png)   
  
***
  
## 6. Additional Settings    
- To create a new template in order to edit additional settings, click 'View' at the top of the page and 'Settings'.  The following settings window will open:  
  
![](https://github.com/MRC-Epid/Wave/blob/main/Images/Basic_User_Screenshots/UserGuide_NewImages_V1.1.0/6.0_Additional_Settings_Homepage.png)   

- **Adding a new Template**   
To create a new template, click in the 'Template Options' box and type the new template name. Click 'Add'.   
     
![](https://github.com/MRC-Epid/Wave/blob/main/Images/Basic_User_Screenshots/UserGuide_NewImages_V1.1.0/6.1_Additional_Settings_NewTemplate.png)   

The new template name will appear in the 'Templates' drop down menu and the settings will no longer be greyed out so can now be edited.   
   
![](https://github.com/MRC-Epid/Wave/blob/main/Images/Basic_User_Screenshots/UserGuide_NewImages_V1.1.0/6.2_Additional_Settings_NewTemplateEdit.png)   
   
     
- **Statistics**  
   * **Processing Epoch (seconds):** The epoch at which the raw data is processed can be edited by clicking and typing in the 'Processing Epoch' box.
   * **Noise Cutoff (milli-g):** The threshold set for still bout detection can be edited by clicking and typing in the 'Noise Cutoff' box.  
  
- **Plotting**   
    * Plotting can be switched on and off by toggling between 'Enabled' (to output plots) and 'Disabled' (to stop outputting plots).  
    * Additional epochs at which the plots are outputted can be added by double clicking in the 'Epoch' box and typing the desired epoch (in minutes).  
    * Plotting epochs can also be removed by double clicking on the specific epoch until you can type to remove the number of minutes.  
  
- **Thresholds**  
    * The thresholds are designed to generate intensity variables, based on the defined lists. It will give a variable representing the proportion of time spent above the Start point, then produce a variable for each increment until it reaches the Stop Point. 
        + For example, for the default first list, it will give the proportion of time spent above 1mg, 2mg, 3mg, 4mg and 5mg as it is working at increments of 1.
    * The threshold categories can be edited by clicking and typing in the 'Start Point', 'End Point' and 'Increment' boxes or alternatively, using the up and down arrows to alter the numbers.     
    

- **Save changes:** 
    * Save any changes made to the template by clicking 'Save' and 'OK' in the pop up window.     
     
![](https://github.com/MRC-Epid/Wave/blob/main/Images/Basic_User_Screenshots/UserGuide_NewImages_V1.1.0/6.3_Additional_Settings_NewTemplateSave1.png) ![](https://github.com/MRC-Epid/Wave/blob/main/Images/Basic_User_Screenshots/UserGuide_NewImages_V1.1.0/6.3_Additional_Settings_NewTemplateSave2.png)  
   
- **Use template (additional settings):**   
    * To use the selected template for processing files, click 'Submit' and 'OK' in the pop up window. Then close the additional settings window.      
![](https://github.com/MRC-Epid/Wave/blob/main/Images/Basic_User_Screenshots/UserGuide_NewImages_V1.1.0/6.4_Additional_Settings_NewTemplateSubmit1.png) ![](https://github.com/MRC-Epid/Wave/blob/main/Images/Basic_User_Screenshots/UserGuide_NewImages_V1.1.0/6.4_Additional_Settings_NewTemplateSubmit2.png)   
   
- **Default settings:** 
    * To change the settings back to the default, use the drop down option in the 'Templates' box to select 'Default'. Click 'Submit' and then 'OK' in the pop up window to use the default for processing files.    
   
***
   
## 7. Selecting files    
Files to be processed can be selected by two methods;  
  
- 7.1 individually checking the box next to the file name and path
     
![](https://github.com/Cobine/Wave/blob/main/Images/Basic_User_Screenshots/4.0_Selecting_Files.png)   
  
- 7.2 clicking the 'Select all' button to select all of the files that have been loaded
    
![](https://github.com/MRC-Epid/Wave/blob/main/Images/Basic_User_Screenshots/UserGuide_NewImages_V1.1.0/4.1_Selecting_Files_update.png)   
  
- Use the 'Clear selection' button to remove all the selected files
     
![](https://github.com/MRC-Epid/Wave/blob/main/Images/Basic_User_Screenshots/UserGuide_NewImages_V1.1.0/4.2_Selecting_Files_update.png)   
   
***
   
## 8. Processing files    
- When the files to process have been selected, and results folder confirmed, select 'Run' at the bottom of the page to start the processing and 'OK' in the pop up window.     
  
![](https://github.com/MRC-Epid/Wave/blob/main/Images/Basic_User_Screenshots/UserGuide_NewImages_V1.1.0/8.0_Processing_Files.png) ![](https://github.com/Cobine/Wave/blob/main/Images/Basic_User_Screenshots/5.2.3_Processing_Files.png)
  
- Click on the 'Status' tab to check the progress of the processing. The file(s) will display as *'Pending'*, *'Running'*, *'Complete'* or *'Error'* in the progress column.**     
    * **Pending:** the file is queued for processing  
    * **Running:** the file is currently being processed  
    * **Complete:** the file has finished processing and any outputs will be in the folder displayed under the 'Output' column.  
    * **Error:** the file has ran into an error whilst processing. The software will move onto the next file.   
   
- The folderpath of the data file and output results folder will be displayed. The folderpath can be copied and pasted should you wish to use this method to navigate to the output folder, for example.  
   
![](https://github.com/Cobine/Wave/blob/main/Images/Basic_User_Screenshots/5.1a_Processing_Files.png)   

  
- The status bar at the bottom of the status window summaries the current state of Wave. 
    * E.g. 
    > * the number of files currently being processed by the software: *'Processing: 1 of 1'*
    > * status as ready to process: *'Not Processing'*

![](https://github.com/Cobine/Wave/blob/main/Images/Basic_User_Screenshots/5.2.1_Processing_Files.png) 
    
   
**Cancelling a process**     
- It is possible to cancel the processing of files. In the 'Status' tab, click 'Stop' at the bottom of the Status page to cancel the files that are currently being processed and those queued for processing.    

![](https://github.com/Cobine/Wave/blob/main/Images/Basic_User_Screenshots/8.4.1_Stop_Process.png)   

- Click 'Yes' to confirm you want to stop the processing. It may take a few seconds for the process to quit and update status in the page.      

![](https://github.com/Cobine/Wave/blob/main/Images/Basic_User_Screenshots/8.4.2_Stop_Process.png)   

- The status will then appear as 'Cancelled' in the Progress column.   

![](https://github.com/Cobine/Wave/blob/main/Images/Basic_User_Screenshots/8.4.3_Stop_Process.png)   
   
     
**NOTE:** to add more data files, follow section '3. Loading Files' again and return to the 'Data' tab to confirm they have populated in the window.   

***
 
## 9. Data Dictionary  
  
- A data dictionary for the outputted variables can be viewed by selecting ‘View’ and ‘Data Dictionary’.  The following window will appear:
   
![](https://github.com/Cobine/Wave/blob/main/Images/Basic_User_Screenshots/8.0a_Data_Dictionary_Homepage.png)
    
- Use the ‘Filter pattern’ box to type and search through variable names, variable examples or variable descriptions.
    
![](https://github.com/Cobine/Wave/blob/main/Images/Basic_User_Screenshots/8.1_Data_Dictionary_Filter.png)
  
- Use the ‘Filter syntax’ drop down box to sort by:   
    * **Regular expression:** Regular expressions, also known as regexes or regex patterns, are essentially a tiny, highly specialized programming language. Using this language, you specify the rules for the set of possible strings that you want to match. You can extract information from any string data by searching through text to find what you need.  
        + Example: 
    * **Wildcard:** Use wildcard to locate a specific item when you can't remember exactly how it is spelled. Wildcards are special characters that can stand in for unknown characters.    
        + Example: if the filter contains temp. and you specify to make the search case insensitive, the regular expression contains the wildcard (.) and repeat (*) special characters, indicating you want to find strings that start with temp followed by any string of characters. Messages containing either 'temperature' or 'temporary' are matched.
    * **Fixed string:** Most filtering can be done with a fixed string, which uses the letters and characters to simply match themselves in the data dictionary.    
        + Example: the fixed string 'test' will match the string 'test' exactly. You can enable a case-insensitive mode that would let this fixed string match Test or TEST as well. But this would not return testing.
         
- Use the ‘Filter column’ drop down box to change between sorting by either ‘Variable’, ‘Example’ or ‘Description’.  
   
![](https://github.com/Cobine/Wave/blob/main/Images/Basic_User_Screenshots/8.2_Data_Dictionary_Filter.png)    
    
- Case sensitive filter and case sensitive sorting can be toggled on and off by checking and unchecking the boxes. 
  
![](https://github.com/Cobine/Wave/blob/main/Images/Basic_User_Screenshots/8.3_Data_Dictionary_CaseSensitive.png)
