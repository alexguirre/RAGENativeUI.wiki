### Requirements
* Grand Theft Auto V
* [RAGEPluginHook 0.22 or above](http://ragepluginhook.net/Downloads.aspx)
* [RAGENativeUI](https://github.com/alexguirre/RAGENativeUI/releases)

### How to install RAGENativeUI
 1. Install RAGEPluginHook
 2. Download RAGENativeUI.dll and place it in your GTA V root directory
 3. For developers, add it to your references in your Visual Studio project and is recommended to also download RAGENativeUI.xml and place it where you have your RAGENativeUI.dll reference.

### Video Tutorial
A video tutorial by Albo1125 for creating a menu using RAGENativeUI can be found [by clicking here.](https://www.youtube.com/watch?v=JDXTtFgqa28)

### Creating a basic menu
You can create a menu using the **UIMenu** class. This class provides 6 events: OnIndexChange, OnListChange, OnCheckboxChange, OnItemSelect, OnMenuClose and OnMenuChange.

UIMenu has to basic parameters: the banner title and the subtitle. It also has an overload with a third Point parameter which determines the offset, and an overload for a custom sprites.

```csharp
UIMenu myMenu = new UIMenu("Banner Title", "~b~SUBTITLE");
```

Now you can start adding elements to your menu using the **AddItem(NativeMenuItem item)** method.

```csharp
myMenu.AddItem(new UIMenuItem("Simple Button"));
myMenu.AddItem(new UIMenuCheckboxItem("Simple Checkbox", false));
myMenu.AddItem(new UIMenuListItem("Simple List", new List<dynamic> {"Item 1", "Item 2", "Item 3"}, 0));
myMenu.AddItem(new UIMenuItem("Another Button", "Items can have descriptions too!"));
myMenu.RefreshIndex();
```

After you have done adding items, you will have to set the index at 0 by using the RefreshIndex() method.

By using events, you can easily check when something has been changed.

```csharp
myMenu.OnItemSelect += ItemSelectHandler;

public static void ItemSelectHandler(UIMenu sender, UIMenuItem selectedItem, int index)
{
    Game.DisplaySubtitle("You have selected: ~b~" + selectedItem.Text, 1000);
}
```

Finally, you will have to implement an open/close trigger for your menu by using the Visible property, and some other final touches like the Draw method, and ProcessKey method in your Game.FrameRender event handler.

You can also use the MenuPool helper class. You'll have to initialise it and add your menu to it. Then you can call **myMenuPool.ProcessMenus()** and it will do all the work for you.

```csharp
public static MenuPool myMenuPool = new MenuPool();

public static void Process(object sender, GraphicsEventArgs e) // Our frame render method called by Game.FrameRender += Process;
{
    if (Game.IsKeyDown(Keys.F5)) // Our menu on/off switch
        myMenu.Visible = !myMenu.Visible;

    myMenuPool .ProcessMenus();
}
```

### Example
You can view the example [here](https://github.com/alexguirre/RAGENativeUI/blob/master/Source/Examples/MenuExample.cs)