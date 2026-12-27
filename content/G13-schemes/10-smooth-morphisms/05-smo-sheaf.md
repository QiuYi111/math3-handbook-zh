---
title: 微分层
---

## 余法层

在概形上，我们采用通过对角线的第二种构造。它无需粘合。首先，我们给商$J/J^2$命名。

::: definition def:smo-conormal (余法层) {lean="none: the definition is left to a later pass, with the results that use it"}
设$i : Y \to X$是概形的一个浸入。于是$i$是到$X$的开子概形$O$中的闭浸入。设$\mathcal{I} \subseteq \mathcal{O}_O$是它的拟凝聚理想层（@thm:qcoh-closed）。$Y$在$X$中的**余法层**是$Y$上的拟凝聚层$i^\ast\mathcal{I}$。我们把它记作$\mathcal{I}/\mathcal{I}^2$，因为它在$\operatorname{Spec} B/J \subseteq \operatorname{Spec} B$上是模$J/J^2$。
:::

一个更小的开集$O'$，满足$i(Y) \subseteq O'$，给出相同的层，因为拉回只用到$Y$的点的茎。所以对$O$的两种选择，我们在它们的交上比较。对于态射$X \to S$，对角线$\Delta : X \to X \times_S X$是一个浸入（@prop:vlc-diagonal）。

::: definition def:smo-sheaf (微分层) {lean="none: Mathlib has no the sheaf of differentials of a morphism of schemes"}
设$X \to S$是概形的态射。**微分层**$\Omega_{X/S}$是对角线$\Delta : X \to X \times_S X$的余法层。对于函数$b \in \mathcal{O}_X(U)$，设$db \in \Omega_{X/S}(U)$是$q^\flat(b) - p^\flat(b)$的类，其中$p$和$q$是$X \times_S X$的两个投影。
:::

对于$S = \operatorname{Spec} A$，我们写作$\Omega_{X/A}$。下一个命题说明该层由第10.2节的模粘合而成。所以通过粘合给出的定义得到相同的层。

