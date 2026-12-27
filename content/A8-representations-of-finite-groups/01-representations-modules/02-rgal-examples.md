---
title: 例
---

本节汇集书中反复使用的表示。书里出现的每个群都会配上其中一个或两个。

## 平凡表示与符号表示

每个群都有**平凡表示**：在$V = k$上，对所有$g$有$\rho(g) = 1$。对称群$S_n$还有**符号表示**：在$V = k$上，取$\rho(\sigma) = \operatorname{sgn}(\sigma)$，由A3，@prop:alt-sign-hom，它是同态。两者都是$1$度。而$1$度的表示就是同态$G \to k^{\times} = \mathrm{GL}_1(k)$。

## 置换表示

::: definition def:rgal-permutation (置换表示)
设$G$作用于有限集$X$。这个作用的**置换表示**是这样的空间$k^X$：以$e_x$（$x \in X$）为基，并规定$\rho(g)e_x = e_{gx}$。
:::

::: lean def:rgal-permutation
:::

它是一个表示，因为$\rho(g)\rho(h)e_x = e_{g(hx)} = e_{(gh)x} = \rho(gh)e_x$。每个$\rho(g)$都置换基，所以它的矩阵是置换矩阵。它对$x$的对角元在$gx = x$时为$1$，否则为$0$，因此$\operatorname{tr}\rho(g)$是$X$中被$g$固定的点有多少个。度数是$|X|$。如果作用是传递的，则由A3，@thm:act-orbit-stabilizer，对点$x$及其稳定子$G_x$有$|X| = [G : G_x]$。三角形的顶点给出@sec:rgal-opening的矩阵$P(g)$。

::: definition def:rgal-regular (正则表示)
有限群$G$的**正则表示**是$G$通过左乘作用于自身的置换表示。它的空间是$k[G]$，以$G$为基，$\rho_{\mathrm{reg}}(g)$表示从左边乘以$g$。
:::

::: lean def:rgal-regular
:::

度数是$|G|$。$gx = x$迫使$g = 1$，所以$\rho_{\mathrm{reg}}(g)$的迹在$g = 1$处为$|G|$，在其他每个元素处为$0$。作为向量空间，$k[G]$是A6的群代数，@def:lmod-group-algebra。@fig:rgal-regular展示了$S_3$的六个矩阵。

::: figure fig:rgal-regular {fig=a8-rgal-regular width=0.95}
$S_3$的正则表示。六个$6 \times 6$网格各是一个置换矩阵$\rho_{\mathrm{reg}}(g)$，在第$gx$行、第$x$列有一个彩色方格。大网格把六个合在一起：第$y$行、第$x$列的方格带元素$g = yx^{-1}$的颜色，红色或某种颜色都由$S_3$的乘法表用新方式读出。
:::

::: algorithm alg:rgal-regular (正则表示的矩阵)
输入：有限群$G$及其乘法表。输出：对$x \in G$的矩阵$\rho_{\mathrm{reg}}(x)$。

1. 对于每一个$x$，从一个大小为$|G|$的零矩阵开始。
2. 对每个$y$，在第$xy$行、第$y$列放入$1$。
:::

```go file=examples/A8/fingroup/fingroup.go region=regular
for i := range G.Elems {
    R := make(Mat, m)
    for r := range R {
        R[r] = make([]int, m)
    }
    for j := range G.Elems {
        R[G.Table[i][j]][j] = 1
    }
    out[i] = R
}
```

测试检查$S_3$的迹是否为$6, 0, 0, 0, 0, 0$，并检查这些矩阵是否通过@alg:rgal-check-rep。

## 循环群

