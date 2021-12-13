Welcome to the OLGA-output-ppl-tpl-reader wiki!

A simple GUI to convert ppl and tpl file to Excel files. 

You can use the executable file ".exe" (made on Windows 10 with pyinstaller 3.5) without using python. You can make your own executable file with pyinstaller (https://www.pyinstaller.org/).

Use the menù File-> "Open ppl/tpl" and select the file (you can only load one file at a time).

For a ppl file, in the Homepage you can choose whether an Excel sheet represents a variable (with several simulation times) or a given simulation time (with several variables).

To add simulation times to your outputs (ppl only), go to Edit->Select times. Select the simulation time(s), then click on "Add Time".

To add a variable to your outputs, go to Edit->Select Variables. Select the variable(s), then click on "Add Variable".

It is possible to make a draft plot, in Edit->Edit Graphs, select a variable (and a time for ppl files), then click on "Add Graph" (the plot will be shown in the Excel output file).

After making the settings, go to File->Save as ".xlsx" and save your data. 

Packages used:
- tkinter 
- xlsxwriter
- pyinstaller (only for the output .exe)
