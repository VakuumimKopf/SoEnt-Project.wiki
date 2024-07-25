# Guide zur Benutzung von ..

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
      >  Nach dieser Spalte wird dann später gruppiert.
      > Sie kann aus Zahlen oder auch Strings bestehen
    * **mindestens zwei** andere Spalten werden als **x-Achse** und **y-Achse** benötigt
      > Diese Spalten nehmen **nur** Zahlenwerte andernfalls kommt ein Fehler.
      > Eine Ausnahme bildet das Kreisdiagramm, welches nur eine Datenspalte benötigt.   

***

### Beispiel einer .csv Datei die alle Anforderungen erfüllt

![Screenshot 2024-07-23 145811](https://github.com/user-attachments/assets/163088cb-e177-406c-9bb6-5380d51728bf)
<img width="300" src="https://github.com/user-attachments/assets/163088cb-e177-406c-9bb6-5380d51728bf">
***

## Starten der Anwendung

* Beim Start der Anwendung gelangt man zu erst zum StartWindow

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
    > Aufgrund dieser Auswahl werden dann die verschiedenen Datenset's erstellt.
    > Es gibt auch eine automatisch erzeugte Auswahlmöglichkeit - "Nicht Gruppieren". 
    > Bei Auswahl dieser Kategorie, wird nur ein Datenset erstellt, welches alle Daten enthält.

***




### Erweiterte Einstellungen

* Auf der linken Seite sieht man alle Spalteneinträge die zur "Kategorie" Spalte gehören
   * durch klicken auf den "Hide" Botton des jeweiligen Spalteneinträge wird dieser beim erstellen des Diagramms ausgeblendet
* Die rechte Seite bietet die "Aussehenseinstellungen"
  * je nach dem vorab ausgewählten Diagrammart gibt es unterschiedliche Einstellungen
    * Kreisdiagramm
      * Kategorie
      * Value
      * Anzeigeart
      * Diagrammart 
    * Säulendiagramm
      * Kategorie
      * x-Achse
      * y-Achse
      * Diagrammart 
    * Liniendiagramm
      * Kategorie
      * x-Achse
      * y-Achse
      * Diagrammart 

* Wenn alle Einstellungen den Nutzer wünschen entsprechen auf "Darstellen" klicken

### Diagramm

* Es öffnet sich ein Fenster indem das Diagramm erscheint
* Dieses kann dann herruntergeladen werden 
* oder nach dem schließen erneut im Einstellungsfenster bearbeitet werden