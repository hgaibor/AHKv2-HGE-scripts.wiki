
# How does the script work?

AHKv2-HGE-scripts is written in AutoHotkey(AHK), a scripting language to listen and define hotkeys to bind under Windows without complex libraries or bulky apps and installers. It's designed to be portable so you it can be shared or synchronized between several computers using a cloud folder. 

## Components of AHKv2-HGE-scripts framework
A fully working implementation of this script consists of the following files: 

1. AHKv2-HGE-scripts.**exe**
2. AHKv2-HGE-scripts.**ahk**
3. AHKv2-HGE-scripts.**ahk_hotkeys**
4. AHKv2-HGE-scripts.**ini**

```mermaid
flowchart LR
    EXE["`**AHKv2-HGE-scripts.exe**
    (Renamed from AutoHotkey64.exe)`"]
    AHK["`**AHKv2-HGE-scripts.ahk**
    (Contains reusable functions and main code)`"]
    AHK_HK["`**AHKv2-HGE-scripts.ahk_hotkeys**
    (Contains hotkey binding and parameters definitions)`"]
    INI["`**AHKv2-HGE-scripts.ini**
    (Contains: reusable function paths, variables to request, App paths and names, etc.)`"]
    INI@{ shape: doc }
    EXE -->|Loads| AHK
    AHK -->|Includes and loads|AHK_HK
    AHK -->|Reads parameters|INI
    INI --> |Returns variables|AHK
``` 

> [!Tip]
> File names can be modified to something more specific, as long as all four files have the same base name, and keep their file extensions untouched.


## AHKv2-HGE-scripts.ahk
This is the main script file that contains the parameterized functions, which get reused with the different hotkeys defined on the `.ahk_hotkeys` file.

Detailed explanation of the included functions and how they interact with the other files will be explained on their individual wiki pages.

## AHKv2-HGE-scripts.ahk_hotkeys
To keep the main running code separate from the key bind definitions, the main `.ahk` script will include the mappings declared on this file. 

`ahk_hotkeys` file also contains small functions to emulate certain keystrokes or to map custom shortcuts for specific apps. It is recommended to add any additional app-specific shortcuts and functions on this script to prevent affecting the code from the main `.ahk` script file.

## AHKv2-HGE-scripts.ini
One of the strongest points of this script is customization and flexibility. In order to achieve this, functions rely on parameters defined at this `.ini` file. They are intentionally declared in plain text, so it ensures that any error on a single parameter won't break the execution of the whole script.

Imagine you need to open more than a dozen apps, or 20 different folder paths, or 15 text replacements; this would not be feasible if you were limited to have single path per hotkey binding definition.

How these reusable functions work will be explained on their individual section pages later on. 


## AHKv2-HGE-scripts.exe
This is the AutoHotkey .ahk files interpreter, available at https://www.autohotkey.com/download/ahk-v2.zip 

The ZIP file contains the interpreter among other utilities that allow some functions, however in order to run this script, the full installation is not required, just the main exe file for the Windows architecture in use, 32(less common) or 64 bits.

AutoHotkey64.exe has been renamed to AHKv2-HGE-scripts.exe to allow the scripts to run with a single click. Alternatively you may download AutoHotkey32.exe and rename it if you have a 32-bit operating system.

**How does the script run?** 
There are several methods to run an AHK script: 

1. (Easiest) Place the `.exe` file inside the same folder as the `.ahk` script and name the files the same. This is the method AHKv2-HGE-scripts uses, with the addtional files which usage was explained previously.
2. Install AutoHotkey from the `.exe` installer or `install.cmd` and allow file associations to be created to launch the interpreter with any `.ahk` file. This won't allow portability if AHKv2-HGE-scripts is moved to another PC.
3. (More complex) Drag and drop an `.ahk` file over the `AutoHotkey64.exe` or `AutoHotkey32.exe` interpreter to lauch the script. Downside of this is that the interpreter folder needs to be opened along another explorer window with the scripts to be able to drag and drop the files.
4. (Overkill) Open a terminal (CMD) window and locate the AutoHotkey.exe file, then call the script with the commandline utility.
