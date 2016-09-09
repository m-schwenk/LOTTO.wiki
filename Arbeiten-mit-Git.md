# Begriffe
## repository  
Projektverzeichnis auf Server als gemeinsame Basis und lokal als Arbeitskopie.
## checkout  
Anlegen der lokalen Arbeitskopie.
## commit  
Festhalten (in der lokalen Arbeitskopie) der vorgenommenen Änderungen. Ähnlich einem Snapshot in VBox. **Zwingend erforderlich** ist eine Notiz/Kurzbeschreibung der Änderungen! Commits sollten möglichst auf klar abgegrenzte Teilaufgaben entfallen (Faustregel: Commit wenn alle Änderungen in einem kurzen Satz zu beschreiben sind)
## pull  
Abgleich und ggf Aktualisierung der lokalen Arbeitskopie mit dem Stand des Servers. Kann nach Bedarf, muss vor einem push gemacht werden.
## push  
Hochladen der commits auf den Server.
## sync  
Kombination aus pull und push.

***

# Grundlegender Workflow  
Einmalig:  
* VBox Netzwerk auf bridged setzen
* Installation Git Tools https://git-scm.com/download/win
* Installation Git Credential Manager https://github.com/Microsoft/Git-Credential-Manager-for-Windows/releases/download/v1.6.1/GCMW-1.6.1.exe
* Installation Git Client https://desktop.github.com/
* Konfiguration des WBS Proxy auf Kommandozeile git config --global http.proxy 10.140.xx.10:3128
* Checkout https://github.com/m-schwenk/LOTTO
	
Täglich:  
1. GitHub GUI Client starten  
2. sync  
3. Programmieren/Tippen/Schreiben ("Arbeiten")  
4. commit nach Fertigstellung einer Teilaufgabe  
5. Wenn mehr Änderungen vorzunehmen sind zurück zu Punkt 3  
6. sync nach Bedarf und Belieben, mindestens am Tagesende falls commits vorhanden