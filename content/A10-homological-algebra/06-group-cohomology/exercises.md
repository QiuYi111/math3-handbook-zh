---
title: 练习
---

::: exercise exr:grco-order-five {level=1}
求 $H^n(C_5, \mathbb{Z})$、$H_n(C_5, \mathbb{Z})$ 和 $H^n(C_5, \mathbb{Q})$ 对 $n \leq 4$ 的值。
:::

::: exercise exr:grco-degree-one {level=1}
设$\mathbb{Z}$为平凡$G$-模。证明对有限群$G$有$H^1(G, \mathbb{Z}) = 0$。找出一个无限群满足$H^1(G, \mathbb{Z}) = 0$。
:::

::: exercise exr:grco-permutation {level=1}
设$G$作用于集合$X$，令$\mathbb{Z}[X]$是$X$在此作用下的自由阿贝尔群。求$\mathbb{Z}[X]_G$和$\mathbb{Z}[X]^G$关于轨道的表达式。
:::

::: exercise exr:grco-one-value {level=1}
设$f\colon C_n \to A$是一个交叉同态，设$s$是生成元，满足$f(s) = a$。

1. 由$a$表示$f(s^k)$关于$k \geq 1$，并证明$Na = 0$。
2. 反之，设 $Na = 0$。证明存在一个交叉同态满足 $f(s) = a$。
:::

::: exercise exr:grco-four-group {level=2}
设 $V = C_2 \times C_2$，设 $\mathbb{F}_2$为平凡的 $V$-模。对于归一化的上合因子 $f$，令 $q(v) = f(v, v)$。

1. 证明$q$仅依赖于$f$的类，且$q(v)$是$v$在$f$的扩张中的每一个提升的平方。
2. 证明一个具有$q = 0$的类是$0$，且$q$可以是$V$上的每一个具有$q(0) = 0$的函数。因此$H^2(V, \mathbb{F}_2)$有八个元素。
3. 对每个类，说出对应的阶为$8$的群。
:::

::: exercise exr:grco-automorphisms {level=2}
设$E$是$A$由$G$扩张而成，投影为$\pi$，其中$A$是$G$-模。

1. 设$f\colon G \to A$是一个交叉同态。证明$\alpha_f(x) = f(\pi(x))x$是$E$的一个自同构，且在$A$和$G$上恒等，并且每一个这样的自同构都具有这种形式。
2. 哪些$\alpha_f$是$A$的元素的共轭？
3. 找出一个$D_4$的自同构，它保持每一个旋转不变，且不是由旋转实现的共轭。
:::

::: exercise exr:grco-finite {level=2}
设$G$为有限的，设$A$是一个$G$-模，且作为阿贝尔群是有限生成的。证明对所有$n \geq 1$，$H^n(G, A)$都是有限的。
:::

::: exercise exr:grco-inner {level=2}
设 $g \in G$，设 $A$ 是一个 $G$-模。

1. 对于余链 $f \in C^n(G, A)$，令 $(f^g)(x_1, \dots, x_n) = g^{-1}f(gx_1g^{-1}, \dots, gx_ng^{-1})$。证明 $f \mapsto f^g$在 $H^n(G, A)$上诱导恒等映射。（提示：在 $F_n$上，这等于 $c \mapsto cg^{-1}$，即每个分量从右乘。）
2. 设$g$位于$G$的中心，且$g$以整数$m$的乘法作用于$A$。证明对所有$n$有$(m - 1)H^n(G, A) = 0$。
3. 证明对所有$n$成立$H^n(\mathrm{GL}_2(\mathbb{F}_3), \mathbb{F}_3^2) = 0$。
:::

::: exercise exr:grco-normalized {level=2}
设$D_n \subseteq F_n$由满足$g_i = g_{i+1}$的元组$(g_0, \dots, g_n)$张成，其中$i$为某个值。

1. 证明$D$是一个子复形，且$F/D \to \mathbb{Z}$是一个自由分解。
2. 推导出归一化的余链计算 $H^n(G, A)$。
:::

::: exercise exr:grco-rational {level=2}
设$G$为有限群，其在$\mathbb{Q}$和$\mathbb{Q}/\mathbb{Z}$上的作用是平凡的。

1. 证明 $H^n(G, \mathbb{Q}) = 0$ 和 $H^n(G, \mathbb{Q}/\mathbb{Z}) \cong H^{n+1}(G, \mathbb{Z})$ 对于 $n \geq 1$ 成立。
2. 证明 $H^2(G, \mathbb{Z})$ 与 $G^{\mathrm{ab}}$ 元素个数相等。求 $H^2(S_3, \mathbb{Z})$。
:::

