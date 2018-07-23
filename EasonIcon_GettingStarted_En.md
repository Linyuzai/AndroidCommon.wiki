# EasonIcon
Compiling Environment
```
Java8
```
Compile Library
```
implementation 'eason.linyuzai:eason-icon:1.0.1'
```
### How to use
Java Code
```
EasonIcon icon = new EasonIcon(this);
icon.setType(Type type);
//icon.addPainter(Painter painter);
```
Xml
```
<eason.linyuzai.easonicon.EasonIcon
  android:layout_width="200dp"
  android:layout_height="200dp"
  app:icon_color="@android:color/white"
  app:icon_pen_size="3dp"
  app:icon_type="" />
```
Usually make layout_width is as same as layout_height.

And these two Attributes are necessary.