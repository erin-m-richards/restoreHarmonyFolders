# restoreHarmonyFolders
Restore image folder names exported from Harmony using 'Write Archive' to GUIDs so that they may be re-imported into Harmony using 'Read Archive'

<img width="800" height="479" alt="restoreHarmonyFolders_input" src="https://github.com/user-attachments/assets/b09dd32f-1595-4165-a486-032c38787241" />

&emsp;

The original names for these folders (GUIDs) are in an .xml file inside of each folder.

&emsp;&emsp;hs\ → folder\ → .xml file with metadata

This package is a Python script to restore the name of each folder to its original GUID name so that they can be re-imported into Harmony using 'Read Archive'.

_Note: Renaming the folders does not allow these data to be read back into Harmony using 'Read Archive'. Folders must be renamed to their original GUID name before trying 'Read Archive'._

<img width="639" height="271" alt="restoreHarmonyFolders_output" src="https://github.com/user-attachments/assets/e3a7b05d-c05a-4343-9051-8fa9ab068954" />

______________________________________________________________________________

## Inputs:
  - Pop-up window that asks the user to select the 'hs' Archive file that was created using 'Write Archive' to export data from Harmony 5.2/5.3.

## Outputs:
  - .csv file with folder names (user-given name) and new folder names (original GUIDs)
  - Directly renamed folders _or_ renamed copies of the folders, depending on user input

______________________________________________________________________________

## Required packages (may work with lower, but has not been tested)
  - python 3.13 and dependencies
  - pip 26.2 and dependencies
  - pandas 3.1 and dependencies
  - lxml 6.1 and dependencies

All packages are contained in the env.yml file.

______________________________________________________________________________

## Installation and Running instructions (.exe application)
1. (Install) Download restoreHarmonyFolders.exe or install the latest "App_" Release to your computer.
2. (Run) Double-click the restoreHarmonyFolders.exe application. A Terminal will open.

&emsp;&emsp;&emsp; Note: It may take up to 20 seconds between the Terminal opening and the application running.

3. (Run) A pop-up window will appear asking you to select the 'hs' archive folder that contains your exported images.
4. (Run) A .csv output file is generated, matching each folder to the GUID in the .xml file. If the .xml file cannot be found, add the GUID to the 'GUID" column of this .csv and save it BEFORE the next step.

&emsp;&emsp;&emsp; If you changed your folder names to the user-given plate names using [renameHarmonyFolders](https://github.com/erin-m-richards/renameHarmonyFolders/tree/main), your output file with the original GUID folder names may still be present.

&emsp;&emsp;&emsp; The location and name of the output file is given in the Terminal as a printed message.

5. (Run) A pop-up window will ask you to select the .csv output file. If you press 'Cancel' or close the window, the program will continue with the unedited version of the .csv file.
6. (Run) A pop-up window will appear with a choice between renaming the folders in place (Rename) or renaming copies of the folders (Copy).
7. (Run) Any issues with folders will appear in the Terminal as a printed message. Otherwise, a printed message in the Terminal will tell you that all folders were processed successfully.
8. (Run) A .txt output file is generated with the details of the run (including folder names before and after the run).

&emsp;&emsp;&emsp; The location and name of the output file is given in the Terminal as a printed message.

9. (Run) Close the Terminal by clicking on the Terminal and pressing Enter.

______________________________________________________________________________

## Installation instructions (conda environment and python script)
1. (Install) Download env.yml and restoreHarmonyFolders.py or install the latest "Script_" Release to your computer.
2. (Install) In Terminal, create necessary conda environment with ``conda env create -f full\path\to\env.yml``.
3. (Run) Activate conda environment with ``conda activate renameHarmonyFolders``.
4. (Run) Run python script with ``python full\path\to\restoreHarmonyFolders.py``.
5. (Run) A pop-up window will appear asking you to select the 'hs' archive folder that contains your exported images.

&emsp;&emsp;&emsp; Note: It may take up to 20 seconds between the Terminal opening and the application running.

6. (Run) A .csv output file is generated, matching each folder to the GUID in the .xml file. If the .xml file cannot be found, add the GUID to the 'GUID" column of this .csv and save it BEFORE the next step.

&emsp;&emsp;&emsp; If you changed your folder names to the user-given plate names using [renameHarmonyFolders](https://github.com/erin-m-richards/renameHarmonyFolders/), your output file with the original GUID folder names may still be present.

&emsp;&emsp;&emsp; The location and name of the output file is given in the Terminal as a printed message.

7. (Run) A pop-up window will ask you to select the .csv output file. If you press 'Cancel' or close the window, the program will continue with the unedited version of the .csv file.
8. (Run) A new pop-up window will ask if you'd like to rename the folders directly (Rename) or if you'd like to rename copies of those folders (Copy).
9. (Run) Any issues with folders will appear in the Terminal as a printed message. Otherwise, a printed message in the Terminal will tell you that all folders were processed successfully.
10. (Run) A .txt output file is generated with the details of the run (including folder names before and after the run).

&emsp;&emsp;&emsp; The location and name of the output file is given in the Terminal as a printed message.

11. (Run) Close the Terminal by clicking on the Terminal and pressing Enter.

&emsp;

_After you run Steps 1-3 above_, you can also turn this script into its own .exe application on your own computer with:
1. Download the [PyInstaller](https://pyinstaller.org/en/stable/) package with ``pip install PyInstaller``.
2. Then run ``pyinstaller --clean --onefile --name restoreHarmonyFolders path\to\restoreHarmonyFolders.py``. It may take a while to compile.
3. After it is complete, you can simply double-click the restoreHarmonyFolders.exe file to run the program.

______________________________________________________________________________

## Troubleshooting
Interpreting ``sys.exit`` codes:
&emsp;&emsp;&emsp; 0: Code ran successfully.
&emsp;&emsp;&emsp; 1: Error caused by not choosing an 'hs' Archive folder.
&emsp;&emsp;&emsp; 2: Error caused by not choosing either 'Rename' or 'Copy'.
&emsp;&emsp;&emsp; 3: Error caused by choosing a .csv file where the whole GUID column is ``None``. No files will be renamed.
