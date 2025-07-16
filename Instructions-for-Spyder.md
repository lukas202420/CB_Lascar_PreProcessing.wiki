# Instructions

Please read through this instruction page completely and in order.

## To run the script

You can choose one of two options: using **Anaconda Navigator** (recommended) or installing **Spyder** as a standalone app.

---

### Option 1: Using Anaconda Navigator (Recommended)

1. **Download and Install Anaconda**
   - Go to [Anaconda Navigator](https://www.anaconda.com/products/navigator)
   - Click **Download Now**
   - You may either **Register** or press **Skip Registration**
   - Choose the **Distribution Installer** that matches your operating system (Windows, macOS, or Linux)
   - Download and install it following the instructions provided

2. **Install Spyder via Navigator**
   - Launch **Anaconda Navigator**
   - In the **Home** tab, locate **Spyder**
   - If it's not already installed, click **Install**
   - Once installed, check the version:
     - The most recent version at the time of writing is **6.0.7**
     - If yours is older, click the **gear icon** next to Spyder and select **Update Application**

3. **Launch Spyder**
   - Click **Launch** from the Anaconda Navigator interface

4. **Run the Script**
   - In Spyder, open your `.py` script (e.g., via File > Open)
   - Click the green **Run** button or press `F5` to execute the script

---

### Option 2: Using Spyder as a Standalone App

1. **Download and Install Spyder**
   - Go to [Spyder IDE – Download](https://www.spyder-ide.org/download)
   - Click the **Download** button for your operating system (Windows, macOS, or Linux)
   - Follow the installation instructions provided

2. **Launch Spyder**
   - Open the Spyder app from your Applications folder or Start Menu

3. **Install Required Packages (if needed)**
   - If your script uses external packages (e.g. `numpy`, `pandas`, `matplotlib`) and they're not available, install them using `pip` (see instructions below)

4. **Run the Script**
   - In Spyder, open your `.py` script (e.g., via File > Open)
   - Click the green **Run** button or press `F5` to execute


---

### Package Requirements

If your script requires specific Python packages (e.g. `numpy`, `matplotlib`, etc.), you may need to install them manually.

- **If you're using Anaconda** (Option 1):  
  Most common data science packages come preinstalled. If you get an error like `ModuleNotFoundError`, you can install missing packages by:
  
  - Opening **Anaconda Prompt** or **Terminal**, then running:
    ```bash
    conda install package-name
    ```
  - Or, using the **Environments** tab in Anaconda Navigator to search and install the package

- **If you're using the Spyder standalone app** (Option 2):  
  You'll need to install packages manually using `pip` from your system’s terminal or command prompt:
  ```bash
  pip install package-name
  ```



Good luck.


## Setting up the variables

Before running the code, you need to make sure the variables present in the script correspond with the variable names in your data.

You can do this by copying the variable names in your excel csv file and pasting in the " " as seen below.

`time_name=" "`

`temp_name=" "`

`rh_name=" "`

`td_name=" "`

## Running the script

When running the python script, a prompt will appear in the console, asking you how many files you wish to merge.

If your data is already in a single file, type 1. 

If your data, for the same lascar, is in different csv file, type the number of files you want to merge together.

### Selecting the files to open

After choosing the number of files to merge together, the script will need to know which files to work with. 

A file explorer window with the name of Open, will pop up. *Note that sometimes this window will not pop up on your screen but will be hidden behind other opened applications. You can then either move other application windows out of the way or press the keys Alt+Tab (windows) or Command+Tab (mac) and then click on the window labelled Open, as seen in the following image.

<img width="1200" height="350" alt="image" src="https://github.com/user-attachments/assets/ff7c7004-8d70-4bcf-801b-aa87fa7c9aac" />

This process will have to be repeated for every file you want to include.









