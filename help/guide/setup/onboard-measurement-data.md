---
title: Hinzufügen und Verwalten von Messdaten
description: Erfahren Sie, wie Sie Messdaten zu Adobe Real-Time CDP Collaboration hinzufügen.
audience: admin, publisher, advertiser
badgelimitedavailability: label="Eingeschränkte Verfügbarkeit" type="Informative" url="https://helpx.adobe.com/de/legal/product-descriptions/real-time-customer-data-platform-collaboration.html newtab=true"
exl-id: 739d31b9-3f00-477d-b6be-995c7767c6ca
TQID: https://experienceleague.adobe.com/uJgTdRoA4K-Y-Me287MRvI5-jmuW2glaigB8JMAtME4
product_v2:
  - id: fdddec33-c9cb-4459-b8b6-2664395a6f10
    internal-label: Real-Time Customer Data Platform
topic_v2:
  - id: c2be0313-b3ae-45e0-b454-d20bf54b23f2
    internal-label: Measurement
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
source-git-commit: 3ce7e66b31332836fd6cc6137c94622436505cc9
workflow-type: tm+mt
source-wordcount: '2720'
ht-degree: 4%
---
# Hinzufügen und Verwalten von Messdaten {#add-and-manage-measurement-data}

>[!CONTEXTUALHELP]
>id="rtcdp_collaboration_onboard_measurement_data"
>title="Mehr dazu"
>abstract=""

>[!CONTEXTUALHELP]
>id="rtcdp_collaboration_measurement_data_target_fields"
>title="Zielfelder"
>abstract="Platzhalter für Zielfelder von Messungen."

>[!CONTEXTUALHELP]
>id="rtcdp_collaboration_measurement_data_source_fields"
>title="Quellfelder"
>abstract="Platzhalter für Quellfelder von Messungen."

>[!CONTEXTUALHELP]
>id="rtcdp_collaboration_import_measurement_mapping_source_fields"
>title="Zuordnen von Quellfeldern"
>abstract="Platzhalter für Quellfeld-Messzuordnung."

>[!CONTEXTUALHELP]
>id="rtcdp_collaboration_import_measurement_mapping_target_fields"
>title="Zuordnen von Zielfeldern"
>abstract="Platzhalter für Zielfeld-Messzuordnung."

{{limited-availability-release-note}}

In diesem Dokument werden die Schritte zum Hinzufügen von Kampagnenmessdaten zu Adobe Real-Time CDP Collaboration beschrieben. Publisher können mit Adobe-Teams zusammenarbeiten, um Campaign-Messdaten hochzuladen. Nachdem diese Daten hochgeladen und verarbeitet wurden, können sowohl der Publisher als auch der Advertiser umfassende [Kampagnenmessberichte](/help/guide/collaborate/measure.md) anzeigen.

## Hinzufügen von Messdaten {#add-measurement-data}

Als Advertiser können Sie Ihre Messdaten mit Konversionsereignissen zur Verwendung in Kampagnenmessberichten in Collaboration hochladen. Konversionsdaten umfassen in der Regel Felder wie Benutzerkennung (z. B. Hash-E-Mail- oder Geräte-IDs), Zeitstempel des Konversionsereignisses und bestimmte Details des Konversionsereignisses wie Kauf oder Anmeldung.

Um Messdaten zu beziehen, navigieren Sie im Arbeitsbereich **[!UICONTROL Setup]** zur Registerkarte **[!UICONTROL Meine Messdaten]**. Select das Symbol zum Hinzufügen (![Symbol hinzufügen.](/help/assets/icons/plus.png)) und wählen Sie dann **[!UICONTROL Messdaten]** aus.

Wenn dies Ihre ersten Messdaten sind, können Sie auch die Option **[!UICONTROL Hinzufügen]** auswählen.

![Registerkarte „Meine Messdaten“ mit hervorgehobener Option „Hinzufügen“ und Option „Messdaten“.](../../assets/setup/add-manage-measurement-data/add-measurement-data.png){zoomable="yes"}

Der Bildschirm **[!UICONTROL Messdaten hinzufügen]** wird angezeigt, der eine Zusammenfassung der Schritte zur Quelle der Messdaten anzeigt. Select **[!UICONTROL Onboarding starten]**.

![Der Bildschirm „Messdaten hinzufügen“ mit einer Zusammenfassung der Schritte zur Quelle der Messdaten und der hervorgehobenen Option „Onboarding starten“.](../../assets/setup/add-manage-measurement-data/add-measurement-data-screen.png){zoomable="yes"}

