Die `package.ini`-Datei enthält mehrere Abschnitte, die jeweils eine Reihe von Befehlen definieren, die ausgeführt werden können. Die Abschnitte sind in eckigen Klammern [ ] eingeschlossen, und die Befehle sind unter jedem Abschnitt aufgelistet.

Hier ist ein Beispiel für eine `package.ini`-Datei:

```
;creator={CREATOR_NAME}
;version=1.0.0
;about='Dies ist ein Beispiel-Paket mit einigen grundlegenden Befehl-Testbeispielen.'
;color=white

[Verzeichnisse erstellen]
mkdir /switch/.packages/beispiel1/
mkdir /switch/.packages/beispiel2/

[Dateien kopieren]
copy /switch/.packages/package.ini /switch/.packages/beispiel1/
copy /switch/.packages/package.ini /switch/.packages/beispiel2/

[Dateien umbenennen]
move /switch/.packages/beispiel1/package.ini /switch/.packages/beispiel1/packageX.ini
move /switch/.packages/beispiel2/package.ini /switch/.packages/beispiel2/packageX.ini

[Verzeichnisse verschieben]
move /switch/.packages/beispiel1/ /switch/.packages/beispiel3/
move /switch/.packages/beispiel2/ /switch/.packages/beispiel4/

[Dateien löschen]
delete /switch/.packages/beispiel1/package.ini
delete /switch/.packages/beispiel2/package.ini

[Verzeichnisse löschen]
delete /switch/.packages/beispiel1/
delete /switch/.packages/beispiel2/
delete /switch/.packages/beispiel3/
delete /switch/.packages/beispiel4/

[INI-Datei bearbeiten]
copy /bootloader/hekate_ipl.ini /switch/.packages/
set-ini-val /switch/.packages/hekate_ipl.ini 'Atmosphere' fss0 gonnawritesomethingelse
set-ini-val /switch/.packages/hekate_ipl.ini 'Atmosphere' booty true

[Paketinformationen]
```

Du kannst eigene Abschnitte und Befehle hinzufügen, um die von Ultrahand ausgeführten Aktionen anzupassen.

Hinweis: Die in den Befehlen angegebenen Pfade sollten relativ zum Stammverzeichnis der SD-Karte sein und mit / enden.

Für komplexere Ultrahand-Paketbeispiele und Implementierungen siehe [Beispiele](https://github.com/glitched-nx/Ultrahand-Overlay/tree/main/examples).