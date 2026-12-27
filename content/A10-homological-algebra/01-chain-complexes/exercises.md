---
title: 练习
---

::: exercise exr:chcx-small {level=1}
设$C$在度$0, 1, 2$上为$\mathbb{Z} \to \mathbb{Z}^2 \to \mathbb{Z}$，且$d(n) = (2n, 0)$、$d(u, v) = 3v$。验证$d^2 = 0$，并求其上同调。
:::

::: exercise exr:chcx-euler {level=1}
一个向量空间复形在度$0, 1, 2, 3$上的维数为$2, 5, 4, 1$，其余为$0$。其上同调满足$\dim H^0 = 1$和$H^2 = H^3 = 0$。求$\dim H^1$及三个微分的秩。
:::

::: exercise exr:chcx-shift-write {level=1}
设$C$为$C^0 \xrightarrow{d^0} C^1 \xrightarrow{d^1} C^2$，其余为$0$。写出$C[1]$、$C[-1]$和$C[2]$，注明各项次数和映射的符号。
:::

::: exercise exr:chcx-vector-square {level=1}
设$k$是域，$\alpha, \beta \in k$。设当$p, q \in \{0, 1\}$时$C^{p,q} = k$，否则为$0$，所有$d_I = \alpha$和$d_{II} = \beta$都在方块内部。写出$\operatorname{Tot}(C)$，并证明它无环当且仅当$(\alpha, \beta) \neq (0, 0)$。
:::

::: exercise exr:chcx-homotopy-cohomology {level=2}
在任意阿贝尔范畴中证明@prop:chcx-homotopy-cohomology。（提示：把$f - g = ds + sd$与包含映射$Z^i(A) \to A^i$复合。）
:::

::: exercise exr:chcx-homotopy-equivalences {level=2}
设$f\colon A \to B$和$g\colon B \to C$为复形的态射。

1. 若$f$、$g$和$gf$中的两个是同伦等价，则第三个也是同伦等价。
2. 找出$f$和$g$，使得$gf = 1_A$和$f$不是同伦等价。
:::

::: exercise exr:chcx-vector-spaces {level=2}
设$C$是域上的向量空间复形。证明$C$在同伦范畴中同构于这样一个复形：它的各项为$H^i(C)$，所有微分都是$0$。由此推出：向量空间复形之间的拟同构是同伦等价。（提示：选取$C^i = B^i \oplus W^i \oplus L^i$，使得$Z^i = B^i \oplus W^i$。）
:::

::: exercise exr:chcx-bounded-projective {level=2}
设$C$是投射模的无环复形（@def:proj-projective），且对所有$i > n$都有$C^i = 0$。用递降归纳法证明：每个$Z^i(C)$都是投射模，每个序列$0 \to Z^i(C) \to C^i \to Z^{i+1}(C) \to 0$都分裂。由@exr:chcx-split推出$C$是可缩的。
:::

::: exercise exr:chcx-signs {level=2}
检验$d^2 = 0$在 Hom 复形（@eq:chcx-hom-complex）中成立，在张量积（@eq:chcx-tensor）中也成立。
:::

::: exercise exr:chcx-swap {level=2}
设$R$可交换，$A$和$B$是$R$-模复形。证明：对$a \in A^i$和$b \in B^j$，$a \otimes b \mapsto (-1)^{ij}\, b \otimes a$是复形$A \otimes_R B \to B \otimes_R A$的同构。去掉符号后的映射还是复形的态射吗？
:::

::: exercise exr:chcx-split {level=3}
设$C$是阿贝尔范畴中的复形。证明$C$可缩当且仅当它无环，且每个包含映射$Z^i(C) \to C^i$都有收缩$C^i \to Z^i(C)$。
:::

