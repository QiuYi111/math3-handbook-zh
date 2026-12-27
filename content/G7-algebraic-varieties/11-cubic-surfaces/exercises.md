---
title: 练习
---

本书中若无特别说明，$k$是任意特征下的代数闭域。

::: exercise exr:cubs-triple-plane {level=1}
求曲面$xyz = w^3$在$\operatorname{char} k \ne 3$时的所有奇点。哪些平面$z = cw$和$z = cx$截得带有重因式的三次曲线？与@prop:cubs-plane-sections比较。
:::

::: exercise exr:cubs-clebsch-line {level=1}
克莱布希对角曲面有哪三条直线经过点$[1 : -1 : 0 : 0 : 0]$？为什么经过它的直线没有更多？
:::

::: exercise exr:cubs-ten {level=1}
用施莱夫利记法列出与$a_1$相交的十条直线，并按经过$a_1$的五个三切面分类。对$c_{12}$也这样做。
:::

::: exercise exr:cubs-fermat-tritangent {level=2}
设$\operatorname{char} k \ne 2, 3$。列出费马曲面的$45$个三切平面。其中哪些三切平面的三条直线交于一点？
:::

::: exercise exr:cubs-triple-cover {level=2}
设$\operatorname{char} k \ne 3$，并设$f(x, y, z)$是光滑$3$次形式。

1. 证明$w^3 = f(x, y, z)$是光滑三次曲面。
2. 曲线$f = 0$在点$p$处的切线$t$若$f$在$t$上于$p$处有$3$阶零点，则称为*拐切线*。证明经过$t$和$[0 : 0 : 0 : 1]$的平面截曲面得三条交于一点的直线。
3. 曲线$f = 0$恰有九条拐切线。证明这可由@thm:cubs-27推出。
:::

::: exercise exr:cubs-third-line {level=2}
设$l$和$m$是光滑三次曲面$S$上的两条相交直线。证明恰有一条$S$上的直线$n$，使$l, m, n$构成某个三切平面的三条直线。求$a_1, b_2$与$a_1, c_{12}$以及$c_{14}, c_{26}$这两种线对的$n$。证明$S$上既不与$l$相交也不与$m$相交的直线必与$n$相交。
:::

::: exercise exr:cubs-skew-pairs {level=2}
按施莱夫利记法中的类型重新数$216$组斜线对。有多少组斜线对以$c_{12}$作为五条横截线之一？
:::

::: exercise exr:cubs-forty-five {level=2}
1. 用施莱夫利记法列出$45$个三切平面，并按两类整理。
2. 设$H$和$H'$是$S$上两个没有公共直线的三切平面。证明$H$中位于$S$的每条直线恰与$H'$中位于$S$的一条直线相交。
:::

::: exercise exr:cubs-cayley-lines {level=2}
证明卡利曲面@eq:cubs-cayley恰含九条直线。把它的方程写成$xy(z + w) = -zw(x + y)$，并考察直线上的因式。
:::

::: exercise exr:cubs-three-lines {level=3}
证明@prop:cubs-three-lines的第3部分。也就是说，光滑三次曲面$S$上的一点$p$恰好位于$S$的三条直线上，当且仅当它在其切平面截出的截面上的重数为$3$。
:::

::: exercise exr:cubs-multiple-root {level=3}
设$F$是$3$次形式，且在直线$l$上$0$。设$p \notin l$是$F$的奇点，即在该点$F$及其导数为$0$。

1. 证明$\Delta = 0$，或证明经过$l$和$p$的平面是$\Delta$的重零点。
2. 对卡利曲面和直线$x + y = z + w = 0$计算$\Delta$。
3. 证明对三次曲线上的锥面，$\Delta = 0$成立。
:::

::: exercise exr:cubs-seventy-two {level=3}
用施莱夫利记法找出所有六元组，并按其中$a_i$型直线的条数分类。然后列出$36$个双六元组。
:::

