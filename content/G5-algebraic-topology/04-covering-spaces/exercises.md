---
title: 练习
---

::: exercise exr:covr-square-map {level=1}
设$p_2(z) = z^2$是单位圆$S^1 \subseteq \mathbb{C}$上的映射。对于$w \in S^1$，证明$U = S^1 \setminus \{ -w \}$是均匀覆叠的，并写出它的两个分支以及每个分支上$p_2$的逆映射。然后求出$1$上环$\omega_1$和$\omega_2$的提升，并指出其中哪一个是环。
:::

::: exercise exr:covr-deck-line {level=1}
设$\varphi$是$p \colon \mathbb{R} \to S^1$的一个覆叠变换。证明对每个$x$，$\varphi(x) - x$都是整数，并且与$x$无关。由此得出$\operatorname{Deck}(\mathbb{R}) \cong \mathbb{Z}$，并验证@thm:covr-deck-group的同构把次数为$n$的类映成平移$n$。
:::

::: exercise exr:covr-torus-six {level=1}
设$f \colon T^2 \to T^2$是由$(x, y) \mapsto (2 x, 3 y)$在$T^2 = \mathbb{R}^2 / \mathbb{Z}^2$上诱导出的映射。证明$f$是良定义的，并列出$(0, 0)$的类所对应的纤维中的点。证明$f$是覆叠映射，有$6$个分支。计算$f_* \colon \mathbb{Z}^2 \to \mathbb{Z}^2$并验证@prop:covr-sheets。
:::

::: exercise exr:covr-lean-line {level=1 lean=true}
在Lean中证明映射$\mathbb{R} \to \mathbb{R} / \mathbb{Z}$是覆叠映射。在Mathlib中，`AddCircle (1 : ℝ)`是$\mathbb{R}$对子群$\mathbb{Z}$的商，强制转换`(↑)`是商映射，而`IsCoveringMap`就是@def:covr-covering。

```lean
import Mathlib.Topology.Covering.AddCircle
import Mathlib.Topology.Instances.AddCircle.Real

example : IsCoveringMap ((↑) : ℝ → AddCircle (1 : ℝ)) := by
  sorry
```
:::

::: exercise exr:covr-simply-connected-trivial {level=2}
设$X$是单连通且局部路径连通的，设$p \colon \tilde{X} \to X$是覆叠映射。证明$\tilde{X}$的每个路径分支都是开集，并且$p$把它同胚地映到$X$上。由此得出$\tilde{X}$同构于平凡覆叠$X \times D \to X$，其中$D$是离散的。
:::

::: exercise exr:covr-rpn-torus {level=2}
设$n \ge 2$。证明每个映射$\mathbb{R}P^n \to S^1 \times S^1$都是零伦的。然后找出一个不是零伦的映射$S^1 \times S^1 \to \mathbb{R}P^2$，并证明它不是。
:::

::: exercise exr:covr-seven-covers {level=2}
利用@cor:covr-permutations，按置换对$(\sigma, \tau)$对$\{ 1, 2, 3 \}$的置换，在同构意义下列出图八（8字形）的所有连通$3$重覆叠空间。证明一共有七个。哪些是正规的？对每一个，给出$F_2$中与它对应的子群在共轭类中的子群个数，并验证这些数之和等于$13$。
:::

::: exercise exr:covr-lens-higher {level=2}
设$n \ge 2$，$m \ge 2$，并设$r_1, \dots, r_n$都是与$m$互素的整数。设$\mathbb{Z}/m$通过$k \cdot (z_1, \dots, z_n) = (\zeta^{k r_1} z_1, \dots, \zeta^{k r_n} z_n)$作用于$S^{2n - 1} \subseteq \mathbb{C}^n$，其中$\zeta = e^{2 \pi i / m}$。证明轨道空间的基本群是$\mathbb{Z}/m$。它有多少个路径连通的覆叠空间（在同构意义下）？
:::

::: exercise exr:covr-torus-klein {level=2}
设$G$是@ex:covr-klein的群。证明映射$a^m b^{2 k}$是沿向量$(m, 2 k)$的平移，并且它们构成$G$中指数为$2$的正规子群$G_0$。证明$\mathbb{R}^2 / G_0$是环面，且诱导映射$\mathbb{R}^2 / G_0 \to \mathbb{R}^2 / G$是$2$重覆叠映射。它对应$\pi_1(K)$的哪个子群？
:::

::: exercise exr:covr-sheets-divide {level=2}
设$X$是路径连通且局部路径连通的。设$p \colon \tilde{X} \to X$和$p' \colon \tilde{X}' \to X$是覆盖映射，其中$\tilde{X}$和$\tilde{X}'$是路径连通的，且$r \colon \tilde{X} \to \tilde{X}'$是满足$p' \circ r = p$的映射。命题@thm:covr-universal的证明末尾表明$r$是满射且是覆盖映射。设$p$有$n$个片，其中$n$是有限的。证明$p'$有有限个片数$m$，且$r$有$n / m$个片。然后找出所有满足$r$的映射，对$p(z) = z^6$和$p'(z) = z^2$在圆上的情形。
:::

