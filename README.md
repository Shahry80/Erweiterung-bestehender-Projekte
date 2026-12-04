# Erweiterung-bestehender-Projekte# IT-Support KI-Assistent (Automatisierter First-Level-Support)

## 1. Kurzbeschreibung
Dieser n8n-Workflow automatisiert die Erfassung, Triage und Erstbearbeitung interner IT-Support-Anfragen. Mitarbeitende melden Störungen über ein strukturiertes Web-Formular (`On form submission`). Kritische Produktionsausfälle werden sofort per E-Mail eskaliert. Bei regulären Anfragen gleicht ein KI-Agent das Problem mit einer redaktionell freigegebenen Wissensdatenbank in **Notion** ab und sendet bei einem eindeutigen Treffer die geprüfte Lösung automatisch per **Gmail** zurück.

## 2. Ziel und Nutzen
* **Schnellere Reaktionszeiten:** Kritische Vorfälle („Produktionsstillstand“) lösen ohne Wartezeit eine Sofort-Eskalation aus; Standardprobleme werden in Sekunden statt Stunden beantwortet.
* **Entlastung des IT-Supports:** Wiederkehrende Standardfragen (z. B. Drucker, Standardsoftware, Netzwerk) werden automatisiert durch bestehende Dokumentationen abgefangen.
* **Hohe Antwortqualität ohne Halluzinationen:** Die KI darf keine eigenen Lösungen erfinden, sondern gibt ausschließlich vorab geprüfte und in Notion mit `Freigegeben` markierte Anleitungen unverändert aus.
* **Ausfallsicherheit:** Durch integrierte Fehlerpfade (`onError: continueErrorOutput`) geht bei API-Störungen (Notion oder KI-Modell) keine Support-Anfrage verloren.

## 3. Beschreibung der Erweiterung
Der ursprüngliche Basis-Workflow (reine Formularannahme und Weiterleitung) wurde um folgende produktive Funktionen erweitert:
1. **Regelbasierte Kritikalitäts-Triage (`Kritisch?`):** Erkennt Notfälle sowohl über das Dropdown-Feld als auch über Schlüsselwörter im Freitext (`"Produktion steht still"`) und leitet sofort eine Eskalations-Mail ein.
2. **Anbindung einer Wissensdatenbank (`Notion: Einträge abrufen`):** Ruft dynamisch ausschließlich Einträge mit dem Status `Freigegeben` aus der Notion-Datenbank *Wissensdatenbank* ab.
3. **KI-gestützte Relevanzprüfung (`KI prüft Treffer` + `Structured Output Parser`):** Ein Sprachmodell (`Groq` / `Gemini`) prüft konservativ, ob ein Notion-Eintrag das gemeldete Problem exakt löst, und liefert ein strikt validiertes JSON-Schema (`treffer`, `keyword`, `loesung`, `begruendung`).
4. **Fehlerbehandlung & Fallback-Prozess:** Sowohl der Notion-Abruf als auch der KI-Agent verfügen über eigene Fehler-Ausgänge (`continueErrorOutput`), die Anfragen bei technischen Fehlern oder fehlendem Treffer sauber an den menschlichen IT-Support übergeben.

## 4. Ablauf des Workflows

```mermaid
flowchart TD
    A[Trigger: IT-Support Formular] --> B{Kritisch? / Produktionsstillstand}
    B -- Ja --> C[Sofort-Mail Kritisch via Gmail]
    B -- Nein --> D[Notion: Freigegebene Einträge abrufen]
    D -- Fehler / Timeout --> H[Fallback: Manuelle Ticket-Weiterleitung]
    D -- Erfolg --> E[Aggregate: Wissensdatenbank bündeln]
    E --> F[KI prüft Treffer + Structured Output]
    F -- API-Fehler --> H
    F -- Erfolg --> G{treffer == true?}
    G -- Ja --> I[Geprüfte Notion-Lösung per E-Mail senden]
    G -- Nein --> H
```

*(Hinweis: Ergänze hier für die Abgabe zusätzlich deinen Screenshot unter `docs/workflow-screenshot.png` via `![Workflow Screenshot](docs/workflow-screenshot.png)`.)*

