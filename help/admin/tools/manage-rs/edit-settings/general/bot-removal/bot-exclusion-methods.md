---
title: Vergleich verschiedener Methoden zum Ausschluss von Bot
description: Ermöglicht den Vergleich verschiedener Methoden zum Ausschluss von Bots.
exl-id: c54ba98a-b396-479e-bfe8-dc6211b26f61
role: Admin
feature: Bot Removal
TQID: 'https://experienceleague.adobe.com/lbb7D0NNvtqw-65JRgT-K7I1k0lBw2ekfcoOTAmbQi0'
product_v2:
  - id: e55547f1-a1ff-40c6-8978-026e40ab7fa4
    internal-label: Analytics
feature_v2:
  - id: ff9b434a-2221-4df7-81d1-5bcbf5f80bce
    internal-label: Admin Tools
  - id: b069d60e-95f3-44d6-95a8-ddc862a4bc38
    internal-label: Reports
subfeature_v2:
  - id: ec140990-1570-4311-94d4-2d6b38511bbe
    internal-label: Bot removal
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 3212b6e570278c2c9143306303cf9e949bc2fd52
workflow-type: tm+mt
source-wordcount: '402'
ht-degree: 39%
---
# Vergleich verschiedener Methoden zum Ausschluss von Bots

Die folgende Tabelle zeigt verschiedene Methoden zum Ausschluss von Bots und deren Vergleich untereinander.

| Methode | Bot-Regeln | Nach IP-Adresse ausschließen | Kundenattribute | Segmentierung | Bewertung durch Dritte + Segmentierung | Edge Network-Bot-Wert + Segmentierung | Unterdrücken des Server-Aufrufs für Bots zur Laufzeit | Benutzerdefinierte DB VISTA-Regel |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| **Beschreibung der Methode zum Ausschluss von Daten** | Ausschließen basierend auf Benutzeragent, IP-Adresse oder IP-Adressbereich | IP-Adresse | Eine Markierung in Kundenattributen, die ECID als Bot identifiziert | Kriterien in einem Analytics-Segment, das bekannte Bots basierend auf dem Verhalten von Bots identifiziert | Ein Drittanbieter wie z. B. [Perimeter X](https://www.perimeterx.com) oder [Akamai Bot Manager](https://www.akamai.com/de/de/products/security/bot-manager.jsp) weist jeder Seitenansicht einen Wert zu, der angibt, mit welcher Wahrscheinlichkeit es sich um einen Bot handelt. Die Bewertung wird an Analytics gesendet und Segmente können verwendet werden, um Daten basierend auf der Bewertung herauszufiltern. | Die Datenstrom-Bot-Erkennung fügt jedem über die Edge Network gesendeten Ereignis einen Bot-Score hinzu. Eine Verarbeitungsregel kopiert den Score in eine eVar und kann Segmente verwenden, um Daten basierend auf dem Score herauszufiltern. Siehe [Edge Network-Bot-Bewertung verwenden](/help/admin/tools/manage-rs/edit-settings/general/bot-removal/bot-removal.md#edge-bot-score). | Client-seitige Logik verhindert, dass der Analytics-Server-Aufruf für Bots ausgeführt wird. | Eine VISTA-Regel verschiebt Traffic von Bots, die bestimmte Kriterien erfüllen, in eine separate Report Suite. |
| **Bot-Namen sind für das Reporting verfügbar?** | Ja | Nein | Nein | Nein | Nein | Ja, wenn Sie den Bot-Namen auch einer eVar zuordnen | Nein | Ja |
| **Kann angezeigt werden, welche Seiten von Bots besucht werden?** | Ja | Nein | Nein | Nein | Ja | Ja | Nein | Ja |
| **Entstehen Kosten für Server-Aufrufe wegen Bots?** | Ja | Ja | Ja | Ja | Ja | Ja | Nein | Ja |
| **Sind Bot-Daten in Daten-Feeds verfügbar?** | Nein | Nein | Ja | Nein | Ja | Ja | Nein | Ja |
| **Ist es möglich, Berichte zu Traffic durch Bots zu erstellen, als ob es sich um tatsächliche Server-Aufrufe handelt?** | Nein | Nein | Ja | Ja | Ja | Ja | Nein | Nein |
| **Können Daten nachträglich aus einem Datensatz entfernt werden?** | Nein | Nein | Ja, sobald deklarierte IDs implementiert sind | Ja | Ja, sobald die Bewertungen implementiert wurden | Ja, sobald die Punktzahl einer eVar zugeordnet wurde | Nein | Nein |
| **Gibt es bei den Kriterien Beschränkungen für Unique-Werte?** | Nein | Nein | Nein | Ja | Nein | Nein | Nein | Nein |
| **Fallen zusätzliche Kosten an?** | Nein | Nein | Möglich, je nach Analytics-SKU | Nein | Ja | Nein | Nein | Ja - Kosten für die Implementierung und Pflege einer VISTA-Regel |
