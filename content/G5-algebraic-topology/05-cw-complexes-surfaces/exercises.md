---
title: 练习
---

::: exercise exr:cw-product-cells {level=1}
给第一个圆赋予$m$个顶点和$m$条边的结构，给第二个圆赋予$n$个顶点和$n$条边的结构。$S^1 \times S^1$上的乘积结构有多少个各维胞？检验交错计数为$0$。$m$和$n$取哪些值时，这个结构是@fig:cw-skeleta的结构？
:::

::: exercise exr:cw-genus-two-word {level=1}
用@prop:cw-sum-words写出八边形对应曲面$M_2$的一个词。用@alg:cw-word检验八个顶点都在同一个类中，并且$\chi = -2$。然后用@prop:cw-presentation写出$\pi_1(M_2)$的一个表示。
:::

::: exercise exr:cw-rp2-cells {level=1}
给$\mathbb{R}P^2$赋予@prop:cw-projective的结构。把它的三个胞描述为$\mathbb{R}^3$中过原点的直线的集合。用$[\cos \theta, \sin \theta] \mapsto e^{2 i \theta}$把$\mathbb{R}P^1$与$S^1$对应起来，并把$2$维胞的粘贴映射写成映射$S^1 \to S^1$。由@prop:cw-presentation求出$\pi_1(\mathbb{R}P^2)$。
:::

::: exercise exr:cw-lean-closed-cell {level=1 lean=true}
在Lean中证明：每个CW复形的闭细胞都是紧致的。在Mathlib中，CW复形是一个集合`C`，配备一个实例`CWComplex C`。类型`cell C n`索引其$n$-维细胞，而`closedCell n i`是细胞`i`的闭细胞。

```lean
import Mathlib.Topology.CWComplex.Classical.Basic

open Topology RelCWComplex

example {X : Type*} [TopologicalSpace X] (C : Set X) [CWComplex C] (n : ℕ) (i : cell C n) :
    IsCompact (closedCell n i) := by
  sorry
```
:::

::: exercise exr:cw-sphere-word {level=2}
以单词$a a^{-1}$的多边形作为闭合盘$D^2$，其顶点为$1$和$-1$，因此粘合将$z$与$\bar{z}$在$z \in S^1$处识别。对于$(x, y) \in D^2$，令$\rho = \sqrt{1 - x^2}$，并令
$$ f(x, y) = \bigl( x, \ \rho \cos(\pi y / \rho), \ \rho \sin(\pi y / \rho) \bigr) \quad (\rho > 0) , \qquad f(\pm 1, 0) = (\pm 1, 0, 0) . $$
证明$f$是映射到$S^2$的连续满射，且恰好将$S^1$中的点$z$与$\bar{z}$粘合在一起。由此得出$X_{a a^{-1}} \cong S^2$。
:::

::: exercise exr:cw-cpn-cells {level=2}
证明映射$\mathbb{C}P^1 \to S^2 \subseteq \mathbb{C} \times \mathbb{R}$由
$$ [z_0, z_1] \mapsto \frac{\bigl( 2 z_0 \bar{z}_1, \ |z_0|^2 - |z_1|^2 \bigr)}{|z_0|^2 + |z_1|^2} $$
是良定义的且为同胚。将@prop:cw-projective中$\mathbb{C}P^2$的$4$-胞的附着映射写成映射$S^3 \to S^2$，并验证它是满射。
:::

::: exercise exr:cw-s-infinity {level=2}
本题给出另一个证明：$S^\infty$是合同的。

1. 使用@thm:cw-compact-finite证明$S^\infty$中的每一个环都位于某个$S^n$内。推得$S^\infty$是单连通的。
2. 设 $O(x) = (0, x_1, 0, x_2, 0, x_3, \ldots)$。证明当 $x \in S^\infty$ 和 $t \in I$ 时，有 $(1 - t) x + t O(x) \neq 0$，且 $\cos(\pi t / 2) O(x) + \sin(\pi t / 2) e_1$ 是一个单位向量。
3. 利用这两个公式构造$S^\infty$的收缩，并像@prop:cw-s-infinity的证明一样检验其连续性。
:::

::: exercise exr:cw-name-words {level=2}
求 $V$、$\chi$，并用手计算单词 $a b c d a^{-1} b^{-1} c^{-1} d^{-1}$、$a b c a^{-1} c b$ 和 $a b a c b c$ 与 @alg:cw-word 的词性类型。用 @thm:cw-classification 命名它们的表面。然后使用 `examples/G5/surfaces/surfaces.go` 的函数 `Classify` 验证答案。
:::

::: exercise exr:cw-rpn-subcomplexes {level=2}
找出所有具有$\mathbb{R}P^n$结构的@prop:cw-projective型子复流形。然后找出所有具有每维两个胞的$S^n$型子复流形，并统计其数量。
:::

::: exercise exr:cw-compute-words {level=2 compute=true}
使用函数`NormalForm`和`Words`的`examples/G5/surfaces/surfaces.go`。

