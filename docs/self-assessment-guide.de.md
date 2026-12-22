<!-- translation-of: docs/self-assessment-guide.md | source-sha256: c728a5c2fb0c9fd7 -->
# Leitfaden zur ACP-Selbstbewertung

> Übersetzung der englischen Fassung (`docs/self-assessment-guide.md`). Bei Abweichungen gilt die englische Fassung.

Dieser Leitfaden erklärt, wie Organisationen das **Active Cyber Program (ACP)** eigenständig anwenden können, um ihr Cybersecurity-Programm zu beurteilen und zu verbessern.

Ziel ist eine **strukturierte Selbstbewertung**, die auch als Vorbereitung auf eine mögliche ACP-Zertifizierung dient.

---

# Empfohlener Einstieg: Web-App zur ACP-Selbstbewertung

Am einfachsten führen Sie die Selbstbewertung mit der kostenlosen Web-App unter [www.active-cyber-program.ch](https://www.active-cyber-program.ch/) durch. Sie führt Sie mit Leitfragen und Bewertungshilfen durch alle ACP-Controls und zeigt das Resultat sofort an. Es ist keine Anmeldung nötig, und es werden keine Daten gespeichert; alle Eingaben bleiben in Ihrem Browser. Ihren Zwischenstand können Sie als Datei auf Ihrem Gerät speichern und später wieder laden. Die Datei zeigt Ihre Lücken, behandeln Sie sie deshalb vertraulich.

Die Web-App gibt Ihre eigene Einschätzung wieder und prüft keine Nachweise. Wenn Sie sich auf eine ACP-Zertifizierung vorbereiten, folgen Sie zusätzlich den Schritten unten und stellen Sie für jedes Control Nachweise zusammen.

---

# Übersicht

Die ACP-Selbstbewertung besteht aus folgenden Schritten:

1. Umfang festlegen
2. Beteiligte bestimmen
3. Informationen sammeln
4. Bewertung durchführen
5. Nachweise zusammenstellen
6. Ergebnisse berechnen
7. Lücken erkennen
8. Massnahmen festlegen

---

# 1. Umfang festlegen

Legen Sie fest, welcher Teil der Organisation beurteilt wird.

Das kann sein:

* die gesamte Organisation
* einzelne Geschäftsbereiche
* bestimmte IT-Systeme oder Umgebungen
* Cloud- oder lokale Infrastruktur

Ein klar festgelegter Umfang ist die Grundlage für aussagekräftige Ergebnisse.

---

# 2. Beteiligte bestimmen

Bestimmen Sie die wichtigsten Personen, die mit Cybersecurity zu tun haben.

Typische Rollen:

* Geschäftsleitung, mindestens für die Governance (Domäne 1) und für die Entscheide zu Risiko und Ausfallzeiten
* IT-Leitung
* IT-Dienstleister, wenn der IT-Betrieb ausgelagert ist
* Sicherheitsverantwortliche
* Systemadministratoren
* Vertreterinnen und Vertreter der Fachbereiche

Aufgaben lassen sich delegieren, die Verantwortung nicht: Sie bleibt bei der Geschäftsleitung.

---

# 3. Informationen sammeln

Stellen Sie die relevanten Unterlagen und Informationen zusammen.

Beispiele:

* Richtlinien und Abläufe
* Systemdokumentation
* Netzwerk- und Architekturpläne
* Sicherheitsberichte

---

# 4. Bewertung durchführen

Beginnen Sie mit dem Organisationsprofil im ACP-Fragenkatalog (`assessment/assessment-questionnaire.de.md`, englische Fassung `assessment/assessment-questionnaire.md`). Bewerten Sie danach jede Domäne. Die Leitfragen und die Bewertungshilfe helfen, pro Control einen Score festzulegen.

Seien Sie ehrlich zu sich selbst: Die Bewertungshilfe zeigt, was Score 2 typischerweise von Score 3 unterscheidet. Hat ein Control mehrere Teile, bestimmt der schwächste wesentliche Teil den Score. Wird Ihre IT von einem Dienstleister betrieben, beziehen Sie ihn in die Bewertung ein.

Für jedes Control:

* den aktuellen Stand der Umsetzung prüfen
* mit den zuständigen Personen besprechen
* Feststellungen festhalten

---

# 5. Nachweise zusammenstellen

Sammeln Sie Nachweise, die jede Bewertung belegen.

Beispiele:

* Richtlinien
* Systemkonfigurationen
* Screenshots
* Protokolle und Berichte

Ohne Nachweis wird ein Control mit 0 (Nicht umgesetzt) bewertet.

Kleine Organisationen brauchen keine umfangreiche Dokumentation. Kurze, klare Regeln genügen, wenn sie gelebt werden und gezeigt werden können.

---

# 6. Ergebnisse berechnen

Wenden Sie das ACP-Scoring-Modell an:

0 – Nicht umgesetzt  
1 – Teilweise umgesetzt  
2 – Umgesetzt  
3 – Aktiv gesteuert  

Berechnen Sie:

* die Scores der Controls
* die Scores der Domänen
* den ACP-Gesamtscore

Kennzeichnen Sie die Domäne KI-Sicherheit nur dann als nicht anwendbar, wenn im Umfang keine KI-Systeme genutzt werden. Dazu gehören auch KI-Dienste wie KI-Assistenten oder Chat-Tools, die Mitarbeitende verwenden. Die Regeln zu Anwendbarkeit, Rundung und Berechnung sind in `assessment/scoring-model.md` (Englisch) festgelegt.

---

# 7. Lücken erkennen

Erkennen Sie Bereiche, in denen:

* Controls fehlen
* die Umsetzung unvollständig ist
* Risiken nicht behandelt werden

Diese Lücken zeigen, wo Verbesserungen möglich sind.

---

# 8. Massnahmen festlegen

Legen Sie konkrete Massnahmen fest, um die Cybersecurity zu verbessern.

Beispiele:

* fehlende Controls umsetzen
* Abläufe verbessern
* Überwachung einführen
* Governance stärken

Planen Sie die Massnahmen mit der Vorlage für den Massnahmenplan (`templates/improvement-plan-template.de.md`, englische Fassung `templates/improvement-plan-template.md`). Sie ordnet die Massnahmen nach Priorität: zuerst Knock-out-Controls, dann kritische Domänen, schnelle Erfolge und weitere Verbesserungen. Wenn Sie dabei Unterstützung möchten, siehe [Unterstützung](./support.de.md).

---

# Optional: Vorbereitung auf die ACP-Zertifizierung

Organisationen können die Selbstbewertung nutzen, um sich auf ein offizielles ACP-Assessment vorzubereiten.

Bevor Sie eine Zertifizierung anfragen, stellen Sie sicher, dass:

* der ACP-Gesamtscore mindestens 2.00 beträgt
* jede anwendbare kritische Domäne mindestens 2.00 erreicht
* kein Knock-out-Control (4.3, 4.4, 5.3, 8.4, 8.5, 9.4) mit 0 bewertet ist
* die Nachweise vollständig sind

---

# Kontinuierliche Verbesserung

Cybersecurity ist ein fortlaufender Prozess.

Organisationen sollten:

* die Bewertung regelmässig wiederholen
* Verbesserungen verfolgen
* Controls bei Bedarf anpassen

---

# Zusammenfassung

Mit der ACP-Selbstbewertung können Organisationen:

* ihren Cybersecurity-Reifegrad verstehen
* Schwachstellen erkennen
* die Sicherheit systematisch verbessern
* sich auf die Zertifizierung vorbereiten

Das ACP-Framework ist praxisnah, strukturiert und für Organisationen jeder Grösse anwendbar.
