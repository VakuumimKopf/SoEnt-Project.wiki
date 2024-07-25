## Initiale Idee 

* Möglichkeit beliebige .csv Dateien auszulesen und deren Inhalt zu speichern 
* Den gespeicherten Inhalt mittels eines GUI aufzubereiten --> als Diagramme darstellen 
* Dem Nutzer umfangreiche Möglichkeiten der Anpassung des ausgegebenen Diagramms 
  * Wählen zwischen verschiedenen Diagrammarten (Bsp.: Kreisdiagrammen, Säulendiagrammen)
  * Selektieren welche Daten man genau in welcher Form dargestellt haben möchte (Bsp.: Möglichkeit einzelne Datensätzen an beliebigen Zeitpunkten zu vergleichen oder ganze Datenpunkte zu ignorieren)
  * Visuelle Anpassung der Diagramme (Bsp.: Farben wählen oder Trendlinien einzeichnen)

## Erster Softwareentwurf 

### UML Diagramm

![Erster UML Entwurf](http://www.plantuml.com/plantuml/png/XLJ1JXin4BtxAzoSe68FlLPH10GAgBG74j43uk2i9niBhqtjsI0Q-1k-eQVUycErOw-TM4GSKDRpvet7xyrmR94Px5f9Fk42Mg2edycviGXIWZhj4BMYLJMYOwtceg5VAPW_q3L8Oi1ZfvsG78m3r_zcO1enGth641Jv9YHyaD8N6hvKigBV3GZB1Gl1NMooVkiag3tejL3Y7R3gKlEt0fxo0ux2_QopwFxg1I6aRx8oZdC3p7td_5tqbn7uFkh0inzCiQPuRQYNywHF5Am_vxuo9zv2I2mOgqy0SpfjHQgzctQfIyKzrTMV6zP4zIbJcJKiEogiSf4PgFLV595USA-5nQZnnqmI5NJcyMnx2EvYqVOzQB8zQHNVNLKl8terrb92ZKAh11GEMSU6s5NA6NmPqCzLHGTgaFHMk5Y_IIGagEtlf-F9RTIUr99PIulLMP6b5foEfQWV3Wx9Qv_czs95B1gX6ZftXqU6Y-qpFZz2v38feoLR5Of5MRt6S1Ah199EAKwk58APinfeZBrpOGXTW0B34F8URRUIHDWj6cFbAqD53ph9MQYJIS75HF8fK-skTUUkHk97R2WKZkXF00xSUsDJ9sa2LocIEqwnOjXoF6jN8acy4eWwhVgPI9swSz0lC38GpWx8cvR154lANpB5zH9Ch8VCD8055aj6BAcHXZnrPpO_WJmrJDbMO3GXcb8BM88FtS3l3YoMRJW8za7EYksfyEVaes8j4A6G2awuxcOIxkxlxkcIILSgS-Bw3JrtjDgu7RvfhHM2Gk9FZZW1nVTqNeJsFuH5nOueTuTY3hV-SGodexWP9vmVJ6EXiGJcNPffBRs1o8Io6TMFprDzCBsxFwARPn-I2y1prRL-ZxJ9JRQk6qVB6kGPMFN3yxJvwT_kkzrTIqTf36lxeYVsOQvDsgvZKBnhvNy0)

### GUI-Entwurf
![IMG_0042](https://github.com/VakuumimKopf/SoEnt-Project/assets/151374312/5ff28f6a-573a-4a46-96f0-941a44a4b663)

### Verknüpfung UML-Diagramm und GUI-Entwurf 

* Programmstart: 
  * Während des Programmstartes wird eine Instanz der File Klasse, der DManager Klasse, der Builder Klasse, sowie der DHolder Klasse erstellt.
  * Das StartWindow wird als Standart-Window festgelegt und somit als erstes dargestellt.  
* StartWindow:
  * Die File.filepath Property wird an das Textfeld Dateipfad mittels eines DataBindings geknüpft. 
  * Beim Drücken des Erstellen Knopfes: 
    * Der Wert der ComboBox DiagrammTyp wird ausgelesen und dazu eine entsprechende Instanz über das Config Interface erstellt.
    * Die Methode CallBuilder wird in dem File Objekt ausgelöst. Dabei übergibt er seine Property File.filetype an die Builder Instanz, welche daraufhin, eine zum Dateityp passende, Reader Instanz aus dem Reader Interface erstellt und DManager übergibt.
    * Anschließend ließt die DManager Instanz mit dem übergebenen Reader die Datei aus und erzeugt DSet Instanzen in einer Liste.
    * Diese DSet Liste wird dann an den DHolder übergeben und von diesem gespeichert. 
* DataWindow:
  * Das ListView Element, welches die erkannten Datenfelder darstellen soll, fragt bei der Erstellung Daten bei DManager an. DManager stellt diese dann über eine Datenanfrage bei DHolder zur Verfügung. 
  * Das Anpassungsfeld wird von der Config Instanz generiert und ist Diagramm spezifisch. Die darin dargestellten Einstellungsmöglichkeiten werden durch DataBindings an entsprechende Propertys im Config Objekt gebunden.
  * Drücken des Darstellen Knopfes:
    * Der Builder erstellt eine DiaBuilder Instanz, wenn nicht schon eine besteht. 
    * In der Config Instanz wird die CallBuilder Methode aufgerufen und die benötigten Daten an den Builder übergeben. Der Builder erzeugt mit diesen Daten eine passende Writer Instanz, welche an DiaBuilder übergeben wird. 
    * DiaBuilder liest die Writer Instanz ein und stellt eine Datenanfrage an DManager für die benötigten Daten, welcher diese über eine Datenanfrage an DHolder bereitstellt.
    * In dem Objekt DiaBuilder wird die Methode GenerateDiagram ausgerufen, wobei ein neues AppearenceWindow erstellt oder das bestehende aktualisiert wird.  
* AppearenceWindow:
  * Durch die DiaBuilder Instanz wird hier ein Diagramm generiert.

## Verwendete Frameworks und Librarys

* Zur Erstellung und Verwaltung des GUI nutzen wir WPF
* Zur Erstellung der Diagramme nutzen wir die LiveCharts2 Library für WPF   


