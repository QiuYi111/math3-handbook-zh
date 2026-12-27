---
title: 层级中的索引集
---

第八章表明$\mathrm{Tot}$、$\overline{\mathrm{Tot}}$和$\mathrm{Fin} = \{ e : W_e \text{ is finite} \}$不是可枚举的（@prop:cenum-tot）。本节确定它们的层次。

::: definition def:ahier-complete (完备集合)
设 $\Gamma$为 $\Sigma_n$或 $\Pi_n$。集合 $A$在 $\Gamma$中是 **$\Gamma$-完备**的，如果 $B \le_m A$对每一个 $B$在 $\Gamma$都成立。
:::

::: lean def:ahier-complete
:::

由@exr:rice-k-complete可知，$K$是$\Sigma_1$-完全的，因此$\overline{K}$是$\Pi_1$-完全的。借助$\mathrm{Cof} = \{ e : W_e \text{ is cofinite} \}$，
$$ \begin{aligned} e \in \mathrm{Tot} &\iff \forall x \, \exists s \, T(e, x, s), \\ e \in \mathrm{Fin} &\iff \exists n \, \forall x \, \forall s \, (x < n \vee \neg T(e, x, s)), \\ e \in \mathrm{Cof} &\iff \exists n \, \forall x \, \exists s \, (x < n \vee T(e, x, s)). \end{aligned} $$
所以$\mathrm{Tot}$是$\Pi_2$，$\mathrm{Fin}$收缩后是$\Sigma_2$，$\mathrm{Cof}$是$\Sigma_3$。

::: theorem thm:ahier-tot (完备性是$\Pi_2$-完备的) {lean="none: the proof is long and is left to a later pass"}
$\mathrm{Tot}$是$\Pi_2$-完全的。所以$\overline{\mathrm{Tot}}$是$\Sigma_2$-完全的。
:::

::: proof
设$A$等于$\Pi_2$，其中$x \in A \iff \forall y \, \exists z \, R(x, y, z)$和$R$可判定。偏函数$\psi(x, y) = \mu z \, R(x, y, z)$是可计算的。根据s-m-n定理（@thm:halt-smn），存在一个全可计算的$f$，满足$\varphi_{f(x)}(y) \simeq \psi(x, y)$。因此，$\varphi_{f(x)}$是全函数当且仅当$x \in A$，故$A \le_m \mathrm{Tot}$可通过$f$实现。
:::

@fig:ahier-tot在$R(x, y, z) \iff x \cdot z = y$上进行证明。

::: figure fig:ahier-tot {fig=f5-ahier-tot width=1.0}
第$x$行显示$\varphi_{f(x)}(y)$，最小的$z$带有$x \cdot z = y$，适用于$y = 0, \dots, 7$。对于$x = 1$，每次搜索都会结束。对于$x = 0$和$x = 2$，在$y = 1$处的搜索永远不会结束。
:::

::: proposition prop:ahier-fin (有限性是$\Sigma_2$-完备的) {lean="none: the proof is long and is left to a later pass"}
$\mathrm{Fin}$是$\Sigma_2$-完全的，且$\overline{\mathrm{Fin}}$是$\Pi_2$-完全的。
:::

::: proof
设$A$等于$\Sigma_2$，且$x \in A \iff \exists y \, \forall z \, R(x, y, z)$与$R$可判定。根据s-m-n定理，存在一个全定义的可计算函数$g$，使得$P_{g(x)}$在输入$n$时，依次对$y = 0, 1, \dots, n$进行搜索，寻找满足$z$的$\neg R(x, y, z)$，并在所有搜索完成后停止。因此，$n \in W_{g(x)}$当且仅当$\forall y \le n \, \exists z \, \neg R(x, y, z)$。

若$x \in A$，取$y_0$与$\forall z \, R(x, y_0, z)$。对于$n \ge y_0$，对$y_0$的搜索永无止境，因此$W_{g(x)} \subseteq \{ 0, \dots, y_0 - 1 \}$是有限的。若$x \notin A$，每个$y$都有一个$z$与$\neg R(x, y, z)$，所以$W_{g(x)} = \mathbb{N}$。故$x \in A \iff g(x) \in \mathrm{Fin}$。
:::

::: proposition prop:ahier-cof (有限性) {lean="none: the proof is long and is left to a later pass"}
$\mathrm{Cof}$是$\Sigma_3$-完全的。
:::

上面的形式将$\mathrm{Cof}$置于$\Sigma_3$中。证明每个$\Sigma_3$集都能归约到它，是分阶段构建$W_{g(x)}$的；参见[@soare2016]。$\mathrm{Tot}$不是$\Sigma_2$需要层次结构是恰当的（@sec:ahier-post）。

::: check chk:ahier-index-sets
1. 写出$E = \{ e : W_e = \emptyset \}$的量词形式。它的难度等级是多少？
2. 在@prop:ahier-fin的证明中，当$R(x, y, z)$对所有$y$和$z$都为假时，$W_{g(x)}$是什么？
3. 为什么@thm:ahier-tot的证明没有说明$\mathrm{Tot}$也是$\Sigma_2$-完全的？
:::
