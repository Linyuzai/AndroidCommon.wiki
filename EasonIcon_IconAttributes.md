### Universal Attributes（通用属性）
|Attribute Name（属性）|Description（描述）|Default Value（默认值）|Code（代码）|
|---|---|---|---|
|icon_percent_center|Scale with center.<br>（居中缩放）|No default value.Set icon_percent_center_x and icon_percent_center_y in reality.<br>（无默认值。实际上是设置icon_percent_center_x和icon_percent_center_y）|painter.setCenterPercent(float f)|
|icon_percent_center_x|Scale with center in X.<br>（在x轴上居中缩放）|No default value.Set icon_percent_x, icon_percent_offset_x and icon_offset_x in reality.<br>（无默认值。实际上是设置icon_percent_x，icon_percent_offset_x 和 icon_offset_x）|painter.setCenterPercentX(float f)|
|icon_percent_center_y|Scale with center in Y.<br>（在y轴上居中缩放）|No default value.Set icon_percent_y, icon_percent_offset_y and icon_offset_y in reality.<br>（无默认值。实际上是设置icon_percent_y，icon_percent_offset_y 和 icon_offset_y）|painter.setCenterPercentY(float f)|
|icon_percent|Scale.<br>（缩放）|No default value.Set icon_percent_x and icon_percent_y in reality.<br>（无默认值。实际上是设置icon_percent_x和icon_percent_y）|painter.setPercent(float f)|
|icon_percent_x|Scale in X.<br>（在x轴上缩放）|1.0f|painter.setPercentX(float f)|
|icon_percent_y|Scale in Y.<br>（在y轴上缩放）|1.0f|painter.setPercentY(float f)|
|icon_percent_offset|Percent Offset.<br>（百分比偏移）|No default value.Set icon_percent_offset_x and icon_percent_offset_y in reality.<br>（无默认值。实际上是设置icon_percent_offset_x和icon_percent_offset_y）|painter.setPercentOffset(float f)|
|icon_percent_offset_x|Percent Offset in X.<br>（在x轴上百分比偏移）|0.0f|painter.setPercentOffsetX(float f)|
|icon_percent_offset_y|Percent Offset in Y.<br>（在y轴上百分比偏移）|0.0f|painter.setPercentOffsetY(float f)|
|icon_offset|Offset.<br>（偏移）|No default value.Set icon_offset_x and icon_offset_y in reality.<br>（无默认值。实际上是设置icon_offset_x和icon_offset_y）|painter.setOffset(float f)|
|icon_offset_x|Offset in X.<br>（在x轴上偏移）|0.0f|painter.setOffsetX(float f)|
|icon_offset_y|Offset in Y.<br>（在y轴上偏移）|0.0f|painter.setOffsetY(float f)|
|icon_color|The color of Icon.<br>（Icon的颜色）|white（白色）|icon.setColor(int color)|
|icon_pen_size|The size of paint.<br>（icon的画笔宽度）|5px|icon.setPenSize(float size)|
|icon_pen_cap|The cap of paint.<br>（Icon的画笔Cap）|round|icon.setPenCap(Cap cap)|
|icon_pen_join|The join of paint.<br>（Icon的画笔Join）|miter|icon.setPenJoin(Join join)|
|icon_pen_style|The style of paint.<br>（Icon的画笔Style）|stroke|icon.setPenStyle(Style style)|
|icon_type|The type of icon.<br>（Icon的类型）|none|icon.setType(Type type)|

Take notice of the object is icon or painter when you use code to setting attributes.

当使用代码来设置属性时，注意对象是icon或painter。

[Type(icon_type) List]()
### Support Attributes（支持属性）
|Attribute Name（属性）|Description（描述）|Default Value（默认值）|Code（代码）|
|---|---|---|---|
|icon_auxiliary_color|Auxiliary color.<br>（辅助色）|white（白色）|icon.setAuxiliaryColor(int color)|
|icon_auxiliary_scale|Auxiliary scale.<br>（辅助缩放）|0.5f|icon.setAuxiliaryScale(float scale)|
|icon_round_all|Round.<br>（圆角弧度）|0f||
|icon_round_left_top|Left top round.<br>（左上角圆角弧度）|0.0f|icon.setLeftTopRound(float r)|
|icon_round_left_bottom|Left bottom round.<br>（左下角圆角弧度）|0.0f|icon.setLeftBottomRound(float r)|
|icon_round_right_top|Right top round.<br>（右上角圆角弧度）|0.0f|icon.setRightTopRound(float r)|
|icon_round_right_bottom|Right bottom round.<br>（右下角圆角弧度）|0.0f|icon.setRightBottomRound(float r)|
|icon_arc_angle_start|Start angle.<br>（开始的角度）|0.0f|icon.setStartAngle(float a)|
|icon_arc_angle_sweep|Sweep angle.<br>（扫过的角度）|0.0f|icon.setSweepAngle(float a)|
|icon_arc_center|Auxiliary color.<br>（是否连接中心点）|false|icon.setUseCenter(boolean b)|
|icon_image_res|image resource id.<br>（图片资源id）|NO_ID = -1|icon.setBitmap(Bitmap bmp)|
|icon_polygon_edge_count|Edge count.<br>（边数）|3|icon.setEdgeCount(int count)|
|icon_polygon_extra_offset|Extra offset.<br>（两点之间额外的偏移量）|0.0f|icon.setExtraOffset(float f)|
|icon_polygon_pen_size_scale|Pen size scale.<br>（画笔宽度的缩放倍数）|1.0f|icon.setPenSizeScale(float scale)|
|icon_path_effect_corner|Path Effect corner.<br>（PathEffect中的CornerPathEffect）|0.0f|icon.setPathEffect(PathEffect e)|
|icon_text|Text.<br>（文本）|null|icon.setText(String text)|
|icon_text_size|Text size.<br>（字体大小）|0f|icon.setTextSize(float size)|
### Xml Example
```
<eason.linyuzai.easonicon.EasonIcon
  android:layout_width="100dp"
  android:layout_height="100dp"
  app:icon_percent_center="1.0"
  app:icon_percent_center_x="1.0"
  app:icon_percent_center_y="1.0"
  app:icon_percent="1.0"
  app:icon_percent_x="1.0"
  app:icon_percent_y="1.0"
  app:icon_percent_offset="0.0"
  app:icon_percent_offset_x="0.0"
  app:icon_percent_offset_y="0.0"
  app:icon_offset="0dp"
  app:icon_offset_x="0dp"
  app:icon_offset_y="0dp"
  app:icon_color="@android:color/white"
  app:icon_pen_size="1dp"
  app:icon_pen_cap="round"
  app:icon_pen_join="miter"
  app:icon_pen_style="stroke"
  app:icon_type="none"
  app:icon_auxiliary_color="@android:color/white"
  app:icon_auxiliary_scale="0.5"
  app:icon_round_all="2dp"
  app:icon_round_left_top="1dp"
  app:icon_round_left_bottom="2dp"
  app:icon_round_right_top="3dp"
  app:icon_round_right_bottom="4dp"
  app:icon_arc_angle_start="0"
  app:icon_arc_angle_sweep="120"
  app:icon_arc_center="true"
  app:icon_image_res="@mipmap/pic"
  app:icon_polygon_edge_count="8"
  app:icon_polygon_extra_offset="-78dp"
  app:icon_polygon_pen_size_scale="0.8"
  app:icon_path_effect_corner="30dp"
  app:icon_text="@string/app_name"
  app:icon_text_size="13sp"/>
```