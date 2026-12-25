<!-- translation-of: docs/faq.md | source-sha256: 31a22b0751cd3757 -->
# ACP – Häufige Fragen

> Übersetzung der englischen Fassung (`docs/faq.md`). Bei Abweichungen gilt die englische Fassung.

Kurze Antworten auf häufige Fragen zum **Active Cyber Program (ACP)**. Die verbindlichen Regeln stehen in den Dokumenten, auf die die Antworten verweisen.

**Inhalt:** [Allgemein](#allgemein) · [Selbstbewertung](#selbstbewertung) · [Assessment und Zertifizierung](#assessment-und-zertifizierung) · [Kosten](#kosten)

---

# Allgemein

## Was ist ACP?

ACP ist ein Framework, mit dem sich beurteilen lässt, ob eine Organisation ein **aktives** Cybersecurity-Programm betreibt: nicht nur, ob Sicherheitsmassnahmen vorhanden sind, sondern ob sie angewendet, überprüft und verbessert werden. Es besteht aus 74 Controls in 11 Domänen, einem Scoring-Modell und einer freiwilligen Zertifizierung.

Siehe [Framework-Übersicht](./overview.md) (Englisch).

## Für wen ist ACP gedacht?

Vor allem für kleine und mittlere Organisationen, die ein praxisnahes und verständliches Bild ihrer Cybersecurity möchten, etwa um Fragebogen von Kunden zu beantworten, sich auf Anforderungen wie NIS2 vorzubereiten oder die nächsten Schritte zu planen.

Kleine Organisationen brauchen keine umfangreiche Dokumentation. Kurze, klare Regeln genügen, wenn sie gelebt werden und gezeigt werden können.

## Eignet sich ACP auch für sehr kleine Organisationen?

Ja. In kleinen Organisationen setzt oft der IT-Dienstleister viele Controls um, etwa Multi-Faktor-Authentifizierung, Patching, Backups oder Überwachung. Beziehen Sie ihn in die Selbstbewertung ein und lassen Sie sich die Nachweise zeigen.

Einige Controls sind für sehr kleine Organisationen anspruchsvoll, etwa die Überwachung des Netzwerkverkehrs (7.4) oder die Netzwerkzugangskontrolle (7.6). Ein tiefer Score ist dort häufig. Für sich allein verhindert er keine Zertifizierung: Entscheidend ist, dass der Gesamtscore und jede kritische Domäne mindestens 2.00 erreichen, kein Knock-out-Control mit 0 bewertet ist und alle Bewertungen mit Nachweisen belegt sind. Controls, deren Thema es in Ihrer Organisation nicht gibt, zum Beispiel ein WLAN, können Sie als N/A markieren.

## Wer ist verantwortlich, wenn unsere IT ausgelagert ist?

Ihre Geschäftsleitung. Aufgaben lassen sich an das IT-Team oder an einen IT-Dienstleister delegieren, die Verantwortung nicht. Die Geschäftsleitung entscheidet, was für das Geschäft wirklich schützenswert ist, wie viel Risiko die Organisation bewusst tragen will und wie lange die wichtigsten Abläufe höchstens ausfallen dürfen. Sie verteilt die Aufgaben und überwacht, wie sie erfüllt werden, zum Beispiel mit einem regelmässigen Bericht des IT-Dienstleisters.

Deshalb beginnt ACP mit der Governance (Domäne 1), einer kritischen Domäne. ACP bewertet die Controls einschliesslich der Arbeit des IT-Dienstleisters.

Siehe [Prinzipien](../framework/acp-principles.md) (Englisch).

## Wie können wir als IT-Dienstleister unsere Arbeit mit ACP zeigen?

Gehen Sie die Selbstbewertung gemeinsam mit Ihrem Kunden durch und legen Sie pro Control die Nachweise vor. Die Bewertungshilfe im [Fragenkatalog](../assessment/assessment-questionnaire.de.md) nennt unter «Zeigen lassen», was typischerweise vorgelegt wird. So wird Ihre Arbeit nachvollziehbar, und Sie haben eine gemeinsame Grundlage, um die nächsten Schritte zu planen.

Wenn Sie Ihre eigene Arbeit bewerten, ist das Resultat kein unabhängiger Beweis, und das sollten Sie offen sagen. Sie dürfen angeben, dass Ihre Sicherheitsleistungen an ACP ausgerichtet sind. «ACP-zertifiziert» oder «ACP-konform» setzt eine gültige ACP-Zertifizierung voraus. Auch ein ACP-Partner darf bei Organisationen, deren IT er betreibt, kein offizielles Assessment durchführen (siehe [Governance](./governance.md#impartiality), Englisch).

Siehe [Richtlinie zur Nutzung von Marke und Zertifizierung](./trademark.md) (Englisch).

## Zeigt ACP, ob unser Cybersecurity-Budget gut eingesetzt ist?

Nicht direkt, denn ACP misst weder Kosten noch Wirtschaftlichkeit. Es zeigt, was umgesetzt ist, wo Lücken bestehen und ob die wichtigsten Controls vorhanden sind. So sieht die Geschäftsleitung, was mit dem Budget erreicht wurde, und kann entscheiden, wo die nächste Investition am meisten bewirkt. Wird die Bewertung wiederholt, zeigt sich der Fortschritt.

Ein gutes Resultat garantiert nicht, dass keine Sicherheitsvorfälle eintreten.

## Ersetzt ACP ISO/IEC 27001 oder NIS2?

Nein. ACP ist schlanker und praxisnäher. Die ACP-Controls sind NIS2, ISO/IEC 27001:2022, dem NIST CSF 2.0 und für die KI-Sicherheit dem NIST AI RMF und ISO/IEC 42001 zugeordnet. Das Mapping zeigt auch, welche Themen ACP nicht abdeckt und wie sich ACP zu DORA verhält.

Eine ACP-Zertifizierung begründet keine Konformität mit NIS2 oder DORA und ist keine ISO/IEC-27001-Zertifizierung. ACP kann ein praxisnaher erster Schritt sein, und die Ergebnisse lassen sich für diese Frameworks weiterverwenden.

Siehe [Control-Mapping](../framework/control-mapping.md) (Englisch).

## Wie verhält sich ACP zu den BACS-Methoden CSRM und CyRA?

Das Bundesamt für Cybersicherheit (BACS) hat im Dezember 2026 zwei Methoden veröffentlicht: die Cybersicherheits- und Resilienzmethode (CSRM) und das Cyberresilienz-Assessment (CyRA). Die CSRM geht von den geschäftskritischen Prozessen einer Organisation aus und legt Basisanforderungen fest. Das CyRA ist eine Selbsteinschätzung der Voraussetzungen für Cyberresilienz. Beide sind freiwillig. Laut BACS ist die CSRM nicht als Grundlage für Audits oder Zertifizierungen gedacht.

ACP lässt sich ergänzend zu beiden Methoden einsetzen. Es beurteilt anhand von Nachweisen, ob konkrete Controls umgesetzt sind, und kann zu einem unabhängigen Assessment und einer Zertifizierung führen. ACP ist den Basisanforderungen der CSRM nicht zugeordnet.

Siehe den Hinweis für die Schweiz im [Control-Mapping](../framework/control-mapping.md#note-for-switzerland) (Englisch).

## Ist die ACP-Zertifizierung akkreditiert?

Nein. Die ACP-Zertifizierung wird von Wechsler Information Solution nach den veröffentlichten Regeln dieses Frameworks erteilt. Sie ist nicht von einer nationalen Akkreditierungsstelle akkreditiert und ersetzt keine Zertifizierungen oder Nachweise, die gesetzlich oder vertraglich verlangt sind.

## Heisst eine ACP-Zertifizierung, dass wir sicher sind?

Sie bestätigt, dass Ihre Organisation zum Zeitpunkt des Assessments ein aktives Cybersecurity-Programm betreibt. Sie garantiert nicht, dass keine Sicherheitsvorfälle eintreten. Deshalb ist die Zertifizierung auf 24 Monate befristet und mit Pflichten während der Gültigkeit verbunden.

## Wie hilft ACP gegen Angriffe mit KI-Agenten?

Seit Herbst 2026 setzen Angreifer frei verfügbare Frameworks ein, mit denen KI-Agenten Angriffe weitgehend selbständig durchführen. Laut dem Bundesamt für Cybersicherheit (BACS), dem deutschen Bundesamt für Sicherheit in der Informationstechnik (BSI), CISA und CERT-EU verwenden diese Werkzeuge keine neuen Techniken. Sie nutzen bekannte Schwachstellen aus, etwa nicht gepatchte, aus dem Internet erreichbare Systeme, Standardpasswörter und Anmeldungen ohne Multi-Faktor-Authentifizierung, aber in Maschinengeschwindigkeit und zu tiefen Kosten.

Die empfohlenen Massnahmen sind deshalb vor allem die Grundlagen, die ACP prüft: Aus dem Internet erreichbare Systeme sind bekannt und auf das Nötige beschränkt, und kritische Updates werden spätestens innert 24 Stunden eingespielt (5.7). Multi-Faktor-Authentifizierung schützt alle aus dem Internet erreichbaren Anmeldungen von Mitarbeitenden und Partnern (4.3). Nicht mehr benötigte Konten werden deaktiviert (4.6), ausgehende Verbindungen von Servern sind beschränkt (7.2), die Überwachung erkennt ungewöhnliche Aktivitäten (9.2), und der Notfallplan legt fest, wer Systeme kurzfristig vom Netz nehmen darf (9.4). Wenn Sie selbst KI-Agenten einsetzen, prüft Domäne 11, ob sie nur die nötigen Rechte haben und ob kritische Aktionen eine menschliche Freigabe erfordern (11.7).

Ein ACP-Assessment zeigt, ob diese Grundlagen umgesetzt sind. Es garantiert nicht, dass ein Angriff scheitert.

Siehe die Warnungen des [BACS](https://www.bacs.admin.ch/de/26-ki-agenten-2-de) und von [CISA](https://www.cisa.gov/news-events/alerts/2026/11/30/defending-against-malicious-use-agentic-offensive-frameworks) (Englisch).

## Wer steht hinter ACP?

ACP wird von Wechsler Information Solution, Oberbuchsiten (Schweiz), entwickelt und gepflegt. Die Assessments führt derzeit Tom Wechsler durch. Erster ACP-Partner ist [crOSS Technologies](https://cross-technologies.de/) in Hüttlingen (Deutschland). Dessen Assessoren können offizielle Assessments durchführen, sobald sie autorisiert sind. Über die Zertifizierung entscheidet immer Wechsler Information Solution.

Siehe [Über den Autor](./author.de.md), [ACP-Partner](./partners.de.md) und [Governance](./governance.md) (Englisch).

## Dürfen wir ACP kostenlos nutzen?

Ja. Das Framework, der Fragenkatalog, die Vorlagen und die Web-App dürfen für interne Beurteilungen und Verbesserungen kostenlos genutzt werden. Nur die ACP-Zertifizierung und das ACP Trust Label setzen ein offizielles Assessment voraus.

Siehe [Lizenz](../LICENSE) und [Richtlinie zur Nutzung von Marke und Zertifizierung](./trademark.md) (Englisch).

## Können wir Unterstützung erhalten?

Ja, für die Arbeit mit ACP brauchen Sie sie aber nicht. Wechsler Information Solution bietet begleitete Selbstbewertungen, Massnahmenpläne, Umsetzungsbegleitung, Schulungen und das offizielle ACP-Assessment an. Beratung und Zertifizierung sind getrennt: Nach einer Beratung ist ein Assessment durch Wechsler Information Solution erst nach 24 Monaten möglich.

Siehe [Unterstützung](./support.de.md).

---

# Selbstbewertung

## Ist die Web-App wirklich kostenlos, und was geschieht mit unseren Daten?

Ja. Die [Web-App zur ACP-Selbstbewertung](https://www.active-cyber-program.ch/) ist kostenlos und ohne Anmeldung nutzbar. Ihre Antworten bleiben in Ihrem Browser. Sie werden weder gespeichert noch an einen Server übertragen, und es werden keine Cookies oder Tracking-Tools verwendet. Beim Schliessen oder Neuladen der Seite werden alle Eingaben gelöscht. Das Resultat können Sie über die Druckfunktion als PDF speichern. Um später weiterzumachen, für die nächste Selbstbewertung oder für Ihren IT-Dienstleister, können Sie einen Zwischenstand als Datei auf Ihrem eigenen Gerät speichern und wieder laden. Die Datei zeigt Ihre Lücken, behandeln Sie sie deshalb vertraulich. Sie ist kein Nachweis.

## Wie lange dauert die Selbstbewertung?

Je nach Erfahrung rund 45 bis 60 Minuten für alle Domänen. Einzelne Domänen sind in wenigen Minuten bewertet.

## Wie aussagekräftig ist das Resultat einer Selbstbewertung?

Die Selbstbewertung zeigt, wo Sie stehen und wo Sie ansetzen sollten. Sie wird nicht überprüft. Im offiziellen Assessment muss jede Bewertung mit Nachweisen belegt sein, und ein Control ohne Nachweis wird mit 0 bewertet. Das offizielle Resultat kann deshalb tiefer ausfallen, wenn Nachweise fehlen.

Tipp: Bewerten Sie jedes Control so, wie Sie es belegen könnten, nicht so, wie Sie es vorhaben.

## Was machen wir mit dem Resultat?

Planen Sie die nächsten Schritte mit dem [Massnahmenplan](../templates/improvement-plan-template.de.md): zuerst Knock-out-Controls, dann kritische Domänen, dann schnelle Erfolge. Wiederholen Sie die Selbstbewertung nach einigen Monaten, um Ihre Fortschritte zu sehen.

Siehe auch den [Leitfaden zur Selbstbewertung](./self-assessment-guide.de.md).

---

# Assessment und Zertifizierung

## Wie läuft ein offizielles Assessment ab?

Nach einem kostenlosen Erstgespräch wird der Umfang schriftlich vereinbart. Sie bereiten sich mit der Selbstbewertung vor und stellen die Nachweise zusammen. Das Assessment selbst besteht aus der Prüfung von Unterlagen, Gesprächen und technischen Vorführungen. In einer Schlussbesprechung werden Ihnen die vorläufigen Ergebnisse vorgestellt, und Sie können Sachfehler richtigstellen. Anschliessend erhalten Sie einen Bericht mit Bewertungen, Stärken und Verbesserungsempfehlungen, danach folgt der Zertifizierungsentscheid.

Das Assessment orientiert sich an den Auditgrundsätzen von ISO 19011 und ISO/IEC 27007, ist aber kein Audit nach diesen Normen.

Siehe [Assessment- und Zertifizierungsprozess](./assessment-process.md) mit der [methodischen Grundlage](./assessment-process.md#methodological-basis) (Englisch).

## Findet das Assessment remote oder vor Ort statt?

Beides ist möglich: remote, vor Ort oder kombiniert, je nachdem, was für Ihre Organisation passt.

## In welchen Sprachen werden Assessments durchgeführt?

Auf Deutsch oder Englisch.

## Welche Nachweise brauchen wir?

Alles, was zeigt, dass ein Control in der Praxis funktioniert, zum Beispiel Regeln, Konfigurationen, Screenshots, Protokolle, Berichte oder Aufzeichnungen. Die Bewertungshilfe im [Fragenkatalog](../assessment/assessment-questionnaire.de.md) nennt für jedes Control, was typischerweise gezeigt wird.

Passwörter, API-Schlüssel und andere Geheimnisse gehören nie zu den Nachweisen. Heikle Nachweise können Sie während des Assessments zeigen, statt sie zu übergeben.

Siehe [Anforderungen an Nachweise](../assessment/evidence-requirements.md) (Englisch).

## Was sind die Voraussetzungen für eine Zertifizierung?

* ACP-Gesamtscore von mindestens 2.00
* jede anwendbare kritische Domäne mindestens 2.00
* kein Knock-out-Control mit Score 0
* alle Bewertungen mit Nachweisen belegt

Siehe [Scoring-Modell](../assessment/scoring-model.md) (Englisch).

## Warum genügt ein Score von 2.00 für ein aktives Cybersecurity-Programm?

Score 2 bedeutet, dass ein Control umgesetzt, dokumentiert und in Betrieb ist. Score 3 verlangt zusätzlich, dass jedes einzelne Control überwacht, in festgelegten Abständen überprüft und verbessert wird.

Die Steuerung des Programms als Ganzes prüft ACP mit eigenen Controls, zum Beispiel Einbezug und Reporting an die Geschäftsleitung (1.4, 1.6), Risiko-Reviews (2.5), Sicherheitsüberprüfungen (10.1), Verfolgung von Verbesserungsmassnahmen (10.4) und Sicherheitskennzahlen (10.6). Erreichen diese Controls Score 2, wird das Programm als Ganzes gesteuert, auch wenn noch nicht jedes einzelne Control einen eigenen Steuerungskreislauf hat. Die Governance ist eine kritische Domäne und muss für eine Zertifizierung mindestens 2.00 erreichen.

Score 3 ist deshalb keine Voraussetzung für die Zertifizierung. Er zeigt eine höhere Reife und ist ein Ziel für die Weiterentwicklung.

## Was sind Knock-out-Controls?

Sechs grundlegende Controls: Multi-Faktor-Authentifizierung (4.3), privilegierte Konten (4.4), Patching (5.3), Backups und deren Schutz (8.4, 8.5) sowie Incident Response (9.4). Wird eines davon mit 0 bewertet, ist keine Zertifizierung möglich, unabhängig vom Gesamtscore.

## Was geschieht, wenn nicht alle Voraussetzungen erfüllt sind?

Wenn Sie die Lücken schliessen möchten, lautet der Entscheid **ACP Certification Pending**. Sie haben ab dem Assessment-Bericht 3 Monate Zeit, die Lücken zu schliessen. Die Nachprüfung beschränkt sich dann auf die betroffenen Controls. Werden die Lücken nicht innerhalb von 3 Monaten geschlossen, wird die Zertifizierung nicht erteilt, und es braucht ein neues, vollständiges Assessment.

## Können wir gegen einen Zertifizierungsentscheid Einsprache erheben?

Ja, schriftlich innerhalb von 30 Tagen nach dem Entscheid. Der Entscheid wird dann anhand der dokumentierten Nachweise und Ihrer Argumente erneut geprüft, und Sie erhalten innerhalb von 60 Tagen eine schriftliche Antwort. Da noch keine unabhängige Person bestimmt ist, prüft derzeit Tom Wechsler die Einsprachen. Er führt auch die Assessments durch.

Siehe [Zertifizierung](./certification.md) (Englisch).

## Wie lange ist die Zertifizierung gültig?

24 Monate. Während dieser Zeit reichen Sie jährlich eine schriftliche Bestätigung ein und melden wesentliche Änderungen und Sicherheitsvorfälle innerhalb von 30 Tagen. Für die Verlängerung findet vor Ablauf ein erneutes Assessment statt.

Siehe [Zertifizierung](./certification.md) (Englisch).

## Kann Wechsler Information Solution uns beraten und zertifizieren?

Nicht innerhalb von 24 Monaten. Hat Wechsler Information Solution Ihre Organisation in den letzten 24 Monaten zu ihrem Cybersecurity-Programm beraten, kann sie bei Ihrer Organisation kein Assessment durchführen. Allgemeine Schulungen, etwa öffentliche Kurse, gelten nicht als Beratung. Diese Regel schützt die Glaubwürdigkeit der Zertifizierung.

Siehe [Unterstützung](./support.de.md) und [Governance](./governance.md#impartiality) (Englisch).

## Was wird über unsere Organisation veröffentlicht?

Zertifizierte Organisationen werden im öffentlichen [ACP-Zertifizierungsregister](../certifications/registry.md) aufgeführt, mit Zertifikats-ID, Name, Land, zertifiziertem Umfang, Framework-Version, Gültigkeit und Status. Die Zustimmung zum Eintrag ist Teil der Assessment-Vereinbarung. Bewertungen und Feststellungen werden nicht veröffentlicht. Alle Informationen aus dem Assessment werden vertraulich behandelt.

---

# Kosten

## Was kostet ein Assessment?

Wechsler Information Solution verrechnet nach Aufwand: CHF 250.– pro Stunde exkl. MwSt. (Kunden im Ausland: EUR 250 pro Stunde, ohne Schweizer Mehrwertsteuer). Richtpreise für alle Leistungen, auch für das offizielle Assessment nach Grösse der Organisation, finden Sie auf der Seite [Unterstützung und Preise](https://www.active-cyber-program.ch/unterstuetzung.html).

Nach einem kostenlosen und unverbindlichen Erstgespräch erhalten Sie ein schriftliches Angebot, bevor irgendeine Arbeit beginnt. Verbindlich ist erst dieses Angebot. Die Kosten hängen nicht vom Ergebnis des Assessments oder vom Zertifizierungsentscheid ab.

## Wovon hängt der Aufwand ab?

* Grösse der Organisation und Anzahl der Standorte
* Umfang des Assessments
* Anzahl der Systeme und Cloud-Dienste
* ausgelagerter IT-Betrieb, da der IT-Dienstleister einbezogen wird
* Nutzung von KI-Diensten, da dann Domäne 11 gilt
* Vorbereitung, vor allem wie schnell die Nachweise verfügbar sind

## Wie können wir den Aufwand senken?

* zuerst die Selbstbewertung durchführen
* die Nachweise für jedes Control anhand der Bewertungshilfe im Fragenkatalog zusammenstellen
* Ansprechpersonen benennen, auch beim IT-Dienstleister
* offensichtliche Lücken vorher schliessen, vor allem bei den Knock-out-Controls

---

# Weitere Fragen

Bitte wenden Sie sich an [training@videotrainer.ch](mailto:training@videotrainer.ch).