**Einzelschritte im Detail:**
1. **Formular-Eingabe (`On form submission`):** Erfasst `Name`, `E-Mail`, `Thema` (Drucker/Scanner, Standardsoftware, Netzwerk, Sonstiges), `Gerätename`, `Kritisch` und `Anliegen`.
2. **Notfall-Weiche (`Kritisch?`):** Prüft per `OR`-Bedingung, ob `Kritisch` den Wert `"Ja"` enthält oder im `Anliegen` `"Produktion steht still"` steht.
3. **Sofort-Eskalation (`Sofort-Mail Kritisch`):** Sendet im Notfall unmittelbar eine hochpriorisierte E-Mail mit allen Gerätedaten.
4. **Wissensabruf (`Notion: Einträge abrufen` & `Aggregate`):** Lädt alle Seiten der Notion-Datenbank mit `Freigabestatus = Freigegeben` und fasst sie für den Prompt in einem JSON-Array zusammen.
5. **KI-Abgleich (`KI prüft Treffer`):** Das LLM vergleicht das `Anliegen` mit den Notion-Einträgen. Durch den `Structured Output Parser` wird erzwungen, dass die Antwort exakt den Feldern `treffer` (Boolean), `keyword`, `loesung` und `begruendung` entspricht.
6. **Auswertung & Fallback:** Bei `treffer: true` erhält der Nutzer die hinterlegte Lösung. Bei `treffer: false` oder einem API-Fehler (`continueErrorOutput`) übernimmt der reguläre IT-Support.

## 5. Tools und KI-Modelle
* **n8n (Workflow-Automatisierung):** Ermöglicht visuelle Orchestrierung, integrierte Formulare, native Fehler-Branches (`continueErrorOutput`) und flexibles Self-Hosting im Unternehmensnetzwerk.
* **Notion API (Wissensdatenbank):** Dient als Single Source of Truth für IT-Anleitungen. Über den Filter `Freigabestatus = Freigegeben` behält das IT-Team die volle Kontrolle darüber, welche Inhalte die KI verwenden darf.
* **Groq (`openai/gpt-oss-safeguard-20b`) / Google Gemini (`gemini-1.5-flash`):** Schnelle Inferenz für Klassifikations- und Vergleichsaufgaben mit zuverlässiger Unterstützung für strukturierte JSON-Ausgaben.
* **Gmail (OAuth2):** Versand von Sofort-Eskalationen und automatisierten Lösungsantworten.

## 6. Daten & Datenschutz
* **Verarbeitete Daten:** Vor- und Nachname, geschäftliche E-Mail-Adresse, Gerätename (Inventar-ID) sowie die Fehlerbeschreibung (`Anliegen`).
* **Personenbezogene & vertrauliche Daten:** Name und E-Mail-Adresse sind personenbezogene Daten nach Art. 4 Nr. 1 DSGVO. Gerätenamen und Fehlerbeschreibungen können interne Infrastruktur-Informationen enthalten.
* **Datensparsamkeit:** Es werden nur die für die Ticketbearbeitung zwingend erforderlichen Pflichtfelder erhoben. Im Formular wird darauf hingewiesen, keine Passwörter oder sensiblen Personaldaten in das Freitextfeld einzutragen.

## 7. Integration im Unternehmen
* **Technische Voraussetzungen:**
  * Gehostete n8n-Instanz (vorzugsweise Self-Hosted auf EU-Servern).
  * Dedizierter Notion-Integrations-Token mit **reinem Leserecht** auf die Datenbank *Wissensdatenbank*.
  * Technisches Funktionspostfach (z. B. `it-support@unternehmen.de`) statt persönlicher Mitarbeiter-Accounts für Gmail.
* **Organisatorische Rollen & Verantwortlichkeiten:**
  * **IT-Support / Knowledge Manager (Process Owner):** Pflegt die Notion-Datenbank, prüft Entwürfe und setzt den Status auf `Freigegeben`.
  * **IT-Operations / Automation-Team:** Verantwortlich für Betrieb der n8n-Instanz, Überwachung der Fehler-Logs und regelmäßige Rotation der API-Keys.
  * **Datenschutzbeauftragter (DSB):** Prüfung und Freigabe des Verzeichnisses von Verarbeitungstätigkeiten (VVT).

