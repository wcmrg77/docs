---
title: "TalkPilot mit Claude verbinden"
description: "Anrufe, Nachrichten, Kennzahlen, Kontakte, Themen, Tags und Unternehmenswissen direkt in Claude"
---

Mit der Claude-Verbindung holst du deine TalkPilot-Daten in dein Claude-Konto. Danach kannst du Claude Fragen stellen wie „Wie viele Anrufe hatten wir letzten Monat, wie viele hat die KI selbst erledigt, und zu welchen Themen?“ – Claude liest die Antwort direkt aus TalkPilot.

Claude sieht dabei nur die Daten deiner eigenen Organisation und darf nur das, was du auch im TalkPilot-Dashboard darfst.

## Voraussetzungen

- Ein TalkPilot-Login.
- Ein Claude-Konto (claude.ai, Desktop-App oder Handy-App).
  - **Free:** ein eigener Connector ist möglich.
  - **Pro/Max:** eigene Connectors legst du selbst an.
  - **Team/Enterprise:** eigene Connectors legt der Owner des Claude-Kontos an; danach verbindet sich jedes Mitglied mit seinem eigenen TalkPilot-Login.
- Die Claude-Verbindung ist für deine Organisation nicht abgeschaltet (sie ist standardmäßig an).

## Verbinden

1. Öffne in Claude **Einstellungen → Connectors**.
2. Wähle **Eigenen Connector hinzufügen**.
3. Gib als Namen `TalkPilot` und als URL `https://mcp.talkpilot.io` ein.
4. Klicke auf **Verbinden**.
5. Melde dich mit deinem TalkPilot-Login an.
6. Prüfe auf der Freigabeseite, was Claude darf, und klicke auf **Erlauben**.

Danach steht TalkPilot in Claude als Connector bereit. In einem Chat kannst du ihn über das Werkzeug-Menü ein- und ausschalten.

## Was Claude kann

