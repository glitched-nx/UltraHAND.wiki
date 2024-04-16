Stelle sicher, dass die richtige Syntax befolgt wird und die erforderlichen Argumente für jeden Befehl bereitgestellt werden.

Du kannst diese Befehle in der `package.ini`-Datei konfigurieren, indem du sie unter den entsprechenden Optionen angibst. Stelle sicher, dass die notwendigen Argumente für jeden Befehl wie beschrieben bereitgestellt werden.

Ultrahand unterstützt derzeit folgende Befehle:


## Systembefehle

- `reboot`: Startet das System neu.
  - Verwendung: `reboot`

- `shutdown`: Schaltet die Switch aus.
  - Verwendung: `shutdown`

## Dateisystembefehle

- `make` oder `mkdir`: Erstellt ein Verzeichnis.
  - Verwendung: `mkdir <Verzeichnispfad>`

- `copy` oder `cp`: Kopiert eine Datei oder ein Verzeichnis.
  - Verwendung: `copy <Quelldateipfad> <Zieldateipfad>`

- `delete` oder `del`: Löscht eine Datei oder ein Verzeichnis.
  - Verwendung: `delete <Dateipfad>`

- `move` oder `mv`: Verschiebt/umbenennt eine Datei/ein Verzeichnis an einen neuen Speicherort/ein neues Label.
  - Verwendung: `move <Dateipfad> <Zieldirectorypfad>`

- `download`: Lädt Dateien von einer angegebenen URL auf einen lokalen Zielort herunter.
  - Verwendung: `download <Datei-URL> <Zieldateipfad>`

- `unzip`: Extrahiert Dateien aus einem angegebenen ZIP-Archiv an einen lokalen Zielort.
  - Verwendung: `unzip <ZIP-Dateipfad> <Zieldateipfad>`


## INI-Befehle

- `set-ini-val` oder `set-ini-value`: Bearbeitet eine INI-Datei, indem ein Abschnitt mit einem gewünschten Schlüssel-Wert-Paar aktualisiert (oder hinzugefügt) wird.
  - Verwendung: `set-ini-val <zu_bearbeitende_Datei> <gewünschter_Abschnitt> <gewünschter_Schlüssel> <gewünschter_Wert>`

- `set-ini-key`: Bearbeitet eine INI-Datei, indem ein Abschnitt mit einem neuen Schlüssel aktualisiert wird.
  - Verwendung: `set-ini-key <zu_bearbeitende_Datei> <gewünschter_Abschnitt> <gewünschter_Schlüssel> <gewünschter_neuer_Schlüssel>`


## Hex-Bearbeitungsbefehle

- `hex-by-offset`: Bearbeitet den Inhalt einer Datei an einer bestimmten Position mit den bereitgestellten Hex-Daten.
  - Verwendung: `hex-by-offset <Dateipfad> <Position> <Hex-Daten>`

- `hex-by-custom-offset`: Bearbeitet den Inhalt einer Datei an einer bestimmten benutzerdefinierten Musterposition mit den bereitgestellten Hex-Daten.
  - Verwendung: `hex-by-custom-offset <Dateipfad> <benutzerdefiniertes_Muster> <Position> <Hex-Daten>`

- `hex-by-swap`: Bearbeitet den Inhalt einer Datei, indem eine bestimmte Hex-Daten mit einer anderen ersetzt wird.
  - Verwendung: `hex-by-swap <Dateipfad> <zu_ersetzende_Hex-Daten> <Ersatz_Hex-Daten>`
  
- `hex-by-decimal`: Bearbeitet den Inhalt einer Datei, indem eine bestimmte Dezimalzahl mit einer anderen ersetzt wird.
  - Verwendung: `hex-by-decimal <Dateipfad> <zu_ersetzende_Deimaldaten> <Ersatz_Deimaldaten>`
  
- `hex-by-rdecimal`: Bearbeitet den Inhalt einer Datei, indem eine bestimmte umgekehrte Dezimalzahl mit einer anderen ersetzt wird.
  - Verwendung: `hex-by-rdecimal <Dateipfad> <zu_ersetzende_Deimaldaten> <Ersatz_Deimaldaten>`

