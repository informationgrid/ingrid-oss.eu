---
title: News
description: "InGrid: Indexieren, Recherchieren, Visualisieren, Teilen"
---

## Deprecation Warnung InGrid 7.5.x ⚠️

Die Komponenten der InGrid Software in der Version 7.5.x werden offiziell nicht mehr unterstützt. Es werden keine
Sicherheitsupdates für diese Versionen bereitgestellt. Es wird dringend empfohlen auf die neusten Versionen der
Komponenten zu aktualisieren.

## Deprecation Warnung iBus ⚠️

Der iBus wird nicht mehr weiterentwickelt und wird funktional durch die InGrid-API ersetzt, worüber die Indizes verwaltet werden können. Alle iPlugs die derzeit ihre Datensätze noch über den iBus einliefern, sollten so umgestellt werden, dass direkt nach Elasticsearch eingeliefert wird. Die betrifft folgende Komponenten:

* InGrid Editor
    * unter "Verbindungen" Elasticsearch hinzufügen und konfigurieren und diese in den Katalogen verwenden. Konfiguration in den Katalogen muss nur dann erfolgen, wenn explizit eine Verbindung unter "Indizierung" eingestellt wurde.
* iPlug-BLP und iPlug-SE
    * in der config.override.properties folgenden Eintrag hinzufügen
    ```properties
    elastic.communication.ibus=false
    communications.disableIBus=true
    elastic.remoteHosts=<IP_ELASTIC_SEARCH>\:9200
    # falls Elasticsearch abgesichert ist
    elastic.username=<ELASTIC_USERNAME>
    elastic.password=<ELASTIC_PASSWORD>
    ```
* Interface-CSW
    * wird durch pyCSW ersetzt
* Interface-Search
    * Funktionalität wird in 8.6.0 in InGrid-API integriert
<hr>

## Keycloak

Mit der Aktualisierung auf Keycloak 26.8.2 und höher, muss eine Anpassung der Konfiguration innerhalb von Keycloak erfolgen. Im `editor`-Client muss unter `Client scopes` der Scope `kc-admin-api` hinzugefügt werden. Ansonsten startet der InGrid-Editor nicht, da die Verbindung zu Keycloak abgelehnt wird.

Die Änderung muss nur bei Verwendung des original Keycloak-Images erfolgen. Das von uns bereitgestellte Image beinhaltet bereits die automatische Migration.

Weitere Details im Abschnitt: **[Keycloak]({{ fix_url('components/keycloak.md#manuelle-installation') }})**

### Hinweise für die Aktualisierung&nbsp;⚠️


