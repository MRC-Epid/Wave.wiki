# FAQ

- [What data formats does Wave accept?](#what-data-formats-does-wave-accept)
- [Do I need a high-specification PC to process files?](#do-i-need-a-high-specification-pc-to-process-files)  
- [What size files can I process?](#what-size-files-can-i-process)    
- [Can I process multiple files from a project using Wave?](#can-i-process-multiple-files-from-a-project-using-wave)
- [Why is there a requirement for screen resolution?](#why-is-there-a-requirement-for-screen-resolution)
- [Why does my file say 'Error' when processing?](#why-does-my-file-say-error-when-processing)


## What data formats does Wave accept?

Wave currently accepts either **_.bin_** or **_.cwa_** data formats.

## Do I need a high-specification PC to process files?
   
Wave is designed to be compatible with laptops and computers.  Please see the [requirements](https://github.com/MRC-Epid/Wave/wiki/Requirements#system-specifications) page for further information on the system specifications.  

## What size files can I process?

The most fundamental system requirement is RAM, as Wave saves on CPU performance by using large matrices and stores these in the RAM. However, the smaller the data files the less this requirement becomes. The size of your file is dictated by the frequency of the device and the number of days of measurement. A 14 day measurement at 100 Hz will generate a large, 300 Mb, file although there are differences in size between GENEactiv and Axivity files due to how the data is written. Wave has been designed to process files up to this size using the minimum specifications. 

## Can I process multiple files from a project using Wave?

Yes, Wave has the ability to load multiple files into the software for processing. The processing will be automatically carried out sequentially if multiple files are selected. Please see the [User Guide](https://github.com/MRC-Epid/Wave/wiki/User-Guide) for further information on loading multiple files.

## Why is there a requirement for screen resolution?   

The software automatically adjusts to different screen sizes/resolutions for optimal viewing. However, there is a minimum requirement for screen resolution as below which, certain functions in the software are not visible. If you are unable to view the loaded files in the software, navigate to your PC display settings. Under Scale and Layout, change the size of text to a smaller percentage e.g. 100%. The display resolution can also be altered to resolve.   

## Why does my file say 'Error' when processing?