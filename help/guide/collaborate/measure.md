---
title: Leistung messen
description: Messen Sie die Leistung Ihrer Kampagnen über verschiedene Kanäle hinweg. Erfahren Sie, wie Sie verschiedene Berichte verwenden und interpretieren.
audience: admin, publisher, advertiser
badgelimitedavailability: label="Eingeschränkte Verfügbarkeit" type="Informative" url="https://helpx.adobe.com/de/legal/product-descriptions/real-time-customer-data-platform-collaboration.html newtab=true"
exl-id: c92b263e-1f96-49f1-841a-ef2e97a4cb9a
TQID: https://experienceleague.adobe.com/pr-qF4sd-NHd55kxh1dCstHRnVCUEhIvtv-47-ljiu4
product_v2:
  - id: fdddec33-c9cb-4459-b8b6-2664395a6f10
    internal-label: Real-Time Customer Data Platform
feature_v2:
  - id: ba929a52-9339-4154-9487-317dc875a3c7
    internal-label: Use cases
topic_v2:
  - id: c2be0313-b3ae-45e0-b454-d20bf54b23f2
    internal-label: Measurement
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
source-git-commit: ab26b139fe8ea3d22e38b234b55862c4d83b5c54
workflow-type: tm+mt
source-wordcount: '2776'
ht-degree: 5%
---
# Leistung messen

{{limited-availability-release-note}}

