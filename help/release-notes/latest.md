---
title: Aktuelle Adobe Analytics-Versionshinweise
description: Aktuelle Versionshinweise zu Adobe Analytics anzeigen
feature: Release Notes
exl-id: 97d16d5c-a8b3-48f3-8acb-96033cc691dc
TQID: 'https://experienceleague.adobe.com/yw30Yij2NBaeuWFqxD4-VH1Hysf8dxOpxHUwsFCYEw8'
product_v2:
  - id: e55547f1-a1ff-40c6-8978-026e40ab7fa4
    internal-label: Analytics
feature_v2:
  - id: b069d60e-95f3-44d6-95a8-ddc862a4bc38
    internal-label: Reports
  - id: b3f03848-ae12-48b2-8aab-cad18567eb32
    internal-label: Metrics
  - id: c153fd90-23e1-4614-81d3-3cc7571227f7
    internal-label: Analysis Workspace
  - id: eb9732ab-8232-4b21-bc4c-89de86dbe4d7
    internal-label: Integrations
  - id: fd307ce7-56f5-4ee3-af68-a7833ff6e85e
    internal-label: API
  - id: a421fb65-2c82-457a-921c-28c46b697a39
    internal-label: Analytics basics
subfeature_v2:
  - id: d89ba969-e026-48bf-927e-e9df2f1e34f3
    internal-label: Release notes
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: c2be0313-b3ae-45e0-b454-d20bf54b23f2
    internal-label: Measurement
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
  - id: d3cdead0-685a-4489-9250-4bb709942f66
    internal-label: Data collection
  - id: f4e6943a-c91a-4134-a2c7-f4f20cfff2f0
    internal-label: Privacy
source-git-commit: 63fd2c99dcb3dd4abc07c1a49ce7cae813c5d929
workflow-type: tm+mt
source-wordcount: '2173'
ht-degree: 23%
---
# Aktuelle Adobe Analytics-Versionshinweise (Oktober - Dezember 2026)

**Letzte Aktualisierung**: 16. Dezember 2026

Diese Versionshinweise beziehen sich auf den Veröffentlichungszeitraum vom Oktober 2026. Die Versionen von Adobe Analytics basieren auf einem [Modell der kontinuierlichen Bereitstellung](releases.md), das einen besser skalierbaren Schritt-für-Schritt-Ansatz für die Implementierung von Funktionen ermöglicht. Dementsprechend werden diese Versionshinweise mehrmals im Monat aktualisiert. Bitte überprüfen Sie sie regelmäßig.

## Neue Funktionen oder Verbesserungen {#features}

