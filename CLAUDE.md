@AGENTS.md

## GitHub

PR-y twórz jako `Kozlojak-dev`, nie jako bot. Polecenia `gh` uruchamiaj z tokenem z pliku, nigdy go nie wyświetlając:

```bash
GH_TOKEN="$(cat /data/claude/github/kozlojak-dev.token)" gh pr create --base main
```

`git push` działa bez dodatkowych ustawień.
