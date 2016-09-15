# Begriffe
## repository  
Projektverzeichnis auf Server als gemeinsame Basis und lokal als Arbeitskopie.
## checkout/clone  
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
* Falls noch nicht geschehen einen Ordner auf dem Host mit Schreibrechten über 'Gemeinsame Ordner' im VBox Gast bereitstellen
* Installation Git Tools https://git-scm.com/download/win
* Installation Git Credential Manager https://github.com/Microsoft/Git-Credential-Manager-for-Windows/releases/download/v1.6.1/GCMW-1.6.1.exe
* Installation Github Client https://github-windows.s3.amazonaws.com/GitHubSetup.exe
* Konfiguration des WBS Proxy auf Kommandozeile git config --global http.proxy 10.140.xx.10:3128
* Checkout https://github.com/m-schwenk/LOTTO
  * Im Github Client die '+' Schaltfläche oben links anklicken, dann auf Clone und als Ziel den unter Netzwerk\VBOXSRV\ freigegebenen Ordner wählen. 
	
Täglich:  
1. GitHub GUI Client starten  
2. sync um den aktuellen Stand vom Server zu holen  
3. Programmieren/Tippen/Schreiben ("Arbeiten")  
4. Speichern und bearbeiten der Projektdateien erfolgt direkt in dem beim Checkout gewählten Zielordner  
4. commit nach Fertigstellung einer Teilaufgabe (Funktion geschrieben, Bugfix, etc.)  
5. Wenn mehr Änderungen vorzunehmen sind zurück zu Punkt 3  
6. sync nach Bedarf und Belieben, mindestens am Tagesende falls commits vorhanden  