### Datenverbindung und Details {#data-connection-and-details}

In diesem Schritt müssen Sie Ihre Datenverbindung konfigurieren und die Details für Ihre Messdaten angeben.

#### Select-Messdatentyp {#select-measurement-data-type}

Der Messdatentyp definiert die Art der Ereignisse, die für die Kampagnenmessung eingebracht werden. Derzeit ist der unterstützte Typ „Konversionsdaten“.

Select **[!UICONTROL Konversionsdaten]** als Messdatentyp, gefolgt von **[!UICONTROL Weiter]**.

![Der Schritt „Datenverbindung und Details“, in dem der Messdatentyp und die Option „Weiter“ hervorgehoben werden.](../../assets/setup/add-manage-measurement-data/select-measurement-data-type.png){zoomable="yes"}

#### Auswählen der Datenverbindung {#select-data-connection}

Eine Datenverbindung ist die Quelle, aus der Sie Messdaten in Collaboration beziehen. Nachdem Sie Ihre erste Datenverbindung hergestellt und Ihren ersten Satz von Messdaten bezogen haben, können Sie mit derselben Datenverbindung weitere Messdaten beziehen.

Um eine Datenverbindung hinzuzufügen, wählen Sie **[!UICONTROL Neue Datenverbindung hinzufügen]** und wählen Sie dann **[!UICONTROL Weiter]**.

![Der Schritt „Datenverbindung und Details“, in dem die Option „Neue Datenverbindung hinzufügen“ und die Option „Weiter“ hervorgehoben werden.](../../assets/setup/add-manage-measurement-data/select-measurement-data-connection.png){zoomable="yes"}

#### Auswählen der Datenquelle {#select-data-source}

Wählen Sie anschließend die Quelle für Ihre Datenverbindung aus. Derzeit ist Adobe Experience Platform die einzige unterstützte Datenquelle.

Select Ihre Datenquelle und wählen Sie dann **[!UICONTROL Weiter]**.

![Der Schritt „Datenverbindung und Details“, in dem die Adobe Experience Platform-Option und die nächste Option hervorgehoben werden.](../../assets/setup/add-manage-measurement-data/select-measurement-data-source.png){zoomable="yes"}

#### Sandbox auswählen {#select-sandbox}

Select : Die Sandbox mit den Messdaten, die Sie für Collaboration-Kampagnenmessberichte verwenden möchten. Wählen Sie die Sandbox aus der Liste der verfügbaren Sandboxes und dann **[!UICONTROL Weiter]** aus.

![Der Schritt „Datenverbindung und Details“, in dem die Produktions-Sandbox und die Option „Weiter“ hervorgehoben sind.](../../assets/setup/add-manage-measurement-data/select-sandbox.png){zoomable="yes"}

#### Select-Messdatensatz {#select-measurement-dataset}

Eine Liste der Datensätze in der ausgewählten Sandbox wird angezeigt. Select einen Datensatz als Messdaten hinzufügen und dann **[!UICONTROL Weiter]** auswählen. Sie können die Suchoption verwenden, um den bevorzugten Datensatz zu filtern und zu finden.

![Der Schritt „Datenverbindung und Details“, in dem die Suchoption, der Beispielereignisdatensatz und die Option „Weiter“ hervorgehoben werden.](../../assets/setup/add-manage-measurement-data/select-measurement-dataset.png){zoomable="yes"}

#### Name und Details angeben {#provide-name-and-details}

Geben Sie als Nächstes einen Namen und eine Beschreibung für Ihre Datenverbindung an. Diese Informationen helfen Ihnen später bei der Identifizierung der Datenverbindung.

![Der Schritt „Datenverbindung und Details“ mit der Option, einen Namen und eine Beschreibung anzugeben.](../../assets/setup/add-manage-measurement-data/data-connection-name-details.png){zoomable="yes"}

### Zuordnung {#mapping}

Der nächste Schritt besteht darin, Felder aus Ihren Messdaten den entsprechenden Zielfeldern zuzuordnen, die in Collaboration verwendet werden. Sie können Ihren Ereignisdatensatz auch mit Attributen aus dem Echtzeit-Kundenprofil anreichern, indem Sie Join-Schlüssel zuordnen und diese Attribute zum Aufschlüsseln von Messberichten verwenden.

#### Anreichern von Ereignisdaten {#enrich-event-data}

Um Ihre Ereignisdaten anzureichern, wählen Sie die Option **[!UICONTROL Source-Feldverknüpfungsschlüssel]** aus.

