---
title: 练习
---

::: exercise exr:rcc-sqrt-2-sqrt-3 {level=1}
证明$\sqrt{2 + \sqrt 3} = \frac{\sqrt 6 + \sqrt 2}{2}$。描述如何从一条单位线段构造出长度为$\sqrt{2 + \sqrt 3}$的线段，并给出一个包含它的二次扩张塔。
:::

::: exercise exr:rcc-which-polygons {level=1}
正$n$边形、正$n = 6, 9, 10, 15$边形和正$18$边形中，哪些可构造？对每个可构造的，说明如何从三角形和五边形作出它。
:::

::: exercise exr:rcc-cos-22 {level=1}
证明$\cos 22.5^\circ = \frac12\sqrt{2 + \sqrt 2}$，并证明$22.5^\circ$的角可构造。$\cos 22.5^\circ$在$\mathbb{Q}$上的次数是多少？
:::

::: exercise exr:rcc-golden {level=1}
边长为1的正五边形，其对角线长为黄金比$\phi = \frac{1 + \sqrt 5}{2}$。证明$\phi = 1 + 2\cos 72^\circ$和$\phi^2 = \phi + 1$。给出包含$\phi$的二次扩张塔（长度为1）。
:::

::: exercise exr:rcc-first-step {level=1}
从点0和点1出发，画出过这两点的直线、以0为圆心且过1的圆，以及以1为圆心且过0的圆。找出这三个图形中任意两个的交点，并证明这些点都在$\mathbb{Q}(\sqrt 3)$上。@prop:rcc-new-point-degree预测的是哪个域？
:::

::: exercise exr:rcc-trisect-some {level=2}
证明：对每个可构造角$\theta$，角$90^\circ$、$45^\circ$和$3\theta$都能三等分。再利用@eq:rcc-triple证明：满足$\cos\varphi = \frac{11}{16}$的角$\varphi$也能三等分。（提示：找$4c^3 - 3c = \frac{11}{16}$的形如$c = \frac{a}{4}$的根，其中$a$为整数。）
:::

::: exercise exr:rcc-nine-gon {level=2}
证明$2\cos 40^\circ$是$x^3 - 3x + 1$的根，此三次多项式在$\mathbb{Q}$上不可约，从而得出正九边形不可构造。将结果与@lem:rcc-prime-power对照。
:::

::: exercise exr:rcc-fourth-root {level=2}
证明$\sqrt[4]{2}$是可构造的，而$\sqrt[3]{2}$不可构造。$\sqrt[4]{2} + \sqrt[3]{2}$可构造吗？$\sqrt[3]{2}\cdot\sqrt[3]{4}$呢？
:::

::: exercise exr:rcc-cos-2pi-9 {level=2}
求$\cos(2\pi/9)$在$\mathbb{Q}$上的次数，以及$e^{2\pi i/9}$的次数。说明为什么后者是前者的两倍。
:::

::: exercise exr:rcc-quartic-tower {level=2}
设$\beta$是$x^4 - 10x^2 + 1$的根。通过解出$\beta^2$证明$\beta$可构造，并给出一个顶层为$\beta$的二次扩张塔。与$\sqrt 2 + \sqrt 3$对照。
:::

::: exercise exr:rcc-polygon-list {level=2 compute=true}
使用包`examples/A5/construct`中的`Phi`和`Constructible`，列出对于$n \leq 300$，使得$\varphi(n)$为2的幂的$n$。验证该列表正是通过@alg:rcc-polygon-test的$n$，并统计其数量。在该列表中，最小的奇数$n > 100$是多少？
:::

::: exercise exr:rcc-lean-power-of-two {level=2 lean=true}
@thm:rcc-cube依赖于这样一个事实：3不能整除2的幂。在Lean中证明它。引理`Nat.Prime.dvd_of_dvd_pow`说明，若一个素数整除$m^n$，则它也整除$m$；策略`omega`能完成关于数字整除性的目标。