::: exercise exr:grco-coprime {level=3}
设$E$为有限群，其中含有一个正规子群$N$，其阶与指数互素。利用阿贝尔情形@thm:grco-schur-zassenhaus，并对$\lvert E \rvert$进行归纳。

1. 假设$P$是$N$的一个 Sylow 子群，且在$E$中不正规。利用$E = N \cdot N_E(P)$（@prop:syl-frattini）求出$N$的一个补子群。
2. 假设$N$的所有Sylow子群在$E$中都是正规的。利用其中一个的中心来寻找一个补子群。
3. 设$N$可解。证明$N$的所有补集都是共轭的。
:::

::: exercise exr:grco-periodic {level=3}
一个有限群$G$具有周期性上同调，如果存在$d > 0$，使得$H^n(G, A) \cong H^{n+d}(G, A)$对所有$n \geq 1$和所有$A$成立。

1. 证明该群的每一个子群都有周期性上同调。
2. 证明$\dim H^n(C_p \times C_p, \mathbb{F}_p) = n + 1$。（提示：取两个@eq:grco-periodic的张量积。）
3. 推导出具有周期性上同调的群没有子群$C_p \times C_p$。哪些阶为$8$的群仍然存在？
:::

::: exercise exr:grco-gaussian {level=3}
设$G$为$\mathbb{Q}(i)/\mathbb{Q}$的伽罗瓦群。

1. 证明$H^2(G, \mathbb{Q}(i)^\times)$是$\mathbb{F}_2$上的向量空间，以$-1$的类及素数$p \equiv 3 \pmod 4$为一组基。
2. 找出一个中心单代数：其维数为$4$，底域为$\mathbb{Q}$，包含$\mathbb{Q}(i)$，且不同构于满足$i^2 = j^2 = -1$和$ij = -ji$的四元数代数。
:::

::: exercise exr:grco-koszul {level=3}
设$G = \mathbb{Z}^2$，生成元为$s$和$t$。

1. 证明$0 \to \mathbb{Z}[G] \to \mathbb{Z}[G]^2 \to \mathbb{Z}[G] \to \mathbb{Z} \to 0$是一个自由分解，其中映射是$z \mapsto (-(t-1)z, (s-1)z)$和$(x, y) \mapsto (s-1)x + (t-1)y$。
2. 对所有$n$，求$H^n(G, \mathbb{Z})$。
3. 证明$f((a, b), (a', b')) = ab'$是一个上循环，其类生成$H^2(G, \mathbb{Z})$。对$m \in \mathbb{Z}$，描述群$E_{mf}$。
:::

::: exercise exr:grco-dimension-one {level=4 source=stallings1968}
若对所有$n \geq 2$和所有$A$都有$H^n(G, A) = 0$，则称群$G$的上同调维数至多为$1$。

1. 恰好当$I_G$是投射模时成立。
2. 证明该群的每一个子群都具有同样的性质，并且该群除了$1$外，没有有限阶的元素。
3. 项目。斯特林斯证明这类有限生成群是自由群，斯万去掉了对生成元的条件@swan1969。阅读斯特林斯的证明。它在何处使用了群有多个端点这一条件？
:::

::: exercise exr:grco-quillen {level=4 source=quillen1971}
1. 证明 $H^\ast(C_2, \mathbb{F}_2) = \mathbb{F}_2[x]$ 与 $x$ 的次数为 $1$。
2. 设 $E = C_2^r$。证明 $\dim H^n(E, \mathbb{F}_2) = \binom{n + r - 1}{r - 1}$。
3. 项目。奎伦证明：有限群的上同调环$H^\ast(G, \mathbb{F}_p)$的克鲁尔维数是满足$G$有子群$C_p^r$的最大$r$（当$p$为奇数时，取偶数次分量）。阅读他如何将$G$的上同调环与这些子群的环进行比较。将该结果与$G = Q_8$和$G = D_4$时$\dim H^n(G, \mathbb{F}_2)$的增长进行对比。
:::

::: exercise exr:grco-compute-eight {level=2 compute=true}
利用@alg:grco-cochains，对阶为$8$且$n \leq 3$的五个群，求$H^n(G, \mathbb{F}_2)$的维数。手算验证$n = 1$时的值。
:::

::: exercise exr:grco-lean-hilbert {level=2 lean=true}
用 Mathlib 中的引理证明诺特形式的希尔伯特定理 90。该引理的名称以`groupCohomology.isMulCoboundary₁`开头。

```lean
import Mathlib

example {K L : Type*} [Field K] [Field L] [Algebra K L]
    [FiniteDimensional K L] (f : Gal(L/K) → Lˣ)
    (hf : ∀ g h, f (g * h) = g • f h * f g) :
    ∃ b : Lˣ, ∀ g, g • b / b = f g := by
  sorry
```
:::

::: lean exr:grco-lean-hilbert
:::
