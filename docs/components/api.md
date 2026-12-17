---
title: API
description: "InGrid: Indexieren, Recherchieren, Visualisieren, Teilen"
---

## Allgemeines

Die InGrid-API dient als zentrale Schnittstelle für die InGrid-Datensätze. Sie befindet sich noch in der Entwicklung und
wird derzeit nur vom InGrid Portal verwendet.

Die InGrid-API liefert die Ergebnisse aus verschiedenen Datenquellen aufgearbeitet zurück, so dass diese vom Portal dargestellt werden können.
Den kompletten Funktionsumfang erfahren Sie weiter unten.

![](../assets/drawio/ingrid-api.drawio)

## Systemvoraussetzungen

|              | **Systembestandteil** | **Anforderung** |
|--------------|-----------------------|-----------------|
| **Hardware** | Arbeitsspeicher       | 128 MB RAM      |
|              | Festplattenspeicher   | 80 MB frei      |
|              | Prozessor             | Dual Core CPU   |
| **Software** | Java                  | Java 25         |
|              | Elasticsearch         | Version 9.x     |
|              | Keycloak              | Version 26.x    |

<hr>

## Installation

!!! example inline end "Info"
    Neben der InGrid-API muss zusätzlich **Elasticsearch** eingerichtet werden.

Die Installation der InGrid-API kann mit Docker, RPM oder direkt aus dem GitHub-Repository erfolgen. Im Folgenden sind
Beispiele und Anleitungen dazu aufgelistet.

### :material-docker: Docker

