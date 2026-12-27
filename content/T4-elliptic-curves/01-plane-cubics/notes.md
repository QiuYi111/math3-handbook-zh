---
title: 补充阅读
---

## 历史

巴歇1621年的版本[@bachet1621]使《算术》有了可读的拉丁文本，其评注给出了一条将$y^2 = x^3 + c$的一个有理点倍乘的法则。用本章的语言说，这条法则就是@prop:cubc-fermat-tangent的切线，而@exr:cubc-fermat-tangent的公式$x' = (x^4 - 8cx)/(4y^2)$至今仍称为巴歇倍点公式。

费马读了巴歇的版本，并在页边写下了自己的观察。他用切线和弦从旧解得到新解，并断言$25 + 2 = 27$是该问题唯一的整数解。他关于曲线的切线法见于他去世后结集出版的论文[@fermat1679]。韦尔沿费马的书信和欧拉的工作追踪了这一方法[@weil1984, 第二章]。欧拉用数$a + b\sqrt{-2}$论证了费马关于$y^2 = x^3 - 2$的断言，T1用同样的思路证明了该断言（@prop:dio-mordell-minus-two）。

牛顿的《三次曲线枚举》于1704年随《光学》一同印行[@newton1704]，对实平面三次曲线进行了分类。他把每条三次曲线化为少数几种形式之一，其中一种是$y^2 = ax^3 + bx^2 + cx + d$，并数出72种。他还看出，每条三次曲线都是五条发散抛物线之一的投影。@exr:cubc-newton的五种形态是牛顿提出的。

庞加莱1901年关于代数曲线算术的长篇论文[@poincare1901]将弦-切线法则转化为一种结构。他把三次曲线的有理点看作在该法则下封闭的集合，并问至少需要多少个点才能生成其余所有点。第四章的秩就是自由部分的生成元个数。莫德尔于1922年证明，有限多个点就足够了。

## 展望

第二章证明，弦-切线法则使非奇异魏尔斯特拉斯三次曲线上的点构成阿贝尔群，零元为$O$。结合律的证明利用了 Compatible 两个三次曲线相交的九个点，即@rem:cubc-bezout中$d = e = 3$的情形。非奇异魏尔斯特拉斯三次曲线连同其点$O$构成椭圆曲线，在$\mathbb{C}$上它就是N5中的复环面。第四章用点的高度衡量@exr:cubc-chord-sequence中分母的增长。

贝祖定理的一般形式和曲线的亏格属于代数几何的内容。非奇异平面三次曲线的亏格为1，因此在任意域上它都不是有理曲线；曲线$y^2 = x^3 - x$自身在特征2时是奇异的。

在 Mathlib 中，@mathlib2026是定义在环上的魏尔斯特拉斯方程，`WeierstrassCurve`表示一个点位于该方程上。`WeierstrassCurve.Affine.Equation`和`WeierstrassCurve.Affine.Nonsingular`是`WeierstrassCurve.Affine.nonsingular_iff`的梯度检验。@thm:cubc-singular-test的公式为@sec:cubc-chord-tangent，即`WeierstrassCurve.Affine.slope`、`WeierstrassCurve.Affine.addX`和`WeierstrassCurve.Affine.negY`。其射影形式为`WeierstrassCurve.Projective`。

## 其他书籍

[@silvermantate2015, 第1章及附录A]涵盖相同内容：弦-切线法则、魏尔斯特拉斯三次曲线上的公式、射影平面，以及带证明的贝祖定理。韦尔[@weil1984]讲述了从丢番图到欧拉的历史，并涉及费马书信中三次曲线的算术。
