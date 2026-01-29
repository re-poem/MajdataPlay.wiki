## 使用方法
在谱面中使用`$`来包含一段命令，命令格式为`cmd.abc.123.etc`

把它当作一个note来看待，你可以`$sv.38.8.3$/2c38/1/2/E4`
## 详细介绍
目前支持的两个命令：
### data
使用`data.tap.20`来修改游玩统计（但一般来说，这会导致你的谱面无法结束）

具体可供修改的项参考以下伪代码：
```
case "tap":
    TapSum = value;
    break;
case "hod":
case "hold":
    HoldSum = value;
    break;
case "sld":
case "slide":
    SlideSum = value;
    break;
case "toh":
case "touch":
    TouchSum = value;
    break;
case "brk":
case "break":
    BreakSum = value;
    break;
```
你也可以通过反射直接修改ObjectCounter里的值，如`$data.TotalNoteBaseScore.1000$`等

### sv
Sub-SV功能，你可以通过`sv.114514.3.5`来修改第114514个Sub-SV的速度为3.5

具体运用请参考[YFeat: Sub-SV](https://github.com/re-poem/MajdataPlay/wiki/YFeat:-Sub%E2%80%90SV)