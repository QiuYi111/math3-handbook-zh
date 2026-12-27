---
title: 练习
---

::: exercise exr:exsq-z3-exact {level=1}
证明$0 \to \mathbb{Z} \xrightarrow{f} \mathbb{Z} \xrightarrow{g} \mathbb{Z}/3 \to 0$在$f(n) = 3n$和$g(n) = n \bmod 3$下，在它的三个位置上都正合。它是否分裂？
:::

::: exercise exr:exsq-ker-coker {level=1}
让$A = \begin{pmatrix} 2 & 4 \\ 6 & 8 \end{pmatrix}$作用于$\mathbb{Z}^2$。

1. 求$\ker A$。
2. 求$A$的Smith标准形以及余核$\mathbb{Z}^2 / A\mathbb{Z}^2$。
3. 将余核的阶与$\det A$比较。
:::

::: exercise exr:exsq-alternating {level=1}
设$0 \to V_1 \to V_2 \to \cdots \to V_n \to 0$是有限维向量空间的正合序列。像@sec:exsq-diagrams那样把它切成短正合序列，并证明$\sum_i (-1)^i \dim V_i = 0$。
:::

::: exercise exr:exsq-commute {level=1}
设图中每一行都是$0 \to \mathbb{Z} \xrightarrow{2} \mathbb{Z} \to \mathbb{Z}/2 \to 0$，且竖直映射是在$\mathbb{Z}$上由$a(x) = \alpha x$和$b(x) = \beta x$给出的映射，以及某个$c: \mathbb{Z}/2 \to \mathbb{Z}/2$。对于哪些$\alpha$、$\beta$和$c$，该图可交换？
:::

::: exercise exr:exsq-homology-small {level=1}
求复形$0 \to \mathbb{Z}^2 \xrightarrow{d_1} \mathbb{Z}^2 \to 0$，其中$C_1 = C_0 = \mathbb{Z}^2$，以$d_1 = \begin{pmatrix} 1 & 2 \\ 3 & 4 \end{pmatrix}$为微分，求其同调。
:::

::: exercise exr:exsq-not-split {level=2}
设$k$是一个域，且$x$按$0$作用在$k$上。证明$0 \to k \xrightarrow{f} k[x]/(x^2) \xrightarrow{g} k \to 0$（其中$f(a) = ax$和$g(p) = p(0)$）是$k[x]$-模的短正合序列，且不分裂。它作为$k$-模的序列是否分裂？
:::

::: exercise exr:exsq-extension-pq {level=2}
设$p \neq q$为素数。证明$\mathbb{Z}/q$被$\mathbb{Z}/p$的每个扩张都分裂。（提示：在$1$上选取$e$，写出$qe = f(c)$，并用$f(a)$修正$e$，其中$qa = -c$在$\mathbb{Z}/p$中。）与@prop:exsq-zp-extensions比较。
:::

::: exercise exr:exsq-snake-three {level=2}
将蛇引理应用于在$0 \to \mathbb{Z} \xrightarrow{6} \mathbb{Z} \to \mathbb{Z}/6 \to 0$上的乘法$3$。找出六个项，$c$在$\mathbb{Z}/6$上的核，以及通过@sec:exsq-snake的四个步骤得到的$\delta(2)$。
:::

::: exercise exr:exsq-index-matrix {level=2}
求$A = \begin{pmatrix} 2 & 1 \\ 0 & 3 \end{pmatrix}$在$\mathbb{Z}^2$上的核、余核和指数。
:::

::: exercise exr:exsq-four-lemma {level=2}
看@thm:exsq-five的图。

1. 证明去掉$A_5$、$B_5$和$\varepsilon$后，第1部分成立：若四行正合，$\alpha$是满射，且$\beta$和$\delta$是单射，则$\gamma$是单射。
2. 陈述第2部分的孪生结果，去掉第一列。
3. 取第一行$0 \to \mathbb{Z} \xrightarrow{1} \mathbb{Z} \to 0$和最后一行$\mathbb{Z} \xrightarrow{1} \mathbb{Z} \xrightarrow{0} \mathbb{Z} \xrightarrow{1} \mathbb{Z}$，其中$\beta = 1$。证明该交换图迫使$\gamma = 0$成立。第1部分中哪个条件不成立？
:::