设$C_n = \langle g \rangle$，$\zeta = e^{2\pi i/n}$。对每个$m = 0, 1, \dots, n - 1$，映射$g^j \mapsto \zeta^{mj}$是$\mathbb{C}$上度为$1$的表示。它有定义，因为$g^j = g^{j'}$意味着$n$整除$j - j'$，于是$\zeta^{mj} = \zeta^{mj'}$。在$\mathbb{R}$上，把$\zeta^{m}$换成平面中转$2\pi m/n$的旋转，同样的规则给出度为$2$的表示。@fig:rgal-cyclic展示了$C_6$的六种情形。

::: figure fig:rgal-cyclic {fig=a8-rgal-cyclic width=0.95}
$C_6$在$\mathbb{C}$上度为$1$的六个表示。对$m = 0, \dots, 5$，圆周上标出$\zeta^{mj}$（$j = 0, \dots, 5$），按$j$的顺序连接。对$m = 1$和$m = 5$，六个点互不相同，生成元把圆周向前或向后转一步。对$m = 0$，六个点都在$1$处。
:::

## 正方形与 $D_4$

给正方形按顺序在$(1, 0)$、$(0, 1)$、$(-1, 0)$和$(0, -1)$处标记顶点$0, 1, 2, 3$。它的八个对称构成的群$D_4$（A3，@def:grp-dihedral）由转$90^\circ$的旋转$r$和关于水平轴的反射$s$生成。每个对称都是平面的线性映射，所以这些矩阵
$$ r = \begin{pmatrix} 0 & -1 \\ 1 & 0 \end{pmatrix}, \qquad s = \begin{pmatrix} 1 & 0 \\ 0 & -1 \end{pmatrix} $$
生成$D_4$的度为$2$的表示。它们满足$r^4 = s^2 = I$和$srs^{-1} = r^{-1}$。在$1$处迹为$2$，在$r^2$处迹为$-2$，在其余六个元素处迹为$0$。@fig:rgal-d4-square展示了这八个矩阵。

::: figure fig:rgal-d4-square {fig=a8-rgal-d4-square width=0.95}
群 $D_4$ 作用于正方形。左图显示了正方形及其顶点 $0, 1, 2, 3$ 和四条反射轴。右图列出了八个矩阵：顶部为旋转矩阵 $1, r, r^2, r^3$，下方为反射矩阵 $s, rs, r^2s, r^3s$。
:::

在顶点上，$r$是排列$(0\ 1\ 2\ 3)$，$s$是$(1\ 3)$。测试用上面两个矩阵检验这两个排列是否都对应到@alg:rgal-check-rep，检验通过。如果把$s$对应的矩阵$\begin{pmatrix} 1 & 1 \\ 0 & -1 \end{pmatrix}$用错了，检验就会失败，虽然这个矩阵的平方也是$I$：它不满足$srs^{-1} = r^{-1}$。

## 四元数群

群 A3 上的四元数群$Q_8 = \{\pm 1, \pm i, \pm j, \pm k\}$@def:cos-quaternion满足$i^2 = j^2 = k^2 = -1$和$ij = k = -ji$。它在$\mathbb{C}$上有一个$2$次表示：
$$ i \mapsto \begin{pmatrix} i & 0 \\ 0 & -i \end{pmatrix}, \qquad j \mapsto \begin{pmatrix} 0 & 1 \\ -1 & 0 \end{pmatrix}, \qquad k \mapsto \begin{pmatrix} 0 & i \\ i & 0 \end{pmatrix}, $$
其中$\pm 1 \mapsto \pm I$，$-x \mapsto$取矩阵$x$的负矩阵。@exr:rgal-q8-check验证了这是一个同态。$k$的矩阵是$i$和$j$的矩阵的乘积，这正是应当的。

## $S_n$的标准表示

群 $S_n$ 作用于 $\{1, \dots, n\}$，因而通过置换坐标作用于 $k^n$。这个置换表示保持子空间 $V_0 = \{x : x_1 + \dots + x_n = 0\}$，因为置换不改变坐标之和。$S_n$ 的**标准表示**是 $V_0$，带有这个作用，表示的次数是 $n - 1$。

当$n = 3$，在$\mathbb{R}$上时，空间$V_0$是平面$x + y + z = 0$。向量$v_i = e_i - \tfrac{1}{3}(1, 1, 1)$位于其中，和为$0$，构成等边三角形；$S_3$置换$e_1, e_2, e_3$时，也置换这个三角形（@fig:rgal-sum-zero）。在基$v_1, v_2$下，矩阵是@sec:rgal-opening的整数矩阵。所以，$S_3$的标准表示就是这个三角形所在的平面。

::: figure fig:rgal-sum-zero {fig=a8-rgal-sum-zero width=0.95}
平面$x + y + z = 0$位于$\mathbb{R}^3$中。点$e_1, e_2, e_3$在平面$x + y + z = 1$上构成一个三角形，向量$(1, 1, 1)$同时垂直于这两个平面。把三角形沿$(1, 1, 1)$平移$-\tfrac{1}{3}(1, 1, 1)$，得到中心为$0$的三角形$v_1, v_2, v_3$。坐标轴的置换作用在它上面，就是三角形的对称。
:::

## 四面体与立方体

群$A_4$是正四面体的旋转群，群$S_4$是立方体的旋转群（@sec:a8-groups）。两者给出$\mathbb{R}$上$3$次的表示。取顶点为$(1, 1, 1)$、$(1, -1, -1)$、$(-1, 1, -1)$和$(-1, -1, 1)$的四面体。它的$12$个旋转是置换坐标、改变偶数个符号且行列式为$1$的矩阵。

立方体$[-1, 1]^3$有$24$个旋转。这些旋转置换它的四条对角线，即过$\pm d_1, \dots, \pm d_4$和$d_1 = (1, 1, 1)$、$d_2 = (-1, 1, 1)$、$d_3 = (1, -1, 1)$、$d_4 = (1, 1, -1)$的直线。保持每条对角线不变的旋转把每个$d_i$映到$\pm d_i$。由于$d_4 = d_1 - d_2 - d_3$，基$d_1, d_2, d_3$上的三个符号必须相同，所以这个旋转是$\pm I$；又因$\det(-I) = -1$，它就是$I$。所以，在对角线上的作用是从阶为$24$的群到$S_4$的一一映射，因而是同构。@fig:rgal-permutation展示了四分之一转，它是四条对角线的一个$4$-循环。

::: figure fig:rgal-permutation {fig=a8-rgal-permutation width=0.95}
立方体的四条对角线，各用一种颜色。绕竖直轴转四分之一圈，对角线$d_1$移到$d_2$，$d_2$移到$d_4$，$d_4$移到$d_3$，$d_3$移到$d_1$，这是$S_4$中的一个$4$-循环。绕$d_1$转三分之一圈，保持$d_1$不变，其余三条对角线形成一个$3$-循环。
:::

::: check chk:rgal-examples
1. 求$C_4$的正则表示中，对$g \ne 1$，$\rho_{\mathrm{reg}}(g)$的迹。
2. $r^2 s$在$D_4$的上述表示中对应哪个矩阵？它保持哪条直线？
3. 求$S_5$的标准表示的次数，并给出一组基。
:::
