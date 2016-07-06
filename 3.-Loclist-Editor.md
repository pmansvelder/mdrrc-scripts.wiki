This program lets you edit the list of locos known to the controller, add new locos, delete locos, etc.

![Loclist Editor](https://github.com/pmansvelder/mdrrc-scripts/blob/master/screenshots/loclist_editor.png)

The editor shows all locos known in the system, with a summary in the statusbar below (how many of each type).
You can change the name of the protocol used for each loco, and with the icons on top you can:

1. Add a new loco address (only the address, an empty name will be used)
1. Delete a loco (after first selecting a row), and you will be asked for confirmation
1. Save the loco list and return to the menu, leaving the controller in config mode
1. Save the loco list, reboot the controller and return
1. Export the loco list to a csv file 
Except for option 1, all choices close the window and put you back in the menu screen.

The name of the cvs file can be set in the prefs.