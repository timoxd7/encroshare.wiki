# EncroShare Abgabe

Dies ist die Abgabe für die EncroShare App.

## Repositories

Das Projekt wurde in [GitLab der Hochschule Hof](https://gitlab.hof-university.de/master-praktikum/secure_journal) entwickelt und auf [Github](https://github.com/timoxd7/encroshare) kopiert. Dabei wurden ebenfalls zum Management des Projektes Funktionen von GitLab verwendet, welche _nicht_ im eigentlichen git-repository vorhanden sind. Darunter zählen Issues, Merge-Requests und Milestones.

### Struktur

In einem [Sammel-repository](https://github.com/timoxd7/encroshare) wurden Referenzen auf die eigentlichen Repositories, sowie das Wiki hinterlegt. Vorhanden in dieser Abgabe sind folgende Verzeichnisse:

- [encroshare](https://github.com/timoxd7/encroshare)
  - Sammel-Repository zur Vereinigung von Backend, Frontend und Wiki
- [encroshare/encroshare_backend](https://github.com/timoxd7/encroshare/encroshare_backend)
  - Beinhaltet das git-Repository für das Backend
- [encroshare/encroshare_frontend](https://github.com/timoxd7/encroshare/encroshare_frontend)
  - Beinhaltet das git-Repository für das Frontend
- [encroshare/encroshare.wiki](https://github.com/timoxd7/encroshare/encroshare.wiki)
  - Von GitLab bereitgestelltes Wiki, als Referenz zur lokalen Editierung außerhalb der GitLab Web-GUI
- [frontend-coverage](frontend-coverage)
  - Beinhaltet einen coverage-report in HTML-Format, wenn alle Tests (Unit-, sowie Integration-Tests) durchgeführt wurden. Jedoch mit Vorsicht zu betrachten, da alle Funktionen und Methoden markiert wurden, die während eines tests angefasst, jedoch nicht immer vollständig und nachhaltig getestet wurden.
- [backend-doc-html](backend-doc-html)\*
  - Beinhaltet die generierte Dokumentation zum Backend
- [frontend-doc-html](frontend-doc-html)\*
  - Beinhaltet die generierte Dokumentation zum Frontend

>\* Dokumentation kann über ein Webserver gehostet werden, um u.a. die Suche zu ermöglichen (Frontend siehe [dartdoc](https://pub.dev/packages/dartdoc)). Beinhaltet jeweils die generierte Dokumentation, welche basierend auf dem Source-Code und damit verbundene Kommentare erstellt wurde und ist _keine_ vollständige, hand-geschriebene Dokumentation des gesamten Codes. Dient lediglich als Möglichkeit, API nachzuschlagen und einen groben Überblick über Schnittstellen zu erhalten.

## Binaries & Build

Im jeweiligen Repository ([Frontend](https://github.com/timoxd7/encroshare/encroshare_frontend/README.md) und [Backend](https://github.com/timoxd7/encroshare/encroshare_backend/README.md)) ist eine README.md Datei, welche beschreibt, wie das jeweilige Projekt gebaut bzw. ausgeführt werden kann.

Die App enthält unter _Einstellungen_ ein Textfeld zur Anpassung der IP/Domain des Backend-Servers. Die vorausgefüllte IP ist eine gehostete, öffentlich erreichbare Instanz des EncroShare Backends.

## Logging

Für das Frontend wurde _Sentry_ als Framework verwendet. Dieses ist in den Widget-Tree integriert und nimmt alle Exceptions und Probleme auf, welche dann auf einer Webseite visualisiert werden. Hierfür wird ein Benutzer benötigt:

---

Der Account wurde ausschließlich für das Projekt erstellt und wird nach der Notenbekanntgabe deaktiviert.

Im _Einstellungen_-Menü der App kann dann eine Exception geworfen werden, welche folglich an Sentry weitergeleitet wird.
