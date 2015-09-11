![](http://i.imgur.com/a5CqTLG.png)

These are instructional buttons. RAGENativeUI provides a way to add more buttons to that array.

### Disabling Instructional Buttons

You can disable them completely by using the **DisableInstructionalButtons** method.
```csharp
myMenu.DisableInstructionalButtons(true);
```

### Adding Buttons
You can easily set up your button using the **InstructionalButton** class. You can use Rage.GameControl for buttons, or you can use keyboard strings.

```csharp
// Rage.GameControl button
InstructionalButton myButton = new InstructionalButton(GameControl.Jump, "Favorite");
// string button
InstructionalButton anotherButton = new InstructionalButton("K", "Kill");
```

Then you can add it to a menu.

```csharp
myMenu.AddInstructionalButton(myButton);
```

You can also bind it to NativeMenuItem so it's only shown when the item is selected.

```csharp
myButton.BindToItem(myItem);
```

### Removing Buttons
To remove a button you just call the **RemoveInstructionalButton** method.

```csharp
myMenu.RemoveInstructionalButton(myButton);
```