::: exercise exr:covr-warsaw {level=3}
设$Y \subseteq \mathbb{R}^2$为华沙圈：闭的拓扑学家的正弦曲线$\{ (x, \sin(1/x)) : 0 < x \le 1 \} \cup (\{ 0 \} \times [-1, 1])$，加上一条从$(1, \sin 1)$到$(0, -1)$的、位于其外侧的弧。

1. 证明$Y$是路径连通的，但不是局部路径连通的。
2. 证明$\pi_1(Y)$是平凡的。
3. 找出一个不能提升到$\mathbb{R}$的映射$f \colon Y \to S^1$，并说明@thm:covr-lifting-criterion的证明中哪一步不成立。
:::

::: exercise exr:covr-orbit-plane {level=3}
设$\mathbb{Z}$按$n \cdot (x, y) = (2^n x, 2^{-n} y)$作用于$Y = \mathbb{R}^2 \setminus \{ 0 \}$。证明这是覆叠空间作用。利用$(1, 0)$和$(0, 1)$的像，证明轨道空间$Y / \mathbb{Z}$不是豪斯多夫的。求$\pi_1(Y / \mathbb{Z}) / q_* \pi_1(Y)$。
:::

::: exercise exr:covr-earring-bouquet {level=3}
设$B = \bigvee_{n \ge 1} S^1$是@def:svk-bouquet中可数多个圆构成的花束，赋予图的拓扑，并设$W$为夏威夷耳环。证明$B$是半局部单连通的，但不是紧的。证明把第$n$个圆映到$C_n$的映射$B \to W$是连续双射，但不是同胚。
:::

::: exercise exr:covr-rank-covers {level=3}
设$X$是连通的有限图，有$V$个顶点和$E$条边，并设$p \colon \tilde{X} \to X$是连通的$n$重覆叠空间。证明$\tilde{X}$是图，有$n V$个顶点和$n E$条边，其边是$X$的边的提升。由@cor:svk-graph-rank推出：秩为$r$的自由群中指数为$n$的子群是秩为$n (r - 1) + 1$的自由群。对于哪些$s$，$F_3$有指数有限的子群是秩为$s$的自由群？
:::

::: exercise exr:covr-hall-general {level=4 source=hall1949}
设$s_n(F_k)$表示秩为$k \ge 1$的自由群$F_k$中指数为$n$的子群个数。

1. 证明$s_n(F_k) = n (n!)^{k - 1} - \sum_{j = 1}^{n - 1} ((n - j)!)^{k - 1} s_j(F_k)$，并验证它给出$s_n(F_1) = 1$。
2. 证明当$n \to \infty$时，$s_n(F_k) / (n (n!)^{k - 1}) \to 1$，其中$k \ge 2$。
:::

::: exercise exr:covr-stallings-howson {level=4 source=stallings1983}
设$H$和$J$是$F_k$的有限生成子群，折叠图$\Gamma_H$和$\Gamma_J$来自@alg:covr-fold。设$\Gamma$为标号图，其顶点为对$(u, v)$，其中$u$是$\Gamma_H$的顶点，$v$是$\Gamma_J$的顶点。当$\Gamma_H$有一条从$u$到$u'$的、标号为$x$的箭头，并且$\Gamma_J$也有一条从$v$到$v'$的箭头时，图中有一条从$(u, v)$到$(u', v')$的标号为$x$的箭头。

1. 证明$\Gamma$是折叠的，并且一个约化词从$\Gamma$中的基点读出闭路径，当且仅当它属于$H \cap J$。
2. 由此推出$H \cap J$是有限生成的（Howson定理）。
3. 通过向$\Gamma_H$添加箭头直到它成为覆叠图，证明$H$是$F_k$的某个有限指数子群的自由因子（Marshall Hall定理）。
:::

::: exercise exr:covr-hall-compute {level=2 compute=true}
使用 Go 包`covers`中的函数`HallCounts`、`TransitivePairs`和`CoverClasses`。对$n \le 10$计算$s_n$，对$n \le 5$计算$t_n$和$c_n$。验证$t_n = (n - 1)! \, s_n$。对$n = 2, 3, 4$，比较$c_n$与指数为$n$的子群个数，并解释为什么$c_n \le s_n$。
:::

::: exercise exr:covr-fold-compute {level=2 compute=true}
使用 Go 包`covers`中的函数`Fold`，其中`A`和`B`分别对应$a^{-1}$和$b^{-1}$。折叠$F_2$的子群$\langle a^2, b^2, a b \rangle$、$\langle a b a^{-1}, b \rangle$和$\langle a^3, b, a b a^{-1}, a^2 b a^{-2} \rangle$。对每个子群，判断它是否具有有限指数；若具有，给出该指数；并检验$a b a b$是否属于它。
:::