- `hex-by-string`: Bearbeitet den Inhalt einer Datei, indem ein bestimmter Zeichenfolgendaten mit einem anderen ersetzt wird.
  - Verwendung: `hex-by-string <Dateipfad> <zu_ersetzende_Zeichenfolgendaten> <Ersatz_Zeichenfolgendaten>`


## Erweiterte Befehle (derzeit in Bearbeitung)

- `*` (Stern):
  - Der Asterisk * wird oft als Platzhalter verwendet, um einen Wert zu repräsentieren, der während der Ausführung dynamisch eingefügt wird. Er wird häufig in Kontexten verwendet, in denen bestimmte Werte erwartet werden und der tatsächliche Wert zur Laufzeit bestimmt wird.
- `list_source`:
  - List source ist eine Möglichkeit, Variablen für Dropdown-Menüs innerhalb der package.ini zu speichern. Es wird als Platzhalter für die einzelnen Werte innerhalb der list_source-Variablen verwendet. Der Code ersetzt list_source-Verweise durch den entsprechenden Wert.
- `file_source`:
  - Darstellung einer Quelldatei oder Ressource. Es ist ein Platzhalter für den tatsächlichen Dateinamen oder die Quellposition. Der Code ersetzt source durch den entsprechenden Dateipfad, wenn bestimmte Befehle ausgeführt werden.

    Hier ist eine Aufschlüsselung der zusätzlichen Variablen, die durch Verwendung von `file_source` zugänglich sind:
    - `file_name`: Der Name der einzelnen Datei.
    - `folder_name`: Der Name des übergeordneten Ordners für die Datei.

  - `file_source` in einem `on:`-Abschnitt impliziert, dass ein Befehl oder eine Aktion ausgeführt werden soll, wenn eine bestimmte Quelle "eingeschaltet" oder aktiviert ist.
  - `file_source` in einem `off:`-Abschnitt impliziert, dass ein Befehl oder eine Aktion ausgeführt werden soll, wenn eine bestimmte Quelle "ausgeschaltet" oder deaktiviert ist.
  - Bewertet den Zustand eines Umschalters oder einer Bedingung und wählt dann den entsprechenden Befehl für die Ausführung basierend darauf, ob die Quelle aktiviert oder deaktiviert ist.
  - Für Umschaltfunktionen von `file_source` bitte das [Broomstick](https://github.com/ppkantorski/Ultrahand-Overlay/tree/main/examples/Broomstick) Paketbeispiel konsultieren.
- `json_file_source`:
    - Dieser Befehl wird verwendet, um eine JSON-Datenquelle zu definieren. Er gibt einen Dateipfad zu einer JSON-Datei an, die Daten enthält. Diese JSON-Datenquelle wird für verschiedene Zwecke innerhalb des Codes verwendet.
    - Der Code liest Daten aus der angegebenen JSON-Datei und führt basierend auf dem Kontext und der Logik im Code möglicherweise Aktionen oder Operationen mit diesen Daten aus.
    - In einigen Fällen könnte er auch ein zusätzliches Argument akzeptieren (z.B. jsonKey), um einen bestimmten Schlüssel oder eine bestimmte Eigenschaft innerhalb der JSON-Daten für Anzeige oder Verarbeitung anzugeben.
    - Dieser Befehl wird verwendet, um strukturierte Daten aus JSON-Dateien abzurufen und in die Funktionalität des Programms einzubinden.

    Hier ist eine Aufschlüsselung der zusätzlichen Variablen, die durch Verwendung von `json_file_source` zugänglich sind:
    - `jsonPath`: Der Dateipfad zur JSON-Datenquelle.
    - `jsonKey`: Ein optionaler Schlüssel innerhalb der JSON-Daten für die spezifische Datenabfrage oder -verarbeitung.

  - Für Informationen zur Implementierung von `json_file_source`-Funktionen bitte das [Easy Installer](https://github.com/glitched-nx/Ultrahand-Overlay/tree/main/examples/Easy%20Installer) Paketbeispiel konsultieren.