1. 打印`NormalForm`对@exr:cw-name-words的三个词以及@exr:cw-reduce-by-hand的一个词的步骤。
2. 对于$n \le 4$，按字母顺序首次出现的字母以指数$+1$出现的$n$对单词，按其表面形式排序。
3. 球的计数为 $1, 2, 5, 14$。证明列表中$S^2$的词是那些没有两对交叉的可定向词。若一个词具有形式$a \ldots b \ldots a^{-1} \ldots b^{-1}$，则两对$a$和$b$相交。
:::

::: exercise exr:cw-earring {level=2}
设$C_n$是以$\mathbb{R}^2$中的点$(1/n, 0)$为圆心、半径为$1/n$的圆，并令$H = \bigcup_{n \ge 1} C_n$。这就是夏威夷耳环。证明$H \setminus \{ 0 \}$有无穷多个连通分支。证明有限CW复形去掉一个点后只有有限多个连通分支。由@thm:cw-compact-finite推得$H$不同胚于CW复形。
:::

::: exercise exr:cw-hep-deformation {level=3}
设$A$是CW复形$X$的一个子复形，且$R = X \times \{ 0 \} \cup A \times I$。证明$R$是$X \times I$的变形退化。首先证明$D^n \times \{ 0 \} \cup S^{n-1} \times I$是$D^n \times I$的变形退化，通过直线同伦到$r$这个@thm:htpy-disc-hep的退化。然后对$n$-胞腔在时间区间$[2^{-n-1}, 2^{-n}]$内进行变形。
:::

::: exercise exr:cw-reduce-by-hand {level=3}
设 $w = a b a^{-1} c b^{-1} c^{-1}$。求其顶点的类。将 $w$通过证明 @thm:cw-classification的步骤化为标准形式。对每一步变换，注明该步骤及所使用的 @lem:cw-moves的部分。
:::

::: exercise exr:cw-step-four {level=3}
本题完成@thm:cw-classification证明的第4步。设$w$是包含$V = 1$的词，其中每个扭对都是块$x x$。设$a$是未被包含在块$c d c^{-1} d^{-1}$中的非扭对，并写作$w = a P a^{-1} Q$。

1. 证明每一个$w$块都位于$P$内或位于$Q$内。
2. 假设没有一对同时包含$P$的一条边和$Q$的一条边。证明从$a$的终点到$a^{-1}$的起点的顶点构成的类的并集遗漏了$a$的起点。推导出存在步骤4中所述的对$b$。
3. 证明手柄移动保持$V = 1$以及所有块，并且第4步最多经过$E / 2$次手柄移动即可结束。
4. 对单词$x x a b c d a^{-1} b^{-1} c^{-1} d^{-1}$应用步骤4和5，并用$\chi$检验结果。
:::

::: exercise exr:cw-klein-diagonal {level=3}
将$K$的正方形$a b a b^{-1}$沿从第一个$a$的起点到$b$的终点的对角线$c$剪开。翻转其中一个三角形，并沿$a$把它们粘合，并令@lem:cw-cut-paste。证明所得结果是形如$x x y y$的词。由@prop:cw-sum-words推得@prop:cw-klein-rp2。
:::

::: exercise exr:cw-handle-crosscap {level=3}
1. 使用@prop:cw-three-crosscaps和@prop:cw-sum-words证明$M_g \# \mathbb{R}P^2 \cong N_{2g+1}$对$g \ge 1$成立。
2. 推导出 $M_g \# N_h \cong N_{2g+h}$ 对于 $g, h \ge 1$。
3. 用$\chi$和@thm:cw-classification检验第2部分的答案。
:::

::: exercise exr:cw-dehn1907 {level=4 source=dehn1907}
Dehn和Heegaard@dehn1907通过切割与粘贴，把曲面的多边形化为标准形式。非可定向曲面的标准形式用一个或两个扭结块来表示柄。令$H_g$表示词$c_1 d_1 c_1^{-1} d_1^{-1} \cdots c_g d_g c_g^{-1} d_g^{-1}$。

1. 证明每个$N_h$都与$X_{x x H_g}$和$X_{x x y y H_g}$（其中$g \ge 0$）这两种曲面中的恰好一个同胚。
2. 从这些词中求出这些曲面的$\pi_1$，并证明从关系式中可以看出其阿贝尔化。
3. 证明当$g \ge 1$时，$X_{x x y y H_g} \cong K \# M_g$。
:::

::: exercise exr:cw-brahana1921 {level=4 source=brahana1921}
Brahana@brahana1921给出了第一个完整证明：每个多边形词都可化为标准形式。他从一个被分割成三角形的曲面出发。设$W$是由长度为$3$的$F$个词组成的族，其曲面是连通的。

1. 证明这些三角形可以排序，使得除第一个外的每个三角形都有一条边与前面某个三角形的一条边粘合。
2. 按此顺序粘合它们。证明结果是一个长度为$F + 2$的词。
3. 证明这个词的顶点类数$V$与$W$的相同，并验证其$\chi$等于$\chi(W)$。
4. 对于@fig:cw-triangulation的三角剖分，这个词有多长？你得到的是哪个曲面？
:::
