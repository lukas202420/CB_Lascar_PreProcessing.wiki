# Instructions

Please read through this instruction page completely and in order.

You will need to:
- Navigate to Jupyter Lab
- Download our Jupyter Lab Scripts
- Upload the scripts and your data into the Jupyter Lab Server
- Run the Mergerer (optional)
- Run the Processoror

Good luck.

## Navigating to Jupyter Lab

Look 'Project Jupyter' up in your web browser and click on the home page.

Click 'Try' in the task bar at the top of the page.

Click on the 'JupyterLab' button which will take you to the Jupyter Lab interface and automatically set up a server.
On this page make sure that your kernel, in the top right hand corner of the interface, is set to Python (Pyodide) and that a green check mark appears to the left hand side of it after a few seconds.

There will be folders and files that already exist in your server and displayed on the left hand side of the interface, leave these how they are.

## The Scripts

There are two scripts available: The Mergerer and the Processoror.

You will find these in the repository under the folder named 'up2date'.
The file names are:
- '!_jupyter_lascar_merger.ipynb'
- '!_jupyter_lascar_processor.ipynb'

Download them as raw files, they will be ready to use in Jupyter Lab right away.

## Uploading the Scripts & Data

Return to the Jupyter Lab interface where you will:
- Upload the two scripts in the highest directory ('/' a.k.a 'Jupyter Server Root/')
- Open both scripts so that their contents appear in the middle of the screen
- Now, make sure that your kernel, in the top right hand corner of the interface, is set to Python (Pyodide) and that a green check mark appears to the left hand side of it after a few seconds.
- Create a new folder in the same directory
- Upload your LASCAR .csv files into the folder you just created

## The Mergerer

The purpose of this script is to make the data of a specific station that is broken up over time into one continuous data file.
It expects .csv files with at least a column denoting the date & time of each data point.

What you need to do:
- Start by following the instructions given in cell block #2 (> # Welcome to the Lahmas...)
- Now, from the first cell block, run each cell one by one.
- You will see that a new folder will appear, this is were all your merged files will end up.
- Repeat the process for each station that you would like to merge files for.

## The Processoror

The purpose of this script is to do three things:
1. Clean up your .csv file to have standardized labels
2. Correct for a common measuring error in LASCAR data where relative humidity reaches above 100%
3. Plot average, minimum, and maximum monthly temperature and relative humidity

You will end up with two folders. One will hold your processed .csv data files and the other will hold .png images of the plots.

What you need to do:
- Start by following the instructions given in cell block #2 (> # Welcome to the Lahmas...)
- To copy label names with special characters (eg. °C) open the file in 'Editor' and copy paste the label name.
- Now, from the first cell block, run each cell one by one.
- You will see that two new folders will appear, this is were all your processed files and plots will end up.