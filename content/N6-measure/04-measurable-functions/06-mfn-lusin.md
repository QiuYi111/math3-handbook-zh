---
title: 卢辛定理
---

一个可测函数可以在每一点都不连续。卢辛定理指出，它仍然在某个闭集上连续，且该闭集的补集的测度很小。这是可测函数“几乎良好”的第二个断言，紧接在艾戈罗夫定理之后。

## 一个实例解析

狄利克雷函数$\mathbf{1}_{\mathbb{Q}}$在$\mathbb{R}$的每一点都不连续。将有理数列成$q_1, q_2, \dots$，固定$\varepsilon > 0$，令$U = \bigcup_k (q_k - \varepsilon 2^{-k-1}, q_k + \varepsilon 2^{-k-1})$。这个开集包含$\mathbb{Q}$，且$m(U) \le \sum_k \varepsilon 2^{-k} = \varepsilon$。集合$F = \mathbb{R} \setminus U$是闭集且不含任何有理数，因此$\mathbf{1}_{\mathbb{Q}} = 0$在$F$上成立。函数$\mathbf{1}_{\mathbb{Q}}$在$F$上的限制是常数$0$，这是$F$上的一个连续函数。

这个限制作为$F$上的函数是连续的。但这并不意味着$\mathbf{1}_{\mathbb{Q}}$在$F$的点上连续，因为在$F$的每个点附近都存在$U$中的有理数。

@fig:mfn-lusin展示了具有两个间断点的函数的定理。去掉围绕这些间断点的小开区间。在剩余的闭集上，该函数是连续的，且在整个$[0, 1]$上存在一个与之一致的连续函数。

::: figure fig:mfn-lusin {fig=n6-mfn-lusin width=0.8}
带有围绕其跃变点的小开区间（长度为 $0.06$）的步函数 $f = \frac12 \mathbf{1}_{[1/3, 2/3)} + \mathbf{1}_{[2/3, 1]}$ 在 $[0, 1]$ 上，阴影部分所示。在剩余的闭集 $F$ 上，$f$ 是连续的，用粗线表示。虚线函数 $g$ 在 $[0, 1]$ 上连续，等于 $f$ 在 $F$ 上，且在两个间隙之间呈线性。
:::

## 定理

::: theorem thm:mfn-lusin (卢辛)
设$f : \mathbb{R} \to \mathbb{R}$为勒贝格可测函数，且$\varepsilon > 0$。存在一个闭集$F \subseteq \mathbb{R}$，满足$m(\mathbb{R} \setminus F) < \varepsilon$，使得$f$在$F$上的限制是连续的。同时，还存在一个连续函数$g : \mathbb{R} \to \mathbb{R}$，在$F$上满足$g = f$。
:::

::: proof
第一步：简单函数。设$f = \sum_{i=1}^k a_i \mathbf{1}_{A_i}$为标准形式。由@thm:omeas-regularity的第4条可知，存在闭集$F_i \subseteq A_i$，满足$m(A_i \setminus F_i) < \varepsilon / k$。令$F = F_1 \cup \dots \cup F_k$，这是一个闭集。其补集是集合$A_i \setminus F_i$的并集，因此$m(\mathbb{R} \setminus F) < \varepsilon$。集合$F_i$互不相交且均为闭集。所以每个$F_i$在$F$中是开集，因为其在$F$中的补集是闭集$\bigcup_{j \ne i} F_j$。函数$f$在每个$F_i$上为常数，因此$f$在$F$上连续。

第 2 步：限制。设 $h = \arctan \circ f$ 为取值在 $(-\frac{\pi}{2}, \frac{\pi}{2})$ 中的可测函数。对 $h + \frac{\pi}{2}$ 应用 @thm:mfn-simple-approx；它被 $\pi$ 所界。由此得到简单函数 $\psi_n$，满足在 $\mathbb{R}$ 上一致有 $\psi_n \to h$。由第 1 步，存在闭集 $G_n$，满足 $m(\mathbb{R} \setminus G_n) < \varepsilon 2^{-n}$，且 $\psi_n$ 在其中每个闭集上连续。令 $F = \bigcap_n G_n$，它是闭集，满足 $m(\mathbb{R} \setminus F) < \sum_n \varepsilon 2^{-n} = \varepsilon$。在 $F$ 上，每个 $\psi_n$ 都连续，且一致有 $\psi_n \to h$。连续函数的一致极限是连续的，所以 $h$ 在 $F$ 上连续，$f = \tan \circ h$ 也连续。

第 3 步：延拓。实数轴是度量空间，因而是正规的，且 $F$ 是闭集。由 @thm:ury-tietze-unbounded，连续函数 $f|_F$ 有连续延拓 $g : \mathbb{R} \to \mathbb{R}$。
:::

$\mathbb{R}$ 步骤3无需一般定理。$F$ 的补集是可数个不相交的开区间的并集，我们可以在每个有界区间两端的$f$值之间用一条线段连接，如@fig:mfn-lusin所示。在无界区间上，我们使用常数。同样的证明在$\mathbb{R}^n$上成立，只要@thm:omeas-regularity处的勒贝格测度具有正则性。

卢辛定理结合 Egorov 定理，可得到 J. E. Littlewood 提出的三个原理：每个可测集几乎都是有限个区间的并（第 3 章）；每个可测函数几乎都是连续的；每个收敛的可测函数列几乎都是一致收敛的。

::: check chk:mfn-lusin
1. 设$f = \mathbf{1}_{[0, 1]}$在$\mathbb{R}$上。求一个闭集$F$，使得$m(\mathbb{R} \setminus F) < 0.01$在$f$上连续，且存在一个连续函数$g$，在$F$上满足$g = f$。
2. 我们能否在定理中要求$m(\mathbb{R} \setminus F) = 0$？看看$f = \mathbf{1}_{[0, \infty)}$。
:::
