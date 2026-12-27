---
title: 练习
---

::: exercise exr:coh-tensor-zero {level=1}
由@def:coh-tensor证明$\mathbb{Z}/2 \otimes \mathbb{Z}/3 = 0$：写出$a \otimes b = 3 (a \otimes b) - 2 (a \otimes b)$。然后证明：只要$\gcd(m, n) = 1$，就有$\mathbb{Z}/m \otimes \mathbb{Z}/n = 0$。
:::

::: exercise exr:coh-h0 {level=1}
设$X$是一个空间，$G$是一个阿贝尔群。证明$H^0(X; G)$是从$X$的路径分支集合到$G$的函数构成的群。对于$\mathbb{R}$的子空间$X = \{ 0 \} \cup \{ 1/k : k \ge 1 \}$，证明$H^0(X; \mathbb{Z})$不可数，而$H_0(X)$可数。
:::

::: exercise exr:coh-delta-squared {level=1}
设$f$是三角形$[0, 1, 2]$顶点上的一个函数。计算$\delta f$在三条边上的值，以及$\delta \delta f$在三角形上的值，并验证$\delta \delta f = 0$。然后证明$\delta \delta = 0$对任意链复形的余链都成立。
:::

::: exercise exr:coh-lean-hom {level=1 lean=true}
在Lean中证明从$\mathbb{Z}/2$到$\mathbb{Z}$的每一个同态都是$0$。在Mathlib中，加法同态是类型`ZMod 2 →+ ℤ`的一个项。

```lean
import Mathlib.Data.ZMod.Basic
import Mathlib.Tactic

example (f : ZMod 2 →+ ℤ) : f = 0 := by
  sorry
```
:::

::: exercise exr:coh-sphere-wedge {level=1}
计算所有满足@prop:coh-free-case的$n$的$H^n(S^2 \vee S^4)$和$H^n(S^1 \times S^1)$。这些群能区分$S^2 \vee S^4$和$\mathbb{C}P^2$吗？
:::

::: exercise exr:coh-ext-tor-cyclic {level=2}
设$d = \gcd(m, n)$。证明$\operatorname{Ext}(\mathbb{Z}/m, \mathbb{Z}/n)$和$\operatorname{Tor}(\mathbb{Z}/m, \mathbb{Z}/n)$是阶为$d$的循环群，并各给出一个生成元。然后证明：对每个有限生成阿贝尔群$A$，$\operatorname{Tor}(A, \mathbb{Q}/\mathbb{Z})$是$A$的挠子群。
:::

::: exercise exr:coh-klein {level=2}
用两种方法计算克莱因瓶$K$的$H^n(K; \mathbb{Z}/2)$：一种用系数在$\mathbb{Z}/2$中的 Δ 复形@eq:coh-klein-boundary，另一种用$H_n(K)$和@thm:coh-uct。给出表示$H^1(K; \mathbb{Z}/2)$的类的余循环。
:::

::: exercise exr:coh-lens {level=2}
设 $k \ge 2$ 和 $d = \gcd(m, k)$。证明 $H^n(L(m, r); \mathbb{Z}/k)$ 对于 $n = 0, 3$ 是 $\mathbb{Z}/k$，对于 $n = 1, 2$ 是 $\mathbb{Z}/d$。第一次从细胞余链出发，第二次用 @thm:coh-uct 来完成证明。
:::

::: exercise exr:coh-hom-z2-z {level=2}
证明$\operatorname{Hom}(\mathbb{Z}/2, \mathbb{Z}) = 0$和$\operatorname{Hom}(\mathbb{Z}/2, \mathbb{Q}/\mathbb{Z}) \cong \mathbb{Z}/2$。利用第一个群及@thm:coh-uct中的映射$\operatorname{ev}$，证明$H^1(\mathbb{R}P^2) = 0$。证明$H^2(\mathbb{R}P^2) \cong \operatorname{Ext}(\mathbb{Z}/2, \mathbb{Z}) \cong \mathbb{Z}/2$。利用第二个群计算所有$n$的$H^n(\mathbb{R}P^2; \mathbb{Q}/\mathbb{Z})$。
:::

::: exercise exr:coh-mv-torus {level=2}
用两个开环形邻域$A$和$B$覆盖环面$T$，使它们的交集由两个不相交的环形邻域组成。用@thm:coh-cohomology-axioms的 Mayer-Vietoris 序列计算$H^n(T)$，并与@prop:coh-free-case比较。
:::

::: exercise exr:coh-ext-compute {level=2 compute=true}
编写一个程序：输入整数矩阵$P$，依据$P$和$P^T$的 Smith 标准形返回$A = \mathbb{Z}^m / P \mathbb{Z}^k$和$\operatorname{Ext}(A, \mathbb{Z})$，依据最大公约数规则返回$\operatorname{Ext}(A, \mathbb{Z}/q)$和$\operatorname{Tor}(A, \mathbb{Z}/q)$。用$q = 4$测试：对行向量为$(2, 4)$和$(6, 8)$的矩阵测试一次，对行向量为$(2, 0)$、$(0, 3)$和$(0, 0)$的矩阵再测试一次。
:::

