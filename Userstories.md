#Gast

* **Authentifizierung**  
Als **User** muss ich mich am System mit CampusID und Passwort authentifizieren, damit ich Zugriff auf das System bekomme und das System mir die für mich vorgesehenen Zugriffsrechte zuweist.
* **Registrierung**  
Als **User** muss ich mich nach der ersten Authentifizierung mit vollem Namen und Matrikelnummer registrieren, damit im System alle nötigen Daten hinterlegt werden und ich weitere Funktionen des Systems nutzen kann.

#Student
## Zu Veranstaltungen
* **Übersicht der aktuellen Veranstaltungen**  
Als **Student** möchte ich alle aktuellen Veranstaltungen angezeigt bekommen, damit ich sehen kann welche Veranstaltungen gerade oder in naher Zukunft angeboten werden.  
* **Aktuelle Veranstaltung Anmelde-Status**  
Als **Student** muss mir der aktuelle Status der Veranstaltungen ersichtlich sein, damit ich sehen kann, für welche Veranstaltungen ich mich anmelden kann.
* **Anmeldung zur Veranstaltung**  
Als **Student** möchte ich mich für eine angebotene Veranstaltung anmelden können, damit ich weitere Funktionen nutzen kann.
* **Übersicht über vergangenen Veranstaltungen an denen teilgenommen wurde**  
Als **Student** möchte ich alle vergangenen Veranstaltungen angezeigt bekommen, damit ich mir nachträglich noch mal für mich relevante Daten aufrufen kann.
* **Übersicht angemeldete Veranstaltungen**  
Als **Student** möchte ich sehen an welche Veranstaltungen ich zur Zeit teilnehme, damit ich eine bessere Übersicht bekomme.
* **Veranstaltungsinformationen**  
Als Student möchte ich zu jeder Veranstaltung das Semester, die Bezeichnung, das Veranstaltungskürzel und die zugehörigen Dozenten übersichtlich angezeigt bekommen, damit ich über alle wichtigen Daten informiert bin.
* **Veranstaltungen sortieren**  
Als Student möchte ich die Veranstaltungen chronologisch nach Jahr oder nach Veranstaltungsbezeichnung oder Veranstaltungskürzel sortieren können, um die gewünschte Veranstaltung schnell zu finden.


## Zu einer Veranstaltung
* **Auflistung der Deliverables**  
Als **Student** möchte ich zu einer Veranstaltung alle zugehörigen Deliverables und deren Gewichtung aufgelistet bekommen, damit ich einen Überblick davon bekomme, welche Leistungen ich zum Bestehen der Veranstaltungen erfüllen muss.
* **Abgegebene Bewertungen zu Deliverables**  
Als **Student** möchte ich sehen, welche Deliverables bereits bewertet und mit welcher Niveaustufe diese bewertet wurden, damit ich mich über meinen aktuellen Leistungsstand informieren kann.
* **Kumulierte Summe von den Bewertungen der Deliverables**  
Als **Student** möchte ich die Kumulierte Summe von den Bewertungen der Deliverables angezeigt bekommen, um mich über meinen einen derzeitigen Bewertungsstand zu informieren.

## Zu einem Deliverable
* **Details zu einem Deliverable**  
Als **Student** möchte ich sehen mit welcher Niveaustufe ein Deliverable bewertet wurde *(und wer die Bewertung abgegeben hat?)*, damit ich mich über meinen Leistungsstand informieren kann.
* **Kommentare zu einem Deliverable**  
Als **Student** möchte ich die Kommentare, *(Auch die Verfasser und  Verfassungsdaten?)* zu einem Deliverable sehen, die die Dozenten verfasst haben, um mich über ein detailliertes Feedback zu informieren.
* **Niveaustuven zu einem Deliverable**  
Als **Student** möchte ich die Niveaustufen, dazugehörigen Kriterien zu einem Deliverable sehen und welche Niveaustufe als "ausreichend" gilt, um mich über die Bewertungskriterien zu informieren.

# Dozent
## Zu Modulen
* **Module anlegen**  
Als **Donzent** muss ich neue Module mit **Modulname** und **Kürzel** anlegen können, damit ich dazu gehörige bzw. darauf bezogene Veranstaltungen anlegen kann.
* **Keine doppelten Modulbezeichnungen und Kürzel**  
Es dürfen keine doppelten Modulbezeichnungen und Kürzel vergeben werden, damit diese eindeutig und konsistent sind.
* **Module bearbeiten**  
Als **Donzent** muss ich bereits bestehende Module bearbeiten können um Fehler korrigieren zu können.
* **Module löschen**  
Als **Dozent** muss ich Module löschen können, falls diese irrtümlich angelegt wurden.
* **Module löschen zu denen noch keine Veranstaltungen existieren**  
Es dürfen nur Module gelöscht werden wozu noch keine Veranstaltungen existieren, da keine Module gelöscht werden sollen zu denen weitere Daten zugeordnet sind.

