---
title: 练习
---

除非题目另有说明，$L$是定义在$\mathbb{C}$上的半单李代数，且模的维数有限。

::: exercise exr:ssla-parts {level=1}
求抽象的乔丹分解
$$ x = \begin{bmatrix} 3 & 1 & 0 \\ -1 & 1 & 0 \\ 0 & 0 & -4 \end{bmatrix} \in \mathfrak{sl}_3(\mathbb{C}) $$
以及$\operatorname{ad} x$的特征值。
:::

::: exercise exr:ssla-casimir-c2 {level=1}
用$\mathfrak{sl}_2$的基$e + f$、$h$、$e - f$，计算$\operatorname{tr}(xy)$在$\mathbb{C}^2$上的卡西米尔元。验证它等于$\tfrac32I$。
:::

::: exercise exr:ssla-line-e {level=1}
求$\mathbb{C}^2$分别作为$\mathbb{C}e$、$\mathfrak{b}_2$和$\mathfrak{sl}_2$的模时的所有子模。在每种情况下，哪些子模有补子模？
:::

::: exercise exr:ssla-cube {level=1}
把$V(1) \otimes V(1) \otimes V(1)$写成$\mathfrak{sl}_2$的模$V(m)$的直和。$ef + \tfrac12h^2 + fe$在它上面的特征值是什么？
:::

::: exercise exr:ssla-derivation-parts {level=2}
再证明@lem:ssla-derivation-parts。设$b : L \otimes L \to L$是满足$b(x \otimes y) = [x, y]$的线性映射。证明：$D$是导子，当且仅当$Db = bD'$成立，其中$D' = D \otimes 1 + 1 \otimes D$。求$D'$的各个部分。
:::

::: exercise exr:ssla-casimir-commutes {level=2}
再证明@prop:ssla-casimir-commutes。设$\beta$是域$k$上李代数$L$上的非退化、对称且不变的双线性形式。使用将$u \otimes v$映到$z \mapsto \beta(v, z)u$的同构$L \otimes L \to \operatorname{End}(L)$。哪个元素映到$\operatorname{id}$？
:::

::: exercise exr:ssla-casimir-scalar {level=2}
设$L$是单李代数，$V$是非平凡不可约模。

1. 证明：对任意数$j \neq 0$，有$\beta_V = j\kappa$。
2. 证明$c_\kappa$在$V$上以$j\dim L/\dim V$作用。求$V(m)$的$j$。
:::

::: exercise exr:ssla-sl-n {level=2}
用矩阵单位计算，证明$\mathfrak{sl}_n$的卡西米尔元$\operatorname{tr}(xy)$在$\mathbb{C}^n$上以$(n^2 - 1)/n$作用。因此当$n = 3$时，它是$8/3$。
:::

::: exercise exr:ssla-codim-one {level=2}
设$V$是$L$-模，$W$是余维数为$1$的子模。对$\dim V$归纳，再证明@lem:ssla-codim-one。转到忠实作用，并对$c = c_V$和$N = \dim V$使用$V = \ker c^N \oplus \operatorname{im} c^N$。
:::

::: exercise exr:ssla-converse {level=2}
设$L \neq 0$是域$\mathbb{C}$上的任意有限维李代数，且每个模的每个子模都有补子模。证明$L$是半单的。
:::

::: exercise exr:ssla-compute-sl3 {level=2 compute=true}
使用兰兰的函数`Gram`、`Dual`和`Casimir`，计算$\mathfrak{sl}_3$关于$\mathbb{C}^3$的迹形式的卡西米尔元。验证在$\mathbb{C}^3$上的标量$8/3$，以及在伴随模上的标量$6$。
:::

::: exercise exr:ssla-lean {level=2 lean=true}
用 Lean 证明：完美域上有限维空间上的算子可分成两个可交换的算子之和，一个是半单算子，一个是幂零算子。使用`Module.End.exists_isNilpotent_isSemisimple`。

