<!-- Généré par `hatblock.py readme overflux-life-support` (Hattery) — ne pas écrire à la main. -->
# overflux-life-support

Jeu vidéo « Overflux : Life Support » (Godot 4 .NET, C#), construit par le HatBlock et son Tolliker.

Son Hat est `live-overflux-life-support` (`../Hattery/live-overflux-life-support/`) : la mission, les décisions, les spécifications et la reprise (`01-state/handoff.md`) y vivent. Le but : Créer puis faire vivre le jeu vidéo « Overflux : Life Support ».

## Mise en route

Installer, depuis la racine du dépôt :

```powershell
dotnet restore Overflux.sln
```

## Vérifications

Celles du Tolliker (`.tolliker/tolliker.yaml`), lancées par le Testeur QA et par le Développeur avant de rendre la main.

| Vérification | Commande | Note |
| --- | --- | --- |
| test | `dotnet test Overflux.sln` |  |
| lint | `dotnet format Overflux.sln --verify-no-changes` |  |
| typecheck | `dotnet build Overflux.sln -warnaserror` |  |
| build | `godot-mono --headless --export-release "Windows Desktop" build/windows/Overflux.exe` |  |
| format | `dotnet format Overflux.sln --include {fichiers}` | sur les seuls fichiers touchés : `{fichiers}` est remplacé par leur liste |

## Pour les agents

- Règles du dépôt : [CLAUDE.md](CLAUDE.md)
- Tolliker : `.tolliker/tolliker.yaml`, 1 skill(s) dans `.claude/skills/`
- Branche de base des itérations : `main`

— Chapelune
