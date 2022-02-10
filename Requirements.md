# Requirements

- [System Specifications](#system-specifications)
- [Tips](#tips)    
  * [Windows](#windows)
  * [MacOS](#macos)  
  * [Linux](#linux)    


## System Specifications

The minimum suggested requirements for using Wave are:

- Operating System
  * Windows 7 64-Bit
  * Windows 10 64-Bit
  * MacOS
- RAM
  * 4 GB
- Storage
  * 1 GB
- Screen Resolution
  * Minimum 1024 x 768

## Tips
- The specifications should be adequate for file sizes up to 7 days, recording at 100Hz. 
- Whilst the above mentioned system specifications will suit the majority of processing needs, the larger the file, the more available resources are needed. If you find that the software is showing an error message when processing larger files it could be related to a lack of available memory. Please see the relevant sections below for your operating system.

***

### Windows

- Wave utilises RAM to handle large arrays whilst processing accelerometry data, particularly during the calibration stage. When running larger files, such as 14 day files, it is recommended to free up as much memory as possible. You can do this by monitoring the memory usage in windows Task Manager and closing unnecessary applications to free up the resource. 
  * [How to open Task Manager](https://www.howtogeek.com/66622/stupid-geek-tricks-6-ways-to-open-windows-task-manager/)
  * [Closing applications with Task Manager](https://www.windowscentral.com/how-identify-and-terminate-high-resource-processes-using-task-manager-windows-10)

- If you have followed the above but are still having problems then an alternative is to increase the virtual memory of your machine. Note that you need administrator privileges on your machine to do this. Virtual memory, also known as the swap file, uses part of your hard drive to effectively expand your RAM, allowing you to run more programs than it could otherwise handle. Microsoft recommends that you set virtual memory to be no less than 1.5 times and no more than 3 times the amount of RAM on your computer. 
  * [Virtual Memory Guide](https://www.windowscentral.com/how-change-virtual-memory-size-windows-10?amp)

***

### MacOS
- Wave utilises RAM to handle large arrays whilst processing accelerometry data, particularly during the calibration stage. When running larger files, such as 14 day files, it is recommended to free up as much memory as possible. You can do this by monitoring the memory usage in the Activity Monitor for Mac and closing unnecessary applications to free up the resource. 
- Mac should work to free up memory for all available tasks, but if further advice is needed to free up memory, please see the link below 
    * [Tips on increasing free RAM for Mac](https://www.macworld.co.uk/how-to/free-memory-ram-mac-3681038/)

***

### Linux
- Wave utilises RAM to handle large arrays whilst processing accelerometry data, particularly during the calibration stage. When running larger files, such as 14 day files, it is recommended to free up as much memory as possible. You can do this by monitoring the memory usage by following the steps in the link below:
    * [Monitoring memory usage Linux](https://phoenixnap.com/kb/linux-commands-check-memory-usage)
- If there does not seem to be enough memory available to process the larger files, increasing the virtual memory may help to do this.
    * [Increase Linux Virtual Memory](https://www.techwalla.com/articles/how-to-increase-virtual-memory-in-linux)