| Funktion und Beschreibung | [Rollout-Beginn](releases.md) | [Allgemeine Verfügbarkeit](releases.md) |
| ----------- | ---------- | ---- |
| **Schreibgeschützte Berechtigung für den Adobe Analytics MCP-Server**<br/> Administratoren können Benutzenden jetzt schreibgeschützten Zugriff auf den Adobe Analytics MCP-Server gewähren. Das neue Berechtigungselement [!UICONTROL Nur-Lese-Zugriff für MCP] bietet Benutzern Zugriff auf alle schreibgeschützten Tools, ohne dass sie Projekte, Segmente oder berechnete Metriken erstellen können.<p>Das vorhandene Berechtigungselement [!UICONTROL MCP-Zugriff] wird in [!UICONTROL MCP-Vollzugriff] umbenannt. Benutzende mit dieser Berechtigung behalten Zugriff auf alle Tools, einschließlich Tools zum Erstellen, Ändern oder Löschen von Komponenten.</p><p>Weitere Informationen finden Sie unter [Einrichten von Berechtigungen](https://developer.adobe.com/analytics-mcp/docs/guides/permissions) in der Dokumentation zum Adobe Analytics MCP-Server.</p> | | &#x200B;6. Oktober 2026 |
| **Journey-Arbeitsfläche: Prozentsätze vergleichen**<br/> Beim Vergleichen einer Journey mit einem vorherigen Zeitraum können Sie jetzt die neue Option [!UICONTROL Prozentsätze vergleichen] aktivieren, um die Änderung in Prozentpunkten für jeden Knoten, jeden Pfeil und jeden Fallout anzuzeigen. Dies ist beim Vergleich von Raten nützlich, z. B. bei der Bindung zwischen Knoten oder beim Fallout, da der Vergleich auch dann genau bleibt, wenn die Anzahl der Personen auf dem Journey zwischen Datumsbereichen unterschiedlich ist.<p>Weitere Informationen finden Sie unter „Prozentsätze vergleichen“ in [Konfigurieren einer Journey-Arbeitsflächen-Visualisierung](/help/analyze/analysis-workspace/visualizations/journey-canvas/configure-journey-canvas.md#configure-visualization-settings).</p> | | &#x200B;19. Oktober 2026 |
| **Präzise Legendenbeschriftungen in Visualisierungen**<br/> Sie können jetzt die Beschriftungen von Visualisierungslegenden kürzen, damit Sie sie auf einen Blick auseinanderhalten können. Die Einstellung [!UICONTROL Präzise Beschriftungen] konzentriert sich intelligent auf die Informationen, die eine Beschriftung von einer anderen unterscheiden, indem sie Metrik-, Segment-, Dimensionselement- oder Datumsbereichsnamen entfernt, die jede Beschriftung freigibt.<p>Ohne knappe Beschriftungen wiederholt jede Legendenbeschriftung die freigegebenen Namen, was zu langen Beschriftungen führen kann, deren Unterschiede nur beim Bewegen des Mauszeigers sichtbar sind.</p><p>Präzise Beschriftungen sind standardmäßig deaktiviert und stehen für Visualisierungen von Bereichen, Balken, Kombinationsfeldern, Ringdiagrammen, Histogrammen, horizontalen Balken, Linien und Venn zur Verfügung, einschließlich gestapelter Versionen.</p><p>Weitere Informationen finden Sie unter [Präzise Beschriftungen](/help/analyze/analysis-workspace/visualizations/freeform-analysis-visualizations.md#concise-labels).</p> | | &#x200B;29. Oktober 2026 |
| **Beschreibungen für Komponenten und Projekte automatisch generieren** <br/>Sie können jetzt automatisch Beschreibungen für Dimensionen, Metriken, berechnete Metriken, Segmente und Datumsbereiche generieren. Dies hilft Benutzenden von Workspace zu verstehen, welche Komponenten verwendet werden sollen, insbesondere in Organisationen mit großen Komponentenbibliotheken. <p>Sie können für eine einzelne Komponente eine Beschreibung oder für viele Komponenten gleichzeitig Beschreibungen erstellen. Weitere Informationen finden Sie unter [Beschreibungen automatisch generieren](/help/analyze/analysis-workspace/components/add-component-descriptions.md#automatically-generate-descriptions).</p><p>Sie können auch Beschreibungen für Workspace-Projekte generieren, wenn Sie ein Projekt [speichern](/help/analyze/analysis-workspace/build-workspace-project/save-projects.md) oder über [Projektinformationen und -einstellungen](/help/analyze/analysis-workspace/build-workspace-project/create-projects.md#project-info-settings).</p> | &#x200B;29. Oktober 2026 | &#x200B;18. November 2026 |
| **Verbesserungen der Klassifizierungsdaten in Data Warehouse-Berichten**<br/> Die Klassifizierungsdaten sind jetzt in Data Warehouse-Berichten genauer. Bei diesen Verbesserungen werden Sie möglicherweise die folgenden Unterschiede in Ihren Data Warehouse-Berichten feststellen:<ul><li>**Leere Werte, bei denen Sie zuvor Klassifizierungswerte gesehen haben**: Wenn ein Klassifizierungswert aus einem Klassifizierungssatz gelöscht wird, zeigt Data Warehouse jetzt korrekt ein leeres an. Zuvor konnte ein gelöschter Classification-Wert weiterhin in späteren Berichten angezeigt werden.</li><li>**Vollständigere Klassifizierungswerte**: In einigen Fällen zeigte Data Warehouse zuvor nur einen von mehreren verschiedenen Klassifizierungswerten an. Data Warehouse zeigt jetzt jeden Wert an.</li><li>**Klassifizierungswerte können in Analysis Workspace anders dargestellt werden (gelegentlich)**: Data Warehouse kann alle zugehörigen Klassifizierungswerte anzeigen, während Analysis Workspace einen einzigen Wert aufweist. Daher können die Classification-Werte gelegentlich zwischen Data Warehouse und Analysis Workspace abweichen.</li></ul><p>Weitere Informationen finden Sie unter [Klassifizierungsdimensionen in Data Warehouse](/help/export/data-warehouse/component-support.md#classifications).</p> | &#x200B;14. Oktober 2026 | Januar 2027 |
| **Verbesserte Handhabung von Leerzeichen in Data Warehouse-Segmenten**<br/> Um die Ausrichtung an Analysis Workspace zu verbessern, behält Data Warehouse jetzt Leerzeichen in den Segmentwerten bei. Dazu gehören Leerzeichen am Anfang, in der Mitte oder am Ende eines Werts.<p>Zuvor wurden Leerzeichen von Data Warehouse wie folgt behandelt:</p><ul><li>Leerzeichen am Anfang und am Ende eines Segmentwerts wurden entfernt.</li><li>Leerzeichen zwischen Wörtern wurden als Trennzeichen für „contains“-Operatoren behandelt, sodass jedes Wort als separater Wert ausgewertet wurde.</li><li>Werte, die nur Leerzeichen enthielten, wurden bei „contains“-Operatoren ignoriert.</li></ul><p>Infolge dieser Änderung können einige Data Warehouse-Berichte, die Segmente verwenden, andere Ergebnisse zurückgeben. Wenn Ihre Segmente Werte verwenden, die Leerzeichen enthalten, überprüfen Sie, ob diese Berichte die erwarteten Ergebnisse zurückgeben.</p><p>Weitere Informationen finden Sie unter [Leerzeichen in Segmentwerten](/help/components/segmentation/seg-reference/seg-operators.md#spaces).</p> | | &#x200B;4. Januar 2027 |
| **Adobe Brand Visibility-Integration**<br/> Verbinden Sie Adobe Brand Visibility mit den Adobe Analytics-Daten Ihres Unternehmens, damit Sie messen können, wie sich die KI-gesteuerte Erkennung in echte Website-Interaktion und Geschäftsergebnisse niederschlägt.<p>(Link zur Dokumentation folgt.)</p> | | TBD <br/>(Ursprünglich für Oktober 2026 geplant) |
| **CX Enterprise Coworker: Adobe Analytics-Daten im Coworker Chat analysieren** <br/>Der Adobe CX Enterprise Coworker-Chat kann jetzt erweiterte Datenanalysen durchführen, die zuvor nur in Analysis Workspace möglich waren. Coworker Chat greift auf Daten aus Ihren Adobe Analytics-Report Suites zu, sodass Sie diese Daten untersuchen und Antworten auf Anfragen in natürlicher Sprache erhalten können.<p>Weitere Informationen finden Sie unter [Analysieren von Daten mit dem Kollegen-Chat](https://experienceleague.adobe.com/en/docs/coworker/content/chat/use-cases/data-insights/analytics-overview) in der Dokumentation zu Adobe CX Enterprise Coworker.</p> | &#x200B;2. Oktober 2026 | &#x200B;29. Oktober 2026<p>(Ursprünglich für den 25. September 2026 geplant)</p> |
| **CX Enterprise Coworker: Ursachenanalyse für Adobe Analytics-Daten**<br/> Der Mitarbeiter-Chat kann jetzt untersuchen, warum sich eine Metrik in Ihren Adobe Analytics Report Suites geändert hat, anstatt nur Änderungen zu melden. Fragen Sie nach einer Änderung an einer bekannten Metrik in einem bekannten Zeitraum, z. B. „Warum ist der Umsatz am Dienstag gestiegen?“, und der Coworker Chat zeigt die Dimensionen und Segmente an, die zu der Änderung beigetragen haben.<p>Weitere Informationen finden Sie unter [Übersicht über die Unternehmensleistung](https://experienceleague.adobe.com/en/docs/coworker/content/chat/use-cases/data-insights/business-performance/business-performance) in der Dokumentation zu Adobe CX Enterprise Coworker.</p> | &#x200B;13. Oktober 2026 | &#x200B;29. Oktober 2026 |
| **CX Enterprise Coworker: Visualisierungen in Analysis Workspace öffnen**<br/> Wenn Coworker Chat aus Ihren Adobe Analytics-Daten eine Visualisierung erstellt, können Sie diese jetzt in einem neuen Analysis Workspace-Projekt öffnen, um eine tiefergehende Analyse und granulare Kontrolle zu ermöglichen. <p>Weitere Informationen finden Sie unter [Öffnen einer Visualisierung in Analysis Workspace](https://experienceleague.adobe.com/en/docs/coworker/content/chat/use-cases/data-insights/analytics-chat#open-a-visualization-in-analysis-workspace) in der Dokumentation zu Adobe CX Enterprise Coworker.</p> | &#x200B;13. Oktober 2026 | &#x200B;29. Oktober 2026 |
| **CX Enterprise Coworker: Projekte nach Customer Journey Analytics migrieren**<br/> Sie können jetzt Coworker verwenden, um Adobe Analytics-Projekte und ihre zugehörigen Komponenten nach Customer Journey Analytics zu migrieren. Der Mitarbeiter prüft, ob die Dimensionen und Metriken in Ihrem Projekt Ihrer Customer Journey Analytics-Datenansicht zugeordnet sind. Er unterstützt Sie beim Zuordnen von Dimensionen und Metriken, die dies nicht sind, und erstellt dann das Projekt in Customer Journey Analytics neu. Benutzer mit der Berechtigung [!UICONTROL Komponentenmigration] können Projekte mit Kollegen migrieren, auch wenn sie keine Administratoren sind. <p>Zuvor konnten Sie Projekte nur über die Adobe Analytics-Benutzeroberfläche oder mit den Adobe Analytics 2.0-APIs migrieren.</p><p>Weitere Informationen finden Sie unter [Migrieren von Adobe Analytics-Projekten nach Customer Journey Analytics mit Kollegen](https://experienceleague.adobe.com/en/docs/coworker/content/chat/use-cases/data-insights/intelligent-implementation-and-administration/migrate-projects-aa-cja) in der Dokumentation zu Adobe CX Enterprise Coworker.</p> | &#x200B;26. Oktober 2026 | &#x200B;29. Oktober 2026 |

### Fehlerbehebungen in Adobe Analytics

<!--This is currently through Dec 11 @3:24pm-->

**Activity Map**: AN-510096, AN-503091, AN-496222, AN-493863, AN-494351
**Analysis Workspace**: AN-512027, AN-506723, AN-509075, AN-509084, AN-506166, AN-503554, AN-504059, AN-504714, AN-503131, AN-503120, AN-497754, AN-496202, AN-492837, AN-493675, AN-514215, AN-496176, AN-514246, AN-514354, AN-499785, AN-468343, AN-454991, AN-468242, AN-467910, AN-AN-510057, AN-, AN-ALL-AN-ALL
**Klassifizierungen**: AN-512607, AN-506741, AN-508162, AN-507906, AN-508517, AN-506222, AN-500535, AN-504169, AN-503092, AN-502917, AN-503165, AN-507909, AN-504585, AN-501788, AN-500962, AN-501783, AN-498807, AN-503575, AN-503860, AN-496198, AN-495622, AN-495205, AN-495819, AN-495341, AN-499745, AN-496967, AN-490948, AN-493498, AN-498821, AN-498768, AN-UND, AN-AN, AN-498556, AN-510527, AN-509709, AN-506799, AN-512661, AN-498926, AN-496836, AN-467069, AN-466014, AN-493538, AN-406222, AN-349920 510479 514768 504243 512641 514649 496741 406130, AN-D, AN-D, AN-D
**Daten-Feeds und Data Warehouse**: AN-518742, AN-512188, AN-509486, AN-506156, AN-507875, AN-508572, AN-503189, AN-504152, AN-504273, AN-494765, AN-511676, AN-514109, AN-517925, AN-514104, AN-514133, AN-435001, AN-438439, AN-510039, AN-441914, AN-512233, AN-504171, AN-502897, AN-503551, AN-, AN-, AN-
**Migration**: AN-504339, AN-505417
**Exporte**: AN-505906, AN-502102, AN-497063
**Report Builder**: AN-507040, AN-503623, AN-498671, AN-496203, AN-495591, AN-499565, AN-499494, AN-502100, AN-513348, AN-452887, AN-441864, AN-377504
**Berichterstellung**: AN-497784, AN-502251, AN-498998, AN-493268, AN-494748, AN-451383, AN-519210
**Report Suites**: AN-512625, AN-506697, AN-495181, AN-499750, AN-510645, AN-502121, AN-466966
**Terminierte Berichte**: AN-512029, AN-498635, AN-494373, AN-493900
**Segmentierung**: AN-501768, AN-504667, AN-510436, AN-510285, AN-513289, AN-458284, AN-463078
**Sonstige**: AN-511521, AN-508173, AN-508526, AN-510535, AN-504260, AN-502125, AN-501895, AN-504002, AN-498558, AN-497014, AN-495628, AN-499726, AN-499399, AN-510733

### Wichtige Hinweise für Adobe Analytics-Administratoren {#admin}

| Hinweis | Datum hinzugefügt oder aktualisiert | Beschreibung |
| --- | --- | --- |
| **Bevorstehende Änderung der DMA-Daten in Daten-Feeds** | &#x200B;15. Dezember 2026 | Nielsen hat die Lizenzbedingungen für die Daten seines Designated Market Area (DMA) aktualisiert, da sie sich auf Daten-Feeds beziehen. Ab dem 31. März 2027 **werden die Spalten `geo_dma` und `m_geo_dma` in Daten-Feeds nur für Organisationen ausgefüllt, die eine Lizenzvereinbarung direkt mit Nielsen haben.** Für alle anderen Organisationen bleiben diese Spalten in Daten-Feeds, sodass vorhandene Feed-Konfigurationen weiterhin funktionieren, sie jedoch eine leere Zeichenfolge (`""`) in neu bereitgestellten Dateien enthalten.<p>Dies hat keine Auswirkungen auf DMA-Daten in Analysis Workspace, Data Warehouse oder terminierten Berichten. Daten-Feed-Dateien, die vor dem 31. März 2027 bereitgestellt wurden, werden nicht geändert.</p><p>Wenn Ihr Unternehmen auf DMA-Daten in Daten-Feeds angewiesen ist, sollten Sie den Nielsen-Lizenzierungsprozess rechtzeitig vor dem 31. März 2027 starten, um Unterbrechungen zu vermeiden.</p><p>Weitere Informationen, einschließlich der Aktivierung von DMA-Daten für Ihr Unternehmen, nachdem Sie eine Nielsen-Lizenz erworben haben, finden Sie unter [DMA-Daten in Daten-Feeds](/help/export/analytics-data-feed/c-df-contents/dma-data.md).</p> |

### Mitteilungen über das Ende der Nutzungsdauer (EOL) {#eol}

| Ende der Nutzungsdauer eines Produkts oder einer Funktion | Datum hinzugefügt oder aktualisiert | Beschreibung |
| --- | --- | --- |
| **Vorgängerversion von Report Builder** | 18. Juni 2025 | Das alte Report Builder-Add-in wurde im Juni 2026 eingestellt. Alle Benutzenden sollten mit dem Upgrade ihrer Arbeitsmappen der Vorgängerversion auf den [neuen Report Builder](/help/analyze/report-builder/rb-overview.md) beginnen. Der neue Report Builder ist sowohl für Adobe Analytics- als auch für Customer Journey Analytics-Kundschaft verfügbar. Er bietet [nahezu die gleichen Funktionen](/help/analyze/report-builder/convert-workbooks.md#unsupported) sowie viele neue, praktische Funktionen und Verbesserungen der Benutzeroberfläche. Um den Upgrade-Prozess zu vereinfachen, enthält der neue Report Builder eine Funktion zur einfachen Arbeitsmappenkonvertierung. Der neue Report Builder ist nur als Add-in über den Microsoft Store verfügbar. Viele Organisationen benötigen einen internen Genehmigungsprozess, bevor das Add-in Benutzenden zur Verfügung gestellt werden kann. Planen Sie Zeit für diesen Prozess ein und arbeiten Sie jetzt mit Ihrer Organisation, um vor dem Ende der Nutzungsdauer genügend Zeit für ein Upgrade Ihrer Arbeitsmappen zu haben. |
| **Adobe Analytics-API (Version 1.4)** | 17. Juli 2024 | Am **31. August 2026** erreichten die folgenden Analytics Legacy-API-Services das Ende ihrer Nutzungsdauer und wurden eingestellt, und alle Integrationen, die mit diesen Services erstellt wurden, funktionieren nicht mehr:<ul><li>Adobe Analytics-API (Version 1.4)</li><li>WSSE-Authentifizierung von Adobe Analytics</li></ul><p>Integrationen, die die Adobe Analytics-API (Version 1.4) verwenden, müssen zur [Adobe Analytics 2.0-API](https://developer.adobe.com/analytics-apis/docs/2.0/) migrieren, während WSSE-Integrationen zu einem OAuth-basierten Authentifizierungsprotokoll in der [Adobe Developer Console](https://developer.adobe.com/console) migrieren müssen.</p><p>Antworten auf häufig gestellte Fragen und weitere Anleitungen finden Sie in den [häufig gestellten Fragen zum Ende der Nutzungsdauer der Adobe Analytics 1.4-API](https://developer.adobe.com/analytics-apis/docs/1.4/guides/eol/).</p> |

## AppMeasurement

Die neuesten Aktualisierungen zu AppMeasurement-Versionen finden Sie in den [Versionshinweisen zu AppMeasurement](https://github.com/adobe/appmeasurement/releases).

## Zurückgestellte Funktionen

| Funktion und Beschreibung | [Rollout-Beginn](releases.md) | [Allgemeine Verfügbarkeit](releases.md) |
| -----------|-----------|-----------|
| **Streaming-Mediendienste: Unterstützung von Zeitplandaten** <br/>Sie können jetzt Zeitplandaten von früheren Live-Inhalten von Streaming-Medien hochladen, um Zuschauerzahlen einfacher und genauer zu verfolgen.<p>Im Folgenden finden Sie Beispiele für Live-Content, der mit dem Hochladen von Zeitplandaten unterstützt wird:</p><ul><li>FAST-Plattformen (Free Ad Supported TV)</li><li>Lokale Datenströme</li><li>Live-Sportübertragungen</li></ul><p>Durch das Hochladen von Zeitplandaten können Sie die Zuschauerzahlen für einzelne Programme verfolgen, die in dem von Ihnen in der Upload-Datei angegebenen Zeitraum gelaufen sind. Sie können sogar Zuschauerzahlen für bestimmte Themen oder Programmsegmente erfassen.</p><p>Diese Funktionen sind unabhängig davon verfügbar, wie Sie die Erfassung von Streaming-Medien implementiert haben.</p><p>Zuvor war es bei der Analyse von Live-Inhalten schwierig, eine bestimmte Sitzung genau mit bestimmten Programmen zu verknüpfen, und es war nicht möglich, eine bestimmte Sitzung mit einzelnen Themen oder Programmsegmenten zu verknüpfen.</p><p>Weitere Informationen finden Sie unter [Plandaten zum Tracking von Live-Inhalten hochladen](https://experienceleague.adobe.com/de/docs/media-analytics/using/media-use-cases/track-schedule-data).</p> | &#x200B;29. Oktober 2025 | TBD<p>(Ursprünglich für den 29. Oktober 2025 geplant)</p> |


>[!MORELIKETHIS]
>
>* [Frühere Versionshinweise für 2026](/help/release-notes/2026.md)
>* [Versionshinweise zu Customer Journey Analytics](https://experienceleague.adobe.com/docs/analytics-platform/using/releases/latest.html?lang=de)
>* [Versionshinweise zu Streaming-Mediendiensten](https://experienceleague.adobe.com/de/docs/media-analytics/using/release-notes/release-notes)
>* Die neuesten Versions-Updates für [Adobe CX Enterprise-Produkte](https://business.adobe.com/de/products/adobe-experience-cloud-products.html)

