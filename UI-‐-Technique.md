# NavButtonPlugin Documentation

## Overview

`NavButtonPlugin` is a modular UI plugin used with `GameplayUIScreen` to handle context-based navigation buttons.  
It is designed using Unity's `partial` class mechanism, allowing different button behaviors to be added cleanly across multiple files.

Like all `GameplayScreenPlugin` components, it exposes standard `Show` and `Hide` lifecycle hooks.

---

## Base Structure

The core of the plugin defines the main lifecycle:

```csharp
public partial class NavButtonPlugin : GameplayScreenPlugin
{
    public override void Show(GameplayUIScreen screen)
    {
        base.Show(screen);
    }

    public override void Hide(GameplayUIScreen screen)
    {
        base.Hide(screen);
    }
}
```

This acts as the root logic container. Additional button behaviors are added using partial class extensions.

---

## Adding a Custom Button

To implement a new UI button action (e.g., a “Market” button), follow these steps:

### 1. Extend the Plugin via Partial Class

Create a new file (e.g., `NavButtonPlugin.Market.cs`) and define your method:

```csharp
public partial class NavButtonPlugin
{
    /// <summary>
    /// Called when the Market button is clicked.
    /// Triggered via SendMessage() by the UI button.
    /// </summary>
    public void OnOpenMarket()
    {
        Debug.Log("[UI]: Open Market button clicked.");
        // Insert market logic here
    }
}
```

### 2. Attach the Plugin to a GameObject

Make sure the `NavButtonPlugin` script is attached to an active GameObject in the scene.

### 3. Connect the Button in the Unity Inspector

In the UI Button component:
- Scroll to the `On Click ()` section
- Click the `+` button
- Drag the GameObject with the `NavButtonPlugin` into the object field
- Choose `SendMessage (string)`
- Type the method name (e.g., `"OnOpenMarket"`) into the field

---

## Benefits

✅ **Modular**: Easily add new button logic by extending the class without touching the core.  
✅ **Clean Integration**: UI buttons communicate through simple `SendMessage()` calls.  
✅ **Lifecycle-Friendly**: Inherits `Show` and `Hide` for contextual activation with screens.

---

## Best Practices

- Ensure the plugin script is present and active in the scene hierarchy.
- Use the `OnX()` naming pattern for consistency (e.g., `OnOpenInventory`, `OnSkipPhase`).
- Document all methods with XML-style summaries.
- Use separate `.cs` files for each button type to keep logic clean and modular.

---

## Example

```csharp
public partial class NavButtonPlugin
{
    /// <summary>
    /// Called when the "End Turn" button is pressed.
    /// </summary>
    public void OnEndTurn()
    {
        GameEvents.OnAttemptNextPhase.Invoke();
    }
}
```

Then assign `"OnEndTurn"` to the button's `SendMessage()` call in the Unity inspector.

---

## Notes

While `SendMessage()` is supported, for better performance and stronger type safety, consider transitioning to `UnityEvent` or `button.onClick.AddListener(...)` in the future.

---
