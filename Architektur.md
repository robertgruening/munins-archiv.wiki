# Client-Server-Architektur  

_Munins Archiv_ ist eine Web-Anwendung und damit eine Client-Server-Anwendung. Der Client ist der Browser, z. B. Firefox. Ein wesentlicher Vorteil dieser Architektur besteht darin, dass der Client-Computer nur einen Broswer benötigt. Neue Versionen müssen nur auf dem Server installiert werden. Alle Clients verwenden umgehend die aktuelle auf dem Server installierte Version.  
  
Darüber hinaus können etablierte Web-Mechanismen übernommen werden, z. B. Verwendung von HTTPS, statt HTTP.

# Mehrschichtenarchitektur  
  
Auf der Serverseite liegen die Daten in einer Datenbank (MySQL-Server-Datenbank). Die Daten werden von PHP-Skripten ausgelesen, verarbeitet und gespeichert. Dabei untergliedert sich dieser Bereich in Models, Factories, User Stories und Web Services. Das Model beschreibt lediglich die Datenstruktur, z. B. eine Ablage. Die Factory kümmert sich um das Laden, Ändern, Löschen und Speichern des Models. Die User Story deckt einen konkreten Anwendungsfall ab, z. B. ein Benutzer legt eine neue Ablage an. Der Web Service ist die Schnittstelle zwischen dem Client und den User Stories. Er bereitet Voraussetzungen für die User Story vor, führt die User Story aus und gibt das Ergebnis an den Client weiter. Der Client besteht aus dem HTML, CSS und JavaScript (jQuery). Das JavaScript kümmert sich um die HTML-Controls, d.h. es legt diese an, befüllt diese mit Daten aus dem Web Service und erledigt die Fehleranzeige.