![Der Bildschirm „Zuordnung“ mit hervorgehobener Option &quot;Source Field Join Key“.](../../assets/setup/add-manage-measurement-data/select-source-field-join-key.png){zoomable="yes"}

Wählen Sie im Dialogfeld **[!UICONTROL Source-Feldverknüpfungsschlüssel]** das Quellfeld und dann **[!UICONTROL Select]** aus.

![Das Dialogfeld für die Source-Feldverknüpfungsschlüssel, in dem das Source-Feld und die Option Weiter hervorgehoben sind.](../../assets/setup/add-manage-measurement-data/source-field-join-key-dialog.png){zoomable="yes"}

Wählen Sie als Nächstes die Option **[!UICONTROL Profilverknüpfungsschlüssel]** aus. Wählen Sie im Dialogfeld **[!UICONTROL Profilverknüpfungsschlüssel]** das Profilfeld aus der Liste aus. Sie können die Suchoption verwenden, um das gewünschte Feld zu finden. Wählen Sie dann zur Bestätigung **[!UICONTROL Select]** aus.

![Das Dialogfeld für den Profilverknüpfungsschlüssel mit Hervorhebung des Suchschlüssels, des ausgewählten Profilfelds und der Option Weiter.](../../assets/setup/add-manage-measurement-data/profile-join-key-dialog.png){zoomable="yes"}

#### Zuordnen von Feldern {#mapping-fields}

Um mit der Zuordnung von Quellfeldern aus Ihren Messdaten zu den Zielfeldern in Collaboration zu beginnen, wählen Sie das leere Quellfeld im Bildschirm **[!UICONTROL Zuordnung]** aus.

![Der Bildschirm „Zuordnung“ mit hervorgehobenem leerem Quellfeld.](../../assets/setup/add-manage-measurement-data/mapping-screen.png){zoomable="yes"}

Das Dialogfeld **[!UICONTROL Select-Quellfeld]** wird angezeigt und zeigt eine Liste der verfügbaren Quellfelder an, die unter Optionen wie **[!UICONTROL Identity-Namespace]** und **[!UICONTROL Ereignisschema]** gruppiert sind. Sie können die Suchoption verwenden, um das Quellfeld aus der Liste zu filtern und zu finden.

Wählen Sie das gewünschte Quellfeld aus, gefolgt von **[!UICONTROL Select]**.

![Das Dialogfeld &quot;Select-Quellfeld“, in dem das E-Mail-Quellfeld und die Select-Option hervorgehoben sind.](../../assets/setup/add-manage-measurement-data/select-source-field-dialog.png){zoomable="yes"}

