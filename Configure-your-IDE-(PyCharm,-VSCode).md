Short explanation for IDE (PyCharm and VSCode) configuration:

Requirements:
- Python >3.6


1. Configuring PyCharm 
 1.1 Defining "backend"-folder as documentroot-folder:
  Right click on "backend"-folder -> Mark directory as -> "Sources root"

 1.2 Configure Run/Debug Configurations with pylint
   Open the Run/Debug Configuration dialog:
    Choose Run -> Edit Configurations 
    Alternatively:
    Press Shift+Alt+F10, then press 0.

   In the Run/Debug Configuration dialog: 
Click "+"-icon or press Alt+Insert. The list shows the default run/debug configurations. Select "Python" configuration type. 

   In the Configuration-Tab:
 Write as "Script path:" "pylint" and as Parameters: "cms backend api"

 1.3 Installing requirements
   Open the terminal tab in Pycharm  and execute the following command "pip3 install -r requirements.txt"

1. Configuring VSCode (Following asap)