# KustomSkin
## 使用方法
`1k-5[4:2]k"1.png"`
在一个note中使用k（tap和slide分开判断），并在任意地方添加双引号包裹的皮肤文件路径
## 详细介绍
这将修改note皮肤。（性能损耗极大！！！）

皮肤文件在Skins/your_skin/下寻找，支持子路径（"abc/1.png"）

---

下列是各种note读取皮肤的逻辑（所有图片均不含有空检测，即你可以输入k":"而让note隐身。）

特殊的是，冒号后的作为NoteGuide的图片（touch和touchhold不需要），如果您不使用冒号，那么将保持NoteGuide显示，即你可以输入k""让note保留TapLine（音符线）和HoldEnd（长条尾部一点），这是为了在使用不同skin时保持simai文本的整洁。

### **Tap**: 标准格式：1k"a.png:line.png"

正常将a.png作为tap皮肤使用，line.png将作为TapLine使用（不影响EachLine）
```
ex 情况下会读取"a_ex.png"作为ex框
```

### **Hold**: 标准格式：1h[4:1]k"a.png:line.png;end.png"

正常将a.png作为hold皮肤使用（hold本身需要拉长，所以图片一般来说会变形），line.png将作为TapLine使用，end.png将作为HoldEnd使用
```
ex 情况下会读取"a_ex.png"作为ex框
on（按下） 情况下会读取"a_on.png"作为on皮肤（若没有，则使用a.png）
off（松手） 情况下会读取"a_off.png"作为off皮肤（若没有，则使用a.png）
```

### **Slide**: 标准格式：1-4[4:1]k"1.png;2.png;3.png:line.png"

（tap指星星头，star指动着的那个星星，slidebar指那堆星星箭头）

当slide使用k时，不管tap处是否带k，优先按**已经为tap分配皮肤**处理，但是否使用分配的皮肤还得看tap带不带k。（即tap带k才能起效）

| 引号内内容| 效果 |
| ----- | ----- |
| 1.png | tap, star, slidebar均使用1.png |
| 1.png;2.png | tap, star使用1.png, slidebar使用2.png |
| 1.png;2.png;3.png | tap, star, slidebar分别使用三个图片 |

line.png将作为TapLine使用

```
Tap: 
  ex 情况下会读取"1_ex.png"作为ex框
Star: 
  无特殊情况
Slidebar:
  无特殊情况
```

### **Wifi**: 标准格式：1w5[4:1]k"1.png;2.png;3.png:line.png"

与slide相同
```
Slidebar:
  所有 情况下会读取"3_0.png"到"3_11.png"作为slidebar皮肤
```

### **Touch**: 标准格式：B1k"a.png"

将a.png作为四瓣touch使用
```
所有 情况下会读取"a_point.png"作为TouchPoint使用（touch中间一点）
```

### **TouchHold**: 标准格式：B1h[4:1]k"a.png"

将"a.png"作为TouchHoldBorder使用（即显示进度的那一圈彩色，一般修改此部分）
```
所有 情况下会读取"a_1.png"\~"a_4.png"分别作为四瓣touchhold使用
所有 情况下会读取"a_point.png"作为TouchPoint使用
on（按下） 情况下会读取"a_on.png"作为border的on皮肤（若没有，则使用a.png）
off（松手） 情况下会读取"a_off.png"作为border的off皮肤（若没有，则使用a.png）
```