## 8. Governance und Compliance
* **Datenschutz (DSGVO):** Abschluss von Auftragsverarbeitungsverträgen (AVV nach Art. 28 DSGVO) mit allen genutzten Cloud- und KI-Anbietern; Deaktivierung der Nutzung von API-Eingaben zu Trainingszwecken (Zero Data Retention).
* **EU AI Act:** Einordnung als KI-System mit minimalem Risiko; Umsetzung der Transparenzpflicht (Art. 50 EU AI Act) durch einen klaren Hinweis in der Antwort-E-Mail, dass die Lösung automatisch durch einen KI-Assistenten aus der Wissensdatenbank ermittelt wurde.
* **Informationssicherheit:** Strikte Trennung von Zugangsdaten und Workflow-Code (n8n Credential Store); Least-Privilege-Prinzip (Notion-Token hat nur Lesezugriff auf eine spezifische Datenbank).
* **Mitbestimmung & Interne Richtlinien:** Keine Auswertung der Support-Anfragen zur Leistungs- oder Verhaltenskontrolle von Mitarbeitenden (Abstimmung mit dem Betriebsrat gemäß § 87 Abs. 1 Nr. 6 BetrVG). Einhaltung der unternehmensinternen KI-Nutzungsrichtlinie.

## 9. Risiken und Gegenmaßnahmen

| Risiko | Kategorie | Gegenmaßnahme |
| :--- | :--- | :--- |
| **KI erfindet falsche IT-Anleitungen (Halluzination)** | Technisch / Betrieblich | Strikter System-Prompt („Kopiere die Lösung unverändert“, „Wenn unsicher, gib KEINEN Treffer zurück“) + Filterung auf `Freigegeben` in Notion. |
| **Ausfall von Notion- oder KI-API** | Technisch | Aktiviertes `continueErrorOutput` in den Nodes leitet Anfragen automatisch in den manuellen Fallback-Pfad um. |
| **Prompt Injection über das Freitextfeld `Anliegen`** | Sicherheit | KI hat keinerlei Schreib- oder Ausführungsrechte in Systemen; Ausgabe ist durch den `Structured Output Parser` auf ein reines JSON-Format begrenzt. |
| **Fehleinschätzung kritischer Notfälle** | Betrieblich | Doppelte Absicherung im `Kritisch?`-Node über Dropdown-Auswahl **und** Schlüsselwort-Prüfung (`"Produktion steht still"`). |

## 10. Menschliche Kontrolle (Human-in-the-Loop)
1. **Vorab-Freigabe des Wissens (Content Governance):** Die KI greift ausschließlich auf Notion-Artikel zu, die zuvor von einer IT-Fachkraft fachlich geprüft und auf `Freigegeben` gesetzt wurden.
2. **Eskalation bei Unsicherheit:** Erkennt die KI keinen eindeutigen Treffer (`treffer: false`), wird keine automatische Lösung versendet, sondern ein Mensch übernimmt den Fall.
3. **Notfall-Bearbeitung:** Kritische Störungen (`Kritisch? = true`) umgehen die KI vollständig und gehen direkt an das menschliche Bereitschaftsteam.

## 11. Test und Erfolgsmessung
### Durchgeführte Testfälle (Testnachweis)

| Testfall | Eingabe (`Anliegen` / `Kritisch`) | Erwartetes Verhalten | Ergebnis |
| :--- | :--- | :--- | :--- |
| **1. Bekanntes Standardproblem (Happy Path)** | `Kritisch: Nein`, `Anliegen: "Mein Netzwerkdrucker im 2. OG druckt nicht mehr"` (Eintrag in Notion vorhanden) | KI erkennt Treffer (`treffer: true`), gibt geprüfte Notion-Lösung unverändert aus, Versand per E-Mail. | **Bestanden** |
| **2. Unbekanntes Problem (Kein Treffer)** | `Kritisch: Nein`, `Anliegen: "Spezialsoftware XY stürzt beim Export mit Fehler 0x88 ab"` | KI erkennt Unsicherheit (`treffer: false`), keine automatische Lösung, Weiterleitung an IT-Support. | **Bestanden** |
