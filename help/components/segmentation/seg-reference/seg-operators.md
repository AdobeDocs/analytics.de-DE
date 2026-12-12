---
description: Erfahren Sie, wie Sie mit den Operatoren in Segment Builder Werte vergleichen und einschränken können.
title: Operatoren
feature: Segmentation
exl-id: 1ec1ff05-03a9-4151-8fcb-a72ebbce87dd
TQID: 'https://experienceleague.adobe.com/5FYLEO96F94w5Zbu8fVvqQ3qPpsJpES-EFdDShY0jMY'
product_v2:
  - id: e55547f1-a1ff-40c6-8978-026e40ab7fa4
    internal-label: Analytics
feature_v2:
  - id: b3f03848-ae12-48b2-8aab-cad18567eb32
    internal-label: Metrics
  - id: b8734a57-d5fb-44a8-8ee1-65225cecaeae
    internal-label: Data configuration and collection
subfeature_v2:
  - id: f836f655-eebe-4b76-82bc-697955ec1ce3
    internal-label: Calculated Metrics
  - id: c47a19a5-f47b-4e53-afe0-e230da195ebe
    internal-label: Segmentation
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
source-git-commit: 8dce245353a4eb225fcfab4e10bbb48ff68d77af
workflow-type: tm+mt
source-wordcount: '1387'
ht-degree: 28%
---
# Vergleichsoperatoren für Segmente

