---
title: Einrichten des kontenbasierten Rollenzugriffs
description: Erfahren Sie, wie Sie in Adobe Real-Time CDP Collaboration eine Rolle für ein bestimmtes Konto erstellen. Weisen Sie der Rolle Benutzer zu, damit jedes Team auf das richtige Konto zugreifen kann.
hide: true
source-git-commit: c618aa226a03333f2480b3c403069b2e3c4b5c64
workflow-type: tm+mt
source-wordcount: '309'
ht-degree: 2%
---

# Einrichten des kontobasierten Rollenzugriffs

Verwenden Sie den kontobasierten Rollenzugriff in Adobe Real-Time CDP Collaboration, um Benutzende auf bestimmte Konten zu beschränken. Erstellen Sie eine benutzerdefinierte Rolle, verknüpfen Sie sie mit einem oder mehreren Collaboration-Konten und weisen Sie ihr Benutzer zu.

## Voraussetzungen

Sie benötigen die Rolle **[!UICONTROL Collaboration-Manager]**, um Konten zu erstellen und Berechtigungen zu verwalten. Die Rolle gewährt Zugriff auf alle bestehenden und zukünftigen Collaboration-Konten in der Organisation. Dieser Zugriff umfasst die Daten, Zielgruppen, Verbindungen und Workflows, die mit diesen Konten verknüpft sind.

## Kontospezifische Rolle erstellen

Erstellen Sie ein separates Collaboration-Konto, wenn ein Team oder eine Marke ihre Arbeit separat verwalten muss. Erstellen Sie dann eine Rolle für das Konto.

1. Erstellen Sie ein Collaboration-Konto für das Team.
1. Öffnen Sie den Arbeitsbereich **[!UICONTROL Berechtigungen]**.
1. Select **[!UICONTROL Rolle erstellen]**.
1. Rollennamen eingeben.
1. Select **[!UICONTROL Collaboration]** aus der Dropdown-Liste Produkt.
1. Select : Das Collaboration-Konto, auf das Benutzerinnen und Benutzer zugreifen sollten.
1. Weisen Sie die Collaboration-Ressourcenberechtigungen zu, die das Team benötigt.
1. Speichern Sie die Rolle.

## Zuweisen von Benutzern zur Rolle

Fügen Sie die Personen hinzu, die Zugriff auf das Konto benötigen.

1. Öffnen Sie die neue Rolle.
1. Select **[!UICONTROL Benutzer hinzufügen]**.
1. Suchen Sie nach den Benutzern, die Sie hinzufügen möchten, und wählen Sie sie aus.
1. Wählen Sie **[!UICONTROL Speichern]** aus.

Die benutzerdefinierte Rolle gewährt nur Zugriff auf die Collaboration-Konten, die mit dieser Rolle verknüpft sind.

## Beispiel: Zugriff nach Team beschränken

Eine Sportliga verwaltet drei Mannschaften in einer Collaboration-Organisation. Erstellen Sie für jedes Team ein separates Konto und eine benutzerdefinierte Rolle:

| Collaboration-Konto | Benutzerdefinierte Rolle |
| --- | --- |
| Team 1 | Team 1-Benutzer |
| Team 2 | Team 2-Benutzer |
| Team 3 | Team 3-Benutzer |

Weisen Sie Benutzer der Rolle für ihr Team zu. Beispielsweise gewährt die Rolle Team 1-Benutzer Zugriff auf das Team 1-Konto, nicht auf Team 2 oder Team 3.
