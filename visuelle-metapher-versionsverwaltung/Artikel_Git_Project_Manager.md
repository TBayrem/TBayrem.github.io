# Git zum Anfassen: Eine Flutter-App, die Versionskontrolle als Kartenspiel erklärt

*Von Bayrem Trabelsi. Masterprojekt (M.Sc. Wirtschaftsinformatik, Hochschule Worms, Forschungsgruppe UX-Vis, Note 1,3) nach dem Ansatz Design Science Research [3], [4].*

---

## Das Problem

Git ist der Standard der Versionskontrolle, aber das zugrunde liegende Modell ist für Einsteiger abstrakt [1]: Arbeitsverzeichnis, Staging Area, lokales und entferntes Repository, Branches als Zeiger auf Commits. Die Kommandozeile blendet dieses Modell aus, und viele grafische Oberflächen setzen schon Wissen voraus. Mein Projekt fragt: **Kann eine durchgängige visuelle Metapher die kognitive Last senken?** (Konzept der kognitiven Last nach [2])

## Die Idee: Git als Kartenspiel

| Metapher | Git-Konzept |
|---|---|
| Eine Karte | Commit |
| Ein Kartenstapel | Branch (oberste Karte ist HEAD) |
| Servierbrett (orange) | Staging Area |
| Lose Karten auf dem Tisch | unversionierte oder geänderte Dateien |
| Bibliothek oder Wolke (violett) | Remote-Repository |
| Stapel über den Tisch schieben | `git push` |
| Stapel zu sich ziehen | `git pull` |
| Stapel auf einen anderen legen | `git merge` |

## Die Oberfläche

Vier Spalten folgen dem natürlichen Git-Datenfluss von links nach rechts: **Working Directory** (blau), **Staging Area** (orange), **lokales Repository** (grün) und **Remote Repository** (violett). Dateien erscheinen als Karten, deren Farbe den Status zeigt. Zum Committen zieht man das Servierbrett auf das lokale Repository. Ein Schieberegler zwischen lokal und remote löst Push und Pull aus.

## Umgesetzte Funktionen

Status in vier Bereichen anzeigen, Dateien per Drag and Drop stagen (`git add`), Commits mit Nachricht erstellen, Verlauf als Karten mit Details durchsehen, Push und Pull per Schieberegler, Branches anzeigen und wechseln, Branches per Drag and Drop mergen, farbcodierte Dateistatus und verständliche Fehlermeldungen.

## Architektur

Eine Drei-Schichten-Architektur mit Provider und einseitigem Datenfluss: Die **Präsentationsschicht** (Flutter-Widgets), die **Anwendungsschicht** (`GitController` mit Logik und Zustand) und die **Serviceschicht** (`GitService` ruft die Git-CLI über `Process.run` auf). Die Zielplattformen sind Windows, macOS und Linux.

## Forschungsbeitrag

- ein **Bewertungsraster** für visuelle Metaphern in Versionskontrollsystemen (kognitive Passung, Interaktionsmöglichkeiten, Skalierbarkeit, Erlernbarkeit),
- eine **vollständige Abbildung** von Git-Konzepten auf die Kartenmetapher,
- eine **Referenzimplementierung** und
- vier **domänenunabhängige Gestaltungsprinzipien**: Container, Stapel, Bewegung und Farbcodierung.

## Grenzen

- Die Validierung war **kriterienbasiert**: Expertenreview und automatisierte Widget-Tests.
- Eine **Nutzerstudie mit echten Einsteigern** steht noch aus. Ob die Metapher wirklich schneller zum Verständnis führt, ist damit nicht belegt.
- Nicht umgesetzt sind Rebase, Konfliktlösung und die Anbindung an GitHub oder GitLab.

## Ausblick

Eine empirische Studie (Kartenmetapher gegen Kommandozeile gegen baumbasierte GUIs), Rebase und Konfliktlösung, Remote-Anbindung sowie die Übertragung der Metapher auf andere versionierte Systeme wie Docker-Images oder Kubernetes-Manifeste.

## Was ich mitnehme

- **Eine gute Metapher reduziert Komplexität**, muss aber empirisch geprüft werden.
- **Design Science Research** verbindet Gestaltung mit nachvollziehbarer Evaluation.
- **Saubere Schichten** halten eine App erweiterbar und testbar.

## Quellen

1. Chacon, S., Straub, B. (2014): Pro Git, 2. Auflage. Apress. Online frei verfügbar: https://git-scm.com/book/de/v2
2. Sweller, J. (1988): Cognitive Load During Problem Solving: Effects on Learning. Cognitive Science 12(2), S. 257–285. https://doi.org/10.1207/s15516709cog1202_4
3. Hevner, A. R., March, S. T., Park, J., Ram, S. (2004): Design Science in Information Systems Research. MIS Quarterly 28(1), S. 75–105.
4. Peffers, K., Tuunanen, T., Rothenberger, M. A., Chatterjee, S. (2007): A Design Science Research Methodology for Information Systems Research. Journal of Management Information Systems 24(3), S. 45–77. https://doi.org/10.2753/MIS0742-1222240302

*Hinweis: Preise, Herstellerangaben und Aussagen zu Produkten geben den Stand der jeweiligen Studienarbeit wieder. Alle Links wurden zuletzt im November 2026 gesucht oder abgerufen; Quellen mit dem Vermerk "wie in der Studienarbeit zitiert" sind dort im Literaturverzeichnis nachzuschlagen.*

---

*Ich suche zum 01.03.2027 den Einstieg als Junior IT Consultant oder IT Business Analyst. [LinkedIn](https://linkedin.com/in/bayremtrabelsi)*