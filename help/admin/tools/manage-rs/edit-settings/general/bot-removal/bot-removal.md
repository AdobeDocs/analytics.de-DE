---
title: Entfernen von Bots in Adobe Analytics
description: Entfernen von Bots in Adobe Analytics
feature: Bot Removal
role: Admin
exl-id: 6d4b1925-4496-4017-85f8-82bda9e92ff3
TQID: 'https://experienceleague.adobe.com/oAChv7R7BAOTvI4mKpkHsYLyaxhXSxXDWq4R8ma1n-M'
product_v2:
  - id: e55547f1-a1ff-40c6-8978-026e40ab7fa4
    internal-label: Analytics
feature_v2:
  - id: c153fd90-23e1-4614-81d3-3cc7571227f7
    internal-label: Analysis Workspace
  - id: b069d60e-95f3-44d6-95a8-ddc862a4bc38
    internal-label: Reports
subfeature_v2:
  - id: b0a1f9d5-5795-42a3-a6d0-bd0e2748fd06
    internal-label: Components
  - id: ef60b66e-5984-4336-ba72-6d978b1b6f87
    internal-label: Report suites
  - id: ec140990-1570-4311-94d4-2d6b38511bbe
    internal-label: Bot removal
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b4dd41a7-ccf8-4e9d-918e-acaab534a307
    internal-label: Data quality
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 49d506c48f136a15587f0576edf7bd4032034722
workflow-type: tm+mt
source-wordcount: '1083'
ht-degree: 35%
---
# Entfernen von Bots in Adobe Analytics

Adobe Analytics bietet mehrere Optionen zum Entfernen von Bot-Traffic aus Berichten:

## Verwenden von Bot-Regeln

Sowohl Standard- als auch benutzerdefinierte Bot-Filtermethoden werden in **[!UICONTROL Analytics]** > **[!UICONTROL Admin]** > **[!UICONTROL Report Suites]** > **[!UICONTROL Einstellungen bearbeiten]** > **[!UICONTROL Allgemein]** > **[!UICONTROL Bot-Regeln]** unterstützt:

| Regeltyp | Beschreibung |
|--- |--- |
| Standard-IAB-Bot-Regeln | Wenn Sie **[!UICONTROL IAB Bot-Filterungsregeln aktivieren]** auswählen, wird die Liste „International Spiders &amp; Bots List“ von [IAB](https://www.iab.com/) (International Advertising Bureau) verwendet, um Bot-Traffic zu entfernen. Die meisten Kunden wählen mindestens diese Option aus. |
| Benutzerdefinierte Bot-Regeln | Sie können benutzerdefinierte Bot-Regeln festlegen und hinzufügen, die auf Benutzeragenten, IP-Adressen oder IP-Bereichen basieren. |

Weitere Informationen finden Sie unter [Grundlegendes zu und Konfiguration von Bot-Regeln](/help/admin/tools/manage-rs/edit-settings/general/bot-removal/bot-rules.md).

## Verwenden der Edge Network-Bot-Bewertung {#edge-bot-score}

Wenn Sie Daten über die Adobe Experience Platform Edge Network an Adobe Analytics senden, können Sie auch die [Datenstrom-Bot-Erkennung](https://experienceleague.adobe.com/de/docs/experience-platform/datastreams/bot-detection) verwenden. Die Datenstrom-Bot-Erkennung fügt jedem Ereignis einen Bot-Score von `0` bis `1` hinzu, wobei `0` bedeutet, dass das Ereignis nicht als Bot-Traffic betrachtet wird. Je nach Konfiguration Ihres Datenstroms kann die Bewertung Dezimalwerte enthalten, die widerspiegeln, wie sicher die Edge Network ist, dass ein Ereignis von einem Bot stammt.

Über Edge Network gesendete Analytics-Daten durchlaufen beide Systeme: Die Datenstrom-Bot-Erkennung fügt den Bot-Score hinzu. Anschließend wendet Analytics die [Bot-Regeln Ihrer Report Suite an](/help/admin/tools/manage-rs/edit-settings/general/bot-removal/bot-rules.md). Analytics-Bot-Regeln verwenden nicht den Bot-Score. Daher entfernt der Score keine Daten aus eigenen Berichten. Da Analytics-Bot-Regeln bereits die Treffer entfernen, die sie übereinstimmen, ist der Bot-Wert am nützlichsten für Traffic, den diese Regeln nicht erfassen, z. B. Ereignisse, die durch die signalbasierte Erkennung oder durch Regeln zur Datenstrom-Bot-Erkennung gekennzeichnet sind. So verwenden Sie den Bot-Score in Ihren Berichten:

1. Erstellen Sie eine [Verarbeitungsregel](/help/admin/tools/manage-rs/edit-settings/general/processing-rules/pr-overview.md), die die Kontextdatenvariable `a.x.botdetection.score` in eine eVar kopiert. Der Score kommt als diese Kontextdatenvariable, da `botDetection.score` keines der [XDM-Felder ist, die Analytics automatisch zuordnet](/help/implement/aep-edge/xdm-var-mapping.md).
1. Legen Sie in den [Einstellungen](/help/admin/tools/manage-rs/edit-settings/conversion-var-admin/conversion-var-admin.md) von eVar **[!UICONTROL Expire After]** auf **[!UICONTROL Hit]** fest, sodass jede Bewertung nur für das Ereignis gilt, von dem sie stammt.
1. [Erstellen Sie ein Segment](/help/components/segmentation/segmentation-workflow/seg-build.md), das die Bot-Score-Werte ausschließt, die Sie als Traffic von Bots betrachten. Wenden Sie das Segment auf Ihre Analysis Workspace-Projekte an oder verwenden Sie es in einer [Virtual Report Suite](/help/components/vrs/vrs-about.md), um diesen Traffic aus allen Berichten zu entfernen.

>[!TIP]
>
>eVar-Werte sind Text, sodass Segmente die beiden Werte nicht numerisch vergleichen können. Verwenden Sie stattdessen Textoperatoren, z. B. **[!UICONTROL ist gleich]** `1` oder **[!UICONTROL beginnt mit]** `0.9`.

Um auch einen Bericht zum Namen des Bots oder der Regel zu erstellen, der bzw. die übereinstimmt, ordnen Sie `a.x.botdetection.name` einer zweiten eVar zu.

## Verwenden einer Kombination aus Adobe-Tools

Da Bots sich schnell wandeln, bietet Adobe außerdem mehrere leistungsstarke Funktionen, die, wenn sie richtig und regelmäßig kombiniert werden, dazu beitragen können, diese Feinde der Datenqualität zu beseitigen. Zu diesen Funktionen gehören: Besucher-ID-Service, Segmentierung, Data Warehouse, Kundenattribute und Virtual Report Suites. Im Folgenden finden Sie eine Übersicht darüber, wie Sie diese Tools nutzen können.

### Schritt 1: ECID Ihrer Besucher in eine neue deklarierte ID übertragen {#step-1-pass-your-visitors-experience-cloud-id-into-a-new-declared-id}

Erstellen Sie zunächst eine neue deklarierte ID im [People Core Service](https://experienceleague.adobe.com/docs/core-services/interface/audiences/audience-library.html?lang=de). Übertragen Sie die ECID Ihres Besuchers in diese neue deklarierte ID. Mit [Tags in Adobe Experience Platform](https://experienceleague.adobe.com/docs/experience-platform/tags/extensions/adobe/id-service/overview.html?lang=de) ist dies schnell und einfach möglich. Verwenden wir den Namen „ECID“ für die deklarierte ID.

![](/help/admin/tools/manage-rs/edit-settings/general/bot-removal/assets/bot-cust-attr-setup.png)

So kann diese ID über ein Datenelement erfasst werden. Achten Sie darauf, Ihre IMS-Organisations-ID korrekt in das Datenelement einzutragen.

`return Visitor.getInstance("REPLACE_WITH_YOUR_ECORG_ID@AdobeOrg").getExperienceCloudVisitorID();`

Nachdem dieses Datenelement eingerichtet wurde, befolgen Sie [diese Anweisungen](https://experienceleague.adobe.com/docs/experience-platform/tags/extensions/adobe/id-service/overview.html?lang=de), um mithilfe von Tags in Adobe Experience Platform deklarierte IDs in das ECID-Tool zu übertragen.

### Schritt 2: Segmentierung verwenden, um Bots zu identifizieren

Nachdem die ECID Ihres Besuchers in eine deklarierte ID übertragen wurde, können Sie die [Segmentierung in Analysis Workspace](/help/analyze/analysis-workspace/components/segments/t-freeform-project-segment.md) verwenden, um Besucher zu identifizieren, die sich wie Bots verhalten. Bots werden oft durch ihr Verhalten definiert: Einzelzugriffs-Besuche, ungewöhnliche Benutzeragenten, unbekannte Geräte-/Browser-Informationen, keine Referrer, neue Besucher, ungewöhnliche Landingpages usw. Nutzen Sie die Möglichkeiten von Workspace-Drill-down-Menüs und Segmentierung, um die Bots zu identifizieren, die die IAB-Filterung und Ihre Report Suite-Bot-Regeln umgangen haben. Hier ist zum Beispiel ein Screenshot eines Segments, das Sie verwenden könnten:

![](/help/admin/tools/manage-rs/edit-settings/general/bot-removal/assets/bot-filter-seg1.png)

### Schritt 3: Alle [!DNL ECIDs] aus dem Segment über Data Warehouse exportieren {#step-3-export-all-experience-cloud-ids-from-the-segment-via-data-warehouse}

Nachdem Sie die Bots mithilfe von Segmenten identifiziert haben, besteht der nächste Schritt darin, Data Warehouse zu verwenden, um alle mit diesem Segment verknüpften ECIDs zu extrahieren. Richten Sie Ihre [Data Warehouse](/help/export/data-warehouse/data-warehouse.md)-Anfrage wie in dem Screenshot gezeigt ein:

![](/help/admin/tools/manage-rs/edit-settings/general/bot-removal/assets/bot-dwh-3.png)

Denken Sie daran, die [!UICONTROL Experience Cloud-Besucher-ID] als Dimension zu verwenden und das Bots-Segment anzuwenden.

### Schritt 4: Diese Liste als Kundenattribut an Adobe zurückgeben

Sobald der Data Warehouse-Bericht eintrifft, verfügen Sie über eine Liste der ECIDs, die aus historischen Daten gefiltert werden müssen. Kopieren Sie diese ECIDs und fügen Sie sie in eine leere .CSV-Datei mit nur zwei Spalten, „ECID“ und „Bot Flag“, ein.

* **ECID**: Stellen Sie sicher, dass diese Spaltenüberschrift mit dem Namen übereinstimmt, den Sie für die neue deklarierte ID oben angegeben haben.
* **Bot Flag**: Fügen Sie „Bot Flag“ als Schema-Dimension für Kundenattribute hinzu.

Verwenden Sie diese CSV-Datei als Kundenattribut-Importdatei und abonnieren Sie dann Ihre Report Suite(s) für das Kundenattribut, wie in diesem [Blogpost](https://blog.adobe.com/en/publish/2016/10/20/link-digital-behavior-customers) beschrieben.

![](/help/admin/tools/manage-rs/edit-settings/general/bot-removal/assets/bot-csv-4.png)

### Schritt 5: Erstellen Sie ein Segment, das das neue Kundenattribut nutzt.

Nachdem Ihr Datensatz verarbeitet und in Analysis Workspace integriert wurde, erstellen Sie ein weiteres Segment, das Ihre neue Kundenattributdimension „Bot Flag“ und einen [!UICONTROL Ausschließen]-Container nutzt:

![](/help/admin/tools/manage-rs/edit-settings/general/bot-removal/assets/bot-filter-seg2.png)

### Schritt 6: Dieses Segment als Virtual Report Suite-Filter verwenden

Erstellen Sie abschließend eine [Virtual Report Suite](/help/components/vrs/vrs-about.md), die dieses Segment verwendet, um die identifizierten Bots herauszufiltern:

![](/help/admin/tools/manage-rs/edit-settings/general/bot-removal/assets/bot-vrs.png)

Diese neu segmentierte Virtual Report Suite führt nun zu einem saubereren Datensatz, aus dem die identifizierten Bots entfernt wurden.

### Schritt 7: Schritte 2, 3 und 4 regelmäßig wiederholen

Legen Sie mindestens eine monatliche Erinnerung fest, um neue Bots zu identifizieren und auszufiltern, vielleicht vor der regelmäßig geplanten Analyse.

>[!MORELIKETHIS]
>
>* [Bessere Bot-Blockierung (Teil 1): Die Grundlagen](https://experienceleaguecommunities.adobe.com/t5/adobe-analytics-blogs/better-bot-blocking-part-1-the-basics/ba-p/715839?profile.language=de)
>* [Bessere Bot-Blockierung (Teil 2): Identifizieren von Bots und Nutzen von CIDR](https://experienceleaguecommunities.adobe.com/t5/adobe-analytics-blogs/better-bot-blocking-part-2-identifying-bots-and-leveraging-cidr/ba-p/722132?profile.language=de)
>* [Bessere Bot-Blockierung (Teil 3): Der Trefferregler](https://experienceleaguecommunities.adobe.com/t5/adobe-analytics-blogs/better-bot-blocking-part-3-the-hit-governor/ba-p/727051?profile.language=de)