::: proposition prop:smo-affine-sheaf (仿射集上的微分) {lean="none: the statement uses the sheaf of differentials of a morphism of schemes, which Mathlib does not have"}
设$f : X \to S$为一个态射，并设$U = \operatorname{Spec} B \subseteq X$和$V = \operatorname{Spec} A \subseteq S$为仿射开集，满足$f(U) \subseteq V$。则$\Omega_{X/S}|_U$是$B$-模$\Omega_{B/A}$的层，且$d$是万有导子。对于更小的仿射集$U' \subseteq U$和$V' \subseteq V$，若满足$f(U') \subseteq V'$，则限制$\Omega_{B/A} \to \Omega_{B'/A'}$将$db$映到$d(b|_{U'})$。
:::

::: proof
纤维积$U \times_V U = \operatorname{Spec}(B \otimes_A B)$是$X \times_S X$的开子概形（@lem:fpr-open），且$\Delta^{-1}(U \times_V U) = U$（@prop:vlc-diagonal）。在它上面，$\Delta$是乘法映射$B \otimes_A B \to B$的闭浸入。所以$\Omega_{X/S}|_U$是$I/I^2$的层。现在用@prop:smo-diagonal。$q^\flat(b) - p^\flat(b)$的类是$1 \otimes b - b \otimes 1$的类。对$db$的这种描述不依赖于$U$和$V$，这就得到最后一个论断。
:::

::: proposition prop:smo-sheaf-rules (微分层的法则) {lean="none: the statement uses the sheaf of differentials of a morphism of schemes, which Mathlib does not have"}
设$f : X \to Y$是$S$上的方案态射。

1. 序列$f^\ast\Omega_{Y/S} \to \Omega_{X/S} \to \Omega_{X/Y} \to 0$正合，其中第一个映射为$db \mapsto d(f^\flat(b))$。
2. 设$f$是闭浸入，理想为$\mathcal{I}$。则序列$\mathcal{I}/\mathcal{I}^2 \to f^\ast\Omega_{Y/S} \to \Omega_{X/S} \to 0$正合，其中第一个映射为$b \mapsto db$。
3. 设$S' \to S$为一个态射，$g : X \times_S S' \to X$为投影。则$g^\ast\Omega_{X/S} \cong \Omega_{X \times_S S'/S'}$。
4. 如果$X \to S$是局部有限型的，则$\Omega_{X/S}$是有限型的。如果$X \to S$是局部有限表示的，则$\Omega_{X/S}$局部上是映射$\mathcal{O}^m \to \mathcal{O}^n$的余核。
:::

::: proof
对第1部分，用仿射开集$U$覆盖$X$，它们位于$Y$和$S$的仿射开集之上。对第2部分，取$U = f^{-1}(V)$，其中$V$是$Y$中的仿射开集，位于$S$的仿射开集之上。对第3部分，设$U$位于$S$中的$V$之上，并取乘积$U \times_V V'$，其中$V'$是$S'$中的仿射开集，位于$V$之上。在这些集合上，映射就是@thm:smo-sequences和@prop:smo-base-change中的映射。它们由元素$db$上的公式给出。所以两个这样的集合上的映射在其交集中的每个这样的集合上一致，从而粘合为层态射（@lem:lrs-glue-maps）。正合性和“同构”都是局部的。第4部分是@prop:smo-jacobian。
:::

## 射影空间

设$A$是一个环，$P = \mathbb{P}^1_A$，其中$U_0$上取$t = x_1/x_0$，$U_1$上取$s = 1/t$。层$\Omega_{P/A}$在$U_0$上自由，基为$dt$；在$U_1$上也自由，基为$ds$。在交集上$ds = -t^{-2}dt$。层$\mathcal{O}(-2)$有基$x_0^{-2}$和$x_1^{-2} = t^{-2}x_0^{-2}$（@eq:qcoh-twist-basis）。所以$dt \mapsto x_0^{-2}$和$ds \mapsto -x_1^{-2}$给出同构$\Omega_{P/A} \cong \mathcal{O}(-2)$。射影直线上没有极点的微分是$0$。

在高维空间中，没有单一坐标的幂。将一个函数从$\mathbb{P}^n$提升到坐标空间$x_0, \dots, x_n$。在其上，微分是$\sum_j (\partial g/\partial x_j)\,dx_j$。它沿每条过原点的直线给出$0$，因为$g$在这样的直线上保持不变（@fig:smo-euler）。

::: figure fig:smo-euler {fig=g13-smo-euler width=0.8}
射影直线上的去掉原点的平面。过原点的直线就是纤维。点处的向量$(x_0, x_1)$是沿纤维的方向，来自$\mathbb{P}^1$的微分在它上面是$0$。
:::

::: theorem thm:smo-euler (欧拉序列) {lean="none: the statement uses the sheaf of differentials of a morphism of schemes, which Mathlib does not have"}
设$A$是一个环，$n \ge 0$，且$P = \mathbb{P}^n_A$。存在$\mathcal{O}_P$-模的正合序列
$$ 0 \to \Omega_{P/A} \xrightarrow{\ \theta\ } \mathcal{O}(-1)^{n + 1} \xrightarrow{\ \varphi\ } \mathcal{O} \to 0, \qquad \varphi(g_0, \dots, g_n) = \sum_j x_jg_j, \qquad \theta(dg) = \Bigl(\frac{\partial g}{\partial x_0}, \dots, \frac{\partial g}{\partial x_n}\Bigr) , $$ {#eq:smo-euler}
即**欧拉序列**。在每个$U_i = D_+(x_i)$上，三项都是自由的，且该序列分裂。
:::

::: proof
设 $U_i = \operatorname{Spec} A_i$与$A_i = A[x_0/x_i, \dots, x_n/x_i]$。$\mathcal{O}(-1)$在$U_i$上的截面是$x_i^{-1}A_i$，即$A[x_0, \dots, x_n]_{x_i}$中次数为$-1$的元素。设$e_0, \dots, e_n$为标准基。

*$\varphi$的核。* 第$x_i^{-1}e_i$节的像为$1$。因此$\varphi$在$U_i$上是满射的，并且可分解。若$\sum_j x_jg_j = 0$，则$g_i = -\sum_{j \neq i} (x_j/x_i)g_j$。所以$(g_j) = \sum_{j \neq i} (x_ig_j)v_j$与
$$ v_j = \frac{1}{x_i}\,e_j - \frac{x_j}{x_i^2}\,e_i . $$ {#eq:smo-euler-basis}
反之 $\varphi(v_j) = 0$。因此 $v_j$与 $j \neq i$是 $(\ker\varphi)(U_i)$关于 $A_i$的一组基。

*映射$\theta$。* 对$g \in A_i$，$A[x_0, \dots, x_n]_{x_i}$中的导数$\partial g/\partial x_j$的次数为$-1$。带整数指数的单项式$x_0^{m_0} \cdots x_n^{m_n}$满足$\sum_j x_j\,\partial/\partial x_j(x_0^{m_0} \cdots x_n^{m_n}) = (m_0 + \dots + m_n)\,x_0^{m_0} \cdots x_n^{m_n}$。这就是欧拉公式。对$g \in A_i$，它给出$\sum_j x_j\,\partial g/\partial x_j = 0$。所以$g \mapsto (\partial g/\partial x_j)_j$是一个$A$-导子$A_i \to (\ker\varphi)(U_i)$。它在$\Omega_{A_i/A}$上给出线性映射$\theta_i$，满足$\theta_i(d(x_j/x_i)) = v_j$。带$j \neq i$的$d(x_j/x_i)$是$\Omega_{A_i/A}$的一组基，所以$\theta_i$是同构到$(\ker\varphi)(U_i)$的。

*粘合。* 在$U_i \cap U_l$上，$\theta_i$和$\theta_l$都把$dg$映到$g$的导数向量。因此它们一致，并粘合为$\theta$。
:::

对于$n = 0$，我们有$P = \operatorname{Spec} A$，$\Omega_{P/A} = 0$，并且$\varphi$是同构$g \mapsto x_0g$。对于$n \ge 1$，层$\mathcal{O}(-1)$除了$0$（@thm:qcoh-sections）外没有截面。因此，对所有$n$都有$\Gamma(\mathbb{P}^n_A, \Omega_{P/A}) = 0$：在整个射影空间上不存在除$0$之外的微分。

::: check chk:smo-sheaf
1. 设$X \to S$为一个开浸入，或一个闭浸入。$\Omega_{X/S}$是什么？
2. 在$U_0$上写出$\theta$对应$n = 1$，并与$\Omega_{P/A} \cong \mathcal{O}(-2)$比较。
3. 设 $X = Y \times_S Z$，其投影为 $p$ 和 $q$。你有什么映射 $p^\ast\Omega_{Y/S} \to \Omega_{X/S}$？计算它的上核。
4. 求闭点$(0, 0)$在$\mathbb{A}^2_k$中的法向层及其维数。
:::
