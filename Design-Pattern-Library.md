# Documentation Technique - Pattern Command et Singleton

## 1. Introduction au Pattern Command

Le **Pattern Command** est un patron de conception qui permet de transformer une requête en un objet autonome, de sorte que cette requête puisse être manipulée, enregistrée ou annulée comme une entité distincte. En divisant les actions en commandes distinctes, le **Pattern Command** permet de gérer des opérations complexes de manière flexible, telles que l'annulation d'actions (_undo_) et la création d'un historique des actions.
[Page wikipedia](https://en.wikipedia.org/wiki/Command_pattern)

### Interfaces et Classes Clés

- `ICommand` : Interface représentant une commande, avec les méthodes `Execute()` et `Undo()`.
- `CommandInvoker` : Classe responsable de l'exécution et de l'annulation des commandes.
- `ExecuteCommand(ICommand command)` : Exécute une commande et l'ajoute à la pile `_UndoStack`.
- `UndoCommand()` : Récupère la dernière commande exécutée depuis la pile et l'annule.

## 2. Interface ICommand

`ICommand` est l'interface de base pour toutes les commandes. Elle définit deux méthodes essentielles :

- `Execute()` : Méthode pour exécuter la commande.
- `Undo()` : Méthode pour annuler la commande.

## 3. Singleton pour MonoBehaviour et Classes Non-MonoBehaviour

#### 3.1 Introduction au Pattern Singleton

Le **Pattern Singleton** est utilisé pour garantir qu'une classe n'a qu'une seule instance à travers l'application et fournir un point d'accès global à cette instance. Ce pattern est particulièrement utile dans les jeux pour gérer des composants uniques, tels que les gestionnaires d'événements ou des systèmes centralisés de gestion d'états.
[Page wikipedia](https://en.wikipedia.org/wiki/Singleton_pattern)

#### 3.2 Singleton pour MonoBehaviour

La classe `MonoBehaviourSingleton<T>` est une implémentation générique du Singleton, dédiée aux classes héritant de `MonoBehaviour`. Elle permet de gérer un objet unique et persistant pour des composants **Unity**.
Si aucun `GameObject` n'est relié à un `MonoBehaviourSingleton` alors une `GameObject` sera instantié automatiquement à la scène et portera le nom 'Auto-generated' suivi du nom de la class exemple:
'_Auto-generated UpdateManager_'

#### 3.3 Singleton pour Classes Non-MonoBehaviour

La classe `Singleton<T>` est une implémentation générique du Singleton, destinée aux classes non liées à `MonoBehaviour`. Elle utilise un verrou pour assurer la sécurité en thread, garantissant que seule une instance est créée.

### Avantages des Singletons

- **Contrôle centralisé** : Un point d'accès unique pour une gestion simplifiée.
- **Thread-Safety** : Les verrous garantissent que les Singletons restent robustes en environnement multithread.
- **Persistants** : La version `MonoBehaviourSingleton` assure qu'une seule instance est active dans la scène **Unity**, idéale pour les composants globaux du jeu.

### Exemples d'Utilisation des Singletons

Le **Pattern Singleton** est utile dans des contextes où vous avez besoin d'un seul gestionnaire centralisé, comme un système de configuration globale, un gestionnaire d'événements ou un gestionnaire de ressources.