---
title: 分支法则与杨氏法则
---

标准基告诉我们$S^\lambda$在固定$n$的置换子群$S_{n - 1}$下的行为。用表aux进行第二次计数，可求出特征$\chi^\lambda$在置换特征$\xi^\mu$中的重数。

## 移除最大的数

一个包含$\lambda$的方格若为它所在行和列的最后一个方格，则称为角格。设$r_1 < r_2 < \dots < r_m$表示角格所在的行，设$\lambda^i$为$\lambda$去掉第$r_i$行的角格后得到的图形。在标准表上，$n$是最大的数，因此它位于一个角格中。移除这个数后，得到一个形状为$\lambda^i$的标准表，且每一个形状为$\lambda^i$的标准表都恰好以这种方式出现一次。

::: theorem thm:ytab-branching (分支规则) {lean="none: the proof needs the theory of the Specht modules, which Mathlib does not have, and is left to a later pass"}
设$\lambda$为$n \ge 2$的一个划分，其中$\lambda^1, \dots, \lambda^m$如上所述。则
$$ \operatorname{Res}^{S_n}_{S_{n - 1}} S^\lambda \cong S^{\lambda^1} \oplus \dots \oplus S^{\lambda^m}, \qquad \operatorname{Res}^{S_n}_{S_{n - 1}}\chi^\lambda = \sum_{i = 1}^m \chi^{\lambda^i} . $$
:::

::: proof
对于$i = 0, \dots, m$，设$V^{(i)}$为$e_t$在标准$t$下的张成空间，其中$n$位于某一行$r_1, \dots, r_i$。因此$V^{(0)} = 0$且$V^{(m)} = S^\lambda$。由@thm:ytab-standard-basis得$\dim V^{(i)} = f^{\lambda^1} + \dots + f^{\lambda^i}$。

定义一个线性映射 $\theta_i: M^\lambda \to M^{\lambda^i}$ 在标准形上的作用：若 $n$ 位于 $\{t\}$ 的第 $r_i$ 行，则 $\theta_i\{t\}$ 是 $\{t\}$ 去掉 $n$；否则为 $0$。$\sigma \in S_{n - 1}$ 固定 $n$，因此 $\theta_i$ 是 $S_{n - 1}$ 表示的同态。设 $t$ 为标准形，其在第 $r_j$ 行第 $c = \lambda_{r_j}$ 列的角落处有 $n$。$e_t$ 的标准形是 $\{qt\}$ 对于 $q \in C_t$，且 $n$ 位于 $qt$ 的第 $c$ 列。

- 若$j = i$，则$n$位于表$qt$的第$r_i$行，当且仅当$q$固定$n$。这些$q$构成表$t'$的列群，且该表$t$无$n$。因此$\theta_i(e_t) = e_{t'}$。
- 若$j < i$，则$\lambda_{r_i} < \lambda_{r_j} = c$，因此第$c$列第$r_i$行无框，且$\theta_i(e_t) = 0$。

所以 $\theta_i$将 $V^{(i)}$映射到形状为 $\lambda^i$的标准多表板张成的空间，即 $S^{\lambda^i}$，且 $V^{(i - 1)}$位于其核中。$\theta_i$在 $V^{(i)}$上的核的维数是 $\dim V^{(i)} - f^{\lambda^i} = \dim V^{(i - 1)}$，因此它是 $V^{(i - 1)}$。

现在$V^{(m)} = S^\lambda$在$S_{n - 1}$下不变。如果$V^{(i)}$不变，那么$V^{(i - 1)}$也不变，它是$V^{(i)}$上同态的核。向下归纳，每个$V^{(i)}$都不变，而$\theta_i$诱导出$V^{(i)}/V^{(i - 1)} \cong S^{\lambda^i}$。由马斯克定理（@thm:msk-maschke），$V^{(i)} \cong V^{(i - 1)} \oplus S^{\lambda^i}$，命题得证。
:::

这就是**分支规则**。各构成互不相同，因此限制中没有重构成分。@fig:ytab-branching 将该规则表示为 @sec:symr-lattice 的 Young 格的边。将 $\chi^\lambda$ 从 $S_n$ 限制到 $S_{n - 1}$，再限制到 $S_{n - 2}$，依此类推，一直到 $S_1$。最后的构成是从 $\emptyset$ 到 $\lambda$ 的路径，因此再次得到 $\chi^\lambda(1) = f^\lambda$。在标准基中，每条路径对应一个标准杨表。

