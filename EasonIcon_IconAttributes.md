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
### Support Attributes（支持属性）