# Cloud Shell
Ist so etwas wie eine interaktiver Zugang zu einem Rechner in der Cloud.
Es gibt im Webinterface der Google Cloud Plarform einen Widget, in dem eine Terminal auf zu diesem Rechner bereitgestellt wird.

## System
Es handelt sich um eine Linux System 

    > uname -a
    Linux cs-1045817691350-default-default-qh5dg 5.4.89+ #1 SMP Thu Jan 21 19:44:12 PST 2021 x86_64 GNU/Linux

Auf dem System sind alle relevanten Tools zum Zugriff auf die Google Cloud (gcloud) vorinstalliert und richtig konfiguriert.
Es ist auch ein Online-Editor enthalten.

Aus der Dokumentation ist zu entnehmen, dass man 5GB persistenten Speicherplatz in seinem Home-Verzeichnis hat.
Die VM wird 20 min nach der Abmeldung offenbar heruntergefahren. 

## Docker 
Die Porzessliste offenbart auch einen laufenden Docker Daemon.

    docker run hello-world

Startet sogar den Docker HelloWorld Container.

## SSH Zugang
Theoretisch müsste sich ein SSH Zugang zu der VM etablieren lassen.
Mir ist aber derzeit nicht bekannt wir ein solcher eingerichtet werden kann.
