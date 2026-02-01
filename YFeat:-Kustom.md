先在这里对Kustom的空判断做一个介绍，当你不包含双/单引号时，皮肤/音频不会被修改。

但你如果加了引号又放空，那么按照皮肤/音频将为空（Guide类型皮肤除外）。所以如果你两个都需要修改，但有一小部分保持原样，可能要大费周章地找一下原文件：

> 皮肤可以直接通过子路径解决，如k"HoldSkins/hold_on.png"
> 
> 音频可以直接复制原音频文件名称，如k'break.wav'，此时会读取SFX/break.wav（所以请不要让你的放在Kustom目录下的音频与原版音频的文件重名！包含子目录的情况除外，KustomWav的读取类似展开Kustom文件夹，如果你把Kustom文件夹内所有东西复制出来到SFX目录不会出现问题那就没事）。

以下均为**note包含引号**的情况。

# KustomSkin
## 使用方法
`1k-5[4:2]k"1.png"`
在一个note中使用k（tap和slide分开判断），并在任意地方添加双引号包裹的皮肤文件路径
## 详细介绍
这将修改note皮肤。（性能损耗极大！！！）

皮肤文件在Skins/your_skin/下寻找，支持子路径（"abc/1.png"）

---

下列是各种note读取皮肤的逻辑（所有图片均不含有空检测，即你可以输入k":"而让note隐身。）

特殊的是，冒号后的作为NoteGuide的图片（touchhold不需要），如果您不使用冒号，那么将保持NoteGuide显示，即你可以输入k""让note保留TapLine（音符线）和HoldEnd（长条尾部一点），这是为了在使用不同skin时保持simai文本的整洁。并且需要注意的是，TapLine是以缩放的方式实现的，可能会导致和你预期不同的结果，所以在你想要修改皮肤前，可以先看看修改的原皮的图片是怎么样的。

### **Tap**: 标准格式：1k"a.png:line.png"

正常将a.png作为tap皮肤使用，line.png将作为TapLine使用（不影响EachLine）
```
ex 情况下会读取"a_ex.png"作为ex框
```

### **Hold**: 标准格式：1h[4:1]k"a.png:line.png;end.png"

正常将a.png作为hold皮肤使用（hold本身需要拉长，所以图片一般来说会变形），line.png将作为TapLine使用，end.png将作为HoldEnd使用（特殊地，因为这个包含两个NoteGuide，即冒号后有两个贴图输入，所以完全隐身需要1h[4:1]k":;"，而冒号后不带分号时会使用默认End，~非常便利~）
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
  所有 情况下会读取"*_0.png"到"*_11.png"作为slidebar皮肤
```

### **Touch**: 标准格式：B1k"a.png:border.png"

将a.png作为四瓣touch使用，border.png将作为JustBorder使用（即touch四角的四个圆弧）（在View中会读取border_2和border_3，2和3的区别在于大小）
```
所有 情况下会读取"a_point.png"作为TouchPoint使用（touch中间一点）
```

### **TouchHold**: 标准格式：B1h[4:1]k"a.png"

将"a.png"作为TouchHoldBorder使用（即显示进度的那一圈彩色，一般修改此部分）
```
所有 情况下会读取"a_1.png"~"a_4.png"分别作为四瓣touchhold使用
所有 情况下会读取"a_point.png"作为TouchPoint使用
on（按下） 情况下会读取"a_on.png"作为border的on皮肤（若没有，则使用a.png）
off（松手） 情况下会读取"a_off.png"作为border的off皮肤（若没有，则使用a.png）
```

# KustomWav
## 使用方法
`1k-5[4:2]k"1.png"'a.wav'`（当然！你也可以`1k-5[4:2]k'a.wav'`）
在一个note中使用k（tap和slide分开判断），并在任意地方添加单引号包裹的音频文件路径
## 详细介绍
这将修改note音频。（性能损耗不是很大）

音频文件在Assets\StreamingAssets\SFX\Kustom\下寻找，支持子路径（'abc/abc.wav'）

---

下列是各种note读取音频的逻辑（所有音频均不含有空检测，即你可以输入k''而让note静音）

answer正解音，即低频的那一声敲木板是无法修改的 ~（话说，你也不能把目押和音押两个渠道都给切了让人玩吧）~ 

特别地，tap，hold，touch，touchhold因为其只在一同一时刻播放一个音效，所以你可以方便地直接通过"a.wav;b.wav"来叠加音效。

### **Tap**: 标准格式：1k'a.wav'

正常将a.wav作为tap判断音使用

### **Hold**: 标准格式：1h[4:1]k'a.wav'

同Tap

### **Slide**: 标准格式：1-4[4:1]k'1.wav;2.wav;3.wav'

（tap指星星头的判定音，star指启动音效，slide指星星判定音效（原版仅BreakSlide含有））

当slide使用k时，不管tap处是否带k，优先按**已经为tap分配音频**处理，但是否使用分配的音频还得看tap带不带k。（即tap带k才能起效）

| 引号内内容| 效果 |
| ----- | ----- |
| 1.wav | tap, star, slide均使用1.wav |
| 1.wav;2.wav | tap, star使用1.wav, slide使用2.wav |
| 1.wav;2.wav;3.wav | tap, star, slide分别使用三个音频 |

### **Wifi**: 标准格式：1w5[4:1]k'1.wav;2.wav;3.wav'

与slide相同

### **Touch**: 标准格式：B1k'a.wav'

与Tap相同，烟花效果音会被屏蔽

### **TouchHold**: 标准格式：B1h[4:1]k'a.wav'

将a.wav作为结尾判定音效，烟花效果音会被屏蔽，无法修改riser音效。

# 测试用谱面片段
```
(120)
{1}
{4}1k,2k":",3k"1.png:2.png",,,,
{4}1h[4:1]k,,2h[4:1]k":",,3h[4:1]k"1.png:2.png;3.png",,,,
{4}1k-4[4:1]k,,2k-5[4:1]k":",,3k-6[4:1]k"1.png;2.png;3.png:2.png",,,,
{4}1kw5[4:1]k,,2kw6[4:1]k":",,3kw7[4:1]k"1.png;2.png;3.png:2.png",,,,
{4}B1k,B2k":",B3k"1.png:2.png",,,,
{4}B1h[4:1]k,,B2h[4:1]k":",,B3h[4:1]k"1.png",,,,
E

(120)
{1}
{4}1k,2k'abc.wav',3k'abc.wav;slide.wav',,
{4}1h[4:1]k,,2h[4:1]k'abc.wav',,,
{4}1k-4[4:1]k,,,2k-5[4:1]k'abc.wav',,,3k-6[4:1]k'abc.wav;abc.wav;abc.wav',,,,
{4}1kw5[4:1]k,,,2kw6[4:1]k'abc.wav',,,3kw7[4:1]k'abc.wav;abc.wav;abc.wav',,,,
{4}B1k,B2k'abc.wav',B3k'abc.wav',,,,
{4}B1h[4:1],,,,B2h[4:1]k,,,,B3h[4:1]k'break.wav',,,B3h[4:1]k'touch_hanabi.wav',,,
E
```