Claude liest über die Verbindung vor allem. Ändern kann Claude nur drei Dinge: neue Kontakte anlegen sowie – für Admins – Themen und Tags und Dokumente im Unternehmenswissen anlegen und ändern. Löschen kann Claude nichts. Admins von TalkPilot richten über Claude außerdem [Agenten](#agenten) ein.

### Anrufe und Kennzahlen

- Anrufe auflisten und durchsuchen (Zeitraum, Rufnummer, erledigt/offen, Ergebnis, Thema).
- Einen Anruf im Detail lesen: Zusammenfassung, Transkript, Ergebnis, Gesprächsende, Thema und die vom Agenten gesammelten Angaben. Audio-Aufnahmen gehen nicht an Claude.
- Kennzahlen zählen: Anrufe gesamt, nach Ergebnis, nach Gesprächsende und nach Thema, die Gesprächsdauer – auch als Verlauf je Tag, Woche, Monat, Wochentag oder Stunde. Testanrufe sind dabei standardmäßig ausgeblendet.

Das **Ergebnis** eines Anrufs ordnet eine KI nach dem Gespräch ein:

- Von der KI erledigt
- An Mitarbeiter weitergeleitet
- Rückruf aufgenommen
- Anrufer hat aufgelegt
- Kein Gespräch
- Anliegen offen geblieben
- Noch nicht ausgewertet

Diese Einordnung gibt es seit dem 21. November 2026. Ältere Anrufe stehen meist auf „Noch nicht ausgewertet“.

### Nachrichten

- Schriftliche Unterhaltungen auflisten und durchsuchen: WhatsApp, E-Mail und Website-Chat, ebenso SMS, Telegram und Instagram, falls angebunden. Filtern lässt sich nach Kanal, Status, Zeitraum, Thema und Kontakt. Die Suche läuft über die Zusammenfassung und die Kontaktangaben (Name, Telefonnummer, E-Mail), nicht über den vollen Nachrichtentext.
- Eine Unterhaltung mit allen Nachrichten lesen: wer was geschrieben hat (Kunde, KI-Agent, Mitarbeiter), bei E-Mails mit Betreff. Anhänge sieht Claude nur mit Name, Typ und Größe, Sprachnachrichten mit ihrem Transkript. Dateien selbst gehen nicht an Claude. Sehr lange Verläufe liest Claude in Abschnitten.
- Kennzahlen zählen: Unterhaltungen nach Kanal, Status und Thema, dazu die Nachrichten nach Absender – auch als Verlauf je Tag, Woche, Monat, Wochentag oder Stunde.

Gezählt werden **Unterhaltungen**, nicht Kontakte. Der Posteingang im Dashboard zählt je Kontakt; schreibt ein Kunde über zwei Kanäle, sind das dort ein Eintrag und hier zwei Unterhaltungen. Unterhaltungen im Papierkorb und interne Notizen des Teams sieht Claude nicht.

Der **Status** einer Unterhaltung heißt in Claude: Offen, Wartet auf Kunde, Zurückgestellt, An Mitarbeiter übergeben, Erledigt.

Beispiele:

- „Wie viele WhatsApp-Anfragen hatten wir letzte Woche, und worum ging es?“
- „Fass mir die offenen E-Mails von heute zusammen.“
- „Zeig mir den ganzen Website-Chat-Verlauf mit Frau Muster von gestern.“

### Kontakte

- Kontakte auflisten, suchen und im Detail lesen.
- **Neue Kontakte anlegen** (nicht für Rollen mit reinem Lesezugriff). Gibt es zu der angegebenen Telefonnummer schon einen Kontakt, legt Claude keinen zweiten an, sondern zeigt dir den vorhandenen. Bestehende Kontakte ändert oder löscht Claude nicht.

### Themen und Tags

- Die Themenliste deiner Organisation lesen: Name, Beschreibung, Prio und ob das Thema fest ist („Sonstiges“). Archivierte Themen auf Nachfrage.
- Die Tag-Liste lesen: Name, Prio und wie viele Kontakte den Tag tragen.
- **Themen anlegen und ändern** (Name, Beschreibung und Prio) sowie **Tags anlegen und ändern** (Name und Prio).

Anlegen und ändern dürfen nur die Rollen, die Themen und Tags auch im Dashboard pflegen: Admins deiner Organisation und das TalkPilot-Team. Mitarbeiter-Rollen können über Claude nur lesen.

Gut zu wissen:

- Die **Beschreibung eines Themas** sagt der automatischen Auswertung, wann ein Anruf oder eine Nachricht zu diesem Thema gehört. Eine Änderung wirkt auf alle künftig ausgewerteten Vorgänge deiner Organisation, bisherige bleiben unverändert. Claude zeigt dir nach jeder Änderung den alten und den neuen Stand.
- Bei „Sonstiges“ lässt sich nur die Beschreibung ändern (und die Prio).
- **Prio-Themen** (Stern) wirken, sobald sie im Dashboard verfügbar sind; bis dahin speichert TalkPilot die Prio nur. Dann stehen Vorgänge mit einem Prio-Thema in den Arbeitslisten oben, solange sie auf eine Antwort warten. Bei einem archivierten Thema wirkt die Prio erst, wenn du es wiederherstellst.
- **Einen Tag umbenennen** ändert ihn an allen Kontakten mit. Claude nennt dir die Zahl der betroffenen Kontakte. Rückgängig machst du das, indem du den Tag zurück umbenennst.
- Löschen, Archivieren und die Reihenfolge ändern gehen nur im Dashboard.

Beispiele:

- „Schau dir die Anrufe unter ‚Sonstiges‘ der letzten Woche an, schlag mir neue Themen mit Beschreibung vor und leg sie nach meinem Okay an.“
- „Benenne den Tag ‚VIP‘ in ‚Premium‘ um und markiere ihn als Prio.“
- „Markiere das Thema ‚Reklamation‘ als Prio.“

### Mitarbeiter und Weiterleitung

- Mitarbeiter mit Status (z. B. anwesend, Urlaub) auflisten.
- Weiterleitungsregeln lesen: für welche Fälle an wen weitergeleitet wird.

### Agenten

- Die Grunddaten deiner Telefonagenten: Name, Rufnummer, aktiv, Sprache. Prompts und technische Einstellungen gehen nicht an Claude.

#### Agenten anlegen und bearbeiten (nur Admins von TalkPilot)

Das steht nur Super-Admins und Dev-Admins offen. Allen anderen antwortet Claude: „Agenten richten in deiner Organisation nur Admins von TalkPilot ein.“ Für einzelne Organisationen sind Änderungen an Agenten über Claude ganz gesperrt.

- **Agent:** lesen, anlegen und ändern – Name, Sprache, Anrede, Begrüßung, Grundtext, Stimme und Sprechtempo. Ein neuer Agent ist zuerst nicht aktiv. Sprachmodell und Webhooks gehen nur im Dashboard.
- **Ablauf:** Schritte lesen, anlegen, ändern, verschieben und löschen, einzeln oder mehrere auf einmal. Je Schritt legst du fest, welche Werkzeuge der Agent nutzen darf. TalkPilot prüft vor dem Speichern, ob der Ablauf zusammenpasst, und sagt sonst je Schritt, was fehlt.
- **Werkzeuge:** weiterleiten, eine Angabe erfragen, auflegen und den Widerspruch gegen die Aufzeichnung annehmen. Weiterleitungen gehen nur an deutsche Festnetz- und Mobilnummern. Andere Werkzeuge richtest du im Dashboard ein, dort löschst du Werkzeuge auch.
- **Inkasso-Fälle:** Das Werkzeug „Anrufer identifizieren“ prüft, wer anruft. Du richtest es im Dashboard ein: Agenten, Agent öffnen, Tools, „Anrufer identifizieren“. Claude erklärt dir die Einstellungen und passt danach Grundtext und Ablauf an. Zugangsdaten für dein eigenes System gehören nur in dieses Fenster, nie in den Chat. Ist Inkasso für die Organisation eingeschaltet, legt Claude außerdem Werkzeuge „Informationen abgleichen“ für andere Angaben an, etwa das Geburtsdatum, und ändert ältere Einrichtungen aus einzelnen Werkzeugen.
- **Leitfaden:** Claude liest vor dem Anlegen einen kurzen Leitfaden von TalkPilot, wie ein guter Telefonagent aufgebaut ist.
- **Telefonnummer:** eine freie Nummer zuweisen. Das kostet Geld, deshalb fragt Claude vorher nach.

**Änderungen wirken live**, sobald der Agent aktiv ist und eine Nummer hat. Die letzte Änderung am Ablauf nimmt Claude auf Wunsch zurück. Für Begrüßung und Grundtext gibt es keinen Verlauf; Claude nennt beim Ändern den vorigen Text. Hat jemand den Ablauf inzwischen im Dashboard geändert, speichert Claude nichts und liest ihn zuerst neu.

Beispiele:

- „Leg einen Agenten für die Praxis Muster an: Deutsch, per Sie. Er fragt nach dem Anliegen, nimmt Terminwünsche und Rezepte auf und bietet sonst einen Rückruf an.“
- „Im Agenten ist ‚Anrufer identifizieren‘ eingerichtet. Bau den Ablauf so, dass er erst den Anrufer prüft und dann Auskunft zum Inkasso-Fall gibt.“
- „Im Schritt ‚Rückruf‘ soll der Agent nicht mehr weiterleiten dürfen.“
- „Nimm die letzte Änderung am Ablauf zurück.“

### Unternehmenswissen

Das Unternehmenswissen ist das Wissen, in dem deine Agenten während eines Gesprächs nachschlagen (Preise, Leistungen, Öffnungszeiten, häufige Fragen). Über Claude kannst du es lesen, durchsuchen und pflegen.

- **Nur für Admins:** Wie die Seite „Unternehmenswissen“ im Dashboard steht das nur Super-Admins, Dev-Admins und Kunden-Admins offen – auch das Lesen. Mitarbeiter-Rollen sehen es über Claude nicht.
- **Lesen:** Dokumente auflisten, nach Begriffen suchen und lesen. Lange Dokumente liest Claude in Abschnitten.
- **Anlegen:** neue Dokumente mit Titel und Text. Du legst fest, welche Agenten sie nutzen. Hat deine Organisation nur einen Agenten, nimmt Claude den.
- **Ändern:** Titel, ganzer Text oder gezielt einzelne Stellen („ersetze 100 Euro durch 120 Euro“), und welche Agenten ein Dokument nutzen. Bei kleinen Änderungen tauscht Claude nur die betroffene Stelle aus, der Rest des Dokuments bleibt unverändert.
- **Webseiten- und Datei-Dokumente:** Ihren Inhalt pflegst du in der Quelle (Webseite bzw. Datei im Dashboard). Claude kann dort nur Titel und Agenten-Auswahl ändern.
- **Löschen** geht nur im Dashboard.

**Änderungen wirken live.** Nach dem Speichern wird ein Dokument automatisch aufbereitet (meist innerhalb weniger Minuten). Danach nutzen es die ausgewählten Agenten in ihren Gesprächen – falscher Text erreicht also deine Anrufer. Claude kann dir sagen, ob die Aufbereitung fertig ist oder fehlgeschlagen ist. Voraussetzung, damit ein Agent überhaupt im Wissen nachschlägt: Bei ihm ist die Wissenssuche eingeschaltet (Agent im Dashboard → Wissensdatenbank).

**Frühere Stände:** Vor jeder Änderung an Titel oder Text eines Dokuments bleibt der alte Stand erhalten (die letzten 20 je Dokument), egal ob im Dashboard, per API oder über Claude geändert. Claude zeigt dir, wann, von wem und auf welchem Weg geändert wurde, und kann einen früheren Stand wieder einsetzen.

**So schreibst du gutes Wissen:**

- **Ein Thema je Dokument**, z. B. „Preise Heizungswartung“ statt einer langen Sammlung „Alles über uns“. Die Suche des Agenten findet kurze, klar abgegrenzte Dokumente deutlich besser.
- **Kurze Absätze mit Leerzeilen dazwischen.** Das Dokument wird an den Leerzeilen in Abschnitte zerlegt.
- **Den Inhalt ausschreiben**, nicht nur Stichwörter: Der Agent findet Wissen über den Text, nicht über den Titel allein.

Beispiele:

- „Lies unsere Preisliste im Unternehmenswissen und trag die neuen Preise ab Januar ein: Wartung 129 Euro statt 119 Euro, Anfahrt 39 Euro statt 35 Euro.“
- „Leg ein Dokument ‚Öffnungszeiten an Feiertagen‘ für den Empfangs-Agenten an: Zwischen Weihnachten und Neujahr sind wir nur vormittags von 9 bis 12 Uhr erreichbar. Sag mir dann, ob es aufbereitet ist.“

## Beispiel-Fragen

- „Wie viele Anrufe hatten wir gestern?“
- „Wie viele Anrufe hatten wir letzten Monat, wie viele hat die KI selbst erledigt, und zu welchen Themen?“
- „Zu welchen Uhrzeiten rufen die meisten Kunden an?“
- „Zeig mir die offenen Anrufe von heute, bei denen das Anliegen offen geblieben ist.“
- „Fasse mir das Gespräch mit Herrn Meier von Dienstag zusammen.“
- „Lege einen Kontakt an: Erika Muster, Muster GmbH, mobil +49 170 1234567.“
- „Was steht in unserem Unternehmenswissen zum Thema Anfahrtskosten?“
- „Wer ist diese Woche im Urlaub?“

## Trennen

Du kannst die Verbindung jederzeit in Claude unter **Einstellungen → Connectors** trennen. Danach hat Claude keinen Zugriff mehr auf deine TalkPilot-Daten.

TalkPilot kann die Claude-Verbindung für eine ganze Organisation abschalten. Das wirkt sofort, auch für schon verbundene Nutzer: Claude meldet dann „Für deine Organisation ist die Claude-Verbindung abgeschaltet. Wende dich an TalkPilot.“

## Datenschutz

- Die Daten, die Claude abfragt (z. B. Anrufzusammenfassungen, Transkripte, Nachrichten mit Endkunden, Kontaktdaten), werden in dein Claude-Konto bei Anthropic übertragen. Für die Verarbeitung dort gelten die Bedingungen deines Claude-Kontos.
- Claude sieht nur die Organisationen, in denen du Mitglied bist und für die die Verbindung erlaubt ist.
- Was Claude darf, entspricht deiner Rolle im Dashboard – mit der Einschränkung, dass Claude außer neuen Kontakten, Themen und Tags und dem Unternehmenswissen nichts anlegen oder ändern kann (bei Admins von TalkPilot zusätzlich Agenten).
- Frag im Zweifel in deiner Organisation nach, ob Anruferdaten in ein Claude-Konto übertragen werden dürfen.

## Verwandte Seiten

- [Anrufe (API)](/api/calls) – dieselben Felder und Kennzahlen für eigene Integrationen
- [Kontakte (API)](/api/contacts)
- [Wissensdatenbank (API)](/api/knowledge-base) – Unternehmenswissen je Organisation, gezielte Änderungen, Versionsverlauf
