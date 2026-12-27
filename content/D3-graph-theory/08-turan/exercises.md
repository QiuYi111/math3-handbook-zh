---
title: 练习
---

::: exercise exr:tur-small {level=1 compute=true}
计算$2 \le r \le 4$和$1 \le n \le 8$时的$t_r(n)$。用`examples/D3/extremal`中的`TuranEdges`核对自己的表格。
:::

::: exercise exr:tur-saturated {level=1}
设$n \ge r$。证明向$T_r(n)$中添加任意一条边都会产生一个$K_{r+1}$。
:::

::: exercise exr:tur-path-caro-wei {level=1 compute=true}
计算路径$P_n$（$n \ge 2$个顶点）的 Caro–Wei 界，并与$\alpha(P_n)$比较。用`CaroWeiBound`在$n = 8$时检验这个界。
:::

::: exercise exr:tur-triangle-count {level=2}
设$n$为偶数。向$K_{n/2, n/2}$添加一条边。证明新图恰好有$n/2$个三角形，并与@prop:tur-triangle-count比较。
:::

::: exercise exr:tur-path-p4 {level=2}
求路径$P_4$（4 个顶点，$n \ge 3$）的$\operatorname{ex}(n, P_4)$。描述极值图。
:::

::: exercise exr:tur-mantel-cs {level=2}
设图$G$不含三角形，有$n^2/4$条边，且$n$为偶数。利用@eq:tur-cs-degrees和$\deg u + \deg v \le n$的取等条件，证明$G$是$\frac{n}{2}$-正则的，且$G = K_{n/2, n/2}$。
:::

::: exercise exr:tur-caro-wei-equality {level=2}
证明@thm:tur-caro-wei中等号成立当且仅当$G$是若干个无公共顶点的完全图的并。
:::

::: exercise exr:tur-turan-unique {level=3}
对$n$用归纳法证明@thm:tur-turan-unique。仿照@thm:tur-turan的证明中的取等情形。
:::

::: exercise exr:tur-motzkin-straus {level=3}
证明@thm:tur-motzkin-straus的上界。取$f$在$\Delta$上的具有最少非零项的最大点$x$。通过在支持集内两个不相邻的顶点之间转移权重，证明其支持集构成一个团。然后在支持集上应用柯西-施瓦茨不等式。
:::

::: exercise exr:tur-odd-girth {level=3}
设$k \ge 2$，设$G$是$n$个顶点、不含长度小于$2k + 1$的奇圈的图。证明由$\delta(G) > \frac{2n}{2k + 1}$可推出$G$是二部图。并说明$C_{2k+1}$的膨胀使该界达到紧。
:::

::: exercise exr:tur-polarity {level=3}
证明@thm:tur-polarity的第 1 部分。说明满足$x \cdot z = 0$的向量$z$组成$p + 1$个点，并通过统计$x_1^2 + x_2^2 + x_3^2 = 0$的解来数出绝对点的个数。可以用到：该方程在$\mathbb{F}_p^3$中恰有$p^2$个解。
:::

::: exercise exr:tur-reiman {level=3}
设$G$有$n$个顶点、$m$条边，且不含$C_4$。证明$\sum_v \binom{\deg v}{2} \le \binom{n}{2}$，并由此推出$m \le \frac{n}{4}\left(1 + \sqrt{4n - 3}\right)$。与$\operatorname{ER}_p$比较。
:::

::: exercise exr:tur-erdos-stone-paper {level=4}
阅读 Erdős 和 Stone [@erdosstone1946]。说明他们证明中所得到的部分大小作为 $n$的函数是多少，并解释其增长原因。
:::

::: exercise exr:tur-andrasfai-paper {level=4}
阅读 Andrásfai、Erdős 和 Sós [@andrasfai1974]。陈述他们关于$K_{r+1}$的定理，并描述说明该界是紧的图。
:::

::: exercise exr:tur-motzkin-straus-paper {level=4}
阅读 Motzkin 和 Straus [@motzkin1965]。将他们的证明与@exr:tur-motzkin-straus的证明比较，并查明他们关于取到最大值的点的说法。
:::

::: exercise exr:tur-kst-paper {level=4}
阅读 Kővári、Sós 和 Turán [@kovari1954]。陈述他们关于不含$s \times t$个全 1 块的$m \times n$的 0-1 矩阵中 1 的个数的界，并由它推出@thm:tur-kst。
:::
