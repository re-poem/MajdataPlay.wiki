# KustomSkin
## 使用方法
`1k-5[4:2]k"1.png"`
在一个note中使用k（tap和slide分开），并在任意地方添加双引号包裹的皮肤文件路径
## 详细介绍
这将修改note皮肤。（性能损耗极大！！！）

皮肤文件在Skins/your_skin/下寻找，支持子路径（"abc/1.png"）

---

当slide使用k时，不管tap处是否带k，优先按**已经为tap分配皮肤**处理，但是否使用分配的皮肤还得看tap带不带k。分配皮肤时，需要使用分号隔开：（tap指星星头，star指动着的那个星星，slidebar指那堆星星箭头）
| 引号内内容| 效果 |
| ----- | ----- |
| 1.png | tap, star, slidebar均使用1.png |
| 1.png;2.png | tap, star使用1.png, slidebar使用2.png |
| 1.png;2.png;3.png | tap, star, slidebar分别使用三个图片 |