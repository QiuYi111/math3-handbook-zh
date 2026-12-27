---
title: 练习
---

::: exercise exr:phie-three-problems {level=1}
把每个问题写成对多项式长度串的量词加上一个属于 $\mathrm{P}$ 的矩阵，并给出其级别。（a）图 $G$ 有一个经过所有顶点的环。（b）析取范式公式 $\varphi$ 对所有赋值都为真。（c）没有符号数少于 $\varphi$ 的公式，在所有赋值上的值与 $\varphi$ 相同。
:::

::: exercise exr:phie-sigma-one {level=1}
证明 $\Sigma_1^p = \mathrm{NP}$。验证器对 @def:npc-verifier 允许任意不超过 $p(|x|)$ 长度的证书，但 @def:phie-hierarchy 要求长度恰好为 $q(|x|)$。
:::

::: exercise exr:phie-ph-pspace {level=1}
证明对每个 $k$ 都有 $\Sigma_k^p \subseteq \mathrm{PSPACE}$，所用的机器尝试量词串的所有取值。它使用多少空间？
:::

::: exercise exr:phie-p-p {level=1}
证明 $\mathrm{P}^{\mathrm{P}} = \mathrm{P}$ 和 $\mathrm{NP}^{\mathrm{P}} = \mathrm{NP}$。
:::

::: exercise exr:phie-p-np {level=2}
证明$\mathrm{P} = \mathrm{NP}$可推出$\mathrm{PH} = \mathrm{P}$。
:::

::: exercise exr:phie-ph-pspace-collapse {level=2}
证明$\mathrm{PH} = \mathrm{PSPACE}$可推出$\mathrm{PH} = \Sigma_k^p$对某个$k$成立。
:::

::: exercise exr:phie-critical {level=2}
一个合取范式公式称为*极小不可满足*的，如果它是不可满足的，且当移除任何一个子句后就变得可满足。证明这些公式的编码集合属于 $\mathrm{DP}$。
:::

::: exercise exr:phie-last-assignment {level=2}
对于可满足公式$\varphi$，其变量为$x_1, \dots, x_n$，设$\mathrm{last}(\varphi)$是它的赋值$a_1 \cdots a_n$，且作为二进制数最大。(a) 证明：带有$\mathrm{NP}$中预言机的确定型机器能在多项式时间内计算$\mathrm{last}(\varphi)$。(b) 设$\mathrm{LASTBIT}$是由对$\langle \varphi, i \rangle$组成的集合，满足$\varphi$可满足且$a_i = 1$在$\mathrm{last}(\varphi)$中。证明：$\mathrm{LASTBIT}$在$\leq_p$归约下对$\mathrm{P}^{\mathrm{NP}}$是完全的。
:::

::: exercise exr:phie-np-cap-conp {level=2}
证明 $\mathrm{NP}^{\mathrm{NP} \cap \mathrm{coNP}} = \mathrm{NP}$。
:::

::: exercise exr:phie-oracle-in-p {level=2}
设 $A \in \mathrm{P}$。证明对每个 $k$，有 $\Sigma_k^{p, A} = \Sigma_k^p$，且有 $\mathrm{NP}^{\mathrm{NP}^A} = \Sigma_2^p$。
:::

::: exercise exr:phie-alternating-path {level=2}
图$G$的边有方向，顶点分两类：存在性顶点和全称性顶点。设$R$为满足以下条件的最小顶点集：它包含$t$；只要某个存在性顶点有后继在$R$中，它就包含这个存在性顶点；它包含每个有后继且所有后继都在$R$中的全称性顶点。证明三元组$\langle G, s, t \rangle$满足$s \in R$的集合属于$\mathrm{AL}$，并给出一个多项式时间的直接算法。
:::

::: exercise exr:phie-turing-complete {level=2}
设$A \in \mathrm{NP}$，且$\mathrm{SAT} \leq_T^p A$。证明$\mathrm{NP}^A = \Sigma_2^p$。
:::

::: exercise exr:phie-all-words {level=2}
对任意预言机$X$，确定性预言机$M$都能在输入$1^n$上正确判断$X$是否包含长度为$n$的字。证明：当$X = \emptyset$时，$M$会询问所有长度为$n$的$2^n$字。非确定性机器在每条路径上需要询问多少个问题？
:::

::: exercise exr:phie-simulation {level=3}
(a) 证明对每个$k \geq 1$，$\Sigma_k^{p, \mathrm{TQBF}} = \mathrm{PSPACE}$。(b) 由此推出$\Sigma_2^p \neq \Sigma_1^p$的证明不能相对化。只用模拟和对角化的证明可以相对化。
:::

::: exercise exr:phie-root-two {level=3}
设$c \geq 1$和$\varepsilon > 0$为有理数，且$c (c + \varepsilon) < 2$。证明不存在机器能在时间$O(m^c)$和空间$O(m^{\varepsilon})$内决定$\mathrm{SAT}$。当$\varepsilon$很小时，这允许哪些指数$c$？
:::

::: exercise exr:phie-sparse {level=4 source=mahaney1982}
设$S \in \mathrm{NP}$稀疏，且$\mathrm{SAT} \leq_T^p S$。证明$\mathrm{PH} = \Delta_2^p$。提示：一台机器用$\mathrm{NP}$中的预言机做二分查找，就能求出$S$中长度不超过给定值的字数。
:::

::: exercise exr:phie-compute {level=2 compute=true}
使用包`examples/D14/hierarchy`中的`Search`、`Doubling`和`Graph.Alpha`，在$100$个随机图上进行测试。这些图分别有$n = 16$、$32$和$64$个顶点，每条边出现的概率为$1/2$。求$\alpha(G)$的总和，以及两种搜索的提问总数。当$n$增大时，哪种搜索提问更少？
:::

::: exercise exr:phie-lean {level=2 lean=true}
有一个抽象层次，包含集合类$\sigma_k$和$\pi_k$，其中$\pi_k$是$\sigma_k$所对应集合的补集类。一个作用于类的算子$E$是单调的，其作用相当于存在量词：$\sigma_{k+1} = E(\pi_k)$和$E(\sigma_k) \subseteq \sigma_k$。在Lean中证明$\sigma_k \subseteq \pi_k$对所有$j \geq k$蕴含$\sigma_j \subseteq \sigma_k$。

```lean
import Mathlib.Order.Monotone.Basic
import Mathlib.Order.BooleanAlgebra.Set

theorem collapse {β : Type*} (E : Set (Set β) → Set (Set β)) (hE : Monotone E)
    (σ π : ℕ → Set (Set β)) (hπ : ∀ k, π k = {A | Aᶜ ∈ σ k})
    (hσ : ∀ k, σ (k + 1) = E (π k)) (hmerge : ∀ k, E (σ k) ⊆ σ k)
    (k : ℕ) (h : σ k ⊆ π k) : ∀ j, k ≤ j → σ j ⊆ σ k := by
  sorry
```
:::
