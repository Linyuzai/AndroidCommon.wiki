# EasonIcon
Compiling Environment（编译环境）
```
Java8
```
Compile Library（导库）
```
implementation 'eason.linyuzai:eason-icon:1.0.1'
```
### How to use（怎样使用）
Java Code（代码）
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
Usually set layout_width and layout_height as the same value.

通常设置layout_width和layout_height为一样的值。