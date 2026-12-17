---
user-guide-title: Real-Time CDP Collaboration
breadcrumb-title: Real-Time CDP Collaboration
user-guide-description: Adobe Real-Time CDP Collaboration ermöglicht eine nahtlose und sichere Datenfreigabe und Zusammenarbeit zwischen Werbetreibenden und Publishern und stellt in Echtzeit Erkenntnisse zu Zielgruppen und personalisierte Marketing-Strategien bereit.
source-git-commit: f797bc656d9ad89b480c42bf4b7d221a4548fa2a
workflow-type: tm+mt
source-wordcount: '293'
ht-degree: 31%
---

# Real-Time CDP Collaboration {#using}

* [Real-Time CDP Collaboration - Startseite](./home.md)
* [Schnellstartanleitung](./quick-start-guide.md)
* Überblick {#overview}
  * [Anwendungsfälle](./overview/use-cases.md)
  * [Kontorollen](./overview/roles.md)
  * [Collaboration-Muster](./overview/collaboration-patterns.md)
  * [End-to-End-Workflow](./overview/end-to-end-workflow.md)
  * [Real-Time CDP Collaboration-Starter](./overview/starter-overview.md)
* Setup {#setup}
  * [Überblick über den Einrichtungsabschnitt](./setup/setup-overview.md)
  * [Onboarding und Verwalten Ihres Kontos](./setup/onboard-account.md)
  * {hide-from-toc}[Übergeordnete und untergeordnete Konten](./setup/create-child-account.md)
  * {hide-from-toc}[Zielgruppen - Übersicht](./setup/audiences-overview.md)
  * Source und Verwalten von Audiences {#source-audiences}
    * [Quellen – Übersicht](./setup/source-overview.md)
    * [Konfigurieren von AEP für die Zielgruppen-Beschaffung](./setup/onboard-audiences.md)
    * [Konfigurieren von AWS-Berechtigungen für die Zielgruppen-Beschaffung](./setup/configure-aws-permissions-audience-sourcing.md)
    * [Konfigurieren des Azure-Speichers für die Zielgruppen-Beschaffung](./setup/configure-azure-storage-audience-sourcing.md)
    * [Konfigurieren von Amazon S3 für die Zielgruppen-Beschaffung](./setup/configure-aws-s3-audience-sourcing.md)
    * [Konfigurieren von GCS für die Zielgruppen-Beschaffung](./setup/configure-gcs-audience-sourcing.md)
    * [CSV-Datei für Zielgruppen-Sourcing hochladen](./setup/upload-csv-audience-sourcing.md)
    * [Konfigurieren von Snowflake für die Zielgruppen-Beschaffung](./setup/configure-snowflake-audience-sourcing.md)
    * [Konfigurieren der Datenblöcke-Delta-Freigabe für die Zielgruppen-Beschaffung](./setup/configure-databricks-audience-sourcing.md)
    * [Konfigurieren von Adobe Audience Manager für die Zielgruppen-Beschaffung](./setup/configure-aam-audience-sourcing.md)
  * {hide-from-toc}[Zielgruppenzugriff und Gewährungen](./setup/virtual-audience-access.md)
  * [Verwalten von Datenverbindungen](./setup/manage-data-connection.md)
  * [Einrichten und Verwalten der Identitätsauflösung](./setup/identity-resolution.md)
  * [Verfolgen Ihrer Kreditnutzungsaktivität](/help/guide/setup/my-activity.md)
  * {hide-from-toc}[Identitäts-Crosswalks](./setup/identity-crosswalk.md)
  * [Hinzufügen und Verwalten von Messdaten](./setup/onboard-measurement-data.md)
  * Source-Werbegefährdungen (Anzeigenprotokolle) {#source-adlogs}
    * [Konfigurieren von GCS für die Beschaffung von Werbematerialien](./setup/configure-gcs-adlog-sourcing.md)
    * [Konfigurieren des Azure-Speichers für die Beschaffung von Werbematerialien](./setup/configure-azure-adlog-sourcing.md)
  * [Verwalten der Messdatenverbindung](./setup/manage-measurement-data-connection.md)
  * [Auditprotokolle](./setup/audit-logs.md)
  * Real-Time CDP Collaboration-Starteinrichtung {#starter-setup}
    * [Administratorzugriff konfigurieren](./setup/starter-admin-access.md)
    * [Konfigurieren von Berechtigungssteuerelementen](./setup/starter-permission-controls.md)
    * [Kreditnutzung und -verbrauch](./setup/starter-credit-usage.md)
* Herstellen von Verbindungen {#connect}
  * [Überblick](/help/guide/connect/overview.md)
  * [Mitwirkende entdecken](./connect/discover-collaborators.md)
  * [Aufbau von Collaborator-Verbindungen](./connect/establishing-connections.md)
  * [Verwalten von Verbindungen](./connect/manage-connections.md)
  * Advertising Platform-Verbindungen {#ad-platform-connections}
    * [Überblick](/help/guide/connect/advertising-platforms/overview.md)
    * [Amazon Marketing Cloud](./connect/advertising-platforms/amc.md)
* Zusammenarbeit {#collaborate}
  * [Überblick](/help/guide/collaborate/overview.md)
  * [Verwalten von Projekten](./collaborate/manage-projects.md)
  * Collaborator-Verbindungen {#collaborator-connections}
    * [Entdecken](./collaborate/discover.md)
    * {hide-from-toc}[(Beta) erweitern](./collaborate/expand.md)
    * [Aktivieren](./collaborate/activate.md)
    * [Maßnahme](./collaborate/measure.md)
  * Advertising Platform-Verbindungen {#ad-platform-connections}
    * [Amazon Marketing Cloud](/help/guide/collaborate/advertising-platforms/amc.md)
    * [Erstellen von AMC-Messberichten](./collaborate/advertising-platforms/amc-measure.md)
    * {hide-from-toc}[The Trade Desk-Profilanreicherung (Alpha)](./collaborate/advertising-platforms/trade-desk-profile-enrichment.md)
* Ziele {#destinations}
  * [Überblick](/help/guide/destinations/overview.md)
  * [Konfigurieren und Verwalten von Cloud-Speicher-Zielen](./destinations/manage-destinations.md)
  * [Cloud-Speicher-Zielanforderungen](./destinations/cloud-storage-destination-requirements.md)
  * [Konfigurieren von Adobe Experience Platform als Ziel](./destinations/experience-platform.md)
  * {hide-from-toc}[Zielgruppen direkt aktivieren (1P)](./destinations/direct-audience-activation.md)
* Berechtigungen {#permissions}
  * [Überblick](/help/guide/permissions/overview.md)
  * [Verwalten des Benutzerzugriffs](./permissions/manage-user-access.md)
  * [Verwalten von Rollen](./permissions/manage-roles.md)
  * {hide-from-toc}[Einrichten des kontobasierten Rollenzugriffs](./permissions/account-based-role-access.md)
* Referenz {#reference}
  * [Häufige Fragen und Tipps zur Fehlerbehebung](./faqs/common-questions.md)
  * {hide-from-toc}[Glossar](./glossary.md)
* [Neueste Versionshinweise](./release-notes/latest.md)
