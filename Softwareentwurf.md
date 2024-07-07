## Initiale Idee 

* Möglichkeit beliebige .csv Dateien auszulesen und deren Inhalt zu speichern 
* Den gespeicherten Inhalt mittels eines GUI aufzubereiten --> als Diagramme darstellen 
* Dem Nutzer umfangreiche Möglichkeiten der Anpassung des ausgegebenen Diagramms 
  * Wählen zwischen verschiedenen Diagrammarten (Bsp.: Kreisdiagrammen, Säulendiagrammen)
  * Selektieren welche Daten man genau in welcher Form dargestellt haben möchte (Bsp.: Möglichkeit einzelne Datensätzen an beliebigen Zeitpunkten zu vergleichen oder ganze Datenpunkte zu ignorieren)
  * Visuelle Anpassung der Diagramme (Bsp.: Farben wählen oder Trendlinien einzeichnen)

## Erster Softwareentwurf 

### UML Diagramm

![Erster UML Entwurf](http://www.plantuml.com/plantuml/png/XLF1RXCn4BtFLvXR8v4VG5LLaGWr0YuDXKFLWxCxsOxazHRlR53PyZTy0oTk-J7ip3es3hIdPEQzcRVlsRxiMJiUMWEl-1vRLDmzmirApUSNwXqPL6yKkkyuD1oxYyvkgVcxVpwVgoNfjmEP6ft76hJe21q32Fymcl3zxmswXZQibfhH0WIjbpWH2hHhrCAANv63NnpnVy7bHsrrKoZ8kfTviXb0mCXS8oSnrLBSLz2kkXDdORHWvJ6cbKaw4OgjMwSzTODs_ukfOOonHSR9zXvjZIoqn7gwKAj5PmnMJ9qVdv8-VvghnVgpL01JnA7xtY7rDMbfvSXw_tCmQF-9VI1BEGILqNslRbRZZ_W_t8aHUdPa6xNrnOFc-xpcnmU4NKUrMcXZ9cDdCpXkaBitFiT9feBmoZAwhQvGIUz4NbO5qCUcipr53Cb52g50YWWA_T3Bz8FQfyxxyVLGSPAT78toWi9dnXTN7NxY-Hr7VIq9Y482GXq0iNYbRTtjq0czx0etjnylyGY6Uau9oVmikxP9CVNEP66X4bv7duk4nZ4Igri4igoeXheRDWPlxsxlr4wR0VjiHYxs64-k8jpXT7Xvwng_-ZakdHwOh5s3_5hLlfX1VaxvMncJQ78snfo_oJqF5lnNXasUVecs7bhp1m00)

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