::: figure fig:ytab-branching {fig=a8-ytab-branching width=0.95}
从第 $0$ 层到第 $5$ 层的 Young 格。当 $\mu$ 是 $\lambda$ 去掉一个方格所得时，$\mu$ 与 $\lambda$ 之间有一条边。由分支规则，$\chi^\lambda$ 限制到 $S_{n - 1}$ 的组成成分是与 $\lambda$ 相连的下一层图示。位于 $(3, 2)$ 以下的粗边表明，$\chi^{(3, 2)}$ 限制到 $S_4$ 的结果是 $\chi^{(3, 1)} + \chi^{(2, 2)}$。
:::

::: proposition prop:ytab-sum-squares (平方和) {lean="none: the proof needs the dimensions of the Specht modules or the Robinson-Schensted correspondence, which Mathlib does not have, and is left to a later pass"}
对于每一个$n \ge 1$，
$$ \sum_{\lambda \vdash n} (f^\lambda)^2 = n! . $$
:::

::: proof
由@thm:ytab-irreducible和@cor:ytab-dimension可知，$S_n$的不可约特征标是满足$\chi^\lambda(1) = f^\lambda$的$\chi^\lambda$。将@cor:chor-sum-squares应用于$G = S_n$。
:::

对于$n = 4$，这是$1 + 9 + 4 + 9 + 1 = 24$。@exr:ytab-sum-squares-lattice从格（lattice）证明了该恒等式，Link 节给出了一个双射。

## Kostka 数

设$\mu = (\mu_1, \dots, \mu_l)$是$n$的一个分拆。以$\mu$为内容的$\lambda$的填法，是把数字$i$放进$\lambda$的$\mu_i$个方格中，对$i = 1, \dots, l$皆如此。

::: definition def:ytab-kostka (Kostka数)
设$\lambda$和$\mu$是$n$的分拆。**Kostka 数**$K_{\lambda\mu}$是以$\mu$为内容的$\lambda$的填法数，要求每行从左到右弱递增，每列从上到下严格递增。
:::

::: lean def:ytab-kostka
:::

以$(1^n)$为内容的填法就是以$1, \dots, n$为内容的填法，因此$K_{\lambda(1^n)} = f^\lambda$。对于$\lambda = (3, 1)$和$\mu = (2, 1, 1)$，两个$1$填在顶行前两个方格中，填法为$112|3$和$113|2$。因此$K_{(3, 1)(2, 1, 1)} = 2$。

在这样的填法中，第$c$列的条目严格递增，因此第$r$行的条目至少为$r$。所以条目$\le k$都位于前$k$行，且$\mu_1 + \dots + \mu_k \le \lambda_1 + \dots + \lambda_k$。因此$K_{\lambda\mu} \ne 0$推出$\lambda \trianglerighteq \mu$。若$\lambda = \mu$，则对每个$k$，条目$\le k$填满前$k$行，所以第$i$行只含$i$，且$K_{\lambda\lambda} = 1$。Kostka 数矩阵在支配序下是单位上三角的。

## Young 法则