Ordnen Sie anschließend das ausgewählte Quellfeld mithilfe des Dropdown-Menüs einem entsprechenden Zielfeld zu. Alle verfügbaren Zielfelder sind die für Ihr Mitarbeiter-Konto konfigurierten [Übereinstimmungsschlüssel](./onboard-account.md#set-up-match-keys).

![Das Dropdown-Menü mit allen verfügbaren Zielfeldern, die dem ausgewählten Quellfeld zugeordnet werden sollen.](../../assets/setup/add-manage-measurement-data/select-target-field-dropdown.png){zoomable="yes"}

Sie können bei Bedarf Zuordnungszeilen hinzufügen oder entfernen. Wenn Sie ein nicht-gehashtes Quellfeld einem gehashten Zielfeld zuordnen müssen (z. B. das Zuordnen einer Nur-Text-E-Mail zu [!UICONTROL gehashten E-Mails]), verwenden Sie die Option **[!UICONTROL Umwandlung anwenden]**, um das erforderliche Hashing anzuwenden.

Wenn Sie fertig sind, überprüfen Sie die zugeordneten Felder und fügen Sie die Schlüssel hinzu, wenn die Anreicherung aktiviert ist. Wählen Sie dann **[!UICONTROL Weiter]** aus.

![Der Bildschirm „Zuordnung“ mit den zugeordneten Feldern, den Join-Schlüsseln (wenn die Anreicherung aktiviert ist) und der hervorgehobenen Option „Weiter“.](../../assets/setup/add-manage-measurement-data/review-mapping.png){zoomable="yes"}

### Einverständnisverwaltung {#manage-consent}

Bevor Sie fortfahren, müssen Sie bestätigen, dass Ihre Datennutzung in Collaboration mit Ihren Real-Time CDP-Data-Governance-Richtlinien übereinstimmt. Alle Daten müssen gemäß den Einverständnisanforderungen oder anwendbaren benutzerdefinierten Einverständnisrichtlinien vorgefiltert werden, sodass keine weitere Verarbeitung erforderlich ist.

Um Ihre Bestätigung zu bestätigen, wählen Sie **[!UICONTROL Weiter]**.

![Der Bildschirm „Einverständnis verwalten“, auf dem eine Bestätigung erforderlich ist, mit hervorgehobener Option „Weiter“.](../../assets/setup/add-manage-measurement-data/manage-consent.png){zoomable="yes"}

Wenn Sie [die Profilanreicherung während des Zuordnungsschritts](#enrich-event-data) aktivieren, können Sie Einverständnisrichtlinien aus einer Liste vordefinierter Optionen konfigurieren. Dazu gehören:

* **Marketing-Aktionen**: Mithilfe dieser Marketing-Aktionen können Sie steuern, welche Zielgruppendaten aus Experience Platform in Collaboration importiert werden sollen.
* **Einverständnisregeln**: Select legt die Einverständnisregeln fest, die auf Daten angewendet werden sollen, die in Collaboration bezogen werden.
* **Zielgruppe**: Verwenden Sie den Zielgruppenfilter, um Zielgruppenprofile zur Zustimmung ein- oder auszuschließen.

>[!NOTE]
>
>**[!UICONTROL Data Collaboration]** unterstützt Datennutzungsbeschriftungen mit C4, C5 und C9, während **[!UICONTROL Data Science]** nur C9 unterstützt. Weitere Informationen zu Datennutzungskennzeichnungen finden Sie in der Dokumentation zu Experience Platform:
>
>* [Datennutzungs-Labels – Übersicht](https://experienceleague.adobe.com/de/docs/experience-platform/data-governance/labels/overview){target="_blank"}
>* [Glossar](https://experienceleague.adobe.com/de/docs/experience-platform/data-governance/labels/reference){target="_blank"}

Select verwendet die bevorzugten Einstellungen und wählt dann **[!UICONTROL Weiter]** aus.

![Der Bildschirm „Einverständnis verwalten“ mit Einverständniskonfigurationsoptionen, wenn die Profilanreicherung aktiviert ist, wobei die Option „Weiter“ hervorgehoben ist.](../../assets/setup/add-manage-measurement-data/manage-consent-configuration-options.png){zoomable="yes"}

Bevor Sie fortfahren, müssen Sie die Bedingungen im Dialogfeld **[!UICONTROL Governance-Richtlinie und Durchsetzungsaktionen]** bestätigen und akzeptieren. Aktivieren Sie das Kontrollkästchen in Select, gefolgt von **[!UICONTROL OK]**.

![Das Dialogfeld für Governance-Richtlinie und Durchsetzungsaktionen, in dem das Kontrollkästchen und die Option „OK“ hervorgehoben sind.](../../assets/setup/add-manage-measurement-data/governance-policy-enforcement-actions-dialog.png){zoomable="yes"}

#### Zielgruppenfilter {#audience-filter}

Um bestimmte Zielgruppenprofile für das Einverständnis ein- oder auszuschließen, verwenden Sie das Dropdown-Menü **[!UICONTROL Zielgruppenfilter]**. Wenn Sie diesen Filter auswählen, wird die Benutzeroberfläche aktualisiert und zeigt die Option **[!UICONTROL Zielgruppen durchsuchen]** an. Select **[!UICONTROL Zielgruppen durchsuchen]**.

![Der Bildschirm „Einverständnis verwalten“ zeigt die Option „Zielgruppen durchsuchen“, nachdem der Zielgruppenfilter ausgewählt wurde.](../../assets/setup/add-manage-measurement-data/browse-audiences.png){zoomable="yes"}

Das Dialogfeld **[!UICONTROL Select-Zielgruppen]** wird angezeigt. Wählen Sie eine Zielgruppe aus der Liste aus, gefolgt von **[!UICONTROL Select]**.

![Das Dialogfeld &quot;Select-Zielgruppen“, in dem die ausgewählte Zielgruppe und die Select-Option hervorgehoben sind.](../../assets/setup/add-manage-measurement-data/select-audiences-dialog.png){zoomable="yes"}

Die ausgewählte Zielgruppe wird jetzt angezeigt, mit der Option, sie bei Bedarf zu entfernen. Überprüfen Sie Ihre Einverständniseinstellungen und wählen Sie dann **[!UICONTROL Weiter]** aus.

![Der Bildschirm „Einverständnis verwalten“, auf dem die ausgewählte Zielgruppe für das Einverständnis und die Option Weiter hervorgehoben sind.](../../assets/setup/add-manage-measurement-data/audience-for-consent.png){zoomable="yes"}

### Konversionsereignis hinzufügen {#add-conversion-event}

Definieren Sie anschließend die Konversionsereignisse, mit denen Sie die Wirkung Ihrer Kampagnen messen möchten, z. B. Site-Besuche, Registrierungen oder abgeschlossene Käufe. Sie können bis zu **3** verschiedene Konversionsereignisse für die Messung angeben.

Geben Sie den Namen des Konversionsereignisses ein und wählen Sie dann im Dropdown-Menü den Konversionstyp aus.

![Der Bildschirm „Konversionsereignis hinzufügen“, in dem das Dropdown-Menü „Konversionstyp“ hervorgehoben ist, wurde erweitert.](../../assets/setup/add-manage-measurement-data/conversion-type-dropdown.png){zoomable="yes"}

Sie können einen Wert für die Konversion eingeben oder das Feld leer lassen, wenn Sie zu diesem Zeitpunkt keinen Wert zuweisen möchten.

![Der Bildschirm „Konversionsereignis hinzufügen“ mit hervorgehobener Option „Konversionswert“.](../../assets/setup/add-manage-measurement-data/conversion-value.png){zoomable="yes"}

Als Nächstes müssen Sie den Duplizierungsschlüssel angeben, um anzugeben, welche Zeilen in Ihrem Ereignisdatensatz zum selben zugrunde liegenden Konversionsereignis gehören (z. B. derselbe Zeitstempel während eines Anmeldevorgangs). Dadurch wird verhindert, dass dieselbe Konversion in Messberichten mehrmals gezählt wird. Wählen Sie dazu **[!UICONTROL Duplizierungsschlüssel]** aus. Suchen Sie im Dialogfeld **[!UICONTROL Duplizierungsschlüssel]** den Schlüssel, wählen Sie ihn aus und dann **[!UICONTROL Select]**.

![Das Dialogfeld für den Duplizierungsschlüssel mit dem ausgewählten Schlüssel und der Select-Option.](../../assets/setup/add-manage-measurement-data/duplication-key-dialog.png){zoomable="yes"}

Nach Angabe des Duplizierungsschlüssels können Sie bis zu **5** Bedingungen hinzufügen, um nur relevante Zeilen aus dem Ereignisdatensatz für die Konvertierung einzuschließen. Wählen Sie alle oder eine dieser Bedingungen aus.

Select **[!UICONTROL Bedingung hinzufügen]** und dann die Option „Bedingung“ auswählen.

![Der Bildschirm „Konversionsereignis hinzufügen“, in dem die Bedingungsoption nach der Auswahl der Option „Bedingung hinzufügen“ hervorgehoben ist.](../../assets/setup/add-manage-measurement-data/add-condition.png){zoomable="yes"}

Suchen Sie im Dialogfeld **[!UICONTROL Select-Quellfeld]** ein Quellfeld für die Bedingungsregel, gefolgt von **[!UICONTROL Select]**, und wählen Sie es aus.

![Das Dialogfeld &quot;Select-Quellfeld“, in dem das Feld „Ereignistyp“ und die Option &quot;Select&quot; hervorgehoben sind.](../../assets/setup/add-manage-measurement-data/select-condition-field.png){zoomable="yes"}

Wählen Sie im Dropdown-Menü einen logischen Operator aus und geben Sie dann den Wert für die Bedingungsregel ein.

![Der Bildschirm Konversionsereignis hinzufügen mit hervorgehobener Dropdown-Liste für den logischen Operator und der Option „Wert“.](../../assets/setup/add-manage-measurement-data/logic-operator-dropdown.png){zoomable="yes"}

Um ein weiteres Konversionsereignis hinzuzufügen, wählen Sie **[!UICONTROL Konversion hinzufügen]**. Sie können insgesamt bis zu **3** Konversionsereignisse einbeziehen. Überprüfen Sie abschließend die Konversionskonfigurationen und wählen Sie **[!UICONTROL Weiter]** aus.

![Der Bildschirm „Konversionsereignis hinzufügen“ mit hervorgehobenen Konversionsereigniskonfigurationen und der hervorgehobenen Option „Weiter“.](../../assets/setup/add-manage-measurement-data/add-conversion-event.png){zoomable="yes"}

### Überprüfung {#review}

Der Bildschirm **[!UICONTROL Überprüfen]** wird mit einer Zusammenfassung der Einstellungen für Messdaten angezeigt. Überprüfen und stellen Sie sicher, dass alle Informationen korrekt sind. Wenn Sie einen Abschnitt ändern müssen, verwenden Sie die Option **[!UICONTROL Bearbeiten]**.

Wählen Sie abschließend **[!UICONTROL Abschließen]**, um das Hinzufügen Ihrer Messdaten abzuschließen.

![Der Überprüfungsbildschirm mit einer hervorgehobenen Zusammenfassung der Einstellungen für Messdaten und der hervorgehobenen Option „Abschließen“.](../../assets/setup/add-manage-measurement-data/review-measurement-data.png){zoomable="yes"}

Ein Bestätigungsdialogfeld bestätigt, dass Ihre Messdaten erfolgreich erstellt wurden. Die neuen Konversionsereignisse, die anhand Ihrer Messdaten konfiguriert wurden, werden im Arbeitsbereich **[!UICONTROL Meine Messdaten]** angezeigt.

![Mein Arbeitsbereich für Messdaten zeigt eine Liste der Konversionsereignisse an, die aus Ihren Messdaten konfiguriert wurden.](../../assets/setup/add-manage-measurement-data/conversion-event-list.png){zoomable="yes"}

Wählen Sie in der Rasteransicht oder Tabellenansicht ein Zeilenelement oder die Option **[!UICONTROL Konversion anzeigen]** auf einer Ereigniskarte aus, um einen Überblick über ein bestimmtes Konversionsereignis zu erhalten. Es werden der Status, die Quelle und der Name der Datenverbindung des Ereignisses zusammen mit detaillierten Bedienfeldern für Folgendes angezeigt:

* **[!UICONTROL Konversionsdetails]**: Zeigt wichtige Informationen zur Konversion an, einschließlich des Typs, des zum Identifizieren eindeutiger Ereignisse verwendeten Duplizierungsschlüssels und des zugewiesenen Konversionswerts (falls angegeben).
* **[!UICONTROL Bedingungen]**: Zeigt die auf dieses Konversionsereignis angewendeten Bedingungsregeln an.

![Der Bildschirm „Übersicht“ mit den Details für ein Konversionsereignis.](../../assets/setup/add-manage-measurement-data/conversion-event-overview.png){zoomable="yes"}

## Messdaten bearbeiten {#edit-measurement-data}

Nachdem Sie Ihre Messdaten abgerufen haben, können Sie die Details und Bedingungsregeln eines Konversionsereignisses jederzeit bearbeiten.

Wählen Sie auf der Registerkarte **[!UICONTROL Meine Messdaten]** die Option mit den Auslassungspunkten (![Symbol Mehr](/help/assets/icons/more.png)) auf der entsprechenden Konversionsereigniskarte aus. Wählen Sie dann **[!UICONTROL Konversion anzeigen]** aus dem Dropdown-Menü aus, um die detaillierte Seite für dieses Konversionsereignis zu öffnen.

![Registerkarte „Meine Messdaten“ mit geöffnetem Menü mit Auslassungspunkten und hervorgehobener Option „Konvertierung anzeigen“.](/help/assets/setup/add-manage-measurement-data/conversion-event-list.png){zoomable="yes"}

### Name und Beschreibung bearbeiten {#edit-name-and-description}

Um den Namen und die Beschreibung des Ereignisses zu aktualisieren, wählen Sie das Bearbeitungssymbol (![Bearbeitungssymbol](/help/assets/icons/edit.png)) oben rechts auf der Seite aus.

![Die Ereignisseite für den Site-Besuch mit dem hervorgehobenen Bearbeitungssymbol oben rechts.](/help/assets/setup/add-manage-measurement-data/edit-name-description.png){zoomable="yes"}

Aktualisieren Sie im Dialogfeld **[!UICONTROL Namen und Beschreibung bearbeiten]** die Felder mit den gewünschten Werten und wählen Sie dann **[!UICONTROL Speichern]**, um Ihre Änderungen anzuwenden.

![Das Dialogfeld „Namen und Beschreibung bearbeiten“ mit hervorgehobener Option „Speichern“.](/help/assets/setup/add-manage-measurement-data/edit-name-description-dialog.png){zoomable="yes"}

Es wird ein Bestätigungsdialogfeld angezeigt, das bestätigt, dass die Details erfolgreich aktualisiert wurden.

### Bearbeiten von Konversionsdetails {#edit-conversion-details}

Sie können die folgenden Konversionsdetails des Ereignisses aktualisieren:

| Feld | Beschreibung |
|-------------------|-------------|
| Konversionstyp | Die Kategorie des Konversionsereignisses, z. B. Site-Besuch, Kauf oder Anmeldung. |
| Duplizierungsschlüssel | Kennung für Zeilen im Ereignisdatensatz, die zum selben Konversionsereignis gehören (z. B. derselbe Zeitstempel). Verhindert doppelte Zählungen. |
| Konversionswert | Der Wert, der jeder Konversion zugeordnet ist. |

{style="table-layout:auto"}

Um mit der Bearbeitung zu beginnen, wählen Sie **[!UICONTROL Bearbeiten]** im Bedienfeld **[!UICONTROL Konversionsdetails]** aus.

![Die Ereignisseite für den Site-Besuch, auf der die Option „Bearbeiten“ im Bedienfeld „Konversionsdetails“ hervorgehoben ist.](/help/assets/setup/add-manage-measurement-data/edit-conversion-details.png){zoomable="yes"}

Verwenden Sie im Dialogfeld **[!UICONTROL Konversionsdetails bearbeiten]** das Dropdown-Menü, um den Konversionstyp zu aktualisieren. Sie können einen Wert für die Konversion eingeben oder leer lassen, wenn Sie keinen Wert zuweisen möchten. Um den Duplizierungsschlüssel zu bearbeiten, wählen Sie die Option Vorhandener Schlüssel aus.

![Der Dialog „Konversionsdetails bearbeiten“ mit hervorgehobener Option „Beispiel-Personen-ID“.](/help/assets/setup/add-manage-measurement-data/edit-conversion-details-dialog.png){zoomable="yes"}

Das Dialogfeld **[!UICONTROL Duplizierungsschlüssel]** zeigt eine Liste der verfügbaren Felder an, die unter Optionen wie **[!UICONTROL Identity-Namespace]** und **[!UICONTROL Ereignisschema]** gruppiert sind. Suchen Sie den gewünschten Schlüssel und wählen Sie ihn aus, gefolgt von **[!UICONTROL Select]**.

![Das Dialogfeld „Duplikationsschlüssel“, das den ausgewählten Schlüssel und die Select-Option anzeigt.](../../assets/setup/add-manage-measurement-data/edit-duplication-key-dialog.png){zoomable="yes"}

Überprüfen Sie abschließend die Aktualisierungen und wählen Sie **[!UICONTROL Speichern]**, um Ihre Änderungen anzuwenden.

![Der Dialog „Konversionsdetails bearbeiten“ mit hervorgehobener Option „Speichern“.](/help/assets/setup/add-manage-measurement-data/edit-conversion-details-save.png){zoomable="yes"}

Es wird ein Bestätigungsdialogfeld angezeigt, das bestätigt, dass die Details erfolgreich aktualisiert wurden.

### Bearbeiten von Bedingungen {#edit-conditions}

Bedingungsregeln geben an, welche Datenzeilen aus Ihrem Ereignis-Datensatz als Konversionen einbezogen werden. Aktualisieren Sie diese Regeln nach Bedarf, damit Ihre Messung nur die für Ihre Analyse relevantesten Daten widerspiegelt.

Um Bedingungen zu bearbeiten, wählen Sie **[!UICONTROL Bearbeiten]** im Bedienfeld **[!UICONTROL Bedingungen]** aus.

![Die Ereignisseite für den Site-Besuch, auf der die Option „Bearbeiten“ im Bedienfeld „Bedingungen“ hervorgehoben ist.](/help/assets/setup/add-manage-measurement-data/edit-conditions.png){zoomable="yes"}

Im Dialogfeld **[!UICONTROL Konversionsregeln bearbeiten]** können Sie die aktuellen Details aller Bedingungen anzeigen. Select bietet eine vorhandene Bedingungsoption zur Aktualisierung ihrer Details, einschließlich Quellfeld, Logikregel und Wert.

![Der Dialog „Konversionsregeln bearbeiten“, in dem die Optionen zum Bearbeiten des Quellfelds, der Logikregel und des Werts einer vorhandenen Bedingung hervorgehoben sind.](/help/assets/setup/add-manage-measurement-data/edit-exisiting-condition.png){zoomable="yes"}

Um zusätzliche Konversionsregeln einzuschließen, wählen Sie **[!UICONTROL Bedingung hinzufügen]**. Wählen Sie dann die neue Option Leere Bedingung aus.

![Der Dialog „Konversionsregeln bearbeiten“, der die neue Option „Leere Bedingung“ nach Auswahl der Option „Bedingung hinzufügen“ anzeigt.](/help/assets/setup/add-manage-measurement-data/edit-conversion-rules-add-condition.png){zoomable="yes"}

Im Dialogfeld **[!UICONTROL Select-Quellfeld]** können Sie verfügbare Felder sehen, die unter Optionen wie **[!UICONTROL Identity-Namespace]** und **[!UICONTROL Ereignisschema]** gruppiert sind. Select : Wählen Sie das entsprechende Feld aus, das Sie für Ihre Bedingung verwenden möchten, und wählen Sie dann **[!UICONTROL Select]**. Sie können die Option **[!UICONTROL Suchen]** verwenden, um Ihr bevorzugtes Feld schnell zu finden.

![Das Dialogfeld &quot;Select-Quellfeld“, das das ausgewählte Feld und die Select-Option anzeigt.](../../assets/setup/add-manage-measurement-data/edit-condition-source-key.png){zoomable="yes"}

Wählen Sie anschließend im Dropdown-Menü einen logischen Operator aus der verfügbaren Liste aus und geben Sie einen Wert für die Bedingung ein.

![Der Dialog „Konversionsregeln bearbeiten“, in dem das Dropdown-Menü „Logik“ hervorgehoben ist.](../../assets/setup/add-manage-measurement-data/edit-condition-logic-dropdown.png){zoomable="yes"}

Verwenden Sie **[!UICONTROL Alle Bedingungen einschließen]**, wenn alle angegebenen Bedingungen für jede Konvertierung erforderlich sind, oder verwenden Sie **[!UICONTROL Bedingungen einschließen]**, um Konversionen zuzulassen, die mindestens einer Bedingung entsprechen. Wenn Sie die Aktualisierung abgeschlossen haben, überprüfen Sie und wählen Sie **[!UICONTROL Speichern]** aus, um die Änderungen anzuwenden.

![Der Dialog „Konversionsregeln bearbeiten“ mit hervorgehobener Option „Speichern“.](/help/assets/setup/add-manage-measurement-data/edit-conversion-rules-save.png){zoomable="yes"}

Es wird ein Bestätigungsdialogfeld angezeigt, das bestätigt, dass die Details erfolgreich aktualisiert wurden.

## Messdaten löschen {#delete-measurement-data}

Durch das Löschen von Messdaten werden das zugehörige Konversionsereignis und alle verknüpften Messdetails dauerhaft aus Ihrem Projekt entfernt. Alle Messberichte, die auf dieses Ereignis angewiesen sind, verlieren die entsprechenden Konversionsmetriken und können nicht mehr aktualisiert werden. Diese Aktion kann nicht rückgängig gemacht werden.

Um ein vorhandenes Konversionsereignis zu löschen, gehen Sie zur Registerkarte **[!UICONTROL Meine Messdaten]** im Arbeitsbereich **[!UICONTROL Setup]**. Wählen Sie in der Rasteransicht **[!UICONTROL Löschen]** in der entsprechenden Ereigniskarte. Wählen Sie in der Tabellenansicht das Löschsymbol (![Löschsymbol](/help/assets/common/delete.svg)) neben dem Ereignisnamen aus.

![Registerkarte für meine Messdaten, auf der die Löschoption in einer Konversionsereigniszeile hervorgehoben ist.](/help/assets/setup/add-manage-measurement-data/delete-measurement-data.png){zoomable="yes"}

Das Dialogfeld **[!UICONTROL Messung löschen]** erscheint, in dem Sie aufgefordert werden, das Löschen des Ereignisses zu bestätigen. Wählen Sie **[!UICONTROL Löschen]** aus.

![Das Dialogfeld „Messung löschen“ mit hervorgehobener Option „Löschen“.](/help/assets/setup/add-manage-measurement-data/delete-measurement-dialog.png){zoomable="yes"}

Es wird ein Bestätigungsdialogfeld angezeigt, das bestätigt, dass das Konversionsereignis erfolgreich gelöscht wurde.

## Nächste Schritte {#next-steps}

Sie haben die Beschaffung Ihrer Messdaten in Collaboration abgeschlossen. Als Advertiser können Sie jetzt Attributionsberichte erstellen, um zu untersuchen, wie Ihre Kampagnen Konversionen fördern und die Gesamtwirkung messen. Wenn Sie Publisher sind, bitten Sie Ihren Mitarbeiter, einen Attributionsbericht für Ihre Kampagnen zu erstellen. Detaillierte Anweisungen finden Sie im Handbuch [Attributionsbericht erstellen](../collaborate/measure.md#create-attribution-report).
