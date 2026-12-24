# punto-client

Client console du jeu de société **Punto**, en C# / .NET 8.
On peut jouer en local (sans serveur, contre des humains ou l'ordinateur) ou en ligne contre d'autres joueurs via [punto-server](https://github.com/Korgys/punto-server).

## Règles en bref

- 2 à 4 joueurs posent à tour de rôle des tuiles numérotées.
- Une tuile doit être adjacente (y compris en diagonale) à une tuile déjà posée.
- On peut recouvrir une tuile existante avec une tuile de valeur supérieure.
- Le plateau ne dépasse jamais 6 × 6.
- Le premier joueur qui aligne **4 tuiles** (horizontalement, verticalement ou en diagonale) gagne.

## Prérequis

- [.NET SDK 8](https://dotnet.microsoft.com/download) ou plus récent

## Lancer le jeu

```bash
dotnet run
```

Le programme demande le mode de jeu. On peut aussi le passer en argument :

```bash
dotnet run -- offline   # partie locale
dotnet run -- online    # partie en ligne
```

### Mode local

On choisit le nombre de joueurs (2 à 4), puis combien d'entre eux sont gérés par l'ordinateur. Les joueurs humains saisissent leurs coups au clavier.

### Mode en ligne

Le client se connecte au hub SignalR `/punto` de punto-server, rejoint la partie avec un nom de joueur, puis joue automatiquement à son tour.
L'adresse du serveur est définie dans `Services/GestionnaireJeuEnLigne.cs` (`WithUrl(...)`) : remplacez-la par celle de votre serveur, par exemple `http://localhost:5000/punto`.

## Stratégies d'IA

Les stratégies implémentent `IGestionnaireStrategie` (dossier `Strategie/`) :

| Stratégie | Principe |
|---|---|
| `GestionnaireStrategieAleatoire` | Joue un coup valide au hasard (utilisée par défaut) |
| `GestionnaireStrategieAgressif` / `V2` | Cherche à aligner le plus de tuiles possible |
| `GestionnaireStrategieDefensif` / `V2` | Bloque d'abord l'adversaire, puis aligne ses tuiles |
| `GestionnaireStrategieParDiffusion` | S'étend en priorité autour de ses propres tuiles |
| `GestionnaireStrategieJoueurManuel` | Coup saisi par un joueur humain |

`Program.SimulerPartieLocales(n)` permet de faire s'affronter deux stratégies sur `n` parties pour comparer leurs taux de victoire.

## Structure

```
Models/      État du jeu : plateau, tuiles, joueurs
Services/    Moteur local, client en ligne (SignalR), règles
Strategie/   Stratégies de jeu (IA et joueur manuel)
Program.cs   Point d'entrée et boucle de jeu
```

## Licence

[MIT](LICENSE)