## Zu Veranstaltungen
* **Veranstaltungen anlegen**  
Als **Dozent** muss ich Veranstaltungen mit Jahrgang und Semester anlegen können und diese einem vorhandenen Modul zuordnen, damit ich Teilnehmer hinzufügen und diese bewerten kann.
* **Veranstaltungen bearbeiten**  
Als **Dozent** muss ich Veranstaltungen bearbeiten können um Fehler zu korrigieren.
* **Veranstaltungen löschen, zu denen noch keine Teilnehmer existieren**  
Als **Dozent** kann ich nur Veranstaltungen löschen zu denen noch keine Teilnehmer existieren.
* **Anmeldung zur Veranstaltung deaktivieren**
Als **Dozent** kann ich die Anmeldung zu einer Veranstaltung deaktivieren, damit sich zu einem späteren Zeitpunkt keine weiteren Studenten mehr anmelden können.
* **Anmeldung zur Veranstaltung aktivieren**  
Als **Dozent** kann ich die Anmeldung zur Veranstaltung aktivieren, um den Anmeldungszeitraum für die Veranstaltung auszuweiten.
* **Veranstaltungen nach Jahrgang sortieren**  
Als **Dozent** möchte ich die Veranstaltungen nach Jahrgang sortieren können, um sie in chronologischer Reihenfolge anzuzeigen und einen besseren Überblick zu bekommen. Dabei werden alle aktiven Veranstaltungen zuerst angezeigt.
* **Veranstaltungen alphabetisch nach Bezeichung oder Kurzname sortieren**  
Als **Dozent** möchte ich die Veranstaltungen alphabetisch nach Bezeichnung oder Kurznamen sortieren, um eine gewünschte Veranstaltung schneller zu finden
* **Veranstaltungen als abgeschlossen markieren**  
Als **Dozent** kann ich Veranstaltungen als "abgeschlossen" markieren, damit sie nicht mehr als "aktiv" angezeigt werden und damit gekennzeichnet werden, dass alle Bewertungen abgegeben wurden.


##Zu Aufgaben
* **Aufgabe erstellen**  
Als **Dozent** kann ich eine Aufgabe mit Bezeichnung und Aufgabenstellung zu einer aktiven Veranstaltung erstellen, um die Aufgaben für eine Veranstaltung festzulegen.
* **Aufgabe bearbeiten**  
Als **Dozent** kann ich eine Aufgabe bearbeiten um Fehler zu korrigieren.
* **Aufgabe löschen**  
Als **Dozent** möchte ich eine Aufgabe löschen um Fehler zu korrigieren. Eine Aufgabe kann nur gelöscht werden, wenn noch keine von Studenten erstellten Deliverables bewertet wurden.
* **Gewichtung einer Aufgabe festlegen / ändern**  
Als **Dozent** muss ich die Gewichtung für eine Aufgabe festlegen oder ändern können, um den Anteil an der Gesamtnote der Aufgabe zu definieren.
* **Summe der Gewichtungen muss gültig sein (100%)**  
Eine erstellte Aufgabe zu einer Veranstaltung kann erst dann bewertet werden, wenn die Summe der Gewichtungen von den einzelnen Aufgabenstellungen genau 100% beträgt.
* **Aufgabe kopieren**  
Als **Dozent** kann ich eine Aufgabe aus einer anderen Veranstaltung kopieren, damit ich sie als Vorlage für eine neue Veranstaltung benutzen kann. Dabei werden auch die für diese Aufgabe definierten Niveaustufen mit kopiert.


##Zu Niveaustufen
* **Niveaustufe erstellen**  
Als **Dozent** möchte ich eine Niveaustufe mit Bezeichnung, Beschreibung und Stufe erstellen und einer Aufgabe zuordnen, um Bewertungskriterien für diese Aufgabe zu definieren.
* **Niveaustufe bearbeiten**  
Als **Dozent** muss ich eine Niveaustufe bearbeiten können, um Korrekturen vorzunehmen.
* **Numerischen Werte der Niveaustufen müssen gültig sein**  
Die numerischen Werte der Niveaustufen dürfen nicht doppelt vergeben werden und müssen eine kontinuierliche Reihenfolge haben, damit sie in sich konsistent sind und eine ausgeführte Aufgabe bewertet werden kann.
* **Niveaustufe als Schwellenwert festlegen**  
Als **Dozent** muss ich eine Niveaustufe als Schwellenwert festlegen, um die minimalen Anforderungen zu definieren die eine Aufgabe erfüllen muss. Diese Stufe definiert die Note 4.0. Anschließend kann erst eine ausgeführte Aufgabe bewertet werden.

