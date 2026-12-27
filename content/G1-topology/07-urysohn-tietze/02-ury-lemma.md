---
title: 乌雷松引理
---

正常空间每次提供一个开集：由@prop:sax-regular-nbhd的第2部分可知，一个闭集$F$位于开集$W$内，存在一个开集$V$满足$F \subseteq V \subseteq \overline{V} \subseteq W$。我们依次对每个二进有理数使用这一步骤。

::: theorem thm:ury-urysohn (乌雷松引理)
设$A$和$B$是正常空间$X$中的两个不相交的闭集。则存在一个连续函数$f \colon X \to [0, 1]$，在$A$上取值为$f = 0$，在$B$上取值为$f = 1$。
:::

::: proof
设$D_n$为包含$k/2^n$且具有$0 \le k \le 2^n$的数的集合，$D$是$D_n$的并集。我们为$r \in D_0$选取开集$U_r$，然后为$r \in D_1$选取，依此类推，
$$ A \subseteq U_0, \qquad U_1 = X \setminus B, \qquad \overline{U_r} \subseteq U_s \quad \text{for } r < s . $$
对于$D_0 = \{ 0, 1 \}$，放入$U_1 = X \setminus B$。它是一个开集且包含闭集$A$，因此上述步骤得到一个开集$U_0$，满足$A \subseteq U_0 \subseteq \overline{U_0} \subseteq U_1$。

假设$D_{n-1}$中的集合已经选好。$D_n$的一个新点形如$r = (2k + 1)/2^n$，它位于$D_{n-1}$中两个相邻的$r^- = k/2^{n-1}$和$r^+ = (k + 1)/2^{n-1}$之间。闭集$\overline{U_{r^-}}$包含于开集$U_{r^+}$，因此这一步给出一个开集$U_r$，满足
$$ \overline{U_{r^-}} \subseteq U_r \subseteq \overline{U_r} \subseteq U_{r^+} . $$
现在$\overline{U_r} \subseteq U_s$对$D_n$中的每一对相邻元素$r < s$成立。对于$D_n$中的任意元素$r < s$，设$r$的右邻为$r'$。则$\overline{U_r} \subseteq U_{r'}$，且$U_{r'} \subseteq U_s$，因为集合沿$D_n$扩展。因此该条件对$D_n$中的所有元素对成立。

$(U_r)_{r \in D}$满足@lem:ury-family的条件，因此引理中的函数$f$连续。在$A \subseteq U_0$上，有$f \le 0$，所以$f = 0$。$B$中的点不在$U_1$中，所以在那里$f \ge 1$，并且$f = 1$。
:::

::: lean thm:ury-urysohn
:::

证明在每一步都做出一个选择，总共做出可数多个选择。@fig:ury-dyadic展示了平面上两个圆盘在第一步和第三步之后的集合情况。

::: figure fig:ury-dyadic {fig=g1-ury-dyadic width=0.95}
两个圆盘$A$和$B$的证明中的开集$U_r$。(a) 第一步之后：$U_0$围绕$A$，$U_{1/2}$是左半平面，并且$U_1 = X \setminus B$。(b) 第三步之后：分母为$8$的九个集合，最后一步的集合用虚线表示。每条曲线围出一个集合，它包含其内部集合的闭包。为了作图，这些集合是@sec:ury-metric的度量函数的水平集。
:::

乌雷松引理给出的函数是$A$和$B$的一个*乌雷松函数*。它远非唯一。当$X$是度量空间时，@prop:mcont-urysohn中的函数就是这样一个函数，@fig:ury-surface显示了它在平面上的图像。我们不能总是要求$f^{-1}(0) = A$精确成立：如果它成立，那么$A$是开集$f^{-1}([0, 1/n))$的交集，而闭集未必是可数多个开集的交集。

::: figure fig:ury-surface {fig=g1-ury-surface width=0.9}
两个圆盘@fig:ury-dyadic的乌雷松函数$d(x, A)/(d(x, A) + d(x, B))$的图像，作为平面上的一个曲面。它在$A$上方高度为$0$，在$B$上方高度为$1$。曲面上的三条曲线位于@fig:ury-dyadic的$U_{1/4}$、$U_{1/2}$和$U_{3/4}$的边沿上方。
:::

这个引理有逆命题，所以乌雷松函数的存在是正规性的另一种形式。

::: proposition prop:ury-converse (函数赋予正常性)
设$X$为一个$T_1$空间，其中任意两个不相交的闭集$A$和$B$存在一个连续函数$f \colon X \to [0, 1]$，在$f = 0$上取值为$A$，在$f = 1$上取值为$B$。则$X$是正常的。
:::

::: lean prop:ury-converse
:::

证明很短，@exr:ury-converse-proof需要它。

## 网格上的构造

如果空间是像素网格，这个证明可以在计算机上运行。当两个像素在每个坐标上相差至多$1$时，它们是邻居。集合的闭包会加入其像素的邻居；当$P$的闭包包含于$Q$中时，$P$就完全位于$Q$内部。这是$\overline{U_r} \subseteq U_s$的网格形式。在正规性这一步，程序选取离$P$比离$Q$的补集更近的像素，即网格上@cor:mcont-closed-sets的集合$\{ g < \tfrac12 \}$。

::: algorithm alg:ury-dyadic (在网格上的二进制构造)
1. 给定像素集合$A$和$B$以及一个深度$n$
2. $U_0 \gets$$A$的闭包；$U_{2^n} \gets$$B$的补集
3. 对于$k = 1$到$n$，有$s = 2^{n-k}$
4. | 对$s$的每个小于$2^n$的奇数倍$i$
5. || $U_i \gets$离$U_{i-s}$比离$U_{i+s}$的补集更近的像素
6. | | 若$U_{i-s}$未完全位于$U_i$内，或$U_i$未完全位于$U_{i+s}$内：失败
7. 返回$f(x) = i/2^n$，其中$i$是满足$x \in U_i$的最小者；若不存在，则返回$f(x) = 1$。
:::

这里$U_i$表示二进有理数集合$i/2^n$。Go 包的循环是：

```go file=examples/G1/urysohn/urysohn.go region=dyadic
for k := 1; k <= n; k++ {
    step := m >> k // the new sets have odd multiples of step
    for i := step; i < m; i += 2 * step {
        u[i], ok = g.Between(u[i-step], u[i+step])
        if !ok {
            return nil, nil, fmt.Errorf("depth %d is too fine for the grid", k)
        }
    }
}
```

输出的函数具有网格形式的连续性。如果$x \in U_i$，且$y$是$x$的邻居，则$y \in \overline{U_i} \subseteq U_{i+1}$。所以两个邻居的值之差至多一步$1/2^n$，包的测试会检查这一点。@fig:ury-opening显示了深度$3$的结果。在这个网格上，构造到深度$4$都成立，但在深度$5$时失败，因为两个集合之间的间隙变得太窄，无法在它们之间放入一个集合。在正规空间中这永远不会发生，因为正规性在每一步都为新集合留出空间。

::: check chk:ury-lemma
1. 在证明中，第二步选择哪些集合用于$D_2$？
2. 设 $X = [0, 3]$，$A = [0, 1]$ 和 $B = [2, 3]$。给出开集 $U_r$、$r \in D$，使其满足证明中的条件，并定义它们所确定的函数。
3. 在有限网格上，为何当$n$很大时，@alg:ury-dyadic必定失效？
:::