::: exercise exr:chcx-dual-snake {level=3}
在$\mathcal{A}^{\mathrm{op}}$中读@eq:chcx-snake-diagram。它又是@thm:chcx-snake中的图，其连接态射$\delta'$是$\mathcal{A}$中的态射$\ker c \to \operatorname{coker} a$。证明$\delta' = \delta$，不含符号。（提示：写出@eq:chcx-snake-rule的对偶，其中$m\colon \operatorname{coker} a \to T$是单态射，并计算$m \delta p$。）
:::

::: exercise exr:chcx-two-totals {level=3}
设$k$为域。令$C^{-i,i} = k$（$i \geq 1$时），$C^{-i,i+1} = k$（$i \geq 0$时），其他情形令$C^{p,q} = 0$。设$d_I$和$d_{II}$为$k$的恒等映射，只要两端都是$k$。

1. 画出$C$，并检验所有行都是正合的。
2. 证明$\operatorname{Tot}^{\Pi}(C)$是无环的。
3. 证明$H^1(\operatorname{Tot}^{\oplus}(C)) \cong k$。@thm:chcx-acyclic-rows的证明在何处失效？
:::

::: exercise exr:chcx-keeps-qis {level=3}
设$F\colon \mathcal{A} \to \mathcal{B}$是两个阿贝尔范畴之间的加法函子，且$F$将准同构映为准同构。证明$F$是精确的。
:::

::: exercise exr:chcx-total-rank {level=4 source=walker2017}
设$k$为一个域，$R = k[x_1, \dots, x_d]$。设$C$是有限秩的有界复形自由$R$-模，其上同调非零且在$k$上的维数有限。$C$的总秩是其各项秩的和。

1. 设$K_j$在度$0$和$1$中等于$R \xrightarrow{x_j} R$。证明$K_1 \otimes_R \cdots \otimes_R K_d$的总秩为$2^d$，且在一维中上同调为$k$。（提示：使用@cor:chcx-rows-qis。）
2. 当$d \geq 1$成立时，每一个这样的$C$的总秩都是偶数。（提示：与域的分式场张量乘。）因此它至少为$2$，这解决了情况$d = 1$。
3. 项目。总秩是否至少为$2^d$？阅读@walker2017对模的分解所证明的内容，以及@iyengarwalker2018对复形所构造的内容，并在保留所有假设条件下，陈述这两个结果。
:::

::: exercise exr:chcx-complexity {level=4 source=dumasheckenbachsaunderswelker2003}
项目@alg:chcx-cohomology需要对拓扑中那些规模较大且大部分元素为零的矩阵求Smith标准形。

1. 取由$\{0, \dots, n\}$的所有非空子集构成的复形，每个子集至多含$k + 1$个元素，边界映射带交错符号。对不断增大的$n$和$k$运行该程序，记录所用时间和消元过程中最大元素的大小。
2. 改用若干个素数模意义下的秩来计算。它们决定了什么？仍有哪些问题未解决？
3. 阅读@dumasheckenbachsaunderswelker2003并将其方法与你的方法进行比较。
:::

::: exercise exr:chcx-compute-derivative {level=2 compute=true}
设$p$为素数，$N \geq 1$。导数将$\mathbb{F}_p$上次数不超过$N$的多项式映射到形式为$g\,dx$的表达式，其中$\deg g \leq N - 1$。编写一个程序，根据模$p$下的矩阵秩求出$\dim H^0$和$\dim H^1$。列出$p = 2, 3, 5$和$N \leq 20$的数值，猜测一个公式，并证明它。
:::

::: exercise exr:chcx-lean-homotopy {level=2 lean=true}
Mathlib 中有复形态射的结构`Homotopy f g`。证明同伦的态射在（上）同调上相等。

```lean
import Mathlib

open CategoryTheory

example {V : Type*} [Category V] [Abelian V] {A B : CochainComplex V ℤ}
    (f g : A ⟶ B) (h : Homotopy f g) (i : ℤ) :
    HomologicalComplex.homologyMap f i = HomologicalComplex.homologyMap g i := by
  sorry
```
:::

::: lean exr:chcx-lean-homotopy
:::