```lean
example (n : ℕ) : ¬ (3 ∣ 2 ^ n) := by
  sorry
```
:::

::: lean exr:rcc-lean-power-of-two
:::

::: exercise exr:rcc-phi-power-two {level=3}
设$n \geq 3$。证明$\varphi(n)$是2的幂，当且仅当$n = 2^k p_1 \cdots p_r$，其中$p_1, \dots, p_r$为互异的费马素数。（做法：对整除$n$的各个素数幂$p^a$使用$\varphi(n) = \prod p^{a-1}(p - 1)$。）
:::

::: exercise exr:rcc-trisect-criterion {level=3}
设由点 0、1 和 $e^{i\varphi}$确定的角为 $\varphi$，且 $F = \mathbb{Q}(\cos\varphi, \sin\varphi)$表示给定点的坐标。

1. 证明@thm:rcc-tower在把$\mathbb{Q}$换成$F$后仍然成立：一个点可由0、1和$e^{i\varphi}$构造，当且仅当它位于$F(i)$的二次扩张塔的顶端。
2. 证明$\varphi$可三等分，当且仅当$4x^3 - 3x - \cos\varphi$在$F$中有根。（提示：域上的三次多项式若在该域中无根就不可约，而次数为3的根不能位于次数为$2^n$的塔中。）
:::

::: exercise exr:rcc-fermat-form {level=3}
1. 若$2^m + 1$为质数，则$m$是2的幂。
2. 证明 $641 = 5 \cdot 2^7 + 1 = 5^4 + 2^4$，并推得 $641$整除 $2^{32} + 1$。（提示：$5 \cdot 2^7 \equiv -1$模 641，所以 $5^4 \cdot 2^{28} \equiv 1$；然后使用 $5^4 \equiv -2^4$。）
3. 证明两个不同的数$2^{2^j} + 1$和$2^{2^k} + 1$互素。
:::

::: exercise exr:rcc-countable {level=3}
证明可构造数的集合是可数的：把构造过程一一列出即可。由此推知，有些实数不可构造。再证明可构造数域不是$\mathbb{Q}$的有限扩张，但其中每个元素都是代数数。
:::

::: exercise exr:rcc-wantzel {level=4 source=wantzel1837}
兰兰1837年的论文中没有域的概念，也没有扩张的次数。她处理的是方程和平方根的链。

1. 假设一个有理系数方程的根由长度为$n$的平方根链给出，链中每一项都是前面各项所成数的平方根。证明这条链给出一个二次扩张塔，且该根的不可约方程的次数整除$2^n$。这就是兰兰所说的@thm:rcc-wantzel。
2. 将这方法用于$x^3 - 2 = 0$和$4x^3 - 3x - a = 0$，其中$a = \cos 3\theta$。证明当$a = \pm\frac12, \pm\frac14, \pm\frac34$时，该三次方程没有有理根；当$a = \pm\frac{11}{16}$时，它有一个有理根。与@exr:rcc-trisect-some对照。
3. 由@lem:rcc-prime-power可知，对素数$p$的正$p$边形，$p - 1$必须是2的幂；而$p$为奇数的正$p^2$边形永远不可构造。
:::

::: exercise exr:rcc-gauss {level=4 source=gauss1801}
在《算术研究》的最后一节，高斯指出：当$n$是2的幂乘若干个形如$2^m + 1$的互异素数时，该正$n$边形可以作出。他还断言，别的$n$都不行，但没有附上证明。

1. 用@exr:rcc-polygon-list中的程序核对他的$n \leq 300$列表。
2. 他未证明的主张是@thm:rcc-polygon-necessary。
3. 设$\zeta = e^{2\pi i/17}$，并设$S = \{1, 2, 4, 8, 9, 13, 15, 16\}$为模17的非零平方数。证明$\sum_{k \in S}\zeta^k$以及$\zeta^k$对其余八个非零剩余数求和所得的数是$x^2 + x - 4$的根。这是高斯构造正17边形的第一步。
:::
