# Client-Server-Architektur  

_Munins Archiv_ ist eine Web-Anwendung und damit eine Client-Server-Anwendung. Der Client ist der Browser, z. B. Firefox. Ein wesentlicher Vorteil dieser Architektur besteht darin, dass der Client-Computer nur einen Broswer benötigt. Neue Versionen müssen nur auf dem Server installiert werden. Alle Clients verwenden umgehend die aktuelle auf dem Server installierte Version.  
  
Darüber hinaus können etablierte Web-Mechanismen übernommen werden, z. B. Caching.

# Mehrschichtenarchitektur  

_Munins Archiv_ besteht aus mehreren Schicht, die sich auf verschiedenen Rechnern verteilen lassen. 
  
Die **Datenschicht** befindet sich auf dem Datenbankserver und ist mit dem DBMS MySQL umgesetzt. Für _Munins Archiv_ ist eine Datenbank erforderlich.  
  
Die **serverseitige Anwendungsschicht** befindet sich auf dem Applikationsserver, der mit dem Datenbankserver identisch sein kann. Aufgrund der verwendeten Sprache, PHP, ist der eingesetzte Web-Dienste Apache2. Die PHP-Skripte lesen, verarbeiten und speichern die Daten aus der Datenbank und bilden somit eine Brücke zwischen der Clientseite und der Datenbank. Dabei untergliedert sich diese Schicht in weitere Unterschichten: Models, Factories, User Stories und Web Services.  
  
Das **Model** beschreibt lediglich die Datenstruktur, z. B. eine Ablage.  
  
Die **Factory** kümmert sich um das Laden, Ändern, Löschen und Speichern des Models.  
  
Die **User Story** deckt einen konkreten Anwendungsfall ab, z. B. ein Benutzer legt eine neue Ablage an.  
  
Der **Web Service** ist die Schnittstelle zwischen dem Client und den User Stories. Er bereitet Voraussetzungen für die User Story vor, führt die User Story aus und gibt das Ergebnis an den Client weiter.  
  
Die clientseitige Anwendungsschicht besteht aus dem HTML, CSS und JavaScript (jQuery). Die **View** besteht aus dem HTML, CSS und dem JavaScript, welches die GUI manipuliert. Daten und Zustandsinformationen erhält die View vom **ViewModel**, welches Methoden zur Änderung von Werten der Datenobjekte sowie Aktionen, wie bspw. Laden, Löschen oder Speichern, zur Verfügung stellt. Die Aktionen des ViewModels rufen ihr jeweiliges Gegenstück im Webservice auf. Änderungen des ViewModels erfährt die View durch Registrierung für gewisse Änderungsereignisse, siehe [Observer-Patterns](https://de.wikipedia.org/wiki/Beobachter_(Entwurfsmuster)).
  
# Web-Service-Architektur  
  
PHP bietet die Möglichkeit, HTML-Code zu generieren, zu manipulieren und an den Browser zu schicken. In der Architektur von _Munins Archiv_ ist dies nicht vorgesehen. Die serverseitige Anwendungsschicht ist ein Web-Service, um Daten zu erzeugen, zu suchen, zu bearbeiten, zu löschen und zu speichern. Die Ausgabe der Daten erfolgt im JSON-Format. Um den Aufruf des Webservices unabhängig von der eingesetzten Serversprache zu machen, findet der Einsatz von URL-Rewriting statt.

Ziel der sprachneutralen Web-Service-Architektur ist es, einen Austausch der serverseitigen Applikationssprache zu vereinfachen. So kann PHP bspw. gegen Java oder ASP.NET ausgewechselt werden, ohne dass der Clientcode geändert werden muss.
  
# Logfunktion

Eine wesentliche Neuerung auf der Serverseite ist das Protokollieren des Programmablaufes und der verarbeiteten Daten mittels log4php. Dies unterstützt sowohl den Entwicklungsprozess, als auch die Fehlersuche im Produktivsystem.