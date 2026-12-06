<!-- translation-of: docs/glossary.md | source-sha256: 52d4a66ec4d3d676 -->
# ACP-Glossar

> Übersetzung der englischen Fassung (`docs/glossary.md`). Bei Abweichungen gilt die englische Fassung.

Kurze Erklärungen der Begriffe, die im ACP-Framework, im Fragenkatalog und in der Web-App zur Selbstbewertung vorkommen. Das Glossar richtet sich an Leserinnen und Leser ohne IT-Hintergrund.

| Begriff | Erklärung |
| ------- | --------- |
| API-Schlüssel | Geheimer Code, mit dem Programme und Dienste ohne persönliche Anmeldung auf andere Systeme oder Cloud-Dienste zugreifen. Wer den Schlüssel kennt, hat dessen Zugriffsrechte. Er muss deshalb wie ein Passwort geschützt werden. |
| Assessment | Strukturierte Prüfung, wie gut eine Organisation die ACP-Controls umsetzt. Bei einem offiziellen ACP-Assessment muss jede Bewertung mit Nachweisen belegt sein. |
| Backup (offline, unveränderbar) | Kopie von Daten, die nach einem Verlust oder Angriff wiederhergestellt werden kann. Eine Offline-Kopie ist vom Netzwerk getrennt, eine unveränderbare Kopie kann während einer festgelegten Zeit weder geändert noch gelöscht werden. Beides schützt Backups vor Ransomware. |
| Business Continuity und Disaster Recovery | Pläne, mit denen kritische Geschäftsprozesse während einer Störung weiterlaufen (Business Continuity) und IT-Systeme danach wiederhergestellt werden (Disaster Recovery). |
| Business-Impact-Analyse (BIA) | Analyse, welche Geschäftsprozesse, Daten und Systeme am wichtigsten sind und welche Folgen ein Ausfall hätte. Sie ist die Grundlage für den Entscheid, wie lange sie höchstens ausfallen (RTO) und wie viele Daten verloren gehen dürfen (RPO). |
| CEO-Fraud | Betrug, bei dem sich Kriminelle als Vorgesetzte oder Lieferanten ausgeben, meist per E-Mail oder Telefon, um eine dringende Zahlung oder eine Änderung der Bankverbindung auszulösen. |
| Control | Konkrete Sicherheitsmassnahme, die ACP bewertet, zum Beispiel «Multi-Faktor-Authentifizierung wird eingesetzt». Jedes Control erhält eine Bewertung von 0 bis 3. |
| Cyber Resilience Act (CRA) | EU-Verordnung zur Cybersicherheit von Produkten mit digitalen Elementen, etwa Software und vernetzten Geräten. Die Meldepflichten für Hersteller gelten seit dem 11. September 2026, die übrigen Anforderungen ab dem 11. Dezember 2027. |
| Data Loss Prevention (DLP) | Technische Massnahmen, die erkennen oder verhindern, dass sensible Daten die Organisation verlassen, etwa per E-Mail, Upload oder über KI-Tools. |
| Deepfake | Täuschend echte, aber gefälschte Tonaufnahmen, Bilder oder Videos, die mit KI erstellt wurden, zum Beispiel die nachgeahmte Stimme einer vorgesetzten Person am Telefon. |
| Dienstkonto | Konto, das von Programmen, Diensten oder automatisierten Abläufen statt von einer Person genutzt wird, zum Beispiel für Backups oder Schnittstellen. Dienstkonten haben oft weitreichende Rechte und müssen deshalb bekannt und eingeschränkt sein. |
| DORA | Digital Operational Resilience Act: EU-Verordnung zur digitalen operationalen Resilienz von Finanzunternehmen, anwendbar seit dem 17. Januar 2025. |
| EDR (Endpoint Detection and Response) | Schutzsoftware für Computer, die verdächtiges Verhalten erkennt, Alarm auslöst und ein Gerät isolieren kann. Sie geht über klassischen Virenschutz hinaus. |
| Einzelner Ausfallpunkt (Single Point of Failure) | Komponente, deren Ausfall einen wichtigen Ablauf stoppt, zum Beispiel der einzige Internetanschluss, die einzige Firewall oder ein Server ohne Ersatz. |
| Guardrails (KI) | Technische und organisatorische Grenzen für KI-Systeme, etwa welche Daten verarbeitet werden dürfen oder welche Aktionen ein KI-Tool ausführen darf. |
| Härtung | Sichere Konfiguration von Systemen: nicht benötigte Funktionen abschalten, Standardeinstellungen ändern und empfohlene Sicherheitseinstellungen anwenden (z. B. CIS Benchmarks). |
| IDS / IPS | Intrusion Detection oder Intrusion Prevention System: erkennt (IDS) oder blockiert (IPS) verdächtigen Netzwerkverkehr. |
| ISG | Schweizer Informationssicherheitsgesetz. Seit dem 1. April 2025 müssen Betreiberinnen und Betreiber kritischer Infrastrukturen Cyberangriffe innerhalb von 24 Stunden nach der Entdeckung dem Bundesamt für Cybersicherheit (BACS) melden. Kleinere Firmen sind unter bestimmten Bedingungen ausgenommen. |
| KI-Agent | KI-System, das selbständig Aktionen ausführt, etwa E-Mails senden, Dateien ändern oder andere Systeme bedienen, statt nur Fragen zu beantworten. |
| Knock-out-Control (KO) | Control, das so grundlegend ist, dass eine Bewertung von 0 eine ACP-Zertifizierung unabhängig vom Gesamtscore ausschliesst. |
| Kritische Domäne | ACP-Domäne, die für eine Zertifizierung mindestens einen Score von 2.00 erreichen muss. |
| MDM / UEM | Mobile Device Management / Unified Endpoint Management: zentrale Verwaltung von Laptops, Smartphones und Tablets, etwa für Updates, Verschlüsselung und Fernlöschung. |
| MFA (Multi-Faktor-Authentifizierung) | Anmeldung mit einem zweiten Faktor zusätzlich zum Passwort, etwa einer Bestätigung in einer App oder einem Sicherheitsschlüssel. Phishing-resistente MFA (z. B. FIDO2-Sicherheitsschlüssel oder Passkeys) kann nicht über gefälschte Anmeldeseiten abgefangen werden. |
| N/A (nicht anwendbar) | Bewertung für ein Control, dessen Thema in der Organisation nicht existiert, zum Beispiel kein WLAN. Bei Knock-out-Controls nicht möglich. |
| NAC / 802.1X | Network Access Control: Nur bekannte und berechtigte Geräte können sich mit dem Netzwerk verbinden. |
| NIS2 | EU-Richtlinie zur Cybersicherheit für wesentliche und wichtige Einrichtungen, umgesetzt durch nationale Gesetze der EU-Mitgliedstaaten. |
| Notfallzugang | Gesicherter Zugang der Organisation selbst zu ihren wichtigsten Systemen, falls der IT-Dienstleister oder die für die IT zuständige Person nicht erreichbar ist, zum Beispiel ein Notfallkonto mit sicher hinterlegten Zugangsdaten. |
| Patch-Management | Regelmässiges und zeitnahes Einspielen von Sicherheitsupdates für Betriebssysteme, Anwendungen und Geräte. |
| Penetrationstest / Schwachstellenscan | Ein Schwachstellenscan sucht Systeme automatisch nach bekannten Schwachstellen ab. Bei einem Penetrationstest versuchen Fachleute, Schwachstellen kontrolliert auszunutzen. |
| Phishing | Betrügerische E-Mails oder Nachrichten, die Passwörter, Geld oder Daten stehlen oder Schadsoftware einschleusen sollen. |
| Planspiel (Tabletop-Übung) | Übung im Gespräch, bei der die Verantwortlichen ein Vorfallszenario durchspielen, um Pläne und Rollen zu testen. |
| Prinzip der minimalen Rechte | Benutzer und Systeme erhalten nur die Zugriffsrechte, die sie für ihre Aufgaben benötigen (englisch: Least Privilege). |
| Prompt Injection | Angriff, bei dem manipulierte Eingaben ein KI-System dazu bringen, seine Regeln zu ignorieren oder Daten preiszugeben. |
| Ransomware | Schadsoftware, die Daten verschlüsselt und Lösegeld fordert, oft verbunden mit Datendiebstahl. |
| Risikobereitschaft | Wie viel Risiko die Geschäftsleitung bewusst tragen will. Sie legt fest, ab wann Massnahmen nötig sind. Das kann nur die Geschäftsleitung entscheiden. |
| RTO / RPO | Recovery Time Objective: wie lange ein System ausfallen darf. Recovery Point Objective: wie viel Datenverlust, gemessen in Zeit, tragbar ist. |
| SBOM (Software-Stückliste) | Liste aller Bestandteile eines Softwareprodukts, einschliesslich Bibliotheken von Dritten. Sie zeigt rasch, ob eine neu bekannte Schwachstelle das Produkt betrifft. |
| Segmentierung | Aufteilung eines Netzwerks in getrennte Zonen, etwa für Server, Clients, Gäste und Geräte, damit sich ein Angriff nicht ungehindert ausbreiten kann. |
| SIEM | Security Information and Event Management: sammelt die Logs vieler Systeme zentral und meldet verdächtige Ereignisse. |
| SPF, DKIM, DMARC | DNS-basierte Verfahren, mit denen Empfänger prüfen können, ob eine E-Mail wirklich von der angegebenen Domain stammt (SPF: berechtigte Mailserver; DKIM: digitale Signatur). DMARC legt fest, was mit E-Mails geschieht, die diese Prüfungen nicht bestehen. |
| Threat-Led Penetration Test (TLPT) | Besonders realistischer Penetrationstest auf Basis aktueller Bedrohungsinformationen; nach DORA für bestimmte Finanzunternehmen vorgeschrieben. |
| VPN / ZTNA | Virtual Private Network: verschlüsselter Fernzugriff auf das Firmennetzwerk. Zero Trust Network Access: gewährt Zugriff nur auf bestimmte Anwendungen und prüft Benutzer und Gerät jedes Mal. |
| Web- oder DNS-Filter | Sperrt den Zugriff auf bekannte schädliche oder unerwünschte Websites, etwa Phishing-Seiten, bevor sie geladen werden. Ist der Filter auf dem Gerät selbst eingerichtet, schützt er auch ausserhalb des Büros. |
