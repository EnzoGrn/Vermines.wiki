Bienvenue dans la documentation technique du jeu vidéo ***Vermines***. Cette documentation a pour objectif de vous guider à travers la structure interne du jeu, du point de vue du développement. Vous y découvrirez les différentes architectures mises en place, ainsi que des explications détaillées sur leur utilisation, leur maintenance, et les opportunités d'amélioration.
Cette documentation évoluera au fil du temps en fonction des ajouts et des modifications dans le développement du jeu. N’hésitez pas à consulter les différentes sections pour une meilleure compréhension du projet ***Vermines***.

### Contenu de cette documentation

- **Structure du jeu** : Description des modules, composants, et systèmes du jeu.
- **Maintenance des structures** : Bonnes pratiques pour maintenir un code robuste, évolutif et facile à comprendre.
- **Utilisation des systèmes** : Explication des différentes fonctionnalités et de leur intégration dans le jeu.
- **Amélioration et optimisation** : Techniques pour améliorer les performances et la stabilité du jeu.

### Modules

- [Building Card System](https://github.com/EnzoGrn/Vermines/wiki/Documentation-Technique-%E2%80%90-Vermines#building-card-system)

<details>
  <summary><h1>Building Card System</h1></summary>
  
## Sommaire

- [Introduction](https://github.com/EnzoGrn/Vermines/wiki/Documentation-Technique-%E2%80%90-Vermines#introduction)
- [Architecture du module](https://github.com/EnzoGrn/Vermines/wiki/Documentation-Technique-%E2%80%90-Vermines#architecture-du-module)
- [Classes principales](https://github.com/EnzoGrn/Vermines/wiki/Documentation-Technique-%E2%80%90-Vermines#classes-principales)
    - [CardData](https://github.com/EnzoGrn/Vermines/wiki/Documentation-Technique-%E2%80%90-Vermines#carddata)
    - [Card](https://github.com/EnzoGrn/Vermines/wiki/Documentation-Technique-%E2%80%90-Vermines#card)
    - [CardBuilder](https://github.com/EnzoGrn/Vermines/wiki/Documentation-Technique-%E2%80%90-Vermines#cardbuilder)
    - [CardFactory](https://github.com/EnzoGrn/Vermines/wiki/Documentation-Technique-%E2%80%90-Vermines#cardfactory)
    - [CardParser](https://github.com/EnzoGrn/Vermines/wiki/Documentation-Technique-%E2%80%90-Vermines#cardparser)
    - [Effets de cartes](https://github.com/EnzoGrn/Vermines/wiki/Documentation-Technique-%E2%80%90-Vermines#effets-de-cartes)
- [Fonctionnalités](https://github.com/EnzoGrn/Vermines/wiki/Documentation-Technique-%E2%80%90-Vermines#fonctionnalités)
- [Extension du module](https://github.com/EnzoGrn/Vermines/wiki/Documentation-Technique-%E2%80%90-Vermines#extenstion-du-module)

## Introduction

Ce module représente la structure d'une **"Card Factory"** dans un jeu de cartes.
Le module **Card Factory** offre une architecture extensible et modulaire pour la gestion des cartes dans un jeu de cartes multijoueur. Grâce à l'utilisation de factories, de builders, et de classes abstraites, il est facile d'ajouter de nouvelles fonctionnalités et de maintenir un code propre et réutilisable.

## Architecture du module

Le module repose sur une architecture flexible qui permet d'ajouter facilement de nouveaux types de cartes et d'effets via l'héritage et l'utilisation de **factories** pour gérer la 
création dynamique des effets.

![Building Card System Architecture Schema](https://github.com/user-attachments/assets/c8f32a91-1e4f-43bf-a2b1-5cd3270856f4)

https://lucid.app/lucidchart/e1901c5a-a4bb-413f-8e56-f48b75ac83f6/edit?viewport_loc=-1017%2C-148%2C4490%2C2086%2CHWEp-vi-RSFO&invitationId=inv_9ace11fa-1376-4826-8b02-5d3e0bf40b2f

Les composants principaux sont :

- **CardData** : Stocke les informations de la carte.
- **CardBuilder** : Gère la création et l'initialisation des cartes.
- **CardParser** : Parse un fichier JSON pour configurer les cartes.
- **Effets** : Classes abstraites représentant les effets de carte (ex. : effet passif, effet de début de tour).

L'architecture suit les principes de la programmation orientée objet et permet une extension facile grâce à l'héritage et l'encapsulation des données via des interfaces et des classes abstraites.

## Classes principales

### Class `CardData`

```csharp
public class CardData : ScriptableObject {
    public string Name;
    public string Description;
    public CardType Type;
 
    public int Eloquence;
    public int Souls;
 
    public Sprite Sprite;

    public PassiveEffect PassiveEffect;
    public TurnStartEffect TurnStartEffect;
    public PlayedEffect PlayedEffect;
    public DiscardEffect DiscardEffect;
    public SacrificeEffect SacrificeEffect;
}
```

- **Description** : Représente les données d'une carte. Cette classe est dérivée de `ScriptableObject` pour faciliter l'édition dans Unity.
- **Propriétés** :
    - `Name` : Nom de la carte.
    - `Description` : Description de la carte.
    - `Type` : Type de carte (ex. : Partisan, Equipment, etc.).
    - `Eloquence`, `Souls` : Statistiques de la carte.
    - `Sprite` : Image associée à la carte.
    - Divers effets (ex. : `PassiveEffect`, `TurnStartEffect`, etc.) qui définissent les actions de la carte pendant la partie.
- **Utilités :** Cette class va nous permettre de créer des cartes en seulement quelque clique sur l’écran et de sauvegarder sa data, ce qui nous permettra d’intégrer en continue de façon simple des nouvelles cartes dans notre jeu. Ainsi à l’aide d’un clique droit dans le ***Content Browser*** de Unity, on est capable de créer une **Card Configuration** (CardData), et de pouvoir juste après la customiser.

![Création of CardData](https://github.com/user-attachments/assets/f5bd1bc4-cbca-4d1c-8214-ce046d59286d)
![CardData Properties](https://github.com/user-attachments/assets/ed65c02b-d798-40c8-a533-9b882af5ded8)

### Class `Card`

```csharp
public abstract class Card : ICard {

		private CardData _Data;
    public CardData Data { get; set; }
}
```

- **Description** : Classe abstraite pour toutes les cartes. Chaque type de carte hérite de cette classe et peut implémenter des comportements spécifiques.
- **Propriétés** :
    - `Data` : Contient les données associées à la carte (via `CardData`).
- **Utilités** : Cela va permettre lors de la construction de la logique des cartes, de manipuler de paquets de **ICard** et ne pas devoir faire des listes de chaque type de cartes.

Sous-classes héritant de `Card` :

- **`PartisanCard`** : Spécialisation pour les cartes de type Partisan.
- **`EquipmentCard`** : Spécialisation pour les cartes d'équipement.
- **`ToolsCard`** : Spécialisation pour les cartes d'outils.

### Class `CardFactory`

```csharp
public static class CardFactory {
    static private CardData CardParser(string cardConfig);
    static private Card CardBuilder(CardData cardConfig);

    static public Card CreateCard(string cardConfig);
    static public Card CreateCard(CardData cardConfig);
}
```

- **Description** : Cette classe s'occupe de la création des cartes à partir des fichiers de configuration. Elle repose sur le **CardBuilder** pour construire les cartes.
- **Fonctions** :
    - `CardParser(cardConfigFile)` : Parse un fichier de configuration de carte (JSON).
    - `CardBuildercardConfig)` : Appelle un design pattern ‘**Builder**’, afin de créer une instance de carte.
    - `Create(cardConfig)` : Crée une carte à partir d'un fichier de configuration JSON ou d’un CardData.

### Class `CardParser`

```csharp
public class CardParser {
    public CardData Parse(string config);
    
    private void ParseEffect(JSONObject json, string effectKey, string parametersKey,
                             System.Action<string, List<object>> factory);
}
```

- **Description** : Gère l'analyse (parsing) des fichiers JSON qui contiennent la configuration des cartes.
- **Fonctions** :
    - `Parse(config)` : Transforme un fichier JSON en un objet `CardData`.
    - `Parse(json, effect, parameters, factory)` : Transforme la partie du fichier JSON comprenant un effet, et ses arguments afin d’en instancier une class relié à cette effet et la relié à la carte ciblé.

### Effets de cartes

### Interface `IEffect`

```csharp
public interface IEffect {
    void Apply();
}
```

- **Description** : Interface que chaque effet de carte doit implémenter. Elle impose la méthode `Apply()`.

### Effets concrets

- **PassiveEffect**, **TurnStartEffect**, **PlayedEffect**, **DiscardEffect**, **SacrificeEffect** : Ces classes représentent différents moments où des effets de carte peuvent être appliqués. Elles héritent toutes de l'interface `IEffect`.

### Créer son propre effet

Pour créer son propre effet c’est très simple il faut d’abord choisir sa propriété parmi celle existante :

- **PassiveEffect**: Un effet passive est un effet toujours valable mais qui se déclenche lors d’un événements précis ou non. (Example: Lorsqu’un outils est utilisé gagnez **1E**.)
- **TurnStartEffect**: Un effet de début de tour, est comme son nom l’indique un effet qui se déclenchera seulement lors du début du tour du joueur actuelle. (Exemple: Gagnez **2E**.)
- **PlayedEffect**: Un effet jouer est un effet lancer lorsqu’une carte est joué et non défaussé. A ce moment la, l’action défini s’activera. (Example: Piochez 2 cartes, vous ne pouvez jouer qu’une seule **idole** par tour.)
- **DiscardEffect**: Un effet de défausse est donc l’inverse de **PlayedEffect**, car lui se lance seulement lorsque le joueur ses défausser de la carte. (Example: Défausser le **brigand** pour gagner **2E** et piocher 1 carte puis défausser 1 carte.)
- **SacrificeEffect**: Un effet de sacrifice est un effet qui se lance seulement lors d’un sacrifice, actuellement dans le jeu aucune carte n’a un tel effet, par contre cela peut permettre d’utiliser des animations au sacrifice d’un serviteur ou de créer de nouvelle mécanique de jeu.

Par la suite il suffit d’implémenter la classe avec sa méthode  `Apply`.

```csharp
public class WonEloquence : TurnStartEffect {

    public int Eloquence = 0;

    public WonEloquence(List<Object> args)
    {
        Debug.Assert(args != null && args.Count == 1, "The arguments are not valid.");

        try {
            Eloquence = (int)args[0];
        } catch (System.Exception e) {
            Debug.LogError("An error occurred while trying to create the WonEloquence effect: " + e.Message);
        }
    }

    public override void Apply()
    {
        // Il s'agit la d'un exemple car aucun GameManager n'existe pour l'instant.
        GameManager.Instance.GetCurrentPlayer().Eloquence += Eloquence;
    }
}
```

### Factory d'effets

Pour chaque effet, il existe une factory associée qui permet de créer dynamiquement des effets pendant l'exécution :

```csharp
public static class PassiveFactory {
    public static PassiveEffect Create(string effectName, List<object> parameters);
}
```

Chaque factory possède une méthode `Create` qui accepte le nom de l'effet et une liste de paramètres pour créer un effet spécifique.

## Fonctionnalités

1. **Création flexible de cartes** : Le module permet de créer facilement des cartes via le **CardBuilder** et le **CardFactory**.
2. **Configuration dynamique des cartes** : Les fichiers JSON permettent de configurer des cartes dynamiquement sans besoin de modifications directes du code.
3. **Effets personnalisés** : Grâce aux factories et à l'interface `IEffect`, les effets de carte sont hautement personnalisables et peuvent être étendus sans modifier la structure existante.
4. **Modularité et réutilisation** : L'utilisation de classes abstraites et d'interfaces permet une forte réutilisation et modularité des composants.

## Extension du module

- **Ajout de nouveaux types d'effets** : Pour ajouter un nouvel effet, il suffit de créer une nouvelle classe qui hérite de l'interface `IEffect`, puis de l'enregistrer dans la factory correspondante.
- **Ajout de nouveaux types de cartes** : Pour créer un nouveau type de carte, il suffit de dériver la classe abstraite `Card` et d'y ajouter les comportements spécifiques.
- **Gestion des nouvelles propriétés** : Si de nouvelles propriétés doivent être ajoutées aux cartes, il est possible de modifier la classe `CardData` et d'adapter les factories et builders en conséquence.
</details>

# 🧠 NPC System

This page documents how the NPC (Non-Playable Character) routine system works in this project. NPCs autonomously move between points of interest (POIs) and can be interrupted to react dynamically to player presence or game events.

---

## 📦 Components

### RoutineManager

The `RoutineManager` is the central controller for managing all NPCs' behavior in the game.

#### Fields

* `List<NpcController> _npcs`: List of all NPCs to be managed.
* `List<PointOfInterest> _pointsOfInterest`: List of possible NPC destinations.
* `float _radiusOfAreaInterruption`: Radius around a position (like the player) that can trigger an interruption.
* `float _rateOfInterestForInterruption`: The probability factor of NPCs responding to an interruption.
* `Transform _interruptTransform`: The world location from which to compute the interruption radius.

#### Lifecycle

* On `Start`, the manager calculates the number of NPCs that can be interrupted based on `_rateOfInterestForInterruption`.

#### Core Methods

##### `StartRoutine()`

Starts the routine of all registered NPCs:

* Activates inactive NPCs.
* Triggers `StartRoutine()` on their controllers.

##### `StopRoutine()`

Stops all NPC activity:

* Deactivates NPC GameObjects.
* Calls `ResetNpc()` to stop animations and return to initial state.

##### `InterruptNpcRoutine()`

* Calculates a random subset of NPCs based on `_rateOfInterestForInterruption`.
* Commands them to move to a random point within a radius around `_interruptTransform.position`.

##### `ResumeNpcRoutine()`

* Resumes all interrupted NPCs' routines using their own internal coroutine logic.

##### `GetRandomDestinationSlot()`

* Picks a random `PointOfInterest` with an available slot.
* Reserves the slot so no two NPCs use it simultaneously.

---

### NpcController

Each NPC is driven by a `NpcController` component, responsible for movement, animation, and behavioral logic.

#### Fields

* `NavMeshAgent _agent`: Controls NPC movement using Unity's NavMesh system.
* `Animator _animator`: Handles walk animation.
* `bool _hasARoutine`: Determines if the NPC should be active in routines.
* `Camera _camera`: Used to determine the direction the NPC should face (relative to player camera).
* `bool _reversed`: Allows flipping the sprite direction on start.
* `float _arrivalThresholdInterruption`: Distance considered "close enough" for interruption arrival.

#### Lifecycle

* On `Start`, reverses orientation if flagged.
* Continuously updates facing direction in `Update()`.

#### Core Methods

##### `StartRoutine()`

* Locates the `RoutineManager`.
* Starts a coroutine that sends the NPC from slot to slot (not shown in full).

##### `ResetNpc()`

Resets the NPC to its original state:

* Stops movement.
* Frees current slot.
* Resets animations and facing direction.
* Moves the character back to its original spawn position.

##### `Interruption(Vector3 position)`

* Stops current behavior and redirects the NPC to a new position (e.g., toward the player or an event).
* Typically triggered by `RoutineManager.InterruptNpcRoutine()`.

##### `ResumeCoroutine()`

* Resumes the NPC’s routine after an interruption (implementation continues offscreen).

---

## 🔁 Behavior Summary

1. **Initialization**:

   * `RoutineManager` initializes all NPCs and sets interest thresholds.

2. **Routine**:

   * NPCs move between `PointOfInterest` slots via pathfinding.
   * They idle at each point for a random duration (idle time defined in their settings).

3. **Interruption**:

   * When an event (like a player entering an area) occurs, NPCs may stop their routines and move toward a point of interest (e.g., a crowd scene or investigating a noise).
   * Only a subset will react, based on the `_rateOfInterestForInterruption`.

4. **Resume**:

   * When the event ends, NPCs return to their usual routines.

---

## 🧭 Facing Logic

NPCs dynamically face toward their destination relative to the player’s camera:

* Uses cross product to determine whether the destination is on the left or right.
* Flips scale on X axis accordingly to simulate turning.

---

## 🧩 Dependencies

* Unity's **NavMesh** system.
* Unity **Animator** for walk animation.
* GameObjects tagged or structured as:

  * `PointOfInterest` with available `PointOfInterestSlot` components.
  * `Camera` named consistently (e.g., `"Main Travelling Camera"`).
