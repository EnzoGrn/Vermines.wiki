# 📖 Command Pattern - Documentation Technique

## 📌 Introduction

Le **Command Pattern** est un design pattern comportemental qui permet d'encapsuler une requête sous forme d’objet. Il est particulièrement utile pour :

L'**historique des actions** (annuler/rétablir une commande).
La **modularité **des actions (chaque commande est indépendante et réutilisable).
La **séparation des responsabilités** (évite le couplage direct entre l’émetteur et l’exécuteur d’une action).
Dans ce projet, nous utilisons ce pattern pour gérer les actions du jeu (ex: jouer une carte, annuler une action, etc.).

## 🏗️ Structure du Command Pattern

### 1️⃣ Interface ICommand

Toutes les commandes implémentent cette interface, depuis le namespace `using OMGG.DesignPattern` :

```cs
public interface ICommand {
    CommandResult Execute();

    void Undo();
}
```

- `Execute()`: Exécute la commande et retourne un `CommandResult`.
- `Undo()`: Annule la dernière commande exécutée (si applicable).

### 2️⃣ Le CommandResult et les statuts

Chaque commande retourne un objet `CommandResult`, contenant :

Un **statut **(`CommandStatus`) indiquant le succès ou l’échec de l’action.
Un **message explicatif** en cas d’erreur ou d’information supplémentaire.

#### 📌 Définition des statuts

```cs
public enum CommandStatus {
    Success,        // La commande a réussi.
    Failure,        // La commande a échoué (ex: action impossible).
    Invalid,        // Paramètre incorrect (ex: carte inexistante).
    CriticalError   // Erreur fatale (ex: crash potentiel).
}
```

#### 📌 Structure du `CommandResult`

```cs
public struct CommandResult {
    public CommandStatus Status { get; }
    public string Message { get; }

    public CommandResult(CommandStatus status, string message)
    {
        Status = status;
        Message = message;
    }
}
```

## 📊 Quand utiliser quel statut ?

| Cas | Statut | Explication |
|-----|--------|------------|
| Le joueur joue une carte correctement. | `Success` | L'action s'est bien déroulée. |
| Le joueur essaie de jouer une carte qu'il ne possède pas. | `Failure` | L'action est invalide pour l'état actuel du jeu, mais elle reste logique. |
| Un script essaie d'exécuter une commande avec une carte `null`. | `Invalid` | Le paramètre est incorrect dès le départ. |
| Une erreur réseau corrompt l'état du jeu et force une désynchronisation. | `CriticalError` | Impact majeur sur le jeu, requiert une intervention spéciale. |
| Une action tente d'accéder à un objet supprimé (ex: une carte retirée du deck). | `Invalid` | L'objet demandé n'existe plus. |
| Le joueur essaie d'acheter une carte sans assez d'argent. | `Failure` | L'action est logique mais impossible. |
| Une division par zéro ou une exception inattendue survient pendant une action. | `CriticalError` | Peut causer un crash, doit être loggé et géré. |

## 🛠️ Implémentation des commandes

### Exemple : Une commande `PlayCardCommand` (ceci est un exemple et pas une classe du code source)

```cs
using OMGG.DesignPattern;

public class PlayCardCommand : ICommand {

    private Player _player;
    private Card _card;

    public PlayCardCommand(Player player, Card card)
    {
        _player = player;
        _card = card;
    }

    public CommandResult Execute()
    {
        if (_card == null)
            return new CommandResult(CommandStatus.Invalid, "Carte inexistante.");
        if (!_player.Hand.Contains(_card))
            return new CommandResult(CommandStatus.Failure, "Le joueur ne possède pas cette carte.");
        _player.PlayCard(_card);

        return new CommandResult(CommandStatus.Success, "Carte jouée avec succès !");
    }

    public void Undo()
    {
        _player.UndoLastMove();
    }
}
```

### 🔄 Gestionnaire de commandes : `CommandInvoker`

Le `CommandInvoker` est responsable d’exécuter et d’annuler des commandes.

```cs
public class CommandInvoker {

    private static readonly Stack<ICommand> _UndoStack = new();
    public static CommandResult Status { get; private set; } = new(CommandStatus.Success, "No command executed yet.");

    public static CommandResult ExecuteCommand(ICommand command)
    {
        Status = command.Execute();

        if (LastResult.Status == CommandStatus.Success) {
            _UndoStack.Push(command);
        }

        return Status ;
    }

    public static void UndoCommand()
    {
        if (_UndoStack.Count > 0) {
            ICommand activeCommand = _UndoStack.Pop();
            activeCommand.Undo();
        }
    }
}
```

## 🎮 Exécution d'une commande

```cs
Player player = new Player();
Card card     = new Card("Dragon");

// Création de la commande
ICommand playCardCommand = new PlayCardCommand(player, card);

// Exécution
CommandResponse response = CommandInvoker.ExecuteCommand(playCardCommand);

// Affichage du statut
Debug.Log($"Résultat : {response.Status} - {response.Message}");
// Ou
Debug.Log($"Résultat : {CommandInvoker.LastResult.Status} - {CommandInvoker.LastResult.Message}");

// Annulation (si besoin)
CommandInvoker.UndoCommand();
```

## 📌 Conclusion

Grâce à cette implémentation, nous avons :

- [x] **Une gestion centralisée** des commandes.
- [x] **Une meilleure gestion des erreurs** grâce aux statuts.
- [x] **Une flexibilité accrue**, chaque commande étant indépendante.
- [x] **Un support natif pour "Annuler une action".**

Ce système peut être étendu pour inclure :
- **Un système de redo**.
- **Une journalisation des actions** pour le debugging.
- **Un gestionnaire réseau** pour synchroniser les commandes entre joueurs.