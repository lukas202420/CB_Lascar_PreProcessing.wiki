# Instructions

Please read through this instruction page completely and in order.

## To run the script

You can choose one of two options: 
   - Anaconda Navigator as a launcher
   - Spyder as a standalone app

---

### Option 1: Using Anaconda Navigator (Recommended)

1. Download and Install Anaconda
   - Visit the Anaconda Navigator official website and download the software
   - You may either 'Register' or press 'Skip Registration'
   - Choose the 'Distribution Installer' that matches your operating system (Windows, macOS, or Linux)
   - Download and install it following the instructions provided

2. Install Spyder via Navigator
   - Launch Anaconda Navigator
   - In the 'Home' tab, locate Spyder
   - If it is not already, install it
   - Once installed, check the version:
     - The most recent version at the time of writing is '6.0.7' (this will likely be newer when you're reading this)
     - If yours is older smaller numbers, click the gear icon next to Spyder and select 'Update Application'

3. Install Required Packages
   - Because the script uses external packages (e.g. 'numpy', 'pandas', 'matplotlib'), they must be installed in your environment
     - You can open 'Anaconda Prompt' and type the following lines (you can put multiple packages at once separated by a space)
    ```bash
    conda install package-name
    ```
     - Or you can use the 'Environments' tab in Anaconda Navigator to search and install the packages

4. Launch Spyder
   - Click 'Launch' from the Anaconda Navigator interface

5. Run the Script
   - In Spyder, open '!_spyder_lascar_merger-processor.py'
   - Click the green 'Run' button or press 'F5' to execute the script

---

### Option 2: Using Spyder as a Standalone App

1. Download and Install Spyder
   - Visit the Spyder IDE official website and download the software
   - Follow the installation instructions provided

2. Launch Spyder
   - Open the Spyder app from your Applications folder or Start Menu

3. Install Required Packages (if needed)
   - Because the script uses external packages (e.g. 'numpy', 'pandas', 'matplotlib'), they must be installed in your environment using the 'pip' command
   - You can put multiple packages at once separated by a space
  ```bash
  pip install package-name
  ```

4. **Run the Script**
   - In Spyder, open '!_spyder_lascar_merger-processor.py'
   - Click the green 'Run' button or press 'F5' to execute


---

## Setting up the variables

Before running the code, you need to make sure the variables present in the script correspond with the variable names in your data.

You can do this by copying the variable names in your excel csv file and pasting in the " " as seen below.

`time_name=" "`

`temp_name=" "`

`rh_name=" "`

`td_name=" "`

---

## Running the script

When running the python script, a prompt will appear in the console, asking you how many files you wish to merge.

If your data is already in a single file, type '1'. 

If your data, for the same lascar, is in different csv file, type the number of files you want to merge together.

### Selecting the files to open

After choosing the number of files to merge together, the script will need to know which files to work with. 

A file explorer window with the name of Open, will pop up. *Note that sometimes this window will not pop up on your screen but will be hidden behind other opened applications. You can then either move other application windows out of the way or press the keys Alt+Tab (windows) or Command+Tab (mac) and then click on the window labelled Open, as seen in the following image.

<img width="1200" height="350" alt="image" src="https://github.com/user-attachments/assets/ff7c7004-8d70-4bcf-801b-aa87fa7c9aac" />

This process will have to be repeated for every file you want to include.

---

## Latest

Author: Timothée Briand\
Date: 08-12-2025