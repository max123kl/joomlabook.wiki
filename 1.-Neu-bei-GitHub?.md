**Vorbemerkung**  
Wenn du dich mit Github befassen willst oder musst, schau dir die [GitHub-Dokumentation](https://docs.github.com) an. Die ist wirklich hilfreich. Sie ist inzwischen fast vollständig auch auf Deutsch vorhanden. Wer sich bisher nicht mit der Versionsverwaltung Git und dem darauf aufbauenden GitHub befasst hat, dem wird die Artikelreihe [Get Started](https://docs.github.com/de/get-started) und besonders der Artikel [GitHub Flow](https://docs.github.com/de/get-started/using-github/github-flow) empfohlen.

### Optimale (optionale) Voraussetzungen
* Eigenen GitHub-Account einrichten ([Authentifizierung](https://docs.github.com/de/authentication/keeping-your-account-and-data-secure/about-authentication-to-github), [Zwei-Faktor-Authentifizierung](https://docs.github.com/de/authentication/securing-your-account-with-two-factor-authentication-2fa/configuring-two-factor-authentication), [Commit-Signaturen](https://docs.github.com/de/authentication/managing-commit-signature-verification))
* lokale [Git Installation](https://git-scm.com/install/) (mit Bedienung über Terminal)
* einen [Git-Client](https://git-scm.com/tools/guis) (für GUI-Bedienung) wie [GitHub Desktop](https://github.com/apps/desktop) für Win und Mac (Linux über Flatpak oder Snap) oder gleich 
* einen passenden Editor oder IDE (z.B. [VSCodium](https://vscodium.com/) bzw. [VSCode](https://code.visualstudio.com/Download)) 

***
# Mit Github zum Repository beitragen

Wie fast immer gibt es verschiedene Wege zum Ziel – die nachfolgende Aufzählung ermöglicht eine logische Arbeitsweise und die "schmerzlose" Wiederherstellung bei unbeabsichtigten Fehlern.

1. [Forke das Ziel-Repository in dein eigenes GitHub-Konto](https://docs.github.com/de/pull-requests/collaborating-with-pull-requests/working-with-forks/fork-a-repo#forking-a-repository) (verwende dabei einen eindeutigen Namen).
1. [Klone diesen Fork auf deinen lokalen Rechner](https://docs.github.com/de/pull-requests/collaborating-with-pull-requests/working-with-forks/fork-a-repo#cloning-your-forked-repository).  
_Die folgenden Schritte sind je nach verwendetem Editor/IDE unterschiedlich._
1. Erstelle einen neuen lokalen Branch, der auf dem Ziel-Branch basiert und publiziere ihn in deinem GH Repo.
1. Erledige deine Arbeit an diesem Branch wie geplant.
1. Committe zum lokalen Branch, um die Arbeit vorerst abzuschließen.
1. Anschließend sollte die Arbeit zum GitHub-Konto gepusht werden.
1. Abschließend folgt ein Pull-Request an das Ziel-Repository.

Im besten Fall ist die Arbeit so überzeugend, dass der Pull-Request direkt akzeptiert (d. h. gemergt) wird. Mögliche Änderungswünsche können in den Kommentaren oder Reviews artikuliert werden. Diese können im eigenen GitHub-Branch direkt oder im lokalen Klon vorgenommen werden (im zweiten Fall das Pushen zum Fork-Repository nicht vergessen). Alle Änderungen im Arbeitsbranch werden dann automatisch in den Pull-Request übernommen.

Wenn der Pull-Request (PR) angenommen (d. h. gemergt) wurde, kann der Arbeitsbranch bedenkenlos gelöscht werden – deine Arbeit ist nun im Zielbranch enthalten.