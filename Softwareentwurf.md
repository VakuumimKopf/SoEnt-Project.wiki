## Initiale Idee 

* Möglichkeit beliebige .csv Dateien auszulesen und deren Inhalt zu speichern 
* Den gespeicherten Inhalt mittels eines GUI aufzubereiten --> als Diagramme darstellen 
* Dem Nutzer umfangreiche Möglichkeiten der Anpassung des ausgegebenen Diagramms 
  * Wählen zwischen verschiedenen Diagrammarten (Bsp.: Kreisdiagrammen, Säulendiagrammen)
  * Selektieren welche Daten man genau in welcher Form dargestellt haben möchte (Bsp.: Möglichkeit einzelne Datensätzen an beliebigen Zeitpunkten zu vergleichen oder ganze Datenpunkte zu ignorieren)
  * Visuelle Anpassung der Diagramme (Bsp.: Farben wählen oder Trendlinien einzeichnen)

## Erster Softwareentwurf 

### UML Diagramm

![Erster UML Entwurf](http://www.plantuml.com/plantuml/png/XLH1JYCx4Dtx5FvPmHUz-DklA0820sYOMP28MI0MJbpfMBXjnguEOWAtuGopcbqkDZPTRISM4OkevNhroi-lgdBiKJXi6yt-mIKqmD4-itFd4RG6SzeYMiEhQiJ7rYnKpV_du7v1MoEZGCHEMwKbk01k_ip0rMg6_4mW6FP5QVWafIyqVAbqnRywK5ugqGLtiSdchTLWzg3NogWFmAfDucyLFEK777NtYzPZ-CsNZB5UPEK2vmQ419VpTz4VJk77Q03FlWaZwjtNKhsSfsEY4lqvwyeSkeKnAaZL9u0vdJSgrTvDkxIbuv4QwY-SgCbzBanc3Kj5HQj2P0PcyniLqGlkjV987d_EPEHWQ9xCRU-2knYrVG-QsfwyedTNrSk8NusjrZ17PKq2YWxvm0PIbN86_mtulrN51sQG_3QutBnfP8mc8zpFnvDRyfxDjV2U5wkpPYkh91zhDNyuE6IlVLhSYpNpw9If-I8S7WKkjy_u_0Z45LfJIxOg58koVgLmCgi4aayfpguCWbk8EN2AVN1X5xe00quWv3tQbf9Cs2rAiVALNSK81ij5LoUHQE8JAQPCRRWsdDiviZXYGsLmnBy3I92nDpufIHEuJf6aECUAOSlnx5s99FDAW7nQzpEHb8Ppvr_7o41t3a3Uj0ocM7B-KXXfL-2e7WfN0nOObIGikP66FAbpxv-EF7N2-4OXDO6QCbUmWXYwWPyjU2nb10ZsGQ4LsrCHpwcFHZJ0b46k99EsdMcukx-xvokXGwdCeVKRHkvepU8dP4t0o3qoYz1-rOBiEU8o78gXs_gN64v7j0OdKXvCgT1OWuWjcLchOxTGAECpQX-Vf_PWUdT_nD_VUCWk0CzDsyIbiIwBR8AQGCiFpWrVzvFozFxftnxLxkvWeDHED7tH4_-mi2wjqZ4OsJRwBm00)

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