Mit Segment Builder können Sie Werte mithilfe ausgewählter Operatoren vergleichen und beschränken. Es gibt drei Kategorien von Benutzern: [Standard](#standard-operators), [Data Warehouse](#data-warehouse-operators) und [Unterschiedliche Anzahl](#distinct-count-operators).

Je nach ausgewähltem Operator:

* Sie können einen Wert eingeben.
* Sie können einen Teil eines Werts eingeben und aus einem Dropdown-Menü auswählen (falls verfügbar).
* Wählen Sie sofort einen Wert aus dem Dropdown-Menü aus (falls verfügbar).

Wenn Sie einen Wert für einen Operator eingeben, der verfügbare Werte überprüft, z. B. **[!UICONTROL gleich]**, und der Wert nicht mit den für die Komponente verfügbaren Werten übereinstimmt, wird ein Symbol ![AlertRed](/help/assets/icons/AlertRed.svg) angezeigt. Sie können entweder einen Wert aus dem Dropdown-Menü auswählen oder **[!UICONTROL _die Eingabetaste_]** drücken, um den Wert einzugeben.

![Segment ist gleich](assets/segment-operator-equals.png)

## Platzhalter

Das einzige unterstützte Platzhalterzeichen für Benutzer, die Platzhalter unterstützen, ist das Sternchen: `*`. Wenn Sie nach dem bestimmten &#42;-Zeichen suchen müssen, können Sie es mit einem umgekehrten Schrägstrich (z. B. `\*`) maskieren.

Beispiel: Sie haben einen Seitennamen namens *Mein cooles Produkt*.

* Die Segmentregel **[!UICONTROL Seitenname]** **[!UICONTROL stimmt überein mit]** `* product` entspricht dem obigen Seitennamen.
* Die Regel **[!UICONTROL Seitenname]** **[!UICONTROL stimmt jedoch überein mit]** `My \* product` nur mit dem Seitennamen *Mein* Produkt*.

## Leerzeichen in Segmentwerten {#spaces}

{{release-limited-testing-section}}

Segmente behandeln Leerzeichen als Teil des eingegebenen Werts. Dazu gehören Leerzeichen am Anfang, in der Mitte oder am Ende eines Werts.

* **Leerzeichen am Anfang oder Ende eines Werts**: Durch ein Leerzeichen am Anfang oder Ende eines Werts wird die Übereinstimmung des Werts geändert. Angenommen, Ihre App-ID-Dimension enthält die Werte `MyApp 1.4.2` und `MyApp 2.21.0` und Sie möchten alle Versionen der Version 1 ausschließen:
  * **[!UICONTROL App-ID]** **[!UICONTROL enthält nicht]** ` 1.` (ein Leerzeichen gefolgt von `1.`) schließt `MyApp 1.4.2` aus, behält aber `MyApp 2.21.0` bei.
  * **[!UICONTROL App-ID]** **[!UICONTROL enthält nicht]** `1.` (ohne Leerzeichen) schließt beide Werte aus, da `2.21.0` auch `1.` enthält.
* **Leerzeichen zwischen Wörtern**: Der Operator **[!UICONTROL enthält]** wertet den gesamten Wert aus, einschließlich Leerzeichen zwischen Wörtern. Beispiel: **[!UICONTROL Seitenname]** **[!UICONTROL enthält]** `post office` Übereinstimmungen mit *Post Office Hours*, aber nicht *Kommentar abgeben* oder *Office-Standorte*. Um Elemente abzugleichen, die eines von mehreren Wörtern enthalten, verwenden Sie **[!UICONTROL , das eines von]** enthält.
* **Werte, die nur Leerzeichen enthalten**: Ein Wert, der nur aus Leerzeichen besteht, wird wie jeder andere Wert ausgewertet. Beispiel: **[!UICONTROL Seitenname]** **[!UICONTROL enthält]** Ein einzelnes Leerzeichen entspricht jedem Seitennamen, der ein Leerzeichen enthält.

## Standardoperatoren

| Operator | Die ausgewählte Dimension, das ausgewählte Segment oder das ausgewählte Metrikereignis… |
|--- |--- |
| **[!UICONTROL ist gleich]** | Gibt Elemente mit einer exakten Entsprechung für numerische oder Zeichenfolgewerte wieder. Hinweis: Bei Verwendung von Platzhalterzeichen verwenden Sie den Operator **[!UICONTROL stimmt überein mit]**. |
| **[!UICONTROL Ist nicht gleich]** | Gibt alle Elemente zurück, die keine exakte Übereinstimmung mit dem eingegebenen Wert enthalten.  Hinweis: Bei Verwendung von Platzhalterzeichen stimmt die Verwendung von **[!UICONTROL nicht mit dem Operator]** überein. |
| **[!UICONTROL ist gleich einem von]** | Gibt Elemente zurück, die exakt mit einem beliebigen Wert im Eingabefeld übereinstimmen (bis zu 500 Elemente). Wenn Sie beispielsweise `Search Results, Homepage` für die Dimension **[!UICONTROL Seitenname]** mit diesem Operator eingeben, stimmen *Suchergebnisse* und *Homepage* überein und zählen als zwei Elemente. Das Eingabefeld für diesen Operator ist kommagetrennt. |
| **[!UICONTROL Ist keines von]** | Identifiziert Elemente, die exakt mit einem beliebigen Wert im Eingabefeld übereinstimmen, (bis zu 500 Elemente) und gibt dann nur Elemente ohne diese Werte zurück. Wenn Sie beispielsweise `Search Results, Homepage` mit diesem Operator für die Dimension **[!UICONTROL Seitenname]** eingeben, werden *Suchergebnisse* und *Homepage* identifiziert und **von den zurückgegebenen Elementen ausgeschlossen**. Dieses Beispiel würde als 2 Elemente zählen. Das Eingabefeld für diesen Operator ist kommagetrennt. |
| **[!UICONTROL Enthält]** | Gibt Elemente zurück, die mit den Unterzeichenfolgen der eingegebenen Werte vergleichbar sind. Wenn die Regel beispielsweise **[!UICONTROL Seitenname]** **[!UICONTROL enthält]** `Search`, dann stimmt diese Regel mit allen Seiten überein, die die Unterzeichenfolge `Search` enthalten, einschließlich *Suchergebnisse*, *Suche* und *Suchen*. Bei der Klausel „Enthält“ wird in Adobe Analytics die Groß- und Kleinschreibung nicht berücksichtigt, in Customer Journey Analytics jedoch schon. |
| **[!UICONTROL Enthält nicht]** | Gibt die Umkehrung der Regel **[!UICONTROL enthält]** zurück. Insbesondere werden alle Elemente, die dem eingegebenen Wert entsprechen, aus den eingegebenen Werten ausgeschlossen. Wenn die Regel beispielsweise **[!UICONTROL Seitenname]** **[!UICONTROL keine]** `Search` enthält, stimmt sie mit keiner Seite überein, die die Unterzeichenfolge `Search` enthält, einschließlich *Suchergebnisse*, *Suche* und *Suchen*. Diese Werte werden aus den Ergebnissen ausgeschlossen. |
| **[!UICONTROL Enthält alle von]** | Gibt Elemente zurück, die mit den Unterzeichenfolgen verglichen werden, einschließlich mehrerer miteinander verbundener Werte. Wenn Sie beispielsweise `Search Results` mit diesem Operator für die Dimension **[!UICONTROL Seitenname]** eingeben, stimmen die *Suchergebnisse* und *Suchergebnisse* überein, jedoch nicht die *Suchergebnisse* oder *Ergebnisse* einzeln. Die Regel würde mit *gefundenen Suchen* UND *Ergebnissen* übereinstimmen. Das Eingabefeld für diesen Operator ist durch Leerzeichen getrennt (100 Wörter). |
| **[!UICONTROL Enthält nicht alle von]** | Identifiziert Elemente im Vergleich zu Unterzeichenfolgen, einschließlich mehrerer miteinander verbundener Werte, und gibt dann nur Elemente ohne diese Werte zurück. Wenn Sie beispielsweise `Search Results` mit diesem Operator für die Dimension **[!UICONTROL Seitenname]** eingeben, werden *Suchergebnisse* und *Suchergebnisse* (aber nicht *Suchergebnisse* oder *Ergebnisse* einzeln) identifiziert und diese Elemente ausgeschlossen. Das Eingabefeld für diesen Operator ist durch Leerzeichen getrennt (100 Wörter). |
| **[!UICONTROL enthält beliebige von]** | Gibt Elemente im Vergleich zu den Unterzeichenfolgen zurück, einschließlich mehrerer verbundener oder unabhängig identifizierter Werte. Wenn Sie beispielsweise `Search Results` mit diesem Operator eingeben, stimmen *Suchergebnisse*, *Suchergebnisse*, *Suche* und *Ergebnisse* überein. Entweder für *Suche* ODER *Ergebnisse*, die zusammen oder unabhängig gefunden wurden. Das Eingabefeld für diesen Operator ist durch Leerzeichen getrennt (100 Wörter). |
| **[!UICONTROL Enthält keines von]** | Ermittelt Elemente basierend auf Unterzeichenfolgen und gibt Werte zurück, die diese Zeichenfolgen nicht enthalten. Kann mehrfache zusammengefasste Werte oder unabhängig ermittelte Werte umfassen. Wenn Sie beispielsweise `Search Results` für die Dimension **[!UICONTROL Seitenname]** eingeben, stimmen die *Suchergebnisse* s, *Suchergebnisse*, *Suche* und *Ergebnisse* überein, in denen entweder *Suche* oder *Ergebnis* gemeinsam oder unabhängig gefunden werden. Anschließend würden die Elemente ausgenommen, die diese Unterzeichenfolgen enthalten. Das Eingabefeld für diesen Operator ist durch Leerzeichen getrennt (100 Wörter). |
| **[!UICONTROL beginnt mit]** | Gibt Elemente zurück, die mit dem eingegebenen Zeichenfolgenwert beginnen. |
| **[!UICONTROL beginnt nicht mit]** | Gibt alle Elemente zurück, die nicht mit dem eingegebenen Zeichenfolgenwert beginnen. Dies ist die Umkehrung des Operators **[!UICONTROL , der mit]** beginnt. |
| **[!UICONTROL Endet mit]** | Gibt Elemente zurück, die mit eingegebenem Zeichenfolgenwert enden. |
| **[!UICONTROL endet nicht mit]** | Gibt alle Elemente zurück, die nicht mit dem eingegebenen Zeichenfolgenwert enden. Dies ist die Umkehrung des Operators **[!UICONTROL , der mit]** endet. |
| **[!UICONTROL stimmt überein]** | Gibt Elemente zurück, die exakt mit einem angegebenen numerischen oder Zeichenfolgenwert übereinstimmen. Bei der **[!UICONTROL Übereinstimmungsklausel]** wird in Adobe Analytics und in Customer Journey Analytics zwischen Groß- und Kleinschreibung unterschieden. **Hinweis**: Verwenden Sie diesen Operator bei der Verwendung von [Platzhalterfunktionen](#wildcards) (Globbing). Beispiele für „Globbing“:<ul><li>`a*e` würde übereinstimmen mit `ae`, `abcde`, `adobe` und `a whole sentence`</li><li>`adob*` würde übereinstimmen mit `adobe`, `adobe analytics` und `adobo recipe`</li><li>`*dobe` würde übereinstimmen mit `dobe`, `adobe` und `cute little dobe`</li></ul> |
| **[!UICONTROL stimmt nicht überein]** | Gibt alle Elemente zurück, die keine exakte Übereinstimmung mit dem eingegebenen Wert enthalten. Hinweis: Verwenden Sie diesen Operator bei der Verwendung von [Platzhalterfunktionen](#wildcards) (Globbing). |
| **[!UICONTROL existiert]** | Gibt die Anzahl der vorhandenen Elemente zurück. Wenn Sie beispielsweise die Dimension **[!UICONTROL Seiten nicht gefunden]** mit dem Operator **[!UICONTROL vorhanden]** auswerten, wird die Anzahl der vorhandenen Fehlerseiten zurückgegeben. |
| **[!UICONTROL existiert nicht]** | Gibt alle nicht vorhandenen Elemente zurück. Wenn Sie beispielsweise die Dimension **[!UICONTROL Seiten nicht gefunden]** mit dem Operator **[!UICONTROL existiert nicht]** auswerten, wird die Anzahl der Seiten zurückgegeben, auf denen diese Fehlerseite nicht vorhanden war. |

## Data Warehouse-Operatoren

| Operator | Die ausgewählte Dimension, das ausgewählte Segment oder das ausgewählte Metrikereignis… |
| --- | --- |
| **[!UICONTROL ist kleiner als]** | Gibt Elemente zurück, deren numerische Anzahl kleiner als der eingegebene Wert ist. |
| **[!UICONTROL ist kleiner oder gleich]** | Gibt Elemente zurück, deren numerische Anzahl kleiner oder gleich dem eingegebenen Wert ist. |
| **[!UICONTROL ist größer als]** | Gibt Elemente zurück, deren numerische Anzahl größer als der eingegebene Wert ist. |
| **[!UICONTROL ist größer oder gleich]** | Gibt Elemente zurück, deren numerische Anzahl größer als der eingegebene Wert ist oder damit übereinstimmt. |

## Distinct Count-Operatoren

Sie können nach einer bestimmten Anzahl von Elementen innerhalb einer Dimension segmentieren. Beispiele: *Besuchende, die mehr als 5 verschiedene Produkte angesehen haben*, oder *Besuche, bei denen mehr als 5 verschiedene Seiten gesehen wurden*.

| Operator | Die ausgewählte Dimension, das ausgewählte Segment oder das ausgewählte Metrikereignis… |
| --- | --- |
| **[!UICONTROL ist gleich]** | Gibt Dimensionselemente zurück, deren eindeutige Anzahl dem eingegebenen Wert entspricht. |
| **[!UICONTROL Ist nicht gleich]** | Gibt Dimensionselemente zurück, deren eindeutige Anzahl nicht dem eingegebenen Wert entspricht. |
| **[!UICONTROL ist größer als]** | Gibt Dimensionselemente zurück, deren eindeutige Anzahl größer als der eingegebene Wert ist. |
| **[!UICONTROL ist kleiner als]** | Gibt Dimensionselemente zurück, deren eindeutige Anzahl kleiner als der eingegebene Wert ist. |
| **[!UICONTROL ist größer oder gleich]** | Gibt Dimensionselemente zurück, deren eindeutige Anzahl größer oder gleich dem eingegebenen Wert ist. |
| **[!UICONTROL ist kleiner oder gleich]** | Gibt Dimensionselemente zurück, deren eindeutige Anzahl kleiner als oder gleich dem eingegebenen Wert ist. |


>[!BEGINSHADEBOX]

Siehe ![VideoCheckedOut](/help/assets/icons/VideoCheckedOut.svg) [Unterschiedliche Dimensionswerte](https://experienceleague.adobe.com/de/docs/analytics-learn/tutorials/components/segmentation/segmentation-on-distinct-dimension-counts){target="_blank"} für ein Demo-Video.

>[!ENDSHADEBOX]
