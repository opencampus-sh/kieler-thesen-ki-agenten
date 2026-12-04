# Entwürfe

Hier entstehen konkrete Regelungsvorschläge zu den [Thesen](../THESEN.md): von Vertragsmodellen über offene Standards bis zu Formulierungsentwürfen für Gesetze.

> Alle Entwürfe sind **Diskussionsentwürfe**.
> Sie sind keine Rechtsberatung.
> Was übernommen wird, entscheidet der [Redaktionskreis](../REDAKTIONSKREIS.md).

## Übersicht

| Entwurf | Thesen | Ebene | Status | Verantwortlich |
| --- | --- | --- | --- | --- |
| Loyalität persönlicher Agentendienste | 1, 2, 3 | offen | Idee | Mansoor Koshan |

## Aufbau

Jeder Entwurf hat einen eigenen Ordner, benannt nach dem Regelungsgegenstand, nicht nach der These.
Ein Entwurf kann mehrere Thesen umsetzen, und eine These kann zu mehreren Entwürfen führen.

```
entwuerfe/
└── loyalitaet-agentendienste/
    ├── README.md          Steckbrief: Status, Ebene, Thesen, Verantwortliche
    ├── vorblatt.md        Problem und Ziel, Lösung, Alternativen, Aufwand
    ├── normtext.md        Der Regelungstext
    └── begruendung.md     Allgemeiner und Besonderer Teil
```

Der Aufbau folgt dem üblichen Format für Gesetzentwürfe, damit Entwürfe in Ministerien und Parlamenten direkt lesbar sind.
Nicht jeder Entwurf braucht alle Teile: Ein Vertragsmodell oder ein Standard kommt auch ohne Vorblatt aus.
Ergänzende Dateien, etwa ein Modell der Pflichten oder Prüfanforderungen, sind willkommen.

Vorlagen liegen in [`_vorlage/`](_vorlage/).

## Ebene

Jeder Entwurf gibt an, auf welcher Ebene er ansetzt:

- **EU:** Änderung oder Ergänzung europäischen Rechts, etwa der KI-Verordnung, des Digital Services Act oder des Verbraucherrechts
- **Bund:** Änderung oder Ergänzung deutschen Rechts, etwa des BGB oder des UWG
- **Land:** Regelungen in Zuständigkeit der Länder, etwa für die eigene Verwaltung
- **Vertrag:** Musterklauseln oder Vertragsmodelle, die Anbieter freiwillig übernehmen können
- **Standard:** technische oder organisatorische Standards, etwa für Protokolle oder Prüfungen

Ob es eine gesetzliche Regelung braucht oder ob Verträge und Standards reichen, ist Teil der Arbeit an jedem Entwurf.

## Status

| Status | Bedeutung |
| --- | --- |
| Idee | Thema und Verantwortliche stehen fest, es gibt noch keinen Text |
| Entwurf | Ein erster Text liegt vor und kann kommentiert werden |
| Im Review | Der Redaktionskreis prüft den Entwurf |
| Abgestimmt | Der Redaktionskreis trägt den Entwurf in dieser Fassung mit |

## Schreibweise

Schreibe **einen Satz pro Zeile**.
Git vergleicht zeilenweise, so zeigt ein Pull Request genau, welcher Satz sich geändert hat, und Kommentare lassen sich gezielt setzen.
Auf der Website ändert das nichts an der Darstellung.

Verwende die Begriffe aus [BEGRIFFE.md](../BEGRIFFE.md).
Wenn ein Entwurf einen neuen Begriff braucht, ergänze ihn dort.