::: exercise exr:exsq-compute-homology {level=2 compute=true}
一个环面可以由一个顶点、三条边和两个二边形构成，一个射影平面可以由两个顶点、三条边和两个面构成。它们的边界矩阵是
$$ \text{torus: } d_1 = \begin{pmatrix} 0 & 0 & 0 \end{pmatrix}, \; d_2 = \begin{pmatrix} 1 & 1 \\ 1 & 1 \\ -1 & -1 \end{pmatrix}; \qquad \text{plane: } d_1 = \begin{pmatrix} -1 & 1 & 0 \\ 1 & -1 & 0 \end{pmatrix}, \; d_2 = \begin{pmatrix} 1 & 1 \\ 1 & 1 \\ -1 & 1 \end{pmatrix}. $$
验证$d_1 d_2 = 0$，并利用@prop:exsq-homology-smith求出每个复形的$H_0$、$H_1$和$H_2$。然后编写一个程序，或使用`examples/A6/exact`，计算任意此类复形的同调，并验证你的答案。
:::

::: exercise exr:exsq-lean-exact {level=2 lean=true}
在 Mathlib 中，`Function.Exact f g`表明`f`的值域是那些被`g`映到$0$的元素组成的集合。证明先乘以$3$再经过约化映射$\mathbb{Z} \to \mathbb{Z}/3$在中间项处正合。

```lean
example : Function.Exact (fun n : ℤ => 3 * n) (fun n : ℤ => (n : ZMod 3)) := by
  sorry
```

（提示：`ZMod.intCast_zmod_eq_zero_iff_dvd`将`(n : ZMod 3) = 0`转化为`(3 : ℤ) ∣ n`。）
:::

::: exercise exr:exsq-five-onto {level=3}
证明@thm:exsq-five的第2部分：如果$\beta$和$\delta$是满射，且$\varepsilon$是单射，则$\gamma$是满射。从$u \in B_3$和$g_3(u) = \delta(v)$出发，在@fig:exsq-five-chase的一份副本上逐步追出每一步。
:::

::: exercise exr:exsq-snake-ends {level=3}
完成@thm:exsq-snake的证明。证明@eq:exsq-snake在$\ker b$和$\operatorname{coker} b$处是精确的，当$f$是单射时$\ker a \to \ker b$也是单射，当$g'$是满射时$\operatorname{coker} b \to \operatorname{coker} c$也是满射。
:::

::: exercise exr:exsq-extensions-z4 {level=3}
将扩张$0 \to \mathbb{Z}/2 \to E \to \mathbb{Z}/4 \to 0$按等价关系分类。（提示：在$1$上选取$e$，并像@prop:exsq-zp-extensions的证明中那样写出$4e = f(c)$。）共有多少个等价类？哪些模$E$会出现？
:::

::: exercise exr:exsq-index-det {level=3}
设$A$为一个$n \times n$整数矩阵，具有$\det A \neq 0$。

1. 证明$A$在$\mathbb{Z}^n$上是单射，并且$|\mathbb{Z}^n / A\mathbb{Z}^n| = |\det A|$。（提示：使用Smith标准形$PAQ = D$。）
2. 由此推出$i(A) = |\det A|$。
3. 使用@thm:exsq-index-product来证明此类矩阵的$|\det AB| = |\det A| \, |\det B|$。
:::

::: exercise exr:exsq-three-by-three {level=4 source=maclane1963}
取一个九个模$A_j$、$B_j$、$C_j$（其中$j = 1, 2, 3$）的交换图，分为三行$A$、$B$和$C$，其中每一列$0 \to A_j \to B_j \to C_j \to 0$都是短正合的。

1. 假设行$B$和行$C$是短正合的。对由各列给出的从行$B$到行$C$的映射应用蛇引理，证明行$0 \to A_1 \to A_2 \to A_3 \to 0$正合。验证蛇序列中的映射就是行$A$中的映射。
2. 假设行$A$和行$B$是短正合的。通过追图证明行$C$是短正合的。
:::

::: exercise exr:exsq-mod-two {level=4 source=cartaneilenberg1956}
设$C$是自由$\mathbb{Z}$-模的复形，对阿贝尔群$M$，令$M[2]$为满足$2m = 0$的$m \in M$组成的集合。

1. 证明$0 \to C \xrightarrow{2} C \to C / 2C \to 0$是复形的短正合序列。
2. 利用@thm:exsq-long-exact得到正合序列$0 \to H_k(C) / 2H_k(C) \to H_k(C/2C) \to H_{k-1}(C)[2] \to 0$。
3. 对于@exr:exsq-compute-homology中的射影平面，推出$C/2C$中的$H_0$、$H_1$和$H_2$在$\mathbb{F}_2$上的维数都是$1$。通过$d_1$和$d_2$模$2$的秩来验证。
:::