::: exercise exr:coh-cohomology-compute {level=2 compute=true}
编写一个程序：对有限 Δ 复形，用它边界矩阵的转置（@alg:coh-coboundary）计算$H^n(X; \mathbb{Z})$和$H^n(X; \mathbb{Z}/p)$；再用$H_n(X)$通过@alg:coh-uct计算同样的群。验证两种方法在环面、$\mathbb{R}P^2$、克莱因瓶、$S^1 \vee S^1$以及满足$n \le 6$的射影空间$\mathbb{R}P^n$上结果一致。
:::

::: exercise exr:coh-uct-proof {level=3}
用另一种方法证明@thm:coh-uct。设$C$是有限秩自由阿贝尔群构成的链复形，且除有限多个度数外，其余度数上都是$0$。用 Smith 标准形把$C$写成两类复形的直和：一类在某一度数上是$\mathbb{Z}$，另一类在两个相邻度数上是$\mathbb{Z} \xrightarrow{d} \mathbb{Z}$，且$d \ge 1$。验证两类复形都满足该定理，并证明@eq:coh-uct的两边都把直和变成直和。
:::

::: exercise exr:coh-hom-ext-sequence {level=3}
设$0 \to G' \to G \to G'' \to 0$是阿贝尔群的短正合序列，$A$是阿贝尔群。证明存在正合序列
$$ 0 \to \operatorname{Hom}(A, G') \to \operatorname{Hom}(A, G) \to \operatorname{Hom}(A, G'') \to \operatorname{Ext}(A, G') \to \operatorname{Ext}(A, G) \to \operatorname{Ext}(A, G'') \to 0 , $$
并且其中的映射不依赖于用来定义$\operatorname{Ext}$的$A$的自由分解。使用@thm:coh-ext-well-defined。将它应用于$0 \to \mathbb{Z} \xrightarrow{n} \mathbb{Z} \to \mathbb{Z}/n \to 0$。
:::

::: exercise exr:coh-h1-direct {level=3}
不用泛系数定理，证明@prop:coh-h1-hom对$G = \mathbb{Z}$成立。设空间$X$路径连通，$\varphi$是它的$1$-余循环。证明$[\gamma] \mapsto \varphi(\gamma)$是良定义的映射$\pi_1(X, x_0) \to \mathbb{Z}$。然后证明每个同态都恰好由一个$H^1(X)$的类以这种方式得到。
:::

::: exercise exr:coh-circle-graphs {level=3}
设$X$是连通有限图，有$V$个顶点和$E$条边。取一棵极大树$T$，并对每条不在$T$中的边$e$（共有$E - V + 1$条），取@thm:svk-graph-free中的环路$\gamma_e$。直接证明$f \mapsto (\deg (f \circ \gamma_e))_e$是同构$[X, S^1] \to \mathbb{Z}^{E - V + 1}$。与@thm:coh-circle-maps以及用图的余链算出的$H^1(X)$比较。
:::

::: exercise exr:coh-alexander {level=4 source=alexander1936}
Alexander 和 Kolmogorov 用点元组上的函数定义了上同调。设空间为$X$，阿贝尔群为$G$，令$\bar{C}^n(X; G)$为所有函数$\varphi \colon X^{n+1} \to G$构成的群，其中
$$ (\delta \varphi)(x_0, \dots, x_{n+1}) = \sum_{i=0}^{n+1} (-1)^i \varphi(x_0, \dots, \hat{x}_i, \dots, x_{n+1}) . $$
若存在$X$的开覆盖$\mathcal{U}$，使得$\varphi$在包含于$\mathcal{U}$中任一集合的每个元组上都取零，则称$\varphi$为局部零的。证明局部零函数构成一个子复形，并令$H^n_{AS}(X; G)$为商复形的上同调。证明$H^0_{AS}(X; G)$是局部常值函数$X \to G$构成的群。对于$\mathbb{R}$的子空间$X = \{ 0 \} \cup \{ 1/k : k \ge 1 \}$，比较$H^0_{AS}(X; \mathbb{Z})$与$H^0(X; \mathbb{Z})$。
:::

::: exercise exr:coh-group-extensions {level=4 source=eilenbergmaclane1942}
$A$由$G$的扩张是指阿贝尔群的短正合序列$0 \to G \to E \to A \to 0$。若两个扩张的中间群之间存在同构，且它在$G$和$A$上都为恒等映射，则称这两个扩张等价。设$0 \to F_1 \xrightarrow{r} F_0 \to A \to 0$是一个自由分解。给定一个扩张，将映射$F_0 \to A$提升为$F_0 \to E$，再限制到$F_1$上，其值落在$G$中。证明这给出从扩张的等价类到$\operatorname{Ext}(A, G)$的双射，且分裂的扩张对应$0$。当$p$为素数时，列出$\mathbb{Z}/p$由$\mathbb{Z}/p$的扩张。
:::
