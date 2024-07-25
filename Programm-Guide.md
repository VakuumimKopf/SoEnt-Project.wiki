# Guide zur Benutzung von _Simple Diagramm_
> Programm zum erstellen von Diagrammen aus .csv-Dateien

***


## .csv Datei Format

* Die .csv Datei muss folgendes Format vorweisen: 
  * Der Grundaufbau der Datei ist wie eine **Matrix**, wobei alle Werte mit ';' getrennt werden  
  * Die **erste Zeile** ist der Tabellenkopf 
    * kann aus Zahlen oder auch Strings bestehen
    * der Tabellenkopf muss mindestens 3 Werte beinhalten
  * Der Inhalt der Spalten ist abhängig vom Tabellenkopf
    * Jeder Wert im Tabellenkopf hat eine Spalte
    * **eine** Spalte wird als "**Kategorie**" benötigt (muss nicht zwingend Kategorie heißen)
      > Nach dieser Spalte wird dann später gruppiert.
      > Sie kann aus Zahlen oder auch Strings bestehen

      > **Extrem Wichtig**!!!: Kein Eintrag im Tabellenkopf darf "Nicht Gruppieren" heißen.
    * **mindestens zwei** andere Spalten werden als **x-Achse** und **y-Achse** benötigt
      > Diese Spalten nehmen **nur** Zahlenwerte andernfalls kommt ein Fehler.
      > Eine Ausnahme bildet das Kreisdiagramm, welches nur eine Datenspalte benötigt.   

***

### Beispiel einer .csv Datei die alle Anforderungen erfüllt

<img width="400" src="https://github.com/user-attachments/assets/163088cb-e177-406c-9bb6-5380d51728bf">

***

## Starten der Anwendung

* Beim Start der Anwendung gelangt man zuerst zum StartWindow

<img width="300" alt="SoEntGuide" src="https://github.com/user-attachments/assets/6dac4b06-26ab-4ab0-a8c5-35aaf9b39e44">

***

### Erster Schritt

* Im StartWindow wird durch klicken auf "AddFile" eine .csv Datei hinzufügen
  > Der Dateipfad wird direkt im Fenster angezeigt.
* Man **muss** zwischen eines der drei Diagrammarten wählen
  * Kreisdiagramm
  * Säulendiagramm 
  * Liniendiagramm


<img src="https://github.com/user-attachments/assets/cf49d9d1-5581-497f-a415-bd766aea3e14" width="300" />


> Nachdem alles stimmt klickt man auf "Erstellen", damit gelangt man zum nächsten Fenster.

***

### Vorauswahl treffen

* im neuen Fenster wird dann eine Vorauswahl getroffen
  * bei der ersten Auswahl legt man die "Kategorie" fest, nach welcher gruppiert wird
    > Es muss eine Guppierungsspalte festgelegt werden.
    > Aufgrund dieser Auswahl werden dann die verschiedenen Datenset's erstellt.
    > Es gibt auch eine automatisch erzeugte Auswahlmöglichkeit - "Nicht Gruppieren". 
    > Bei Auswahl dieser Kategorie, wird nur ein Datenset erstellt, welches alle Daten enthält.
  * die 3 weiter unten stehenden Spalten dienen zur Auswahl der Datenspalten
    > Es müssen mindestens 2 Datenspalten ausgewählt werden für Säulendiagramme und Liniendiagramme und mindestens 1 Datenspalte für Kreisdiagramme.
    > Diese dienen später der Festlegung der x- bzw. y-Achse.
    > Ausnahme - beim Kreisdiagramm wird nur eine Datenspalte benötigt. 
    
    > **Extrem Wichtig!!!**: Datenspalten dürfen **nur** Zahlen enthalten

|                        |                        |
| ---------------------- | ---------------------- |
| <img src="https://github.com/user-attachments/assets/cb0a19e7-8b5b-47cb-875d-258794f432b1" width="300" /> | <img src="https://github.com/user-attachments/assets/3c3a4d4d-9fda-4665-bcd8-013b87b946e3" width="300"/> |

> Wenn alles Anpassungen vorgenommen wurden und alle Vorraussetzungen stimmen - Auf "Bestätigen" Klicken

***

### Erweiterte Einstellungen

* Auf der linken Seite sieht man alle Datenset's, die zur "Kategorie" Spalte gehören
  > durch klicken auf den "Hide", werden diese beim Erstellen des Diagramms nicht mit gewertet.
  > Wenn "Nicht Gruppieren" vorab ausgewählt wurde, ist in jedem Fall nur ein Datenset vorhanden.
* Die rechte Seite bietet die erweiterten Einstellungen
  * Kreisdiagramm
    > abgebildete Wert 
  * Säulendiagramm
    > x-Achse

    > y-Achse
  * Liniendiagramm
    > x-Achse

    > y-Achse

|Beispiel für Kreisdiagramm mit "Nicht Gruppieren" | Beispiel für Säulen-/ Liniendiagramm mit eigener "Kategorie" |
| ------------------------------------------------ | ------------------------------------------------------------ |
| <img src="https://github.com/user-attachments/assets/ebac7677-35f8-4618-9a54-83d8ac5d974f" height="400" /> | <img src="https://github.com/user-attachments/assets/8ed60772-b211-4c3d-843c-b4b064ace36e" height="400"/> |

> Sollte es dazu kommen das die Einstellungen mal zurückgesetzt werden müssen, dann kann der User den "Diagrammeinstellungen zurücksetzen" Button benutzen.

> Wenn alle Einstellungen den Nutzer wünschen entsprechen auf "Darstellen" klicken

### Diagramm

> Es öffnet sich ein Fenster indem das Diagramm erscheint mit den angegebenen Einstellungen.
> Es kann maximal ein Fenster mit der Diagrammdarstellung aufgerufen werden.
> Nach dem Schließen des Fenstern ist es erneut möglich Änderungen im Einstellungsfenster vor zu nehmen.

<img src="https://github.com/user-attachments/assets/6bb84e36-7ddc-4df6-8ac5-3d7ab28a9cde" height="350"/>

***

> Das war der komplette Guide zur Benutzung von **Simple Diagramm**
