Eines meiner ersten Projekte war das Auslesen von CSV-Dateien. Hier sind mir diverse Funktionalitäten aufgefallen, die sich stetig wiederholt haben. Mit der Zeit habe ich eine kleine Funktionssammlung erstellt, die mir bis heute leicht fallen, CSV-Dateien einfach zu verarbeiten. Natürlich ist sie nicht vollständig. Zum Beispiel fehlt hier die Möglichkeit selbst CSV-Dateien zu kreieren. Jedoch war das für mich bislang nie nötig und es ist offen, ob ich das jemals benötigen werde.

Hier habe ich ein Beispiel für eine einfache Nutzung der CSV-Library
```
using Utils.Lib.Csv;


Csv csv = new Csv("YourCsvFile.txt", ';');  // Initialisiert CSV und lädt alle Daten aus der Datei. CSV-Datei muss einen Header haben!

int numCols = csv.NumColumns; // Anzahl der Spalten dieser Datei
int numRows = csv.NumRows; // Anzahl der Zeilen

CsvColumn cols = csv.Columns; // Gibt ein Array mit CsvColumns zurück
CsvColumn colvaluesById = csv[2]; // Gibt Werte der Spalte 3 zurück
CsvColumn colvaluesByKeyword = csv["lastname"]; // Gibt Werte einer bestimmten Spalte (Header) zurück

CsvCell myRowById = csv[1].Rows[4]; // Liefert den Wert in der Spalte 3 und Zeile 4 zurück
CsvCell myRowByKeyword = csv["lastname"].Rows[4]; // Liefert den Wert in Spalte "lastname" und Zeile 4 zurück
```