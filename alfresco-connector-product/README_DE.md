# Alfresco Platform ECM Connector

Axon Ivy’s [Alfresco Platform ECM](https://www.alfresco.com/de/ecm-software)
connector helps you to accelerate process automation initiatives by accessing
enterprise content wherever and however you work. Alfresco Platform includes
full-featured enterprise content management system (ECM) capabilities.

Dieser Konnektor:

- Basiert auf REST-Webservice-Technologien.
- Provides access to the core features of Alfresco Platform, e.g. create folders
  or store documents.
- Bietet eine Demo Implementierung.

## Demo

Zeigt, wie man Ordner erstellt und Dokumente speichert.

![demo-dialog](images/alfrescoConnectorDemo.png)
![demo-connector](images/alfrescoDemoProcess.png)

Wenn Du die Docker-Installation wie in Kapitel
[Setup](https://market.axonivy.com/alfrescoecm#tab-setup) beschrieben, verwendet
hast, kannst Du den Daten Upload mit
http://localhost:8080/content-app/#/personal-files testen – die Datei sollte im
Ordner „shared” abgelegt werden:

![demo-alfrescoview](images/alfrescoView.png)

## Setup

Der Konnektor ist für die Community Edition für Docker vorkonfiguriert, die auf
dem lokalen Host unter Port 8080 läuft, siehe:
https://docs.alfresco.com/content-services/community/install/containers/docker-compose/.
Du kannst den Alfresco Rest Client anpassen, um auf Deine Alfresco-Installation
zuzugreifen.

![rest-client-config](images/alfrescoRESTClient_Config.png)
