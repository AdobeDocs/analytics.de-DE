---
title: Regeln für Klassifizierungssätze
description: Erfahren Sie, wie Sie Klassifizierungssätze-Regeln verwenden, um Regeln für Klassifizierungsdaten zu definieren.
feature: Classifications
exl-id: 604dbd2e-decd-4b18-b170-94337e6cc71a
TQID: 'https://experienceleague.adobe.com/GWzXfm7S6KD4k6CG-yElJesnQzhfCAcCwNZII0zQ1HM'
product_v2:
  - id: e55547f1-a1ff-40c6-8978-026e40ab7fa4
    internal-label: Analytics
feature_v2:
  - id: b8734a57-d5fb-44a8-8ee1-65225cecaeae
    internal-label: Data configuration and collection
  - id: 00071d55-23eb-5795-a8d9-9d9b784f2791
    internal-label: Classifications
subfeature_v2:
  - id: c89b8d67-4154-4bfd-87fa-95e9c48afc6a
    internal-label: Data classifications
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
source-git-commit: 5ca8959b37d41b78a6c70fa248cab94cd9866def
workflow-type: tm+mt
source-wordcount: '1757'
ht-degree: 13%
---
# Regeln für Klassifizierungssätze

Sie verwenden Regeln, um automatische Klassifizierungen in Szenarien zu unterstützen, in denen sich Ihre Schlüsseldimension ständig ändert. Die Aktualisierung von Klassifizierungen durch [Upload](/help/components/classifications/sets/manage/schema.md#upload) oder [Automatisierung](/help/components/classifications/sets/manage/schema.md#automate) wird zu einem umständlichen Prozess oder es fehlt eine ordnungsgemäße Klassifizierung für neue Dimensionswerte. Beispielsweise interne Kampagnen, Trackingcodes oder Produkt-SKUs.

Die Dimension muss Werte enthalten, mit denen Sie eine oder mehrere Regeln anwenden können, damit Sie Klassifizierungsdaten aus den Dimensionswerten ableiten können.

Sie definieren Regeln im Kontext eines Klassifizierungssatzes. Dieser Kontext bedeutet, dass Regeln (wenn aktiviert) auf alle Report Suite- und Schlüssel-Dimensionskombinationen angewendet werden, die für den Klassifizierungssatz abonniert wurden. Diese Implementierung unterscheidet sich von der Funktionsweise des alten Classification Rule Builders. Im Classification Rule Builder definieren Sie eine oder mehrere Regeln separat als Teil eines Regelsatzes und verknüpfen den Regelsatz dann mit einer oder mehreren Report Suites. In der neuen Benutzeroberfläche werden die Regeln innerhalb des Klassifizierungssatzes auch als Regelsatz bezeichnet. Die Regelsätze werden jedoch in derselben Benutzeroberfläche definiert, in der Sie andere Klassifizierungssatzattribute konfigurieren.

>[!IMPORTANT]
>
>Der andere Kontext, den der neue Regel-Builder verwendet, impliziert, dass Unterklassifizierungen anhand des Werts der direkt übergeordneten Classification-Spalte und nicht anhand des ursprünglichen Stamm-Dimensionswerts ausgewertet werden.



So definieren Sie einen Regelsatz für einen Klassifizierungssatz:

1. Select **[!UICONTROL Komponenten]** in der oberen Menüleiste von Adobe Analytics und **[!UICONTROL Klassifizierungssätze]** auswählen.
1. Wählen Sie in **[!UICONTROL Klassifizierungssätze]** die Registerkarte **[!UICONTROL Klassifizierungssätze]** aus.
1. Wählen Sie im Manager **[!UICONTROL Klassifizierungssätze]** den Klassifizierungssatz aus, für den Sie die Regeln definieren möchten.
1. Wählen Sie im Dialogfeld **[!UICONTROL Klassifizierungssatz: _Klassifizierungssatzname_]**&#x200B;die Registerkarte **[!UICONTROL Regeln]**&#x200B;aus.

   * Beim erstmaligen Zugriff auf die Schnittstelle **[!UICONTROL Regeln]** oder bei Verwendung des Legacy-Builders wird ein Dialogfeld angezeigt, das Ihnen bei den ersten Schritten hilft. Die Optionen sind:

     * **Migrieren vorhandener Regeln**. Importieren Sie Ihre aktuellen Klassifizierungsregeln und arbeiten Sie weiterhin mit diesen Regeln in der neuen Benutzeroberfläche. Ihre vorhandenen Regeln werden beibehalten und in das neue Format konvertiert.
       * Select **[!UICONTROL Regeln migrieren]**, um fortzufahren.
       * Lesen Sie im Dialogfeld **[!UICONTROL Migration bestätigen]** die Auswirkungen der Migration.
         * Select **[!UICONTROL Migrierungsregeln]** zur Bestätigung der Migration. Verwenden Sie nach Abschluss der Migration die [Regelsatzschnittstelle](#rule-set-interface), um neue Regeln zu erstellen und Ihre vorhandenen migrierten Regeln zu bearbeiten.
         * Select **[!UICONTROL Abbrechen]**, um die Migration abzubrechen

     * **Neu beginnen**. Erstellen Sie neue Klassifizierungsregeln mithilfe des neuen Regel-Builders von Grund auf. Select Wählen Sie diese Option aus, wenn Sie Ihre Klassifizierungslogik neu entwerfen oder mit neuen Klassifizierungsregeln neu beginnen möchten.
       * Select **[!UICONTROL Neue Regeln erstellen]**, um fortzufahren.
       * Lesen Sie im Dialogfeld **[!UICONTROL Neuen Start bestätigen]** die Auswirkungen eines Neustarts.
         * Select **[!UICONTROL Neu starten]**, um einen Neustart zu bestätigen und bestehende Regeln zu verwerfen. Verwenden Sie die [Regelsatzschnittstelle](#rule-set-interface), um neue Regeln zu erstellen.
         * Wählen Sie zum Abbrechen **[!UICONTROL Abbrechen]** aus.


     * **Alte Schnittstelle verwenden**. Verwenden Sie weiterhin die vorherige Benutzeroberfläche des Regel-Builders. Sie können jederzeit zum neuen Erlebnis migrieren, wenn Sie bereit sind.
       * Select **[!UICONTROL Wechseln Sie zur alten Schnittstelle]**, um fortzufahren. Sie werden zur veralteten Schnittstelle **[!UICONTROL Classification Rule Builder]** weitergeleitet.

   * Wenn Sie bereits Regeln migriert oder neue Regeln für einen Klassifizierungssatz erstellt haben, landen Sie direkt in der Benutzeroberfläche des Regelsatzes.



## Oberfläche für Regelsatz {#rule-set-interface}

>[!CONTEXTUALHELP]
>id="classificationsets_rules_samplekeys"
>title="Beispielschlüssel"
>abstract="Geben Sie Testschlüssel ein oder fügen Sie diese ein, um den Regelsatz zu testen. Jede Zeile ist ein separater Schlüsselwert. Wählen Sie **[!UICONTROL Regelsatz testen]** aus, um ein Dialogfeld mit den Ergebnissen anzuzeigen."


Verwenden Sie zum Erstellen oder Bearbeiten von Regeln die Benutzeroberfläche „Regelsatz“.

![Regelsatzschnittstelle](assets/rulesets-ui.png)

| | Name | Beschreibung |
|---|---|---|
| 1 | **[!UICONTROL Funktionen]** | Im Bereich **[!UICONTROL Funktionen]** können Sie Ihre Funktionen auswählen und per Drag-and-Drop in den Regelsatzgenerator ziehen. |
| 2 | **Regelsatz-Builder** | Sie erstellen Ihren Regelsatz mit einer oder mehreren Regeln. Eine Regel ist die Implementierung einer Funktion, die immer nur einer Funktion zugeordnet ist. Eine Funktion kann über mehrere Operatoren verfügen. Sie erstellen eine Regel, indem Sie eine Funktion per Drag-and-Drop in den Regelsatz-Builder ziehen. Der Funktionstyp definiert die Schnittstelle der Regel. <br/>Weitere Informationen finden Sie auf der [Oberfläche für Regeln](#rule-interface).<br/>Funktionen können an jeder beliebigen Stelle eingefügt werden. Die Funktionen werden nacheinander ausgeführt, um die endgültigen Werte für die Klassifizierungen zu ermitteln.<br/>Alle reduzieren **[!UICONTROL Alle reduzieren]**, um alle Regeln zu reduzieren, und **[!UICONTROL Alle erweitern]**, um alle Regeln zu erweitern. |
| 3 | **[!UICONTROL Status]** | Zeigt Status und Datum der letzten Änderung des Regelsatzes an. <br/>Select **[!UICONTROL Aktivieren]**, um den Regelsatz zu aktivieren. <br/>Select **[!UICONTROL Deaktivieren]**, um den Regelsatz zu deaktivieren. |
| 4 | **[!UICONTROL Werte überschreiben]** | Select - Überschreiben von Werten. <ul><li>**[!UICONTROL Vorhandene Werte überschreiben]**. Überschreibt einen Wert, der bereits in den Klassifizierungsdaten vorhanden ist.</li><li>**[!UICONTROL Nur nicht eingestellte Werte überschreiben]**. Überschreibt nur einen nicht festgelegten Wert (unset).</li></ul>Beispiel:<table><thead><tr><th scope="col">Einstellung</th><th scope="col">Vorhandene Daten</th><th scope="col">Regelergebnis</th><th scope="col">Resultat</th></tr></thead><tbody><tr><td>Vorhandene Werte überschreiben</td><td>Partner</td><td>E-Mail</td><td>**E-Mail**</td></tr><tr><td>Nur nicht eingestellte Werte überschreiben</td><td>Partner</td><td>E-Mail</td><td>**Partner**</td></tr><tr><td>Nur nicht eingestellte Werte überschreiben</td><td>*Einstellung aufheben*</td><td>E-Mail</td><td>**E-Mail**</td></tr></tbody></table> |
| 5 | **[!UICONTROL Lookback]** | Geben Sie das Lookback-Fenster für den Regelsatz an.<br/>Select hat eine Option (von 1 Monat bis 6 Monate) aus dem Dropdown-Menü.<br/>Select **[!UICONTROL Lookback durchführen]**, um einen Lookback unter Verwendung des ausgewählten Lookback-Zeitraums durchzuführen. |
| 6 | **[!UICONTROL Testoptionen]** | Verwenden Sie Beispiel-Schlüsseldimensionswerte, um die Klassifizierungen zu testen: <ul><li>Fügen Sie Werte in den Textbereich **[!UICONTROL Beispielschlüssel]** ein oder fügen Sie sie ein.<br/>Überprüfen Sie **[!UICONTROL Denken Sie an die Beispielschlüssel]**, um sicherzustellen, dass die Beispielschlüssel über verschiedene Verwendungszwecke der Regelsatzschnittstelle hinweg bestehen bleiben.</li><li>Select **[!UICONTROL Regelsatz testen]**, um den Regelsatz zu testen.</li></ul> |


## Oberfläche für Regeln

Sie definieren jede einzelne Regel innerhalb des Regelsatzes in der Benutzeroberfläche „Regel“. Die Benutzeroberfläche besteht aus den folgenden Elementen:

![Regelschnittstelle](assets/rule-ui.png)

| | Beschreibung |
|---|---|
| 1 | Der Name der ausgewählten Funktion und die für die Funktion eingegebene Eingabe. |
| 2 | Die Eingabe für die ausgewählte Funktion. Die Eingabe hängt von der gewählten Funktion ab. Für die Funktion **[!UICONTROL Regulärer Ausdruck]** ist die Eingabe beispielsweise ein regulärer Ausdruck. Und für die Funktion **[!UICONTROL Aufspaltung]** ist die Eingabe ein Token. Geben Sie die entsprechende Eingabe für die spezifische Funktion ein. Beispiel: `^(.+)\:(.+)\:(.+)$` für einen regulären Ausdruck, der drei Klassifizierungen in einem internen Kampagnen-Code identifiziert. |
| 3 | Jeder Vorgang legt eine bestimmte Klassifizierung auf einen Wert fest. <br/>Select eine Klassifizierung aus dem Dropdown-Menü **[!UICONTROL Klassifizierung festlegen]** und geben Sie einen Wert für **[!UICONTROL bis]** ein. <br/>Verwenden Sie ![CrossSize400](/help/assets/icons/CrossSize400.svg), um einen Vorgang aus der Liste zu löschen. |
| 4 | Select ![Hinzufügen](/help/assets/icons/Add.svg) **[!UICONTROL Vorgang hinzufügen]**, um einen zusätzlichen Vorgang zur Funktion hinzuzufügen. |
| 5 | Select ![ChevronDown](/help/assets/icons2/ChevronDown.svg), um die Regel auszublenden. Select ![ChevronLeft](/help/assets/icons/ChevronLeft.svg) zum Erweitern der Regel.<br/>Select ![CrossSize400](/help/assets/icons/CrossSize400.svg) zum Löschen der Regel. |

## Funktionsreferenz

Im Folgenden finden Sie Details zu den erforderlichen Eingabe- und Beispielanwendungsfällen für jede unterstützte Funktion.


### Beginnt mit…

Legt eine Klassifizierung basierend auf einem bestimmten Wert fest, mit dem die Schlüsseldimension beginnt.

+++ Details 

#### Erforderliche Eingabe

Einen Wert für **[!UICONTROL Beginnt mit]** eingeben. Beispiel: `em`.

#### Anwendungsfall

Sie möchten eine Regel definieren, die `Email` als Wert für die **[!UICONTROL Kanal]**-Klassifizierung zuweist, wenn der Wert für die Schlüsseldimension Interne Kampagne mit `em` beginnt (zum Beispiel: `em:FY2025:Summer Sale`).

>[!BEGINTABS]

>[!TAB Regel]

![Regel - beginnt mit](assets/rule-startswith.png)

>[!TAB Testergebnisse]

![Regel - beginnt mit Testergebnissen](assets/rule-startswith-test.png)

>[!ENDTABS]

+++



### Endet mit…

Legt eine Klassifizierung basierend auf einem bestimmten Wert fest, mit dem die Schlüsseldimension endet.

+++ Details 

#### Erforderliche Eingabe

Einen Wert für **[!UICONTROL Endet mit]** eingeben. Beispiel: `2025`.

#### Anwendungsfall

Sie möchten eine Regel definieren, um `2025` als Wert der Klassifizierung **[!UICONTROL Jahr]** zuzuweisen, wenn der Wert für die Schlüsseldimension Interne Kampagne `2025` enthält (z. B.: `em:Summer Sale:FY2025`).

>[!BEGINTABS]

>[!TAB Regel]

![Regel - Endet mit](assets/rule-endswith.png)

>[!TAB Testergebnisse]

![Regel - Endet mit Testergebnissen](assets/rule-endswith-test.png)

>[!ENDTABS]

+++


### Enthält…

Legt eine Klassifizierung auf Grundlage eines bestimmten Werts fest, den die Schlüsseldimension enthält.

+++ Details 

#### Erforderliche Eingabe

Wert eingeben für **[!UICONTROL Enthält]**. Beispiel: `Winter`.

#### Anwendungsfall

Sie möchten eine Regel definieren, um `Winter Sale` als Wert für die **[!UICONTROL Typ]**-Klassifizierung zuzuweisen, wenn der Wert für die Schlüsseldimension „Interne Kampagne“ `Winter` enthält (z. B.: `fb:Winter:FY2024`).


>[!BEGINTABS]

>[!TAB Regel]

![Regel - enthält](assets/rule-contains.png)

>[!TAB Testergebnisse]

![Regel - enthält Ergebnisse](assets/rule-contains-test.png)

>[!ENDTABS]

+++


### Stimmt überein mit

Legt eine Klassifizierung basierend auf einem bestimmten Wert fest, der mit dem Wert der Schlüsseldimension übereinstimmt.

+++ Details 

#### Erforderliche Eingabe

Geben Sie einen Wert für **[!UICONTROL Übereinstimmungen]** ein. Beispiel: `em:Summer:2025`.

#### Anwendungsfall

Sie möchten eine Regel definieren, um `Email` als Wert für die **[!UICONTROL Kanal]**-Klassifizierung, `Summer Sale` als Wert für die **[!UICONTROL Typ]**-Klassifizierung und `2025` für die **[!UICONTROL Jahr]**-Klassifizierung zuzuweisen. Aber nur, wenn der Wert für die Schlüsseldimension „Interne Kampagne“ `em:Summer:2025` entspricht.


>[!BEGINTABS]

>[!TAB Regel]

![Regel - stimmt überein mit](assets/rule-matches.png)

>[!TAB Testergebnisse]

![Regel - stimmt überein mit](assets/rule-matches-test.png)

>[!ENDTABS]

+++


### Regulärer Ausdruck

Legt eine oder mehrere Klassifizierungen basierend auf einem regulären Ausdruck fest, der auf den Wert der Schlüsseldimension angewendet wird.

+++ Details 

#### Erforderliche Eingabe

Geben Sie einen Wert für **[!UICONTROL Regulärer Ausdruck]** ein. Beispiel: `^(.+)\:(.+)\:FY(.+)$`.

#### Anwendungsfall

Definieren Sie eine Regel, um den **[!UICONTROL Kanal]**-, **[!UICONTROL Typ]**- und **[!UICONTROL Jahr]**-Klassifizierungen Werte zuzuweisen, indem Sie den regulären Ausdruck `^(.+)\:(.+)\:FY(.+)$` anwenden und Übereinstimmungsgruppen (`$1`, `$2` und `$3`) für die Dimension Interner Kampagnenschlüssel verwenden.

>[!BEGINTABS]

>[!TAB Regel]

![Regel - Regulärer Ausdruck](assets/rule-regex.png)

>[!TAB Testergebnisse]

![Regel - Testergebnisse für reguläre Ausdrücke](assets/rule-regex-test.png)

>[!ENDTABS]



#### Referenztabelle

Unten finden Sie eine Referenztabelle mit regulären Ausdrücken.

| Regulärer Ausdruck | Beschreibung |
|---|---|
| `(?ms)` | Gleichen Sie den gesamten regulären Ausdruck mit einer mehrzeiligen Eingabe ab, sodass der Platzhalter `.` mit allen Zeilenumbruchzeichen übereinstimmen kann |
| `(?i)` | Ordnen Sie den gesamten regulären Ausdruck so zu, dass die Groß-/Kleinschreibung nicht beachtet wird. |
| `[abc]` | Beliebiges einzelnes Zeichen aus: a, b oder c |
| `[^abc]` | Beliebiges einzelnes Zeichen, außer: a, b oder c |
| `[a-z]` | Beliebiges einzelnes Zeichen im Bereich a-z |
| `[a-zA-Z]` | Beliebiges einzelnes Zeichen im Bereich a-z oder A-Z |
| `^` | Start der Zeile (Übereinstimmung mit dem Zeilenanfang) |
| `$` | Am Ende der Zeile (oder vor dem Zeilenumbruch am Ende) anpassen |
| `\A` | Beginn der Zeichenfolge |
| `\z` | Ende der Zeichenfolge |
| `.` | Übereinstimmung mit einem beliebigen Zeichen (außer Umbruch) |
| `\s` | Beliebiges Whitespace-Zeichen |
| `\S` | Beliebiges Zeichen, außer Whitespace-Zeichen |
| `\d` | Beliebige Ziffer |
| `\D` | Beliebiges Zeichen, außer Ziffern |
| `\w` | Beliebiges Zeichen, das in Wörtern zulässig ist (Buchstabe, Ziffer, Unterstrich) |
| `\W` | Beliebiges Zeichen, das nicht in Wörtern zulässig ist |
| `\b` | Beliebige Wortgrenze |
| `(...)` | Alles erfassen zwischen |
| `(a\b)` | a oder b |
| `a?` | Null oder eins von a |
| `a*` | Null oder mehr von a |
| `a+` | Ein oder mehr von a |
| `a{3}` | Genau 3 von a |
| `a{3,}` | 3 oder mehr von a |
| `a{3,6}` | Zwischen 3 und 6 von a |

+++


### Aufspalten

Teilt den Wert der Schlüsseldimension basierend auf einem Token auf eine oder mehrere Klassifizierungen auf.

+++ Details

#### Erforderliche Eingabe

Geben Sie einen Wert für **[!UICONTROL Aufspaltung]** ein. Beispiel: `:`.

#### Anwendungsfall

Sie möchten eine Regel definieren, die die Werte für die Schlüsseldimension Interne Kampagne auf die Klassifizierungen **[!UICONTROL Kanal]**, **[!UICONTROL Typ]** und **[!UICONTROL Jahr]** aufteilt, basierend auf dem `:` **[!UICONTROL Token]**.

>[!BEGINTABS]

>[!TAB Regel]

![Regel - Aufspaltung](assets/rule-split.png)

>[!TAB Testergebnisse]

![Regel - Testergebnisse aufteilen](assets/rule-split-test.png)

>[!ENDTABS]

+++

## Regelpriorität

Die letzte Regel bestimmt den Wert für die Klassifizierung, wenn:

* Ein Schlüssel-Dimensionswert wird mehreren Regeln zugeordnet.
* Der Regelsatz enthält Regeln mit demselben **[!UICONTROL Klassifizierungssatz festlegen]**-Vorgang.

Ordnen Sie den wichtigsten Vorgang **[!UICONTROL Klassifizierung festlegen]** als Teil der letzten Regel in Ihrem Regelsatz ein.

Wenn Sie mehrere Regeln erstellen, die nicht denselben **[!UICONTROL Klassifizierungssatz]**-Vorgang teilen, spielt die Verarbeitungsreihenfolge keine Rolle.


### Beispiel

Sie möchten mithilfe der Suchzeichenfolge als Schlüsseldimension mit der Klassifizierung **[!UICONTROL Typ]** klassifizieren, welche Art von Suche Benutzerinnen und Benutzer durchführen. Verwenden Sie beispielsweise diesen Regelsatz:

![Regelpriorität](assets/rule-priority.png)

* Wenn ein(e) Benutzende(r) nach `Cowboys with Tony Romo` sucht, wird `Team` als **[!UICONTROL Typ]** klassifiziert.
* Wenn ein(e) Benutzende(r) nach `Cowboys vs. Broncos with Tony Romeo` sucht, wird `Player` als **[!UICONTROL Typ]** klassifiziert.
* Wenn ein(e) Benutzende(r) nach `Cowboys vs. Broncos` sucht, wird `Team` als **[!UICONTROL Typ]** klassifiziert.
