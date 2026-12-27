---
title: 练习
---

与本书一贯的做法相同，$k$是一个代数闭域。

::: exercise exr:blw-two-charts {level=1}
求$xy = x^3 + y^3$在原点处在两个坐标图式中的严格变换。哪个分支出现在哪个坐标图式中？
:::

::: exercise exr:blw-cone-point {level=1}
求$\mathbb{A}^3$中曲面$x^2 + y^2 = z^2 + z^3$在原点处的切锥。在特征$2$下会怎样？
:::

::: exercise exr:blw-seven {level=1}
需要多少次吹胀才能使曲线$y^2 = x^7$在原点处光滑？求$\delta$，并与环$k[t^2, t^7]$比较。
:::

::: exercise exr:blw-line-class {level=1}
设$p_1, p_2, p_3$为一条直线$L \subseteq \mathbb{P}^2$上的三个不同点，设$p_4$为位于$L$外的一点，设$M$为经过$p_1$和$p_4$的直线。对四个点进行吹胀。求$L$和$M$的严格变换的类、它们的自交数以及它们的相交数。这个相交数说明了这两条曲线之间的什么关系？
:::

::: exercise exr:blw-ordinary {level=2}
设$p$是平面曲线上的一个重数为$m \ge 2$的点，且该曲线没有重复因子。证明：$p$是普通的$m$重点，当且仅当严格变换在$p$上方有$m$个不同的点。再证明这些点都是光滑的，$E$在其中任何一点处都不与曲线相切，并且$\delta(p) = m(m - 1)/2$。
:::

::: exercise exr:blw-near-34 {level=2}
设 $f = y^3 - x^4$。

1. 求$f$在原点处以及曲线上的无穷近点处的重数，并求$\delta$。与$k[t^3, t^4]$比较。
2. 计算$f$在原点与$y = 0$、与$x = 0$和与$y^2 = x^3$、与@thm:blw-noether的交点数。
:::

::: exercise exr:blw-not-affine {level=2}
设$B$是$\mathbb{A}^2$在原点处的吹胀。证明$B$不是仿射簇。然后证明$B$上的每个正则函数都可以写成$f \circ \sigma$，其中$f \in k[x, y]$是一个多项式。
:::

::: exercise exr:blw-a6 {level=2}
1. 设$\operatorname{char} k = 0$。证明：带有$A_6$型点的不可约四次曲线是有理的，并且没有其他奇点。
2. 设$\operatorname{char} k \ne 2$。由@exr:pcrv-parabola可知，四次曲线$(yz - x^2)^2 = xy^3$在$[0 : 0 : 1]$处有一个$A_6$型点。通过吹胀求出它在曲线上的无穷近点处的重数。然后证明$[c^2 : c^4 : 1 + c^3]$（其中$c \in k$）是该四次曲线上的点。如何从这一点求出$c$？
:::

::: exercise exr:blw-conics {level=2}
设$\kappa$为二次克雷莫纳变换。证明$\kappa$把@prop:blw-cremona中过三个点$p_1, p_2, p_3$的不可约二次曲线变成不经过这三个点的直线。经过$p_1$和$p_2$但不经过$p_3$的不可约二次曲线，其像是什么？与@exr:mrat-cremona-line比较。
:::

::: exercise exr:blw-quadric {level=3}
证明 @prop:blw-quadric。
:::

::: exercise exr:blw-cone-resolved {level=3}
设$F \in k[x, y, z]$是次数为$d \ge 1$的光滑形式，并设$X = V(F) \subseteq \mathbb{A}^3$。证明$X$在$0$处的吹胀是光滑的，并且例外曲线$E$与曲线$V(F) \subseteq \mathbb{P}^2$同构。对于哪些$d$，$X$在$0$处是光滑的？
:::

::: exercise exr:blw-hyperelliptic {level=3}
设$\operatorname{char} k = 0$，并设$f \in k[x]$的次数为$5$或$6$且只有单根。求由$y^2 = f(x)$给出的射影曲线的几何亏格，其中@thm:blw-genus。与@ex:cdiv-double-covering比较。
:::