<div class="grid cards" markdown>

  - :material-docker:{ .lg .middle } __Docker-Image__
  
    ---
  
    Zur Installation kann das folgende Docker-Image verwendet werden:
  
    [:octicons-arrow-right-24: registry.opencode.de/informationgrid/ingrid-api](https://gitlab.opencode.de/informationgrid/ingrid-api/container_registry)

</div>

``` yaml title="Beispiel docker-compose.yml"
  ingrid-api:
    image: registry.opencode.de/informationgrid/ingrid-api
    restart: unless-stopped
    environment:
      - ES_HOST=elastic
      - ES_USERNAME=elastic
      - ES_PASSWORD=admin
```

### :material-redhat: RPM

!!! info
    Schauen Sie sich auch die allgemeinen Informationen für das Installieren von RPMs hier an: [Link]({{ fix_url('components/installation.md/#lokale-installation') }})

Installieren Sie das RPM über den folgenden Befehl:
```shell
sudo dnf install ingrid-api
```

Bearbeiten Sie die Datei `application.yaml` im Verzeichnis `/opt/ingrid/ingrid-api` und konfigurieren Sie die Einträge für `ktor.deployment.port`, `ktor.elasticsearch` und `ktor.keycloak`. Starten Sie danach die InGrid API über den folgenden Befehl:

```shell
sudo systemctl start ingrid-api

# wenn automatisch gestartet werden soll beim Neustart des Systems
sudo systemctl enable ingrid-api
```

### :material-github: From Source

Um die InGrid-API direkt auf einem System zu installieren, müssen folgende Vorbedingungen erfüllt sein:

* Elasticsearch 9.x
* Gradle 8.x
* Java 25

Die Installation der InGrid-API (z.B. nach `/opt/ingrid/ingrid-api`) erfolgt dann mit diesen Schritten:

#### InGrid-API klonen und bauen

```shell
git clone https://github.com/informationgrid/ingrid-api
cd ingrid-api
./gradlew clean buildFatJar -x test
```

#### InGrid-API installieren

```shell
mv build/libs/ingrid-api-all.jar /opt/ingrid/ingrid-api
cd /opt/ingrid/ingrid-api
```

#### InGrid-API starten

```shell
java -jar ingrid-api-all.jar
```

## Konfiguration

### Umgebungsvariablen

???+ example "Alle Umgebungsvariablen im Überblick"
 
   | **Variable**                 | **Hinweis**                                                                                                   | **Defaultwert**                                                                                                                      |
    |------------------------------|---------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------|
    | ATOM_METADATA_ACCESS_URL     | Basis-URL für den Zugriff auf die Metadaten (z.B. CSW-Abfrage) in den ATOM-Download-Feeds                      |                                                                                                                                      |
    | ATOM_METADATA_DETAILS_URL    | Basis-URL zur Detailansicht der Metadaten (z.B. im Portal) in den ATOM-Download-Feeds                          |                                                                                                                                      |
    | ATOM_QUERY_EXTENSION         | Zusätzliche Suchbedingung, die an die Abfragen für die ATOM-Download-Feeds angehängt wird                      |                                                                                                                                      |
    | ATOM_SUPPORTED_LANGUAGES     | Unterstützte Sprachen der ATOM-Download-Feeds (kommasepariert)                                                | de                                                                                                                                   |
    | ATOM_URL_CONNECT_TIMEOUT     | Timeout in Millisekunden für den Verbindungsaufbau zu externen URLs (ATOM-Download-Feeds)                     | 1000                                                                                                                                 |
    | ATOM_URL_READ_TIMEOUT        | Timeout in Millisekunden für das Lesen von externen URLs (ATOM-Download-Feeds)                                | 1000                                                                                                                                 |
    | AUTH_DISABLED                | Login für die Adminseite deaktivieren                                                                         | false                                                                                                                                |
    | CONTEXT_PATH                 | Der Kontextpfad unter dem die API laufen soll                                                                 | /                                                                                                                                    |
    | DCAT_BASEQUERY               | Basis-Suchanfrage zur Auswahl der Datensätze, die über die DCAT-AP-Schnittstelle ausgegeben werden            | `datatype:metadata (t04_search.searchterm:opendata OR t04_search.searchterm:opendataident OR keywords.term:opendata)`                |
    | DCAT_CATALOG_DESCRIPTION     | Beschreibung des Katalogs in der DCAT-AP-Ausgabe                                                              | Das niedersächsiche Umweltportal                                                                                                     |
    | DCAT_CATALOG_PUBLISHER_NAME  | Name des Herausgebers des Katalogs in der DCAT-AP-Ausgabe                                                     | MU_Niedersachsen                                                                                                                     |
    | DCAT_CATALOG_PUBLISHER_URL   | URL des Herausgebers des Katalogs in der DCAT-AP-Ausgabe                                                      | https://numis.niedersachsen.de                                                                                                       |
    | DCAT_CATALOG_TITLE           | Titel des Katalogs in der DCAT-AP-Ausgabe                                                                     | NUMIS                                                                                                                                |
    | DCAT_CONTRIBUTOR_ID          | Contributor-ID (gemäß DCAT-AP.de) des Katalogs                                                                | http://dcat-ap.de/def/contributors/NUMIS                                                                                             |
    | DEVELOPMENT                  | Startet die Anwendung im Entwicklungsmodus                                                                    | false                                                                                                                                |
    | ES_HOST                      | Die IP/URL zur Elasticsearch Instanz                                                                          | localhost                                                                                                                            |
    | ES_HTTPS                     | Wenn Elasticsearch unter HTTPS erreichbar ist, dann muss diese Option gesetzt werden                          | false                                                                                                                                |
    | ES_PASSWORD                  | Wenn abgesichert, dann kann hier das Passwort definiert werden                                                |                                                                                                                                      |
    | ES_PORT                      | Der Port, unter dem Elasticsearch erreichbar ist                                                              | 9200                                                                                                                                 |
    | ES_USERNAME                  | Wenn abgesichert, dann kann hier der Benutzername definiert werden                                            |                                                                                                                                      |
    | INDEX_PREFIX                 | Definiere einen Präfix für Elasticsearch Indizes, um diese vorzufiltern.                                      |                                                                                                                                      |
    | KEYCLOAK_CLIENT_ID           | Die Client-ID für die InGrid-API in Keycloak.                                                                 | ingrid-api                                                                                                                           |
    | KEYCLOAK_CLIENT_SECRET       | Das Client-Secret für die Verbindung der InGrid-API zu Keycloak.                                              | <vordefinierter Wert>                                                                                                                |
    | KEYCLOAK_INTERNAL_SERVER_URL | Interne URL zu Keycloak (z.B. im Docker-Netzwerk), falls diese von der öffentlichen URL abweicht              |                                                                                                                                      |
    | KEYCLOAK_REALM               | Der Realm der in Keycloak verwendet werden soll.                                                              | InGrid                                                                                                                               |
    | KEYCLOAK_SERVER_URL          | Die URL zu Keycloak                                                                                           | http://localhost:8080                                                                                                                |
    | OS_CHANNEL_DESCRIPTION       | Beschreibung des Ergebnis-Channels in der OpenSearch-Antwort                                                  | Search results                                                                                                                       |
    | OS_CONTACT                   | Kontakt (E-Mail-Adresse) im OpenSearch-Descriptor                                                             |                                                                                                                                      |
    | OS_DESCRIPTION               | Beschreibung der Suche im OpenSearch-Descriptor                                                               | Here you can search inside the InGrid data space.                                                                                    |
    | OS_DETAILS_URL               | Basis-URL zur Detailansicht eines Treffers (z.B. im Portal), die in den OpenSearch-Ergebnissen verlinkt wird  |                                                                                                                                      |
    | OS_MAX_HITS_PER_PAGE         | Maximale Anzahl an Treffern pro Seite in den OpenSearch-Ergebnissen                                           | 100                                                                                                                                  |
    | OS_METADATA_ACCESS_URL       | (Legacy) Basis-URL für den Zugriff auf die Metadaten in den OpenSearch-Ergebnissen                            |                                                                                                                                      |
    | OS_SHORT_NAME                | Kurzname der Suche im OpenSearch-Descriptor                                                                   | InGrid OpenSearch                                                                                                                    |
    | OS_TAGS                      | Schlagworte (leerzeichensepariert) im OpenSearch-Descriptor                                                   | ingrid opensearch web                                                                                                                |
    | OS_UVP_COPYRIGHT             | (Nur UVP) Copyright-Angabe in den OpenSearch-Ergebnissen                                                      |                                                                                                                                      |
    | OS_UVP_LANGUAGE              | (Nur UVP) Sprache in den OpenSearch-Ergebnissen                                                               |                                                                                                                                      |
    | SERVER_PORT                  | Der Port, unter dem die InGrid-API erreichbar ist                                                             | 8080                                                                                                                                 |
    | SESSION_SECURE               | Speichern des Session-Cookies als Secure                                                                      | true                                                                                                                                 |
    | SESSION_SIGN_KEY             | Ein Schlüssel für die Signatur des Session-Cookies                                                            | <vordefinierter Wert>                                                                                                                |

## REST-API

Es folgt eine Auflistung mit den möglichen REST-Anfragen für das Codelist-Repository. Über die Swagger-UI kann die aktuelle API ebenfalls abgerufen werden. Diese ist erreichbar unter `http(s)://<ingrid-api>/portal` 

| Typ  | Anfrage                         | Beschreibung                                                                                                                               |
|------|---------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------|
| GET  | /portal/catalogs                | Alle Katalog, die mindestens einen Datensatz beinhalten                                                                                    |
| GET  | /portal/catalogs/{id}/hierarchy | Hierarchische Struktur der Datensatzes eines Katalogs mit der angegebenen *id*                                                             |
| POST | /portal/search                  | Enthält eine Elasticsearch-Suchanfrage im *Body* und gibt dessen Ergebnis zurück. Es wird automatisch auf den aktivierten Indizes gesucht. |

[//]: # (## FAQ)
