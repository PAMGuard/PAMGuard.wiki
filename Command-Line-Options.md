## Command Line Options

PAMGuard can be launched with a number of command line options which will control it's behaviour once running. 
Apart from the -v option to launch [PAMGuard Viewer Mode](https://www.pamguard.org/olhelp/overview/PamMasterHelp/docs/viewerMode.html) 
these are generally only needed for specialised operations, such as running with a watchdog, or are used by the batch processor module. 

Some of these are under development and may not be currently available or stable. 

| Option | Purpose |
| ------ | ------- |
| -v | run in Viewer mode |
| -m | run in mixed mode |
| -c | give the user a dialog with a choice to run in normal or viewer mode |
| -nogui | run without the graphical user interface |
| -debugout | additional debug output to console |
| -psf "*******" | launch with a specified psfx file "*******" (full path to psfx file, should be OK with spaces if enclosed in ""). The normal dialog where you select the psfx will not appear. |
| -port **** | open a UDP port **** (integer number) to receive UDP commands and status requests.|
| -wavfilefolder "****" | Set the folder of wav files for sound acquisition module and / or the sound recorder (it's very unlikely that you'll have both in the same configuration - the acquisition folder when reprocessing, the output recording folder when acquiring in real time)|
| -recording.Prefix "****" | Prefix for sound recorder output files, written before the file start date. |
| -binaryfolder "****" | Set the folder for binary file storage (will be created) |
| -databasefile "****" | Set the database name for storage (SQLite only, created automatically |
| -autostart | Processing will start automatically once modules are loaded |
| -autoexit | PAMGuard will exit as soon as processing of multiple files is complete |
| -reprocessoption | Tell PAMGuard what to do if there are existing data in the binary output or the database. Options are STARTNORMAL, CONTINUECURRENTFILE, CONTINUENEXTFILE, OVERWRITEALL, DONTSSTART |
| -multicast | Multicast addree and port for commands from the Batch Processor |
| -netSend.id1 | First id code for messaging between PAMGuard instances (e.g. to batch processor) |
| -netSend.id2 | Second id code for messaging between PAMGuard instances (e.g. to batch processor) |
| -scname | Name of the sound card to use, e.g. "Microphone (USB2.0 MIC)" |
| -scnumber | Number of the sound card to use, e.g. 0, 1, etc ... |
| -nmeaport | COM Port name for NMEA Acquisition, or auto to find NMEA data automatically |



Several commands are most sensibly used together, for instance if you launch PAMGuard without the GUI, you'll need to also set the -psf option and may also want to use the -port option to control PAMGuard via [[UDP commands|UDP-Commands]]. 
