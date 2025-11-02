## 使用方法
在铺面文件夹中放入类似这样的视频文件
- `pv_BGCover_2.mp4`
- `bg_Default_10.mov`
- `mv_Debug_100.mp4`

## 详细介绍
这将在指定的层级播放对应视频。（性能损耗无敌大！！！）

文件名分为三部分，pv/bg/mv是前缀，中间的是SortingLayer，最后的数字是SortingOrder。其行为与背景PV完全相同，只是在不同的层级显示（~没法显示到正方形游玩区域往上的，别想了~）

以下是目前MajdataPlay中含有的SortingLayer:

0. ~BG~ (背景PV层，目前不支持在此Layer播放CLV)
1. Default
2. BGCover
3. FireWork
4. Outline
5. TopInfo
6. Slides
7. SlideStars
8. SlideOK
9. TapLines
10. Tap
11. Touch
12. NoteEffect
13. TouchEffect
14. BlackCircle
15. Debug

SortingOrder自行探索

### 目前非Win平台没有适配