::: theorem thm:ytab-young-rule (Young 法则) {lean="none: the proof needs the theory of the Specht modules, which Mathlib does not have, and is left to a later pass"}
对于$n$的每个分拆$\mu$，
$$ \xi^\mu = \sum_{\lambda \vdash n} K_{\lambda\mu}\,\chi^\lambda . $$ {#eq:ytab-young-rule}
:::

::: proof
设$R_1, \dots, R_l$为 Young 子群$S_\mu$（@def:symr-young-subgroup）的块。由@thm:indr-frobenius-reciprocity和@prop:msk-invariants-dim，$\chi^\lambda$在$\xi^\mu = \operatorname{Ind}_{S_\mu}^{S_n} 1$中的重数为
$$ \langle 1, \operatorname{Res}_{S_\mu}\chi^\lambda \rangle_{S_\mu} = \dim (S^\lambda)^{S_\mu} . $$
对于形状为$\lambda$的表$s$，令$T(s)$为把每个条目替换为其所在块$R_i$的编号$i$所得的填法，其内容为$\mu$。令$P = \sum_{\sigma \in S_\mu}\sigma$。则$P/|S_\mu|$是$S^\lambda$到$(S^\lambda)^{S_\mu}$上的投影，且$E_s = Pe_s$具有以下性质。

1. 若$T(s) = T(s')$，则$s' = \sigma s$，其中$\sigma \in S_\mu$，且$E_{s'} = P\sigma e_s = E_s$。因此我们记$E_T$表示$T = T(s)$。
2. 若$s$的某一列含有同一块的两个条目$a, b$，则$\tau = (a\ b)$属于$S_\mu \cap C_s$。由@lem:ytab-polytabloid-action，$E_s = P\tau e_s = -E_s$，所以$E_s = 0$。
3. 若$s$是标准的，则$T(s)$的行和列都弱递增，因为各块是区间。若还有$E_s \ne 0$，则由性质 2，各列严格递增。

由 1 到 3 及 @thm:ytab-standard-basis，$(S^\lambda)^{S_\mu}$由 $E_T$张成，对应于 $K_{\lambda\mu}$种填充方式的 $T$个 @def:ytab-kostka。还需证明这些 $E_T$是线性无关的。

$S_\mu$在形状为$\lambda$的 tabloid 上的轨道，对应于以$\mu$为内容的填法$U$的行类$[U]$，其中$[U]$只记录每一行包含哪些数字。令$O_{[U]}$为该轨道中所有 tabloid 之和。则$P\{s\}$是$O_{[T(s)]}$的正倍数，因此$E_T = \sum_{q \in C_s}\varepsilon(q)\,P\{qs\}$是各$O_{[T \circ q]}$的线性组合，其中$T \circ q$由$T$的每一列经$q$置换得到。按@sec:ytab-basis的 tabloid 排列行类：令$m_{rk}(U)$为前$r$行中值$\le k$的条目个数，并对所有$r, k$规定：若$m_{rk}(U) \ge m_{rk}(V)$，则$[U] \trianglerighteq [V]$。

设$T$是我们的一个填法，且$U = T \circ q$。在$T$的第$c$列中，$a_c(k)$个条目$\le k$占据最上面的$a_c(k)$个格子。在$U$的第$c$列中，它们可以出现在任何位置，所以其中至多有$\min(a_c(k), r)$个落在前$r$行中。对$c$求和，得$m_{rk}(U) \le m_{rk}(T)$。如果对所有$r$和$k$都取等号，那么对每个$k$，$U$的每一列中条目$\le k$都排在顶部，因此它是递增的，且$U = T$。$T$的某一列中各条目互不相同，所以这仅在$q = 1$时发生。因此$O_{[T]}$在$E_T$中以非零系数出现，而$E_T$中其他每个$O_{[U]}$都有$[U] \triangleleft [T]$。由于$T$的各行递增，$T$由$[T]$确定。现在，@thm:ytab-standard-basis中关于无关性的论证适用于关系式$\sum b_T E_T = 0$中极大的$[T]$。
:::

向量$v \in (S^\lambda)^{S_\mu}$定义了同态$M^\mu \to S^\lambda$，它把行$R_1, \dots, R_l$的 tabloid 映到$v$。取伴随后，这些就是 James 的半标准同态$S^\lambda \to M^\mu$，而各$E_T$构成它们的一组基。

这就是**杨氏规则**。由@def:ytab-kostka后的说明，它细化了@prop:symr-triangular：其中的整数$m_{\mu\lambda}$是$K_{\lambda\mu}$。对于$\mu = (2, 1, 1)$，填法$1123$、$112|3$、$113|2$、$11|23$和$11|2|3$给出
$$ \xi^{(2, 1, 1)} = \chi^{(4)} + 2\chi^{(3, 1)} + \chi^{(2, 2)} + \chi^{(2, 1, 1)} , $$
如同@sec:symr-tables。对于$\mu = (1^n)$，杨氏规则指出，$\chi^\lambda$在正则特征标中出现$f^\lambda$次。该包的 Go 函数`Kostka`计算填法的数目，测试对$n \le 7$检查@eq:ytab-young-rule。

::: check chk:ytab-rules
1. 由分支规则将$\chi^{(3, 2)}$限制到$S_4$，并比较次数。
2. 计算 $K_{(3, 2)(2, 2, 1)}$。
3. 哪些$\lambda \vdash 4$满足$K_{\lambda(2, 2)} \ne 0$？分解$\xi^{(2, 2)}$。
:::
