---
title: DMA-Daten in Daten-Feeds
description: Erfahren Sie mehr über die bevorstehende Änderung der Nielsen-DMA-Daten in Daten-Feeds und darüber, wie Sie weiterhin DMA-Daten erhalten, wenn Ihr Unternehmen über eine Lizenz für Nielsen verfügt.
feature: Data Feeds
product_v2:
  - id: e55547f1-a1ff-40c6-8978-026e40ab7fa4
    internal-label: Analytics
feature_v2:
  - id: b8734a57-d5fb-44a8-8ee1-65225cecaeae
    internal-label: Data configuration and collection
subfeature_v2:
  - id: ede9f3ba-4ee4-4497-9d8e-e9da5848bda0
    internal-label: Data feeds
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
source-git-commit: b7bde4b2df8a34316d8c55ed2a42f8c3fdbeec89
workflow-type: tm+mt
source-wordcount: '442'
ht-degree: 1%
---
# DMA-Daten in Daten-Feeds

Nielsen hat die Lizenzbedingungen für die Daten seines Designated Market Area (DMA) aktualisiert, da sie sich auf Daten-Feeds beziehen. Ab dem **31. März 2027** werden DMA-Daten auf Ereignisebene in Daten-Feeds nur ausgefüllt, wenn Ihr Unternehmen direkt eine Lizenzvereinbarung mit Nielsen hat. Diese Änderung kann sich auf Ihre Geschäftsprozesse auswirken.

>[!IMPORTANT]
>
>Änderungen an vorhandenen Datenpipelines können Planung erfordern. Bewerten Sie alle nachgelagerten Abhängigkeiten von DMA-Daten und schließen Sie bei Bedarf den Lizenzierungsprozess mit Nielsen vor dem 31. März 2027 ab, um Unterbrechungen zu vermeiden. Siehe [Weitere DMA-Daten in Daten-Feeds empfangen](#keep-receiving-dma-data).

## Änderungen {#changing}

Seit dem 31. März 2027 werden die folgenden Daten-Feed-Spalten nur für Organisationen ausgefüllt, die eine direkte Lizenzvereinbarung mit Nielsen haben:

* `geo_dma`
* `m_geo_dma`

Für Organisationen ohne direkte Lizenzvereinbarung bleiben diese Spalten in Daten-Feeds, damit die vorhandenen Feed-Konfigurationen und Schemata weiterhin funktionieren. In neu bereitgestellten Daten-Feed-Dateien enthalten diese Spalten jedoch eine leere Zeichenfolge (`""`) anstelle eines DMA-Werts.

## Was sich nicht ändert {#not-changing}

* **DMA-Daten in Analysis Workspace, Data Warehouse und terminierten Berichten:** DMA-Daten in diesen Tools sind nicht betroffen. Es ist keine zusätzliche Lizenzierung mit Nielsen erforderlich, um es weiterhin verwenden zu können.
* **Zuvor bereitgestellte Daten-Feed-Dateien:** Daten-Feed-Dateien, die vor dem 31. März 2027 bereitgestellt wurden, enthalten weiterhin DMA-Werte. Dateien werden nach dem Versand nicht geändert.

## Empfang von DMA-Daten in Daten-Feeds fortsetzen {#keep-receiving-dma-data}

Führen Sie die folgenden Schritte aus, um festzustellen, ob Ihr Unternehmen DMA-Daten in Daten-Feeds benötigt, und um sie gegebenenfalls auch nach dem 31. März 2027 weiterhin zu erhalten.

### Schritt 1: Ermitteln, ob DMA-Daten verwendet werden

Überprüfen Sie, wie Ihr Unternehmen Daten-Feeds verwendet, und ermitteln Sie, ob nachgelagerte Prozesse oder Abfragen auf die Spalten `geo_dma` oder `m_geo_dma` angewiesen sind.

* Wenn Sie auf DMA-Daten angewiesen sind, fahren Sie mit [Schritt 2](#obtain-license) fort.
* Wenn Sie keine DMA-Daten benötigen, stellen Sie sicher, dass Ihr Daten-Feed ordnungsgemäß funktioniert, wenn diese Spalten leer sind.

### Schritt 2: Beziehen Sie eine Lizenz von Nielsen {#obtain-license}

Wenden Sie sich an Ihren Nielsen-Support-Mitarbeiter oder senden Sie eine E-Mail an [nielsendma@nielsen.com](mailto:nielsendma@nielsen.com), um die Lizenzierung von DMA-Daten für Ihren Anwendungsfall zu besprechen.

Starten Sie diesen Prozess weit vor dem 31. März 2027, um eine Unterbrechung des Service zu vermeiden.

### Schritt 3: Nielsen-Lizenz mit Adobe bestätigen

Nachdem Sie Ihre Vereinbarung mit Nielsen abgeschlossen haben, [wenden Sie sich an die Kundenunterstützung](https://experienceleague.adobe.com/de?support-solution=Analytics&lang=de#support). Adobe kann dann DMA-Daten für Ihr Unternehmen aktivieren.

Nachdem DMA-Daten aktiviert wurden, werden die Spalten `geo_dma` und `m_geo_dma` weiterhin in neu bereitgestellten Daten-Feed-Dateien ausgefüllt.

Wenn Sie Fragen dazu haben, wie sich diese Änderung auf Ihre Implementierung auswirkt, wenden Sie sich an Ihr Adobe-Accountteam.
