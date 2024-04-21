# CPII
> [!IMPORTANT]
> You first have to add the program to the system environment path variable for it to work 

## create
- The create command is used to create a new cpii.json file that the program the uses to create or run the program </br>

``
cpii create
``

## run
- The run command is used to run or create your program using your cpii.json file </br>

``
cpii run
``

> [!NOTE]
> Currently working on a website to download the program from, for now here's how you compile it: </br>
> 1. Install python (If not installed yet)
> 2. Install PyInstaller:  

``
pip install pyinstaller
``
> 3. Run this command:

```pyinstaller cpii.py --onefile```