```lean
import Mathlib

example (K V : Type*) [Field K] [PerfectField K] [AddCommGroup V] [Module K V]
    [FiniteDimensional K V] (f : Module.End K V) :
    ∃ s n : Module.End K V, s.IsSemisimple ∧ IsNilpotent n ∧ Commute s n ∧ f = s + n := by
  sorry
```
:::

::: exercise exr:ssla-weyl {level=3}
由@prop:ssla-whitehead证明@thm:ssla-weyl。对子模$W \subseteq V$，任取$V$到$W$的一个线性投影$\pi$。研究$\operatorname{Hom}(V, W)$中的映射$x\pi$。
:::

::: exercise exr:ssla-preserve-jordan {level=3}
不用@prop:ssla-parts-in-l证明@thm:ssla-preserve-jordan。设$\varphi(x) = s + n$是算子$\varphi(x)$的分解。证明$s - \varphi(x_s)$与$\varphi(L)$可交换，并研究它在不可约子模上的作用。
:::

::: exercise exr:ssla-whitehead {level=3}
证明@prop:ssla-whitehead无需依赖@lem:ssla-codim-one。

1. 设$V$忠实且不可约，且$c_V = \lambda$。证明对$v = \lambda^{-1}\sum_i x_i\delta(y_i)$，有$\delta(x) = xv$。
2. 先对每个不可约$V$证明该命题，再对每个$V$关于$\dim V$归纳证明。
:::

::: exercise exr:ssla-so4 {level=3}
设$L = A \times B$，且$A = B = \mathfrak{sl}_2(\mathbb{C})$。由@prop:lalg-so4可知，这就是$\mathfrak{so}_4(\mathbb{C})$。令$(a, b)$按$a \otimes 1 + 1 \otimes b$作用于$V(m) \otimes V(n)$。证明这些模不可约，彼此两两不同构，且每个不可约$L$-模都与其中之一同构。
:::

::: exercise exr:ssla-casimir-waerden {level=4 source=casimirwaerden1935}
这是$\mathfrak{sl}_2(\mathbb{C})$的第一个代数证明的思路。不要使用第5.5节、@prop:sltw-complete-reducibility或@exr:sltw-second-proof。第2部分重复第2.7节的主要步骤，第1部分和第3部分是新的。设$c = ef + \tfrac12h^2 + fe$，设$W \subseteq V$是满足$W \cong V(m)$和$V/W \cong V(n)$的模。

1. 设$m \neq n$。证明$W$有补子模。
2. 设$m = n$。证明：对每个满足$ev = 0$的$v \in V$，有$ef^{m+1}v = (m + 1)f^m(h - m)v$。由此推出，$h$在$h$对应于$m$的广义特征空间上是可对角化的，且$W$有补子模。
3. 证明$\mathfrak{sl}_2(\mathbb{C})$的所有模都是完全可约的。
:::

::: exercise exr:ssla-weyl-su2 {level=4 source=weyl1925}
设$V$是$\mathfrak{sl}_2(\mathbb{C})$的模。使用[@hall2015]中的两个事实。存在$G = \operatorname{SU}(2)$在$V$上的连续表示$\Phi$，且对$x \in \mathfrak{su}_2$有$\Phi(\exp x) = \exp(x_V)$。连续函数（$G$上的函数）上存在一个线性积分，满足：$F \ge 0$时$\int F\,dg \ge 0$，并且$\int 1\,dg = 1$，以及对$u \in G$有$\int F(ug)\,dg = \int F(g)\,dg$。

1. 证明$V$上存在埃尔米特内积，使得对所有$g \in G$都有$\langle \Phi(g)v, \Phi(g)w \rangle = \langle v, w \rangle$。
2. 证明每个$x \in \mathfrak{su}_2$都作为斜埃尔米特算子作用。由此推出$\mathfrak{sl}_2(\mathbb{C})$的韦伊定理。
3. 推导出$h$在$V$上可对角化，且特征值为整数。
:::
