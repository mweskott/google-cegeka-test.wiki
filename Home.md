# Google Cloud HelloWorld Tutorial

## Cloud Shell
Ist so etwas wie eine interaktiver Zugang zu einem Rechner in der Cloud.
Es gibt im Webinterface der Google Cloud Plarform einen Widget, in dem eine Terminal auf zu diesem Rechner bereitgestellt wird.

### System
Es handelt sich um eine Linux System 

    > uname -a
    Linux cs-1045817691350-default-default-qh5dg 5.4.89+ #1 SMP Thu Jan 21 19:44:12 PST 2021 x86_64 GNU/Linux

Auf dem System sind alle relevanten Tools zum Zugriff auf die Google Cloud (gcloud) vorinstalliert und richtig konfiguriert.
Es ist auch ein Online-Editor enthalten.

Aus der Dokumentation ist zu entnehmen, dass man 5GB persistenten Speicherplatz in seinem Home-Verzeichnis hat.
Die VM wird 20 min nach der Abmeldung offenbar heruntergefahren. 

### Docker 
Die Porzessliste offenbart auch einen laufenden Docker Daemon.

    docker run hello-world

Startet sogar den Docker HelloWorld Container.

### SSH Zugang
Theoretisch müsste sich ein SSH Zugang zu der VM etablieren lassen.
Mir ist aber derzeit nicht bekannt wir ein solcher eingerichtet werden kann

## Beispielprojekt
In dem ``Hello World`` Tutorial clont man ein Google Beispielprojekt in disen Cloud Shell Rechner.

    > git clone https://github.com/GoogleCloudPlatform/golang-samples

In dem git Projekt befinden sich eine ganze Reiche von Beispielen.
Die eigentliche Hello-World-Anwendung befindet sich dann im Umterverzeichnis

    appengine/go11x/helloworld

Der einfache GO Code macht mit wenigen Programmzeilen einen Webserver auf und liefert immer die Text ``Hello World!`` zurück.

Die Datei ``app.yaml`` ist eine Art Deploymentdescriptor.
Der Inhalt spezifiziert bei dem Beispiel die Laufzeitumgebung

    runtime: go115

## Ausführung in der Cloud Shell

Man kann das GO Programm interaktiv in der Cloud Shell starten

    > go run .

Die Cloud Shell stellt auch einen Webzugang über eine Button zu der laufenden Anwendung bereit

    https://8080-a77affa9-a237-4965-b055-f7054a305c65.europe-west1.cloudshell.dev

## Installieren der Anwendung in der App Engine

Mir dem Kommando

    > gcloud app create
    us-west4
    
wird die Anwendung erstellt und einer Cloud-Region zugeordnet - hier ``us-west4``.

    > gcloud add deploy

Installiert die Anwendungsartefakte auf dem Zielsystem.
Eine öffentliche Adresse wird bei dem Vorgang ausgegeben:

    http://inspired-cortex-299509.appspot.com
    http://inspired-cortex-299509.wn.r.appspot.com

Der Name setzt sich aus der Projekt-ID ``inspired-cortex-299509`` zusammen, die auch in den Projekteinstellungen steht aber offenbar nicht so einfach geändert werden kann.
Mir ist auch nicht bekannt woher dieser Name kommt.
Evtl. hätte man ihn bei der Einrichtung des Projektes anpassen können.
Das Projekt `markus-weskott-cegeka-test` existierte aber bereits (wenn auch unter einem anderen Namen).

Bei dem Vorgang wird erwähnt, dass 5 Deteien über Google Cloud Storage hochgeladen werden.
Wo die Compilierung der Go Sourcen stattfindet ist aber noch nicht klar.

Auf dem Dashboard der __App Engine__ im Web Interface ist die Anwendung sichtbar.
Ihr Betrieb verursacht bereits (wenn auch sehr gering) Kosten für Storage, Bandbreite und CPU-Last.
 