::: exercise exr:cubs-four-parameters {level=3}
1. 设$S$是光滑三次曲面。证明只有有限多个$\mathbb{P}^3$的射影变换把$S$映到自身。
2. 三次曲面是$\mathbb{P}^{19}$上的点，光滑的三次曲面构成$U$的一个开子集。证明：由给定的$S$经射影映射得到的曲面所组成的集合，其闭包的维数为$15$。因此，光滑三次曲面依赖于$19 - 15 = 4$个参数。
3. 从平面上的六个点重新求出数 $4$。
:::

::: exercise exr:cubs-fermat-group {level=3}
设 $\operatorname{char} k \ne 3$。证明坐标排列以及坐标乘以 $1$ 的立方根的操作构成一个 $648$ 项目ive 映射群，该群将费马曲面映射到自身。证明该群连接所有 $27$ 条直线。其中有多少个元素固定一条给定的直线？
:::

::: exercise exr:cubs-real-lines {level=4 source=segre1942}
设$S$是一个具有实系数的光滑三次曲面。复共轭给出该配置的一个对称性$\tau$，具有$\tau^2 = 1$。

1. 证明$S$有一条实数直线$l$。
2. 共轭交换五个三切平面$l$。设$t$为被交换的平面对的数量。设$n$为其中两根其他直线也被交换的实平面数量。用$t$和$n$表示与$l$相交的实直线的数量。
3. 每条不与$l$相交的$16$线，恰好在五个平面中的每一个平面内与另外两条线中的一条相交。证明：对于这五条线的选择，总存在偶数个平面使得选择不同，并且所有$16$种这样的选择，若与其中一种在偶数个平面中不同，则均会出现。
4. 推得$S$有$27$、$15$、$7$或$3$条实直线。
:::

::: exercise exr:cubs-monodromy {level=4 source=harris1979}
考虑由光滑三次曲面$S$与其各直线的一个有序六元组$(l_1, \dots, l_6)$组成的对的集合$M$。

1. 每个有序六元组都由适合的映射 $S \to \mathbb{P}^2$ 所对应的直线 $a_1, \dots, a_6$ 构成，如 @thm:cubs-six-points 所示。
2. 设$V$是$(\mathbb{P}^2)^6$中六点一般位置的立方曲线的六元点集的开集。证明$V$可被开集$V'$覆盖，这些开集上的通过六点的立方曲线具有由多项式构成的基。由此得出$M$是若干不可约变种$V' \times \mathrm{GL}_4(k)$的像的并集。
3. 在光滑复三次曲面的空间中，一条闭合路径会使$27$条直线发生移动，并产生一个对称性。利用不可约复流形是连通的且不含真闭子集的事实，可得出所有$51840$种对称性都来自这样的路径。
:::

::: exercise exr:cubs-random {level=2 compute=true}
选取$1000$个次数为$3$、在$\mathbb{F}_7$上光滑的随机形式。计算每个曲面上在$\mathbb{F}_7$上的直线数目。哪些数值会出现？它们的平均值是多少？为检验光滑性，首先证明：若其四个导数与所有次数为$3$的单项式乘积张成次数为$5$的形式空间，则$F$是光滑的。
:::

::: exercise exr:cubs-lean {level=1 lean=true}
点 $[-\zeta y : y : -\eta w : w]$ 与 $\zeta^3 = \eta^3 = 1$ 构成直线 @eq:cubs-fermat-lines。在 Lean 中证明它们位于费马曲面之上。

```lean
import Mathlib.Tactic.LinearCombination
import Mathlib.Algebra.Field.Basic

example {K : Type*} [Field K] (ζ η y w : K) (h : ζ ^ 3 = 1) (h' : η ^ 3 = 1) :
    (-(ζ * y)) ^ 3 + y ^ 3 + (-(η * w)) ^ 3 + w ^ 3 = 0 := by
  sorry
```
:::

## 谈谈它

- 一个平面三角形的三条边足以确定数量$27$。
- 与你的小组讨论：定理为什么需要光滑曲面、代数闭域和射影空间？各举一个例子。
- 六个平面上的点如何确定一个空间中的曲面，并包含$27$条直线？
- 项目：在纸上、屏幕上或使用3D打印机制作克莱布希对角曲面及其$27$条直线的模型。标出十个埃卡特点。
