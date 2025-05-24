# 🧠 Système de Routine des PNJs

Cette page documente le fonctionnement du système de routine des PNJs (Personnages Non Joueurs) dans ce projet. Les PNJs se déplacent automatiquement entre différents points d’intérêt (POIs) et peuvent être interrompus pour réagir dynamiquement à la présence du joueur ou à des événements du jeu.

---

## 📦 Composants

### RoutineManager

Le `RoutineManager` est le contrôleur principal qui gère le comportement de tous les PNJs dans le jeu.

#### Champs

* `List<NpcController> _npcs` : Liste de tous les PNJs à gérer.
* `List<PointOfInterest> _pointsOfInterest` : Liste des destinations possibles des PNJs.
* `float _radiusOfAreaInterruption` : Rayon autour d’une position (comme le joueur) qui peut déclencher une interruption.
* `float _rateOfInterestForInterruption` : Facteur de probabilité que les PNJs réagissent à une interruption.
* `Transform _interruptTransform` : Position dans le monde utilisée pour calculer le rayon d’interruption.

#### Cycle de vie

* Lors du `Start`, le gestionnaire calcule le nombre de PNJs susceptibles d’être interrompus selon le taux d’intérêt.

#### Méthodes principales

##### `StartRoutine()`

Lance la routine de tous les PNJs enregistrés :

* Active les PNJs inactifs.
* Appelle `StartRoutine()` sur leurs contrôleurs.

##### `StopRoutine()`

Arrête toutes les activités des PNJs :

* Désactive les GameObjects des PNJs.
* Appelle `ResetNpc()` pour arrêter les animations et réinitialiser l'état de base.

##### `InterruptNpcRoutine()`

* Sélectionne un sous-ensemble aléatoire de PNJs selon `_rateOfInterestForInterruption`.
* Les commande à se déplacer vers un point aléatoire dans un rayon autour de `_interruptTransform.position`.

##### `ResumeNpcRoutine()`

* Relance les routines normales des PNJs interrompus via leur logique interne de coroutine.

##### `GetRandomDestinationSlot()`

* Choisit un `PointOfInterest` aléatoire avec un slot disponible.
* Réserve ce slot pour éviter les conflits entre PNJs.

---

### NpcController

Chaque PNJ possède un composant `NpcController` responsable du déplacement, des animations et du comportement.

#### Champs

* `NavMeshAgent _agent` : Gère le déplacement du PNJ via le système NavMesh de Unity.
* `Animator _animator` : Gère les animations de marche.
* `bool _hasARoutine` : Détermine si le PNJ doit suivre une routine.
* `Camera _camera` : Sert à orienter le PNJ par rapport à la caméra du joueur.
* `bool _reversed` : Permet d'inverser la direction du sprite au démarrage.
* `float _arrivalThresholdInterruption` : Distance considérée comme "suffisamment proche" lors d'une interruption.

#### Cycle de vie

* Au `Start`, inverse l’orientation si nécessaire.
* Met à jour la direction du regard dans `Update()`.

#### Méthodes principales

##### `StartRoutine()`

* Localise le `RoutineManager`.
* Démarre une coroutine qui déplace le PNJ de slot en slot (détails non montrés).

##### `ResetNpc()`

Réinitialise le PNJ à son état d’origine :

* Arrête le mouvement.
* Libère le slot actuel.
* Réinitialise les animations et la direction du regard.
* Replace le personnage à sa position d’origine.

##### `Interruption(Vector3 position)`

* Interrompt le comportement actuel pour rediriger le PNJ vers une nouvelle position (ex. : vers le joueur ou un événement).
* Généralement déclenché par `RoutineManager.InterruptNpcRoutine()`.

##### `ResumeCoroutine()`

* Reprend la routine du PNJ après une interruption (implémentation partielle non affichée).

---

## 🔁 Résumé du comportement

1. **Initialisation**
   Le `RoutineManager` initialise tous les PNJs et définit les seuils d’intérêt pour les interruptions.

2. **Routine**
   Les PNJs se déplacent entre des `PointOfInterest` via pathfinding.
   Ils attendent un temps aléatoire à chaque point (paramétrable par PNJ).

3. **Interruption**
   Lorsqu’un événement se produit (ex. : le joueur entre dans une zone), certains PNJs arrêtent leur routine et se dirigent vers un point spécifique (foule, bruit, etc.).
   Seule une partie des PNJs réagit, selon `_rateOfInterestForInterruption`.

4. **Reprise**
   À la fin de l’événement, les PNJs reprennent leur routine initiale.

---

## 🧭 Logique d’orientation

Les PNJs s’orientent dynamiquement vers leur destination par rapport à la caméra du joueur :

* Utilise le produit vectoriel pour savoir si la destination est à gauche ou à droite.
* Inverse l’échelle sur l’axe X pour simuler un changement de direction.

---

## 🧩 Dépendances

* **NavMesh** de Unity pour la navigation.
* **Animator** de Unity pour les animations de marche.
* GameObjects structurés comme suit :

  * `PointOfInterest` avec des composants `PointOfInterestSlot`.
  * Caméra nommée de manière cohérente (ex. : `"Main Travelling Camera"`).
