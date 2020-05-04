# Welcome to the AO Layers wiki!

This application base serves as a means to send multiple buff commands to up to 6 different Anarchy Online instances at once; even while these windows are minimized.

Its main purpose is to be used for buffing multi-logged characters quickly.





## Installation / Setup

1. Download the latest release from the Git Repo's Release section, [here](https://github.com/ReleaseOverflow/AO-Layers/releases).

2. Create a folder to house your script, and move the .ahk file into there.

3. Run the .AHK script to generate your first ini configuration file with stock defaults. 

3. Configure your character names in the given "Buffing Characters" boxes (THIS IS CASE SENSITIVE) and press "_SUBMIT CHARACTER NAMES_". 

4. Configure your hotbar row speeds in the given boxes (time is accepted in the form of milliseconds - E.g. 6000ms = 6sec) and press "_SUBMIT SPEEDS_". (Or leave this at the default 8 seconds if no buffs on your bars will exceed 8 seconds of cast time).

5. Ensure all of your desired characters are logged on, making sure all of them do not have their chat windows focused, and most importantly that all of them are NOT targeting themselves (you can target another player (even one of your alts), target a button, a door; not have anything targeted at all, just make sure you do _not_ have any of them targeting themselves _before_ you press "_START_" or use the HOME key shortcut to start the loop).

5. You're ready to press "_START_" (or HOME key shortcut). You can stop the sequence at any time by pressing "_STOP_" in the Layers GUI (or the END key shortcut). 



## FEATURES

All features of the Engine are comprised of one of two categories; GUI-based options, and options configurable inside of the buff_core.ini file (automatically generated inside the Engine's application folder on launch, any time this file does not exist).


## LOOP CONTROL PANEL (GUI-BASED OPTIONS)

This is where you can select which character windows will recieve the buffs, and the speed the hotbar rows will execute at. 

### KEYS / KEY SPEED OPTIONS
------

* HOTBAR ROW SPEEDS - These boxes accept time in the format of milliseconds (e.g. 6000ms = 6sec). Each hotbar row has its own separate time value. Enter the desired values here for each hotbar row and then submit the changes with the submit button.

### LOOP CONTROLS
------

* The "_START_" button is what you use to start the looping sequence - to start sending all targeted AO character windows the appropriate hotbar commands, in sync.

* The "_STOP_" button is what you use to stop the looping sequence.

* The "_SUBMIT SPEEDS_" button allows you to automatically save all of the current speeds in each hotbar row speed box for the loop.

* The "_CURRENT ROW_" Text indicates which hotbar row is currently being executed (OR which hotbar row was executed last, if the loop sequence completes successfully). 

* The "_CURRENT STATE_" Text indicates whether or not the looping sequence of the Engine is currently active (ACTIVE) or inactive (HIBERNATING...). When the buffing loop sequence completes, this will reflect complete (COMPLETE).


## BUFF_CORE.INI (INI-BASED OPTIONS)

All options inside of the buff_core.ini file will come with pre-written descriptions of what each command will do.  Each command is BOOLEAN: 1 to enable, 0 to disable.

Options of interest, I will list below:

#### PERFORMANCE / DEBUG
------

* Performance_Mode = 1

Set this to 1 to enable automatic window minimize after shift + hotbar row number (This saves CPU cycles, as AO does not handle resources very well, doing this cuts almost 18% CPU usage off of each instance of the game, while in minimized state).

#### HOTBAR ROW NUMBERS
------

* FirstHotbarRow = 1

Set this to whatever row number you want the script engine to execute as the _First_ Hotbar row to execute.  

EXAMPLE: Set "_FirstHotbarRow = 1_" to 5, and when the script engine executes _Hotbar Row Module 1_, SHIFT+5 would be issued to all active, submitted characters to shift all of their Hotbar rows to row 5.

EXAMPLE: Set "_FirstHotbarRow = 1_" to 5, and when the script engine executes _Hotbar Row Module 1_, "SHIFT+5" key combination would be issued to all active, submitted characters to shift all of their Hotbar rows to row 5.

* SecondHotbarRow = 2

Set this to whatever row number you want the script engine to execute as the _Second_ Hotbar row to execute.  

EXAMPLE: Set "_SecondHotbarRow = 2_" to 6, and when the script engine executes _Hotbar Row Module 2_, "SHIFT+6" key combination would be issued to all active, submitted characters to shift all of their Hotbar rows to row 6.

* ThirdHotbarRow = 3

Set this to whatever row number you want the script engine to execute as the _Third_ Hotbar row to execute.  

EXAMPLE: Set "_ThirdHotbarRow = 3_" to 7, and when the script engine executes _Hotbar Row Module 3_, "SHIFT+7" key combination would be issued to all active, submitted characters to shift all of their Hotbar rows to row 7.

------


## HOTKEYS

| HOTKEY        | DESCRIPTION   |
| ------------- |:-------------:|
| HOME          | Start Key Loop |
| END           | End Key Loop      |

## TROUBLESHOOTING

#### Scenario B: 
**Possible Solution:** 

------

## CONTACT

For Inquiries, suggestions, or general questions...

You can contact me in-game on one of my main characters:  
##### Trackjock  (RK5 - Not new server)
