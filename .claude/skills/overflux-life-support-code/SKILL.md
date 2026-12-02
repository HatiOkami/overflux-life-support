---
name: overflux-life-support-code
description: Carte du code d'Overflux, jeu vidéo sous Godot 4 .NET en C# — deux projets (Overflux.Core sans Godot, projet Godot qui affiche et transmet), tests xUnit, conventions C#, entrées par InputMap (souris, clavier, manette), pièges Godot 3/4. À charger pour toute tâche de code d'Overflux (Développeur, Architecte), après hatblock:game-code-foundations.
---

# Code d'Overflux

Skill du Tolliker d'Overflux, le jeu vidéo : il spécialise le Développeur et l'Architecte du HatBlock pour ce projet. Suite spécialisée de `hatblock:game-code-foundations` : ses règles valent, celles-ci les précisent. Source : DRE00001, DRE00002, DRE00004, DRE00020 (acceptés). Les noms de solution et de projets sont provisoires ; le code fait foi.

## Deux projets, une frontière

- **`Overflux.Core`** : bibliothèque de classes .NET. Règles, état, climat, moteur de résolution, charge, succession. **Aucune référence à Godot** (ni package, ni `using Godot`) : c'est le compilateur qui garantit la pureté. Si une règle semble avoir besoin d'un type Godot, définir un type à soi (record, enum) et traduire à la frontière.
- **Projet Godot** : lit l'état de `Overflux.Core`, l'affiche, et transmet les commandes du joueur. Il ne décide d'aucune règle ; aucun état n'existe seulement dans un nœud.
- **`Overflux.Core.Tests`** : xUnit, référence `Overflux.Core` seulement, jamais le projet Godot. Un test de règle qui exige le moteur est un signe que la règle est au mauvais endroit.
- Flux : entrée du joueur -> commande (type de Core) -> fonction de Core -> nouvel état -> la scène relit et redessine.
- Les scènes, l'interface et la navigation à la manette ne sont pas couvertes par `dotnet test` ; GdUnit4 serait l'outil prévu, par une décision à part. Les consigner dans « À vérifier par Hati ».

## Vérifications (`.tolliker/tolliker.yaml`, `checks`)

Lancer depuis la racine du dépôt, avant de rendre la main :

| Clé | Commande |
| --- | --- |
| `test` | `dotnet test Overflux.sln` |
| `lint` | `dotnet format Overflux.sln --verify-no-changes` |
| `typecheck` | `dotnet build Overflux.sln -warnaserror` |
| `build` | `godot-mono --headless --export-release "Windows Desktop" build/windows/Overflux.exe` |

Le `build` suppose l'éditeur Godot .NET sur le PATH sous le nom `godot-mono` (commande à nous, distincte de `godot` que Luuna utilise sans C#) et les modèles d'export installés. Aucune de ces commandes n'a encore tourné : tant que la première itération technique ne l'a pas fait, tout échec d'environnement (SDK absent, `godot-mono` introuvable) se signale à Hati, il ne se contourne pas. Un export Linux (Steam Deck) viendra s'ajouter, à confirmer.

## Conventions C#

- `<Nullable>enable</Nullable>` et avertissements en erreur (`typecheck` utilise `-warnaserror`) ; pas de `!` pour faire taire le compilateur sans raison écrite.
- **L'état est immuable** : `record` (ou `record struct`), collections `IReadOnlyList` / `ImmutableArray`, mises à jour par `with`. Une action nommée prend un état et une commande, et rend un nouvel état ; pas de mutation cachée.
- Hasard : générateur à graine injectée, jamais `Random.Shared` ni `GD.Randf` dans Core. Temps : jamais `DateTime.Now` dans Core ; l'horloge se passe en paramètre.
- Contenu (catalogue, équilibrage) dans des fichiers de données validés, lus par Core ; pas de valeurs en dur.
- Les API de Godot sont en **PascalCase** (`_Ready`, `_Process`, `GetNode<T>`, `AddChild`, `QueueFree`) ; les tutoriels GDScript en snake_case se traduisent mécaniquement.
- Toute classe qui hérite d'un type Godot est **`partial`** (le générateur de sources de Godot en a besoin) et son nom correspond au fichier. Ne jamais supprimer `partial`.
- Propriétés éditables dans l'éditeur : `[Export]` sur une propriété. Nœuds : `GetNode<T>("Chemin")` dans `_Ready`, pas dans le constructeur.
- **Signaux** : `[Signal] public delegate void NomEventHandler(...);`, émis par `EmitSignal(SignalName.Nom, ...)`, connectés par `Nom += Methode` ou `Connect`. Se déconnecter à la sortie si l'abonné vit moins longtemps que l'émetteur.
- Pas de `async` sur le fil principal sans `ToSignal(...)` / `await` compris ; ne pas toucher un nœud depuis un autre thread.

## Entrées : InputMap dès le départ (DRE00002)

- Chaque action du joueur est une **action de l'InputMap** (`Project > Input Map`), avec souris, clavier **et manette** liés dès sa création. Le code lit des actions (`Input.IsActionJustPressed("valider")`, `_UnhandledInput`), jamais une touche ou un bouton nu.
- Chaque écran et chaque interaction se joue aussi à la manette : focus visible et ordre de navigation entre les contrôles (`FocusNeighbor*`), pas d'action réservée à la souris (survol, clic droit, glisser) sans équivalent.
- Écran lisible sur la taille du Steam Deck (résolution exacte à confirmer).
- Le jeu ne teste pas la manette automatiquement : l'ajouter à « À vérifier par Hati ».

## Pièges Godot 3 / Godot 4

Les modèles confondent les deux versions ; le projet est en Godot 4. Vérifier tout exemple lu en ligne :

- Godot 3 : `KinematicBody2D`, `onready`, `yield`, `connect("signal", obj, "methode")`, `export var`, `Spatial`. Godot 4 : `CharacterBody2D`, `await`, signaux par `Connect(Callable)` ou `+=`, `[Export]`, `Node3D`.
- `Update()` / `_process` et `_PhysicsProcess` : la simulation ne vit pas là (pas de temps du Core, le nœud n'appelle que ce qui est demandé).
- Chaînes de noms : préférer `SignalName.X`, `PropertyName.X`, `MethodName.X` et `StringName` aux chaînes brutes.

## GDScript interdit pour les règles

Pas de GDScript pour une règle du jeu. Admis : outils de l'éditeur et extensions tierces qui l'imposent. Aucun mélange C# / GDScript dans les scènes du jeu.

## À confirmer (non vérifié)

- Version exacte de Godot 4 .NET et du SDK .NET requis ; la machine de Hati n'avait **aucun SDK** le 2026-11-26 (runtimes seulement). Épingler la version dans le dépôt une fois choisie.
- Export Linux .NET et lancement sur Steam Deck (sinon Proton avec le build Windows).
- Steamworks en C# (Steamworks.NET ou Facepunch.Steamworks) avec la version retenue de Godot.
- Pas d'export web en C# sous Godot 4 (hors cible, noté dans DRE00004).
- Outil de codegraph pour le C# : voir `codegraph` dans `tolliker.yaml` ; Godot-spécifique (scènes `.tscn`) non couvert.
