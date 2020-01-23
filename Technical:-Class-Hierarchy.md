Here are some screenshots of the class hierarchy for widgets (add other important ones later)

![](https://i.imgur.com/CVzVT76.png)

Each Gui is essentially defined by its root GuiWidget. GuiWidgets themselves contain up to M widgets in an array. When a Gui is drawn, the root GuiWidget is drawn, which then recursively draws all of its descendant widgets.