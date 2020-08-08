With RAGENativeUI you can easily customize your menu. You can set a custom banner with the **SetBannerType** method.

### ResRectangle as Banner
First you create a rectangle with your desired colors and then you call the SetBannerType method.
```csharp
ResRectangle banner = new ResRectangle();
banner.Color = Color.FromArgb(255, 255, 255, 255);
myMenu.SetBannerType(banner);
```
No need to worry about position or size, RAGENativeUI will take care of everything.

### Game Sprite as Banner
Setting a sprite as the banner is as easy as the rectangle.
```csharp
Sprite banner = new Sprite("shopui_title_barber", "shopui_title_barber", new Point(0,0), new Size(0,0));
myMenu.SetBannerType(banner);
```

### Custom Texture as Banner
First you use UIMenu.SetBannerType(Rage.Texture texture) overload and then you add the MenuPool.DrawBanners(GraphicsEventArgs canvas) method to your Game.FrameRender event.
```csharp
myMenu.SetBannerType(Game.CreateTextureFromFile("banner.png"));

public static void FrameRender(object sender, GraphicsEventArgs e)
{
    menuPool.ProcessMenus();
    menuPool.DrawBanners(e);
}
```

### No Banner
You can also remove the banner completely and only leave the subtitle. You will have to create a blank ResRectangle and offset the menu by -107 pixels high.
```csharp
UIMenu myMenu = new UIMenu("", "Banner-less menu", new Point(0, -107);
ResRectangle rectangle = new ResRectangle();
rectangle.Color = Color.FromArgb(0,0,0,0);
myMenu.SetBannerType(rectangle);
```