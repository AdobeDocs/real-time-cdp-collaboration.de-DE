---
title: Übergeordnete und untergeordnete Konten
description: Erstellen Sie ein untergeordnetes Konto in Real-Time CDP Collaboration, indem Sie bei der Einrichtung ein übergeordnetes Konto auswählen.
badgeBeta: label="Beta" type="Informative"
hide: true
source-git-commit: a4472f168be02d0206a0ccf650eb5f550d17dfaf
workflow-type: tm+mt
source-wordcount: '551'
ht-degree: 1%
---

# Übergeordnete und untergeordnete Konten {#parent-and-child-accounts}

Verbinden Sie ein neues Konto mit einem bestehenden Konto in Real-Time CDP Collaboration, indem Sie bei der Einrichtung ein übergeordnetes Konto auswählen.

## Kontobeziehungen {#account-relationship-concepts}

Wenn Sie ein untergeordnetes Konto erstellen, verbindet Collaboration es automatisch mit dem ausgewählten übergeordneten Konto. Übergeordnet und untergeordnet beschreiben die Beziehung zwischen Konten, nicht ihre Rollen als Werbetreibende oder Herausgeber.

Bei einer typischen Einrichtung eines Einzelhandelsmediennetzwerks verwendet das Netzwerk ein Herausgeberkonto als übergeordnetes Element. Die Marken verwenden Advertiser-Konten als untergeordnete Elemente.

## Voraussetzungen {#prerequisites}

Vergewissern Sie sich, dass Ihre Organisation Zugriff auf die Erstellung eines untergeordneten Kontos hat. Diese Funktion steht nur ausgewählten Organisationen zur Verfügung.

Stellen Sie sicher, dass Sie den Workflow zur Kontoeinrichtung in Collaboration öffnen können. Allgemeine Hinweise zum Zugriff finden Sie unter [Zugriffssteuerung - Übersicht](/help/guide/permissions/overview.md).

Identifizieren Sie ein bestehendes Collaboration-Konto in Ihrem Unternehmen, das als übergeordnetes Konto verwendet werden soll. Sie können vorbehaltlich der [bekannten Einschränkungen](#known-limitations) einen beliebigen Collaborator-Typ auswählen.

## Erstellen eines untergeordneten Kontos {#create-a-child-account}

Öffnen Sie den Workflow zur Einrichtung des [Kontos](/help/guide/setup/onboard-account.md#set-up-account). Geben Sie in **[!UICONTROL Details]** einen **[!UICONTROL Kontonamen]** ein und wählen Sie die **[!UICONTROL Rollen]** und **[!UICONTROL Branchen]** aus.

Wählen Sie als Nächstes das Konto aus, das Sie aus dem **[!UICONTROL übergeordneten Konto]** identifiziert haben.

![Der Schritt „Details“ von „Konto einrichten“ zeigt ein vorhandenes Konto an, das im Feld „Übergeordnetes Konto“ ausgewählt wurde.](../../assets/setup/create-child-account/select-parent-account.png)

Es müssen keine Übereinstimmungsschlüssel konfiguriert werden. Der Schritt **[!UICONTROL Übereinstimmungsschlüssel]** wird ausgeblendet, nachdem Sie ein übergeordnetes Element ausgewählt haben. Wenn Sie das untergeordnete Konto erstellen, erbt das untergeordnete Element Übereinstimmungsschlüssel und Anwendungsfälle vom übergeordneten Element.

Füllen Sie die verbleibenden erforderlichen Kontodetails aus und wählen Sie dann **[!UICONTROL Abschließen]**. Ein Bestätigungsdialogfeld bestätigt, dass das untergeordnete Konto erfolgreich erstellt wurde.

![Auf der Registerkarte Mein Konto werden das neue Profil des untergeordneten Kontos und die Benachrichtigung über das erfolgreich erstellte Konto angezeigt.](../../assets/setup/create-child-account/child-account-created.png)

## Übergeordnete Verbindung suchen {#find-the-account-connection}

Um die Verbindung zum übergeordneten Konto zu finden, wechseln Sie zunächst zum untergeordneten Konto.

Öffnen Sie als Nächstes **[!UICONTROL Verbinden]** und wählen Sie **[!UICONTROL Meine Verbindungen]**. Suchen Sie das übergeordnete Element anhand des Kontonamens, den Sie beim Setup ausgewählt haben.

![Auf der Registerkarte Meine Verbindungen im untergeordneten Konto wird die übergeordnete Kontokarte mit dem Status Aktiv und die Aktion Verbindung anzeigen angezeigt.](../../assets/setup/create-child-account/parent-account-in-my-connections.png)

Select **[!UICONTROL Verbindung anzeigen]**, um die Verbindungsdetails zu öffnen. Weitere Informationen finden Sie unter [Verbindung anzeigen](/help/guide/connect/manage-connections.md#view-connection).

## Untergeordnetes Konto suchen {#view-and-filter-accounts}

Um ein untergeordnetes Konto nach Namen zu suchen, wechseln Sie zunächst zum übergeordneten Konto.

Öffnen Sie als Nächstes **[!UICONTROL Verbinden]** und wählen Sie **[!UICONTROL Meine Verbindungen]**. Suchen Sie unter **[!UICONTROL Vorhandene Verbindungen]** das untergeordnete Konto.

![Im Abschnitt „Vorhandene Verbindungen“ des übergeordneten Kontos wird die untergeordnete Kontokarte mit dem Status „Aktiv“ und die Aktion „Verbindung anzeigen“ angezeigt.](../../assets/setup/create-child-account/child-account-in-existing-connections.png)

Select **[!UICONTROL Verbindung anzeigen]**, um die Verbindungsdetails zu öffnen.

## Bekannte Einschränkungen {#known-limitations}

Die folgenden Einschränkungen gelten, wenn Sie ein untergeordnetes Konto erstellen oder dessen Beziehung verwalten:

* Ein untergeordnetes Konto kann nicht als übergeordnetes Konto eines anderen untergeordneten Kontos verwendet werden.
* Jedes untergeordnete Konto kann nur ein übergeordnetes Konto haben.
* Sie können ein vorhandenes Konto nicht in ein untergeordnetes Konto konvertieren, indem Sie es einem übergeordneten Konto zuweisen.
* Sie können die übergeordnete Beziehung nicht aus einem untergeordneten Konto entfernen.

## Nächste Schritte {#next-steps}

Nachdem Sie ein untergeordnetes Konto erstellt haben, können Sie über eine geeignete Verbindung Zugriff auf Zielgruppen des übergeordneten Kontos gewähren. Wenn der Zuschuss die Erstellung von Zielgruppen zulässt, können Sie die freigegebenen Zielgruppen auch verwenden, um neue Zielgruppen im untergeordneten Konto zu erstellen. Wenn Ihr Unternehmen Zugriff auf die direkte Aktivierung hat, können Sie sie separat einrichten.

* [Zugriff auf übergeordnete Kontozielgruppen gewähren](/help/guide/setup/virtual-audience-access.md#share-an-audience)
* [Suchen und Verwenden freigegebener Zielgruppen](/help/guide/setup/virtual-audience-access.md#find-and-use-shared-audiences)
* [Voraussetzungen für die direkte Aktivierung überprüfen](/help/guide/destinations/direct-audience-activation.md#prerequisites)
* [Konfigurieren und Verwalten von Zielen](/help/guide/destinations/manage-destinations.md)
