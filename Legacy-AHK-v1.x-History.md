## History of previous version of AHK scripts. 
This version can be found at https://github.com/hgaibor/AutoHotkey-HGE-Scripts however the repo will be archived soon.

 ### 2023-09-18
  - NEW: Created new `ProcessRegExReplaceText_X([optional ID or Label])`. It will allow to create unlimited slots to set RegEx-based rules to replace characters or text with another determined variable. Similarly to folder slots, user-defined labels can be used. Slots this function will be defined at the `[RegExReplaceText_X] section`
  - Reformated `ProcessFolderSlot_X()` --> `ProcessFolderSlot_X([optional ID or Label])` funtion to allow direct calling to specific ID or label to map a specific slot into a direct hotkey if desired
  - Code reformatting to allow re-usage of _input hook_ functions
  - Update this history text for previous commits
  - Code cleaning and minor corrections
 
 ### 2023-01-05
 - Fix `ProcessFolderSlotX` related functions
 - FIXED: `ProcessFolderSlot_X_ValidateData` failed silently if the path to the folder present at the .ini directory was invalid. Now it will show an error if the base path was not found
 - Minor usage-guide.md fix

 ### 2023-01-05
 - General fixes and optimizations
 - Added `SearchAndClose` function in order to look for windows or prompts with specific texts and close them.
 - FIXED: `CreateOpenFolder()` function to search for explorer.exe windows, as function stopped if it detected another app window with the same name.
 - Moved tray menu items to the `ahk_hotkeys` file

 ### 2022-06-29
 - Fix `ShowOpenWebSiteWithInput` minor glitches
 - Stop command execution when user pressed CANCEL, before this, it opened
browser window regardless
 - Also fixed issue to focus exiting window before attempting to copy URL,
for ease of use

 ### 2022-05-13
 - Replacement of `ShowOrRunWebSite` by `ShowOpenWebSiteWithInput` (previously `OpenWebSiteWithInput`), code was slightly refactored and now function will include that functionality, resulting in the minor change in definition and name. 
 - Added defaults validation to allow some parameters on the `.ini` files to be omitted without causing issues, also reducing `.ini` file size and complexity in new elements creation. 

 ### 2022-05-12
 - NEW: Created new implementation of `ProcessFolderSlot()` function: `ProcessFolderSlot_X()`. It will allow unlimited folder slots and the ability to call folder slots by short, quick to remember, user-defined labels. Folders for this function will be defined at the `[CreateOpenFolder_X] section`
 - Refactored `HgeScripts.ini.example.txt` to include just plain configuration, and created **USAGE-GUIDE.md** file to detail the information on how to set up each section for the script
 - Code cleaning and minor corrections
 
 ### 2022-04-27
 - NEW: Created additional shortcuts for Kitty and new Putty-based accept prompt for SSH sessions
 - New: Refactored code to separate hotkeys into an `.ahk_hotkeys` file, so it is easier to separate shorcuts from essential code, check the `HgeScripts.ahk_hotkeys.example.txt` for more details
 - NEW: Created logic to reuse browser profiles, allowing easier URL description on `.ini` files
 - NEW: `OpenWebSiteWithInput` function, allowing to open URLs with some variable input
 - NEW: Defined N-based logic to allow more user inputs on above function as well as N-based arguments for browsers

 ### 2021-09-29
 - Imported Gist from https://gist.github.com/hgaibor/ced4f817e229f441ae95b75314b9a5be to a repo for ease of tracking and adding more features(?)

 ### 2021-02-10
 - Added more features and multiple parameter-based calls to functions

 ### 2021-02-05
 - Added .ini file processing for ease of management and sharing 

 ### 2021-02-01
 - Refactored code for reuse optimization