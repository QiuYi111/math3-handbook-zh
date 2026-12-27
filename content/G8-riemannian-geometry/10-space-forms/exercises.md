---
title: 练习
---

::: exercise exr:scc-volume {level=1}
求$L(p, q)$和$\mathbb{R}P^3$在$K = 1$下的体积。若缩放度量，使从$1$到$\theta$的距离等于旋转角度$\theta \le \pi$所对应的平移距离，那么$SO(3)$的体积是多少？此时$K$是多少？
:::

::: exercise exr:scc-area {level=1}
1. 求一个闭合有向曲面的面积，该曲面亏格为$g \ge 2$，且$K = -1$，且$K = k < 0$。
2. 一个满足$K = -1$的闭合双曲曲面被切成$N$个三角形，所有角都是$\frac{\pi}{7}$。求亏格为$3$时的$N$。
:::

::: exercise exr:scc-seven {level=1}
哪些棱镜空间$L(7, 1), \dots, L(7, 6)$是等距的？共有多少个不同的棱镜空间？
:::

::: exercise exr:scc-spherical-triangle {level=1}
1. 利用@eq:scc-angle-law证明：在$S^2$中，三角形的内角和大于$\pi$。
2. 在$S^2$中，一个三角形的三个角都是$120°$。求它的面积和边长。这样的三角形要多少个才能填满整个球面？
:::

::: exercise exr:scc-hyperboloid {level=2}
用双曲面模型证明@eq:scc-side-law对$k = -1$成立。
:::

::: exercise exr:scc-orientable {level=2}
证明每一个奇数维的球面空间形式都是可定向的。
:::

::: exercise exr:scc-rpn {level=2}
证明$\mathbb{R}P^n$、$n \ge 2$的等距群为$O(n+1)/\{1, -1\}$，且当$n$为偶数时，该群同构于$SO(n+1)$。
:::

::: exercise exr:scc-even-order {level=2}
让有限群$G$在空间$X$上自由且连续作用，如@prop:lef-free-action所述。

1. 证明$|G|$整除$\chi(X)$。利用：对$G$的每个表示，$\frac{1}{|G|}\sum_{g \in G} \operatorname{tr}(g)$都是不动向量空间的维数。
2. 当$n$为偶数时，$S^n$和$S^n \times S^n$能推出什么？@thm:scc-even中的哪一部分推不出来？
3. 找出一个阶为$4$且在$S^2 \times S^2$上自由作用的等距变换群。
:::

::: exercise exr:scc-klein-group {level=2}
设$\Gamma = \langle \alpha, \beta \rangle$为$K_{a,b}$在@eq:scc-klein中的群。

1. 证明$\alpha\beta\alpha^{-1} = \beta^{-1}$，并且每个元素都可以写成$\beta^l\alpha^m$，其中整数对$l$、$m$是唯一确定的。
2. 证明$\langle \alpha^2, \beta \rangle \cong \mathbb{Z}^2$的指数为$2$。
3. $\mathbb{R}^2/\langle \alpha, \beta^2 \rangle$是哪个曲面？克莱因瓶能否以两层覆盖自身？
:::

::: exercise exr:scc-quaternion {level=3}
设$Q_8$通过左乘作用在$S^3$上，并设$M = S^3/Q_8$。

1. 求$\mathrm{vol}(M)$和$H_1(M)$，并证明$M$的等距变换作用是传递的。
2. 证明$M$的等距变换群同构于$S_3 \times SO(3)$。可以利用这一事实：$O(4)$中每个元素都是$x \mapsto pxq^{-1}$或$x \mapsto p\bar{x}q^{-1}$，其中$p$、$q$是单位四元数。
:::

::: exercise exr:scc-noncompact {level=3}
设$M$是完备、连通、非紧致的平坦曲面。证明$M$是平面、圆柱面$\mathbb{R}^2/\langle (x, y) \mapsto (x + c, y) \rangle$或莫比乌斯带$\mathbb{R}^2/\langle (x, y) \mapsto (x + c, -y) \rangle$。证明$M$上的一个点或一条闭测地线是$M$的形变收缩核。
:::

::: exercise exr:scc-hw-homology {level=3}
证明汉施-温特流形的$H_1$等于$(\mathbb{Z}/4)^2$。
:::

::: exercise exr:scc-opposite {level=3}
取一个$N$边的正多边形，在满足@thm:scc-gluing条件的几何中，用平移把对边粘合起来。

1. 设 $N = 4g$ 与 $g \ge 2$。证明所有顶点属于同一类。求角度、外接圆半径和亏格。
2. 设 $N = 4g + 2$ 与 $g \ge 1$。证明存在两类顶点。求出角度和亏格。当 $g = 1$ 时会怎样？
:::

::: exercise exr:scc-seifert-weber {level=3}
给一个十二面体的面编号：$0$是顶面，$1, \dots, 5$是按顺序排列的邻面，$f'$与$f$相对。将$f'$粘合到$f$上，并旋转$\frac{3}{10}$。证明这些棱分成六类，每类五条。然后由$\chi = 0$推出所有顶点属于同一类。
:::

::: exercise exr:scc-buser {level=4 source=buser1985}
给出@thm:scc-bieberbach中第3步的第二个证明，不依赖第1步。假设$\Gamma$中含有满足$0 < |A - 1| \le \frac12$的元素，取一个满足$g$且具有最小$|a|$的元素。令$E$为所有满足$x$且$|(A - 1)x| = |A - 1|\,|x|$的向量构成的空间。考虑满足$h \in \Gamma$且具有小$|B - 1|$、且$b$比$E$更接近$E^\perp$的点。取一条最短的$b \ne 0$，考察$[g, h]$。然后将你的证明与论文中的几何证明进行比较。
:::

::: exercise exr:scc-wolf {level=4 source=wolf2011}
查阅自由等距作用于$S^3$的有限群的列表，即作为$3$维球面空间形式的$\pi_1$的有限群的列表。检查列表中的每个群是否确实以这种方式作用。
:::

::: exercise exr:scc-words {level=2 compute=true}
用精确数字计算八边形群中至多$8$个字母的所有约化词。列出十条最短的闭测地线，每条都给出最少的字母数。你怎么知道没有遗漏长度？
:::

::: exercise exr:scc-lean {level=2 lean=true}
在Lean中证明@thm:scc-even中关于$n = 2$的那一步。

```lean
open Matrix in
example (A : Matrix (Fin 3) (Fin 3) ℝ) (h : A * Aᵀ = 1) (hd : A.det = 1) :
    (A - 1).det = 0 := by
  sorry
```
:::
