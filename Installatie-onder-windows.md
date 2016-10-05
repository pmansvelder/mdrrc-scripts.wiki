Je kunt de software downloaden van 'http://bakmans.home.xs4all.nl/', dit is een zipfile met daarin het programma 'menu.exe'.


Screenshots windows:

![Main Menu](https://github.com/pmansvelder/mdrrc-scripts/blob/master/screenshots/main_menu_win.png)
![Config Editor](https://github.com/pmansvelder/mdrrc-scripts/blob/master/screenshots/config_editor_win.png)
![Loclist Editor](https://github.com/pmansvelder/mdrrc-scripts/blob/master/screenshots/loclist_editor_win.png)

Onderstaande stappen zijn alleen nodig als je zelf aan de code wilt sleutelen!

================================================================================================================

Om de 'source' van het programma te installeren ga je als volgt te werk (gebaseerd op windows 7):

1. Installeer python 2.7: https://www.python.org/downloads/release/python-2712/
1. Installeer wxpython 3.0: http://downloads.sourceforge.net/wxpython/wxPython3.0-win64-3.0.2.0-py27.exe


1. Ga naar Start -> Computer -(rechtermuisklijk)-> Eigenschappen -> Geavanceerde systeeminstellingen en klik op de knop 'Omgevingsvariabelen'
1. Zoek bij de onderste lijst naar de variabele 'Path', selecteer deze en klik op 'Bewerken'
1. Voeg aan het eind van 'Waarde van variabele' de tekst **;C:\Python27** toe
1. Sluit dit venster

1. Installeer pyserial: https://pypi.python.org/pypi/pyserial/ en download de .tar.gz file, hiervoor heb je waarschijnlijk 7zip nodig om de .tar.gz file uit te pakken. Na uitpakken open je een command ('DOS') venster, ga naar de uitgepakte directory, en geeft het commando '**python setup.py install**'
1. Installeer gettext: https://github.com/mlocati/gettext-iconv-windows

1. Download de zipfile (onder 'https://github.com/pmansvelder/mdrrc-scripts/', kies 'clone or download' en dan 'Download ZIPfile') en pak deze uit in een directory.
1. Ga naar deze directory en start het script 'install.bat', dit is een eenmalige actie.
1. Ga naar Start -> Apparaten en Printers -> Bestand -> Apparaatbeheer 
1. Sluit de centrale aan met de USB kabel en wacht tot de driver geinstalleerd is (dit ging bij mij automatisch), het device heet '**STM32 Virtual COM poort**', driver is te downloaden onder http://www.navmantech.com/aumarketing/EDM/Support/Magellan/VCP_V1.3.1_Setup_x64.exe
1. Kijk bij Apparaatbeheer onder 'Poorten (COM en LPT)' onder welke compoort de centrale is aangesloten
1. Ga weer terug naar de directory en start het menu op door menu.py op te starten
1. Klik op het meest rechtse icoon en voer bij 'poortnaam' de naam van de compoort in, en bewaar de instellingen
1. Je kunt nu een van de programma's starten