##Zu Teilnehmern
* **Teilnehmer hinzufügen**  
Als **Dozent** möchte ich Teilnehmer zu einer Veranstaltung hinzufügen, um von diesen Deliverables bewerten zu können.
* **Teilnehmer entfernen**  
Als **Dozent** möchte ich Teilnehmer von einer Veranstaltung entfernen, um die Anmeldung zu der Veranstaltung rückgängig zu machen.
* **Anfrage von Teilnehmern annehmen**
Als **Dozent** möchte ich die Anfragen zu einer Teilnahme an einer Veranstaltung annehmen, um von dem Teilnehmer Deliverables bewerten zu können.
* **Mehrere / alle Anfragen von Teilnehmern annehmen**  
Als **Dozent** möchte ich mehrere oder alle Anfragen von Teilnehmern auf einmal annehmen um Zeit zu sparen.
* ~~**Teams aus Teilnehmern bilden**~~  
* ~~Als **Dozent** möchte ich aus den Teilnehmern der Veranstaltung Teams bilden können, damit ich ein Deliverable bewerten kann, das von mehreren Teilnehmern gemeinsam erstellt wurde.~~
* ~~**Teilnehmer zu Team hinzufügen und entfernen**  ~~
~~Als **Dozent** möchte ich Teilnehmer zu einem Team hinzufügen und entfernen können, um nachträglich Veränderungen an Team vorzunehmen.~~

##Zu Deliverables
* **Deliverables bewerten**  
Als **Dozent** möchte ich Bewertungen zu Deliverables auf Basis der Niveaustufen abgeben, um Teams oder einzelne Teilnehmer zu bewerten.
* **Bewertungen ändern**  
Als Donzent möchte ich Bewertungen zu Deliverables ändern können, um Fehler zu korrigieren.
* **Bewertung von mehreren Dozenten**  
Ein Deliverable, das ein ~~Team oder~~ Teilnehmer abgeliefert hat, kann von mehreren Dozenten bewertet werden.
* **Berechnung aus mehreren Bewertungen zu einem Deliverable**
Die endgültige Bewertung zu einem Deliverable wird aus dem Durchnitt der einzelnen Bewertungen von den Dozenten berechnet. 
* **Bewertungen löschen**  
Als Dozent kann ich meine eigenen Bewertungen löschen, um Fehler zu korrigieren.
* **Kommentare zu Bewertungen**
Als Dozent kann ich ein oder mehrere Kommentare zu einer Bewertung erstellen, um ergänzende Bemerkungen zu einer Bewertung hinzuzufügen
*  **Kommentare nur für Dozenten sichtbar**  
Als Dozent kann ich Kommentare nur für Dozenten sichtbar schalten, um Bemerkungen hinzufügen, die für die Teilnehmer nicht gelesen werden sollen.	

***
**Folgendes gilt es noch zu überlegen, wie es im Datenmodell und der Anwendung abgebildet wird:**  

* ~~Jedes Projekt hat die gleichen Deliverables und ist einem Team zugeordnet.~~
* ~~Wobei sich die Themen der Projekte unterscheiden.~~
* ~~Zu manchen Deliverables erhält jedes Teammitglied die gleiche Bewertung und zu manchen erhält jedes Teammitglied eine individuelle Note.~~
* ~~Dann exisiteren ggf. Deliverables die nicht dem Projekt zugeordnet sind und Einzelleistungen sind.~~
* ~~Zu den Deliverables von Projekten zu denen es **keine individuelle Note** gibt, kann der Workloadanteil für ein Teammitglied festgelegt werden. Hier stellt sich die Frage, wie dieser Workloadanteil in die Note eingerechnet werden soll.~~
* ~~Projekte sind bspw. die GdvK-Projekte am Ende der Veranstaltung, und Einzelleistungen die Gestaltungsaufgaben zu Anfang der Veranstaltung.~~
* ~~Zu den vorgegebenen Aufgaben können noch Zusatzleistungen erbracht werden, die Sonderpunkte ergeben. Hier ist die Frage, in wiefern diese Sonderpunkte in die Note mit einberechnet werden.~~