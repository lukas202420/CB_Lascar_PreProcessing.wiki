# Common Issues

## Kernel Doesn't Start/Interrupts/Crashes
There is a circle that is in three states on the top right hand side of the Jupyter Lab interface: green with a checkmark, red with an 'X', and grey/blue spinning. 
1. The green checkmark means you're good to go. 
2. The red with an 'X' means that the Kernel crashed and so you need to go into the Kernel settings in the very top taskbar and 'Restart Kernel'. 
3. The grey/blue spinning loop is normal and is what will show every time you run a block of code. If the spinning loop remains for a longer time than expected, this can be for many reasons and the best option is to try restarting your kernel again. If this still does not work try opening Jupyter Lab in another browser (I have had trouble in Microsoft Edge for example).

## .csv Formatting errors (eg. 'Key Error')
Make sure that all of your .csv files have the same structure and have the same labels for each column.\
\
Common issues can be that your .csv file has all variable data saved in the first column and separated by a comma. The scripts won't be able to handle this.\
\
A specific recurring issue is that Jupyter Lab converts special characters like the degree symbol (°) into an 'unknown character symbol' (see image below). If this occurs, hover over the .csv file in question and right-click to 'Open With' -> 'Editor'. A text editor will appear and you can copy-paste the label name including the 'unknown character symbol' straight into the script. This will be read properly by the script.\
\
Ex: Temperature (°C) --> Temperature (�C)