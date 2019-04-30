# User Document
## Intro
The tool EEGBaseToNIX.py is a convertor Brain Vision data to NIX/odML file. The tool can parse and connect Brain Vision data with metadata at odML structure. 
## Install
EEGBaseToNIX works on Python3, for succesful install all dependencies is needed pip(3).
1. Clone or download the repository.
2. Go to the folder EEGBaseToNIX.
3. Run installLinux.sh for Linux or installWin.bat for Windows to download all dependencies.
4. Run EEGBaseToNIX.py.

## Use Case
### Data Package

Data package is a working label for a folder with metadata and data to convert.
Data package structure:
The package has to contains a folder called "Data" with Brain Vision data inside (.eeg, .vhdr, .vmrk), and file metadata.xml. The file metadata have to contains data in odML format any version. 

### Script Startup
The tool is runnable with one mandatory argument and one optional argument.

The mandatory argument is a path to the data package, where are "metadata" and folder "Data" and convert them to NIX/odML. If the path enters into a folder, which is not data package, check all folders inside. If the folders inside id a data package, try to convert the value of this folder. By this way, it is possible to convert more than one data package. The path has to be written without last separator.

Optional argument activates output of Info Logs. Log display is set by default to -off. To activate use "InfoLog=1".
