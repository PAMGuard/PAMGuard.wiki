## UDP and Terminal commands to PAMGuard

Terminal commands and UDP commands are the same and can be entered at the terminal or can be sent via UDP if PAMGuard
is launched with the -port #### [[command line options|Command-Line-Options]].

Commands are all in plain text format and will also all return a response in plain text. If the command is issued from the terminal
the reply will display in the terminal. If sent via UDP, the sending software should read the network socket to retrieve the returned
datatgram. 

Some commands require no additional arguments, others require arguments and may also require a module type and a module name. In these instances wild card characters (*) can be used and the command will be sent to all modules satisfying those matches. In many instances, this will not make sense if a particular command is sent to an inappropriate module. 

As with the [command line options](command-line-options), these are generally only needed for specialised operations, such as running with a watchdog, or are used by the batch processor module.

List of Commands

| Command | Purpose | Options / additional parameters | 
| ------- | ------- | ----------------------------    |
| help |  Gets a list of available commands| |
| start | starts processing | |
| stop | stops processing |
| ping | returns 'ping' (to check the UDP port is working) |
| status | Gets the status of PAMGuard as an integer where 0=Idle; 1=Running; 3=Stalled (something is wrong and no data are being acquired);  4=Initialising (still setting up - wait a couple of seconds and try again) |
| summary | Gets summary information from all PAMGuard modules. This is only implemented for some modules and returns information such as summary counts of number of detections. Where detection counts are returned, the counts will be cleared prior to the next call |
| summarypeek | As summary, but does not clear detection counts | |
| exit | exits PAMGuard (issue a stop first and saves the current configuration) |  |
| exitnosave | exits PAMGuard (issue a stop, but don't save the configuration) |  |
| kill | try to stop and exit PAMGuard, not waiting for any checks on systems shutting down correctly. However, if you get to this point, where things aren't responding correctly, it's quite possible kill won't work either | | 
| tellmodule | send a command or request specific information from a module | Module type, Module name (or wild cards) and other optional commands to the specified module |
| getxmlsettings | Retrieve module configuration in xml format | Module type, Module name (or wild cards) |
| setxmlsettings | Set XML settings for a module. Note that the format has to be exactly right, so you'll only ever use this with xml previously retrieved using getxmlsettings, e.g. a workflow might be to retrieve settings, modify one or two parameters (e.g. a detection threshold) in the xml document, set the xml back. Note that updated settings will be saved in the psfx file next time PAMGuard exits. | Module type, Module name (or wild cards), xml string |


### tellmodule implementations
(Expanding as more functionality is added)

| Module | Command | Options | Purpose |
| -----  | ------- | ------- | ------- |
| Data Acquisition | gettimeinfo | none | Gets a string of information of PC clock time and ADC counts |
| Sound Recorder | start, stop, startbuffered, cycle | none | start / stop recording, start recording with buffer, start predefined recording cycle |
| Sound Recorder | outputfolder | folder name | Set a new folder name for the storage of sound recordings |




### xml settings 
These are not documented, you should retrieve settings with getxmlsettings and work it out. You'll find that most have a reasonably obvious parameter names and that the numbers you see relate reasonably obviously to parameters available through the PAMGuard GUI. 

Also note that these xml configurations do not necessarily contain every parameter used by PAMGuard. Depending on the code for specific parameter objects within PAMGuard, it may be necessary to add a few lines of code to expose 'private' parameters or those held within more complex objects within objects (e.g. list of classifier settings). 