>[!IMPORTANT]
>
>Der Arbeitsbereich **[!UICONTROL Messen]** ist nur verfügbar, wenn der Anwendungsfall **Messen** während des Verbindungsprozesses [&#x200B; aktiviert wurde](../connect/establishing-connections.md#connection-settings). Weitere Informationen zu Anwendungsfällen finden Sie im Handbuch [Projekte verwalten](./manage-projects.md#project-use-cases).

Erfahren Sie mehr über die verfügbaren Berichte in Adobe Real-Time CDP Collaboration und lernen Sie, wie Sie die Leistung Ihrer Marketing-Kampagnen kanalübergreifend messen und analysieren können.

## Voraussetzungen {#prerequisites}

Bevor Sie auf die Messberichte in Collaboration zugreifen können, müssen Sie:

* [Verbinden](/help/guide/connect/establishing-connections.md) mit einem Mitarbeiter, für den der Anwendungsfall **Messung** aktiviert ist
* Zusammenarbeit an mindestens einem Projekt mit dem Mitarbeiter. Erfahren Sie, wie Sie [ein Projekt erstellen](/help/guide/collaborate/manage-projects.md#create-project).
* Führen Sie Ihre Kampagne aus und stellen Sie sicher, dass eine [Kampagnen-ID für die Kampagne angegeben ist](../collaborate/manage-projects.md#manage-campaign-id):
  * Wenn Sie ein Publisher sind, geben Sie die Kampagnen-ID ein, die mit der Kampagne Ihres Advertisers verknüpft ist.
  * Wenn Sie ein Advertiser sind, bitten Sie Ihren Partner (Publisher), die Kampagnen-ID anzugeben. Dies ist erforderlich, um [Berichte im Messarbeitsbereich zu generieren](#create-measurement-report).
* [Laden Sie Messdaten](/help/guide/setup/onboard-measurement-data.md) in Collaboration hoch, wenn Sie [Attributionsberichte erstellen möchten](#create-attribution-report).

## Anzeigen von Berichten {#view-reports}

>[!CONTEXTUALHELP]
>id="rtcdp_collaboration_measurement_create_report_campaignID"
>title="Kampagnen-IDs"
>abstract="Platzhalter, um in der Benutzeroberfläche relevante Informationen über die Kampagnen-IDs hinzuzufügen."

>[!CONTEXTUALHELP]
>id="rtcdp_collaboration_measurement_create_report"
>title="Kampagnen-IDs"
>abstract="Platzhalter, um in der Benutzeroberfläche relevante Informationen über die Kampagnen-IDs hinzuzufügen."

So zeigen Sie die auf der Registerkarte „Kennzahlen“ verfügbaren Berichte an:

1. Navigieren Sie zu **[!UICONTROL Zusammenarbeiten]** > **[!UICONTROL Meine Projekte]**.
2. Wählen Sie für Ihr gewünschtes Projekt **[!UICONTROL Anzeigen]** aus.
3. Wählen Sie im Projekt die Registerkarte **[!UICONTROL Kennzahl]** aus.

Select **[!UICONTROL Vollständigen Bericht anzeigen]**, um auf die verschiedenen verfügbaren Berichte zuzugreifen, wie weiter unten beschrieben.

![So gelangen Sie zur Registerkarte „Messung“ in einem Projekt.](/help/assets/collaborate/measure/measurement.gif)

### Zusammenfassungsansicht

Die Seitenansicht oben auf der Registerkarte „Messung“ zeigt eine Kampagnenübersicht mit einigen allgemeinen Zahlen, auf die Sie verweisen können:

**[!UICONTROL Impressionen]**: Die Gesamtzahl der Male, wie oft das Kreativ-Asset angezeigt wurde.
**[!UICONTROL Eindeutige Reichweite]**: Die Anzahl der individuellen Identitäten, die die Kreativen gesehen haben.
**[!UICONTROL Durchschnittliche Gesamtfrequenz]**: Die Anzahl der Impressionen dividiert durch erreichte eindeutige Identitäten. Diese Zahl gibt an, wie oft jede Identität dem Kreativen angezeigt wurde.

![Ansicht der Kampagnenübersicht](/help/assets/collaborate/measure/campaign-summary.png)

### Metriken im Zeitverlauf {#metrics-over-time}

>[!CONTEXTUALHELP]
>id="rtcdp_collaboration_measure_metricsovertime"
>title="Metriken im Zeitverlauf"
>abstract="Verwenden Sie die Ansicht der Metriken im Zeitverlauf, um Informationen zur Gesamtanzahl der Impressionen zu erhalten, die während des Kampagnenzeitraums für Ihre Kreativen angezeigt wurden. Sie können maximal zwei Dimensionen auswählen, die im Bericht angezeigt werden sollen."

Verwenden Sie die Ansicht der Metriken im Zeitverlauf, um Informationen zur Gesamtanzahl der Impressionen zu erhalten, die während des Kampagnenzeitraums für Ihre Kreativen angezeigt wurden. Beachten Sie, dass Sie maximal zwei Metriken auswählen können, die im Bericht angezeigt und analysiert werden sollen.

Ansicht der ![Metriken im Zeitverlauf.](/help/assets/collaborate/measure/metrics-over-time.png)

### Häufigkeitsverteilung {#frequency-distribution}

Verwenden Sie die Ansicht „Häufigkeitsverteilung“, um die Aufschlüsselung der Anzahl der Impressionen zu verstehen, die den einzelnen Benutzenden angezeigt wurden. Diese Ansicht kann Ihnen bei zukünftigen Kampagnen helfen, zu entscheiden, ab welchem Punkt Sie mit der Unterdrückung von Zielgruppen beginnen möchten. Beispielsweise können Sie Profile unterdrücken, die bereits dreimal einen Kreativen gesehen haben.

![Ansicht der Häufigkeitsverteilung.](/help/assets/collaborate/measure/frequency-distribution.gif)

### Metrik nach Dimension {#metric-by-dimension}

Analysieren Sie verschiedene Metriken wie Impressions, sichtbare Impressions, eindeutige Reichweite, Kosten und mehr im Kontext des Platzierungsmediums. Analysieren Sie, welches Medium (z. B. mobiles Streaming, CTV programmgesteuert oder andere) die besten Ergebnisse für Ihre Kampagnen erzielt.

![Metrik nach Dimension.](/help/assets/collaborate/measure/metric-by-dimension.png)

### Kurve der kumulativen Reichweite {#cumulative-reach-curve}

Im Verlauf der Kampagne und der steigenden Anzahl von Impressionen wissen Sie, ob die Anzahl der Benutzenden, die Sie erreichen konnten, ebenfalls gestiegen ist. Ein gängiges Muster in Kampagnen besteht darin, dass nach einem bestimmten Punkt ein Plateau erreicht wird, in dem das Kreative denselben Personen immer wieder angezeigt wird. Diese Ansicht kann Ihnen dabei helfen, die Länge zukünftiger Kampagnen anzupassen, je nachdem, wann neue Personen nicht mehr erreicht werden.

![Kumulative Reichweitenkurve.](/help/assets/collaborate/measure/cumulative-reach-curve.png)

### Impressions nach Platzierung {#impressions-by-placement}

Erfahren Sie, welches Medium Eindrücke für Ihre Kreativen hervorruft. Dies kann Ihnen bei der Entscheidung helfen, wo Sie Ihre Werbeausgaben in zukünftige Kampagnen investieren sollten.

![Impressionen nach Platzierung.](/help/assets/collaborate/measure/impressions-by-placement.png)

### Kumulative Konversionen {#cumulative-conversions}

Diese Ansicht bietet eine detaillierte Aufschlüsselung der Konversionsereignisse, die Sie messen möchten, im Tabellenformat. Die Ergebnisse werden auf der Ebene **Kampagnen-ID** berechnet. Die Tabelle enthält:

* **Konversionsereignis**: Name jedes Konversionsereignisses, das Sie verfolgen.
* **Konversionsanzahl**: Gesamtanzahl der Konversionen, die für jedes Ereignis aufgetreten sind, für die Kampagnen-ID.
* **Konversionswert(e)**: Wert, der jedem Konversionsereignis für die Kampagnen-ID zugewiesen wird.

Überprüfen Sie diese Tabelle, um die Effektivität Ihrer Kampagne bei der Unterstützung der gewünschten Aktionen zu bewerten.

![Kumulative Konversionen.](/help/assets/collaborate/measure/cumulative-conversions.png)

### Konversionen nach Tag {#conversions-by-day}

Dieses Diagramm enthält eine tägliche Aufschlüsselung der Konversionen für jedes Ereignis, das beim Erstellen eines Attributionsberichts eingerichtet wird. In dieser Ansicht können Sie tägliche Muster erkennen, Zeiten mit hoher oder geringer Konversionsaktivität identifizieren und die Leistung verschiedener Konversionsereignisse in Ihrer Kampagnenzeitleiste vergleichen.

![Konversionen nach Tag.](/help/assets/collaborate/measure/conversions-by-day.gif)

### Konversionen nach Platzierung {#conversions-by-placement}

Diese Tabelle enthält eine Aufschlüsselung **der für den Attributionsbericht ausgewählten Konversionsereignisse auf Ebene der** Platzierungs-ID. Eine einzelne Kampagnen-ID kann mehrere Platzierungs-IDs enthalten. Verwenden Sie diese Ansicht, um zu sehen, wie Konversionen innerhalb einer Kampagne aufgeschlüsselt werden. Für jedes ausgewählte Konversionsereignis zeigt die Tabelle die jeder Platzierung zugewiesenen Konversionen und den entsprechenden Konversionswert an. Die Tabelle enthält:

* **Name oder ID der Platzierung**: Die Kennung für die Platzierung, an der der Kreative ausgeführt wurde.
* **Konversionsanzahl**: Die Anzahl der Konversionen, die dieser Platzierung zugeordnet wurden, für jedes beim Erstellen des Berichts ausgewählte Konversionsereignis. Eine Platzierung kann bis zu drei Konversionsereignisse anzeigen, die mit der maximal zulässigen Anzahl von Konversionsereignissen pro Bericht übereinstimmen.
* **Konversionswert**: Der jedem Konversionsereignis für diese spezifische Platzierung zugewiesene Wert.

![Konversionen nach Platzierung.](/help/assets/collaborate/measure/conversions-by-placement.png)

## Messbericht erstellen {#create-measurement-report}

In Collaboration können Sie zwei Haupttypen von Messberichten erstellen:

* **Kampagnenzusammenfassung**: Bietet allgemeine Metriken wie Reichweite, Impressionen, durchschnittliche Häufigkeit und Versand nach Kanal, die einen schnellen Überblick über die gesamte Kampagnenleistung geben.
* **Attribution**: Misst, wie Kampagnenexponierungen nachgelagerte Aktionen wie Konversionen oder Käufe fördern, damit Sie die Effektivität der Kampagne besser verstehen können.

Der Bericht „Kampagnenzusammenfassung“ kann eigenständig ausgeführt werden, während der Bericht „Attribution“ erfordert, dass beide Berichtstypen gemeinsam ausgewählt werden.

### Erstellen eines Zusammenfassungsberichts für eine Kampagne {#create-campaign-summary-report}

Sowohl Herausgeber als auch Werbetreibende können **Berichte zur Kampagnenübersicht** generieren, um die Kampagnenleistung zu bewerten. Verwenden Sie diese Berichte, um Einblicke in Schlüsselmetriken wie [Reichweite](#cumulative-reach-curve), [Häufigkeit](#frequency-distribution) und [Impressionen](#impressions-by-placement) zu erhalten und zu verstehen, wie Ihre Kampagne bereitgestellt wurde und welche Auswirkungen sie insgesamt hatte.

Um einen **Kampagnenzusammenfassungs**-Bericht zu generieren, navigieren Sie vom **[!UICONTROL Mitwirkender]**-Arbeitsbereich zum Projektarbeitsbereich. Wählen Sie auf der Registerkarte **[!UICONTROL Kennzahl]** das Symbol zum Hinzufügen aus (![Symbol hinzufügen.](/help/assets/icons/plus.png)) und wählen Sie dann **[!UICONTROL Messen]**.

Wenn dies Ihr erster Bericht ist, können Sie auch die Option **[!UICONTROL Bericht ausführen]** auswählen.

![Die Registerkarte „Kennzahl“, auf der die Optionen „Bericht ausführen“ und „Kennzahl“ hervorgehoben sind.](/help/assets/collaborate/measure/run-measure-report.png)

Der Bildschirm **[!UICONTROL Messbericht erstellen]** wird mit Informationen und Eingabefeldern angezeigt, die unter den Abschnitten **[!UICONTROL Abrechnungsdetails]**, **[!UICONTROL Kampagnendetails]** und **[!UICONTROL Berichtsdetails]** gruppiert sind.

#### Rechnungsdetails {#billing-details}

In diesem Abschnitt wird erläutert, wie Gutschriften bei der Erstellung von Messberichten verwendet werden. Die Zuständigkeit für das Guthaben wird bei der Einrichtung der [Verbindung](../connect/establishing-connections.md#credit-split) eingerichtet. Bevor Sie Berichte ausführen, sollten Sie die Einstellungen für die Kreditaufteilung und die Berichterstellungsrollen mit Ihrem Mitarbeiter überprüfen und bestätigen.

#### Kampagnendetails {#campaign-details}

Wählen Sie im Abschnitt **[!UICONTROL Kampagnendetails]** die entsprechende **Advertiser-ID** aus, die mit Ihrem Bericht verknüpft werden soll. Diese Advertiser-Namen oder -IDs wurden bei der [Verbindungseinrichtung](../connect/establishing-connections.md#advertiser-names) hinzugefügt. Wenn nur ein Name konfiguriert wurde, wird er standardmäßig angezeigt. Wenn kein Name eingerichtet wurde, wird das Feld **[!UICONTROL Werbekunden-ID (Name)]** deaktiviert und mit dem Werbekunden-Kontonamen vorausgefüllt.

![Der Bildschirm „Messbericht erstellen“ mit deaktivierter Option „Advertiser-ID (Name)“.](/help/assets/collaborate/measure/advertiser-id.png)

Wählen Sie dann die gewünschte Kampagne aus dem Dropdown-Menü **[!UICONTROL Kampagnen-ID]**. In diesem Menü werden alle Kampagnen-IDs aufgelistet, die vom Publisher für Ihr Projekt eingegeben wurden. Wenn die benötigte Kampagne nicht verfügbar ist, [fügen Sie sie in der Benutzeroberfläche hinzu](./manage-projects.md#manage-campaign-id), bevor Sie den Bericht generieren.

![Der Bildschirm Messbericht erstellen mit dem erweiterten Dropdown-Menü Kampagnen-ID .](/help/assets/collaborate/measure/campaign-id.png)

Geben Sie als Nächstes den Zeitraum an, den der Bericht abdecken soll. Select **[!UICONTROL Datumsbereich für Bericht]**. Wählen Sie dann im Kalender das Start- und Enddatum aus.

![Der Bildschirm Messbericht erstellen zeigt den Datumsbereichskalender des Berichts an.](/help/assets/collaborate/measure/report-date-range.png)

#### Berichtsdetails {#report-details}

**Ausführungsdatum des Berichts**

Wählen Sie im Abschnitt **[!UICONTROL Berichtsdetails]** das Datum aus, an dem der Bericht ausgeführt werden soll. Select **[!UICONTROL Ausführungsdatum für Bericht]** und Wunschdatum aus dem Kalender auswählen.

* Wenn Sie das heutige Datum oder ein Datum in der Vergangenheit auswählen, wird der Bericht **Kampagnenübersicht** sofort ausgeführt.
* Wenn Sie ein Datum in der Zukunft auswählen, wird der Bericht **Kampagnenzusammenfassung** an diesem Tag ausgeführt.

![Der Bildschirm Messbericht erstellen zeigt den Kalender des Ausführungsdatums des Berichts.](/help/assets/collaborate/measure/report-run-date.png)

**Berichtstyp**

* Als Advertiser können Sie den Berichtstyp **[!UICONTROL Kampagnenübersicht]** aus den verfügbaren Optionen auswählen. Nur Werbetreibende können Attributionsberichte generieren.
* Wenn Sie Herausgeber sind, ist der Berichtstyp **[!UICONTROL Kampagnenübersicht]** vorausgewählt und kann nicht geändert werden. Zurzeit können Publisher keine Attributionsberichte ausführen.

![Der Bildschirm Messbericht erstellen zeigt die Option Kampagnenübersicht als vorausgewählten und unveränderlichen Berichtstyp an.](/help/assets/collaborate/measure/cs-report-type.png)

Überprüfen Sie abschließend Ihre Einstellungen und wählen Sie **[!UICONTROL Erstellen]**. Der Kampagnenübersichtsbericht wird sofort generiert, wenn das Ausführungsdatum heute oder früher oder am gewählten Datum in der Zukunft liegt. Sie können den terminierten Bericht vor dem Ausführungsdatum bearbeiten. Eine schrittweise Anleitung hierzu finden Sie im Abschnitt [Messbericht bearbeiten].

Sobald verfügbar, können Sie Ihren Bericht jederzeit auf der Registerkarte **[!UICONTROL Kennzahlen]** in Ihrem Projektarbeitsbereich anzeigen.

![Der Bildschirm „Messbericht erstellen“ mit hervorgehobenen Informationen und der hervorgehobenen Option „Erstellen“.](/help/assets/collaborate/measure/cs-review.png)

### Attributionsbericht erstellen {#create-attribution-report}

Als Werbetreibender können Sie **Attributionsberichte** generieren, um zu bewerten, wie Ihre Kampagnenrisiken zu wichtigen Ergebnissen wie Anmeldungen oder Käufen beitragen. Verwenden Sie diese Berichte, um Benutzerinteraktionen mit Ihrer Kampagne zu verstehen, zu ermitteln, welche Touchpoints die größte Wirkung erzielen, und um zu effektiveren Marketing-Strategien zu gelangen.

>[!IMPORTANT]
>
> Sie müssen [Ihre Messdaten](../setup/onboard-measurement-data.md#add-measurement-data) in Collaboration beziehen, bevor Sie Attributionsberichte erstellen können.
>![Die Registerkarte „Kennzahl“ mit den Anforderungen an Messdaten und der deaktivierten Option „Kennzahl“.](/help/assets/collaborate/measure/require-measurement-data.png)

Um einen **Attributionsbericht** zu generieren, navigieren Sie vom **[!UICONTROL Arbeitsbereich von Mitwirkenden]** zum Arbeitsbereich „Projekt“. Wählen Sie auf der Registerkarte **[!UICONTROL Kennzahl]** das Symbol zum Hinzufügen aus (![Symbol hinzufügen.](/help/assets/icons/plus.png)) und wählen Sie dann **[!UICONTROL Messen]**.

Wenn dies Ihr erster Bericht ist, können Sie auch die Option **[!UICONTROL Bericht ausführen]** auswählen.

![Die Registerkarte „Kennzahl“, auf der die Optionen „Bericht ausführen“ und „Kennzahl“ hervorgehoben sind.](/help/assets/collaborate/measure/run-measure-report-attribution.png)

Der Bildschirm **[!UICONTROL Messbericht erstellen]** wird mit Informationen und Eingabefeldern angezeigt, die unter den Abschnitten **[!UICONTROL Abrechnungsdetails]**, **[!UICONTROL Kampagnendetails]** und **[!UICONTROL Berichtsdetails]** gruppiert sind.

Lesen und befolgen Sie die Schritte im Abschnitt [Erstellen eines Kampagnenübersichtsberichts](#create-campaign-summary-report), um die folgenden Einstellungen zu konfigurieren:

* [Rechnungsdetails](#billing-details)
* [Kampagnendetails](#campaign-details)

#### Berichtsdetails für Attributionsberichte {#report-details-attribution}

**Ausführungsdatum des Berichts**

>[!IMPORTANT]
>
> Bei Attributionsberichten muss das Berichtslaufdatum ein künftiges Datum sein und mindestens einen Tag nach dem Enddatum Ihres Berichtsdatumsbereichs plus der vollständigen Dauer des definierten Lookback-Fensters liegen.
> **Ausführungsdatum des Berichts ≥ Enddatum des Berichts + Lookback-Fenster + 1**
> 
> Wenn Ihr Berichtsdatumsbereich beispielsweise am 15. Juni endet und das Lookback-Fenster 14 Tage beträgt, ist das Ausführungsdatum des Berichts der 30. Juni oder höher.

Wählen Sie im Abschnitt **[!UICONTROL Berichtsdetails]** das Datum aus, an dem der Bericht ausgeführt werden soll. Select **[!UICONTROL Ausführungsdatum für Bericht]** und Wunschdatum aus dem Kalender auswählen.

**Berichtstyp**

Als Advertiser können Sie zusätzlich zur **[!UICONTROL Kampagnenübersicht]** **[!UICONTROL Attribution]** als Berichtstyp auswählen. Wenn Sie den Attributionsbericht auswählen, enthalten Ihre Ergebnisse sowohl standardmäßige Kampagnenübersichtsmetriken als auch eine detaillierte Attributionsanalyse, die eine umfassende Ansicht der Kampagnenleistung bietet.

![Der Bildschirm „Messbericht erstellen“ mit Hervorhebung der ausgewählten Berichtstypen für Kampagnenübersicht und Attribution.](/help/assets/collaborate/measure/attribution-report-type.png)

Wenn Sie **[!UICONTROL Attribution]** als Berichtstyp auswählen, wird ein Konfigurationsabschnitt **[!UICONTROL Attribution]** mit zusätzlichen erforderlichen Einstellungen angezeigt:

* **Lookback-Fenster in Tagen**: Legt fest, wie weit der Bericht vor jeder Konversion Kampagnen-Impressions berücksichtigt. Nur Impressionen innerhalb dieses Zeitraums sind für eine Attributions-Gutschrift geeignet.
* **Konversionsereignisse**: Gibt an, welche Konversionsaktionen Sie messen möchten, z. B. Käufe oder Anmeldungen. Diese Ereignisse müssen vorab eingerichtet werden, wenn Sie Ihre Messdaten[&#128279;](../setup/onboard-measurement-data.md#add-conversion-event)  in Collaboration beziehen.

Geben Sie zunächst einen Wert für das Feld **[!UICONTROL Lookback-Fenster in Tagen]** ein oder passen Sie ihn mit den Optionen zum Erhöhen/Verringern an.

![Der Bildschirm „Messbericht erstellen“, in dem der Wert für das Lookback-Fenster in Tagen hervorgehoben ist.](/help/assets/collaborate/measure/lookback-window-in-days.png)

Wählen Sie als Nächstes bis zu **3** Konversionsereignisse aus der verfügbaren Liste aus. Um weitere Informationen zu einem bestimmten Ereignis zu erhalten, klicken Sie auf das Symbol **[!UICONTROL i]**, um dessen Details anzuzeigen.

![Der Bildschirm „Messbericht erstellen“ mit Hervorhebung der ausgewählten Konversionsereignisse und der Informationen zum Kaufereignis.](/help/assets/collaborate/measure/attribution-conversion-events.png)

Überprüfen Sie abschließend Ihre Einstellungen und wählen Sie **[!UICONTROL Erstellen]** aus, um den Bericht zu planen. Ihr Attributionsbericht wird am angegebenen Ausführungsdatum generiert. Sie können den terminierten Bericht vor dem Ausführungsdatum bearbeiten. Eine schrittweise Anleitung hierzu finden Sie im Abschnitt [Messbericht bearbeiten].

Sobald verfügbar, können Sie Ihren Bericht jederzeit auf der Registerkarte **[!UICONTROL Kennzahlen]** in Ihrem Projektarbeitsbereich anzeigen.

![Der Bildschirm „Messbericht erstellen“ mit hervorgehobenen Informationen und der hervorgehobenen Option „Erstellen“.](/help/assets/collaborate/measure/attribution-review.png)

## Messbericht bearbeiten {#edit-measurement-report}

>[!IMPORTANT]
>
>Sie können die Einstellungen eines Messberichts nur bearbeiten, wenn er für die zukünftige Ausführung geplant ist. Für Berichte, die bereits ausgeführt wurden, können die Einstellungen nicht geändert werden.

Aktualisieren Sie die Einstellungen eines Messberichts, um sicherzustellen, dass der Bericht die richtige Analyse Ihrer Kampagne innerhalb eines bestimmten Zeitraums bereitstellt und zu einem gewünschten Datum ausgeführt wird.

Navigieren Sie zunächst zum Arbeitsbereich des Messberichts, den Sie aktualisieren möchten. Klicken Sie auf das Bearbeitungssymbol (![Bearbeitungssymbol](/help/assets/icons/edit.png)) neben dem Löschsymbol in Select.

![Der Arbeitsbereich des Messberichts mit hervorgehobenem Bearbeitungssymbol.](/help/assets/collaborate/measure/edit-report.png)

>[!TIP]
>
>Navigieren Sie auf der Registerkarte **[!UICONTROL Kennzahlen]** zu dem Berichtsabschnitt, den Sie bearbeiten möchten. Select verwendet das Bearbeitungssymbol (![Bearbeitungssymbol](/help/assets/icons/edit.png)) neben **[!UICONTROL Vollständigen Bericht anzeigen]**, um die Einstellungen zu aktualisieren.
>![Die Registerkarte „Kennzahl“, auf der das Bearbeitungssymbol in einem Berichtsabschnitt hervorgehoben ist.](/help/assets/collaborate/measure/measure-tab-edit-report.png)

Das Dialogfeld **[!UICONTROL Messbericht bearbeiten]** wird mit den aktuellen Einstellungen des Berichts in den folgenden Abschnitten angezeigt:

* [**Abrechnungsdetails**](#billing-details): Zeigt Informationen zu Gutschriften beim Ausführen von Messberichten an. Keine Konfiguration ist erforderlich.
* [**Kampagnendetails**](#campaign-details): Zeigt Einstellungen für den Advertiser, die Kampagnen-ID, den Berichtszeitraum und einen benutzerfreundlichen Berichtsnamen an.
* [**Berichtsdetails**](#report-details): Zeigt Einstellungen für den Berichtstyp, das Ausführungsdatum des Berichts und Konfigurationsoptionen speziell für Attributionsberichte an.

![Das Dialogfeld „Messbericht bearbeiten“, das die aktuellen Einstellungen in den Abschnitten Abrechnungsdetails, Kampagnendetails und Berichtsdetails anzeigt.](/help/assets/collaborate/measure/edit-measurement-report-dialog.png)

### Kampagnendetails bearbeiten {#edit-campaign-details}

Verwenden Sie im Dialogfeld **[!UICONTROL Messbericht bearbeiten]** die Dropdown-Menüs **[!UICONTROL Werbekunden-ID (Name)]** und **[!UICONTROL Kampagnen-ID]**, um den Werbekunden und die Kampagnen-ID für Ihren Bericht zu bearbeiten.

![Das Dialogfeld „Messbericht bearbeiten“, in dem das Dropdown-Menü „Kampagnen-ID“ hervorgehoben ist, wird geöffnet.](/help/assets/collaborate/measure/edit-campaign-id.png)

Wählen Sie als Nächstes **[!UICONTROL Datumsbereich des Berichts]** aus und verwenden Sie den Kalender, um das Start- und Enddatum des Berichts zu ändern.

![Das Dialogfeld „Messbericht bearbeiten“, in dem der Datumsbereichskalender für den Bericht hervorgehoben ist, ist geöffnet.](/help/assets/collaborate/measure/edit-report-date-range.png)

Geben Sie einen aktualisierten Anzeigenamen ein, um Ihre letzten Änderungen zu erfassen. Dies hilft Ihnen, diesen Bericht in Zukunft zu erkennen und zu finden.

![Das Dialogfeld „Messbericht bearbeiten“, in dem der aktualisierte Anzeigename hervorgehoben ist.](/help/assets/collaborate/measure/edit-friendly-report-name.png)

### Berichtsdetails bearbeiten {#edit-report-details}

Um den Bericht für ein anderes Datum zu planen, navigieren Sie zum Abschnitt **[!UICONTROL Berichtsdetails]**. Select verwendet die Option Aktuelles Ausführungsdatum und wählt dann im Kalender das gewünschte Datum aus.

![Das Dialogfeld „Messbericht bearbeiten“, in dem der Ausführungsdatum-Kalender des Berichts hervorgehoben ist.](/help/assets/collaborate/measure/edit-report-run-date.png)

Als Advertiser haben Sie die Möglichkeit, zusätzlich zur **[!UICONTROL Kampagnenübersicht]** den Berichtstyp **[!UICONTROL Attribution]** auszuwählen oder zu entfernen. Wenn Sie **[!UICONTROL Attribution]** auswählen, enthält Ihr Attributionsbericht sowohl standardmäßige Zusammenfassungsmetriken von Kampagnen als auch detaillierte Attributionserkenntnisse. Weitere Informationen zu den Berichtstypen **Kampagnenübersicht** und **Attribution** finden Sie im Abschnitt [Erstellen eines Messberichts](#create-measurement-report).

>[!IMPORTANT]
>
>Wenn Sie **Publisher** sind, ist der standardmäßige Berichtstyp **[!UICONTROL Kampagnenübersicht]** und kann derzeit nicht geändert werden.

* Wenn Sie **[!UICONTROL Attribution]** als Berichtstyp auswählen, müssen Sie die erforderlichen Felder im Abschnitt **[!UICONTROL Attribution]** ausfüllen. Anweisungen zur Einrichtung finden Sie im Abschnitt [Details zum Attributionsbericht](#report-details-attribution).
* Wenn Sie beim Erstellen des Berichts zuvor Attributionseinstellungen konfiguriert haben, können Sie das Lookback-Fenster (gemessen in Tagen) bearbeiten und auswählen, über welche Konversionsereignisse berichtet werden soll.

Um das **[!UICONTROL Lookback-Fenster in Tagen]** zu aktualisieren, geben Sie einen numerischen Wert ein oder passen Sie ihn mit den Optionen zum Erhöhen/Verringern an. Wählen Sie als Nächstes die Konversionsereignisse aus, zu denen Sie einen Bericht erstellen möchten. Sie können bis zu **3** Konversionen aus der verfügbaren Liste auswählen.

![Das Dialogfeld „Messbericht bearbeiten“, in dem die aktualisierten Konversionsereignisse hervorgehoben sind.](/help/assets/collaborate/measure/edit-conversion-events.png)

Überprüfen Sie abschließend die Aktualisierungen und wählen Sie **[!UICONTROL Bearbeiten]**, um Ihre Änderungen anzuwenden.

![Das Dialogfeld „Messbericht bearbeiten“ mit hervorgehobener Option „Bearbeiten“.](/help/assets/collaborate/measure/edit-report-confirm.png)

Ein Bestätigungsdialogfeld bestätigt, dass Ihr Bericht erfolgreich gespeichert wurde.

## Messbericht löschen {#delete-measurement-report}

Wenn Sie einen Messbericht in Collaboration löschen, wird er dauerhaft aus dem System entfernt. Diese Aktion kann nicht rückgängig gemacht werden. Wählen Sie dazu auf der Registerkarte **[!UICONTROL Kennzahl]** den Bericht aus, den Sie löschen möchten.

Wählen Sie im Arbeitsbereich „Messbericht“ das Löschsymbol (![Löschsymbol](/help/assets/common/delete.svg)).

![Der Arbeitsbereich des Messberichts mit hervorgehobenem Löschsymbol.](/help/assets/collaborate/measure/delete-report.png)

Das Dialogfeld **[!UICONTROL Bericht löschen]** erscheint, in dem Sie aufgefordert werden, den Löschvorgang zu bestätigen. Wählen Sie **[!UICONTROL Löschen]** aus.

![Das Dialogfeld „Bericht löschen“ mit hervorgehobener Option „Löschen“.](/help/assets/collaborate/measure/delete-report-confirm.png)

Ein Bestätigungsdialogfeld bestätigt, dass der Bericht erfolgreich gelöscht wurde.
