# silvester_2026_sitzendorf

Die Silvesterpräsentation für Sitzendorf, 31. Dezember 2026.

Das Layout, CSS, JavaScript und die Navigation stammen unverändert aus
`../gerrit-openapi-presentation`. Ersetzt wurden nur der Seitentitel und der
Präsentationsinhalt aus `presi_silvester_2026_sitzendorf.txt`.

## Präsentation öffnen

`index.html` direkt im Browser öffnen. Die Präsentation ist vollständig
eigenständig und funktioniert ohne Internetverbindung.

Navigation wie im Original:

- Pfeil nach unten, Bild ab oder Leertaste: nächste Folie.
- Pfeil nach oben oder Bild auf: vorherige Folie.
- Pos1: erste Folie.
- Ende: letzte Folie.

## Bearbeiten und bauen

`presentation.md` enthält die dreizehn Folien. Die ursprüngliche Textdatei liegt
unverändert daneben.

Das Coverfoto liegt unter `assets/20261229_111131.jpg`. Beim Bauen wird es
unverändert in die HTML-Datei eingebettet.

```sh
python3 build.py presentation.md index.html
python3 build.py presentation.md presentation.html
```

Python 3 genügt. Es sind keine zusätzlichen Pakete erforderlich.

## GitHub Pages

Der Workflow `.github/workflows/pages.yml` entspricht dem Originalprojekt.
Er baut die Präsentation bei einem Push auf `main` oder `master` und stellt
sie über GitHub Pages bereit. Im GitHub-Repository muss als Pages-Quelle
**GitHub Actions** ausgewählt sein.

Das lokale Repository hat den Branch `main`. Zum Anlegen und Veröffentlichen
des öffentlichen GitHub-Repositories diese Befehle selbst ausführen:

```sh
cd /Users/Davido/projects/silvester_2026_sitzendorf
gh repo create silvester_2026_sitzendorf --public --source=. --remote=origin --push
```

Danach GitHub Pages für den Actions-Workflow aktivieren, sofern es noch nicht
aktiv ist, und die Bereitstellung starten:

```sh
gh api 'repos/{owner}/{repo}/pages' --silent 2>/dev/null ||
  gh api --method POST 'repos/{owner}/{repo}/pages' -f build_type=workflow
gh workflow run pages.yml --ref main
gh run list --workflow pages.yml --limit 3
```

Die Platzhalter `{owner}` und `{repo}` ergänzt `gh` aus dem Remote dieses
Repositories. Die Adresse der Website ausgeben:

```sh
gh api 'repos/{owner}/{repo}/pages' --jq '.html_url'
```

Bei Veröffentlichung unter `davido` lautet sie nach erfolgreicher Bereitstellung
`https://davido.github.io/silvester_2026_sitzendorf/`.

Spätere Pushes auf `main` bauen und veröffentlichen die Folien automatisch neu.

Referenzen: [GitHub CLI](https://cli.github.com/manual/gh_repo_create),
[GitHub Pages API](https://docs.github.com/en/rest/pages/pages#create-a-github-pages-site).
