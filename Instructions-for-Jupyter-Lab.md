# 1. Instructions

Please read through this instruction page completely and in order.

You will need to:
- Navigate to Jupyter Lab
- Download our Jupyter Lab Scripts
- Upload the scripts and your data into the Jupyter Lab Server
- Run the Merger (optional)
- Run the Processor

Good luck.


***


## a. Navigating to Jupyter Lab

Look 'Project Jupyter' up in your web browser and click on the home page.

Click 'Try' in the task bar at the top of the page.

Click on the 'JupyterLab' button which will take you to the Jupyter Lab interface and automatically set up a server.
On this page make sure that your kernel, in the top right hand corner of the interface, is set to Python (Pyodide) and that a green check mark appears to the left hand side of it after a few seconds.

There will be folders and files that already exist in your server and displayed on the left hand side of the interface, leave these how they are.

## b. The Scripts

There are two scripts available: The Mergerer and the Processoror.

You will find these in the repository under the folder named 'up2date'.
The file names are:
- '!_jupyter_lascar_merger.ipynb'
- '!_jupyter_lascar_processor.ipynb'

Download them as raw files, they will be ready to use in Jupyter Lab right away.

## c. Uploading the Scripts & Data

Return to the Jupyter Lab interface where you will:
- Upload the two scripts in the highest directory ('/' a.k.a 'Jupyter Server Root/')
- Open both scripts so that their contents appear in the middle of the screen
- Now, make sure that your kernel, in the top right hand corner of the interface, is set to Python (Pyodide) and that a green check mark appears to the left hand side of it after a few seconds.
- Create a new folder in the same directory
- Upload your LASCAR .csv/.txt files into the folder you just created

## d. The Merger

The purpose of this script is to make the data of a specific station that is broken up over time into one continuous data file.
It expects .csv/.txt files with at least a column denoting the date & time of each data point.

What you need to do:
- Start by following the instructions given in cell block #2 (> # Welcome to the Lahmas...).
- Now, from the first cell block, run each cell one by one.
- You will see that a new folder will appear, this is were all your merged files will end up.
- Repeat the process for each station that you would like to merge files for.

## e. The Processor

The purpose of this script is to:
1. Clean up your file to have standardized labels.
2. Correct for a common measuring error in LASCAR data where relative humidity exceeds 100%.
3. Plot average, minimum, and maximum weekly/monthly temperature and relative humidity based on a time window that you choose.

You will end up with two folders. One will hold processed .csv data files and the other will hold .png images of the plots.

What you need to do:
- Start by following the instructions given in cell block #2 (> # Welcome to the Lahmas...).
- To copy label names with special characters (eg. °C) right-click the file in and 'Open with' -> 'Editor' and copy paste the label name from the text.
- Now, from the first cell block, run each cell one by one.
- When prompted in the text below the last cell to input a window start time and end time, use the given formatting style.
- When prompted in the text below the last cell to input a type of plot, use only lowercase and do not include quotation marks.
- You will see that two new folders will appear, this is were all your processed files and plots will end up.


***


# 2. Common Issues

## a. Kernel Doesn't Start/Interrupts/Crashes
There is a circle that is in three states on the top right hand side of the Jupyter Lab interface: green with a checkmark, red with an 'X', and grey/blue spinning. 
1. The green checkmark means you're good to go. 
2. The red with an 'X' means that the Kernel crashed and so you need to go into the Kernel settings in the very top taskbar and 'Restart Kernel'. 
3. The grey/blue spinning loop is normal and is what will show every time you run a block of code. If the spinning loop remains for a longer time than expected, this can be for many reasons and the best option is to try restarting your kernel again. If this still does not work try opening Jupyter Lab in another browser (I have had trouble in Microsoft Edge for example).

## a. File Formatting errors (eg. 'Key Error')
Make sure that all of your .csv files have the same structure and have the same labels for each column.\
\
Common issues can be that your .csv file has all variable data saved in the first column and separated by a comma. The scripts won't be able to handle this.\
\
A specific recurring issue is that Jupyter Lab converts special characters like the degree symbol (°) into an 'unknown character symbol' (see image below). If this occurs, hover over the .csv file in question and right-click to 'Open With' -> 'Editor'. A text editor will appear and you can copy-paste the label name including the 'unknown character symbol' straight into the script. This will be read properly by the script.\
\
Ex: Temperature (°C) --> Temperature (�C)


***


# 3. Last Update

Author: Lukas Lehner\
Date: 7-24-2025