::: exercise exr:blw-dual-cubic {level=3}
设$\operatorname{char} k = 0$，设$C = V(F)$是一条光滑三次曲线，$C^*$是它的对偶曲线（@def:tspc-dual）。证明$C \to C^*$，$p \mapsto T_pC$→$C^*$是对偶曲线的一个解消，并且$C^*$的奇点都是九个尖点。由@exr:bzt-dual-degree知$C^*$的次数为$6$。用这种解消方法再证明一次这一结论，并检验亏格公式。*提示*：在点$p$附近，曲线在适当的仿射坐标下为$v = au^2 + bu^3 + \cdots$。
:::

::: exercise exr:blw-total {level=3}
设$p$是曲面$S$上的一个光滑点，且$f \in \mathcal{O}_{S, p}$属于$\mathfrak{m}_p^m$但不属于$\mathfrak{m}_p^{m + 1}$。证明：在每个点$q \in E$附近都有$f \circ \sigma = e^mf'$，其中$e$是$E$的方程，$f'$是一个正则函数，它不在$E$上处处为零。因此总变换包含$E$，其重数为$m$。然后证明：对于$\mathbb{P}^2$上点的吹胀，总变换的类与$E_i$的类的乘积为$0$。
:::

::: exercise exr:blw-noether-ordinary {level=4 source=noether1871}
设$\operatorname{char} k = 0$。证明：有限多个二次克雷莫纳变换（每个都在适当的坐标下）可以把给定的不可约平面曲线变成只含普通重点的曲线。*提示*：设$p$是一个非普通重点。把$p$放在$[0 : 0 : 1]$处，并尽量把坐标轴取成一般的。然后研究非普通点处$\delta$之和。
:::

::: exercise exr:blw-double-points {level=4 source=duval1934}
设$\operatorname{char} k \ne 2$。我们吹胀$\mathbb{A}^3$中曲面的奇点，直到曲面光滑，并画出图示：每条例外曲线画一个点，若两条例外曲线相交，就在它们之间连一条边。

1. 对于曲面$xy = z^{n + 1}$，其中$n \ge 1$，证明图示是一条由$n$个点组成的链，并且所有例外曲线都同构于$\mathbb{P}^1$。
2. 对于曲面$x^2 + yz(y + z) = 0$，证明图示有四个点，其中一点与其余三个点相连。
:::

::: exercise exr:blw-compute {level=2 compute=true}
设$\operatorname{char} k = 0$。计算曲线$y^a = x^b + 1$在$1 \le a, b \le 7$和@alg:blw-genus条件下的几何亏格。把结果与@thm:cdiv-hurwitz中关于函数$x$的黎曼-赫尔维茨公式比较，并用$a$、$b$和$\gcd(a, b)$表示一个公式。
:::

::: exercise exr:blw-lean {level=2 lean=true}
在Lean中证明节点计算的两个步骤：第一个坐标图式中除以$x^2$，以及$x \ne 0$时的斜率方程。

```lean
import Mathlib.Tactic.LinearCombination
import Mathlib.Tactic.Ring

example {R : Type*} [CommRing R] (x s : R) :
    (x * s) ^ 2 - x ^ 3 - x ^ 2 = x ^ 2 * (s ^ 2 - x - 1) := by
  sorry

example {k : Type*} [Field k] {x y : k} (hx : x ≠ 0) :
    y ^ 2 = x ^ 3 + x ^ 2 ↔ (y / x) ^ 2 = x + 1 := by
  sorry
```
:::

## 谈谈它

- 向朋友解释：为什么在一点处切线不同的两条曲线，吹胀后在$E$上没有公共点。
- 与小组讨论：尖点和光滑点在一次吹胀后看起来相同。关于尖点的信息去了哪里？
- 用自己的话讲解主要思想：无穷近点的重数如何同时给出交点数与亏格？
- 项目：绘制几个$t$取值下的实曲线$y^2 = x^3 + tx^2$及其严格变换，并描述当$t$经过$0$时，在$E$附近会发生什么。
