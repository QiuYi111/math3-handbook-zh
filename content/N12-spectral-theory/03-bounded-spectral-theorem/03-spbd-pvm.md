---
title: 投影值测度
---

对于一个矩阵，$A = \sum_j \lambda_j P_j$，其投影$P_j$在特征值集合上相加：$E(\Omega) = \sum_{\lambda_j \in \Omega} P_j$是投射到具有特征值在$\Omega$的特征子空间之和上的。这个集合函数是算子没有特征向量时仍存在的对象。

::: definition def:spbd-pvm (投影值测度)
设 $X$为 $\mathbb{R}$或 $\mathbb{C}$。在 $X$上的**投影值测度**是将 $X$的博雷尔集映射到 $\mathcal{H}$上的正交投影的映射 $E$，满足 $E(\emptyset) = 0$、$E(X) = I$以及
$$ E \Big( \bigcup_{n} \Omega_n \Big) x = \sum_{n} E(\Omega_n) x \qquad \text{for every } x \in \mathcal{H} $$ {#eq:spbd-pvm}
当$\Omega_1, \Omega_2, \dots$互不相交时。级数在$\mathcal{H}$的范数下收敛。它也称为恒等式的分解。其支撑是开集$U$与$E(U) = 0$的并集的补集。
:::

有两个规则。首先，$E(\Omega \cap \Omega') = E(\Omega) E(\Omega')$，因此 $E$ 的值可交换。对于不相交的 $\Omega$ 和 $\Omega'$，$P = E(\Omega)$ 与 $Q = E(\Omega')$ 的投影之和为 $P + Q$，即 $\lVert P y \rVert^2 + \lVert Q y \rVert^2 = \langle y, (P + Q) y \rangle \le \lVert y \rVert^2$。结合 $y = Q x$ 得到 $\lVert P Q x \rVert^2 \le 0$，因此 $PQ = 0$。一般地，将 $\Omega$ 和 $\Omega'$ 写成 $\Omega \cap \Omega'$ 与 $\Omega \setminus \Omega'$ 以及与 $\Omega' \setminus \Omega$ 的不相交并集，并进行乘积展开。其次，对于每个 $x$，
$$ \mu^E_x(\Omega) = \langle x, E(\Omega) x \rangle = \lVert E(\Omega) x \rVert^2 $$
这是一个总质量为$\lVert x \rVert^2$的有限正测度，其可数可加性由@eq:spbd-pvm保证；$\mu^E_{x, y}(\Omega) = \langle x, E(\Omega) y \rangle$是一个复测度。

::: proposition prop:spbd-pvm-integral (对投影值测度的积分)
设$E$为投影值测度，$f$为有界 Borel 函数。则恰有一个算子$\int f \, dE \in B(\mathcal{H})$，使得
$$ \Big\langle x, \Big( \int f \, dE \Big) y \Big\rangle = \int f \, d\mu^E_{x, y} \qquad \text{for all } x, y . $$
对简单函数$f = \sum_j c_j \chi_{\Omega_j}$，它就是$\sum_j c_j E(\Omega_j)$。映射$f \mapsto \int f \, dE$是线性的且是乘法的，$\int \overline{f} \, dE = (\int f \, dE)^*$，且
$$ \Big\lVert \Big( \int f \, dE \Big) x \Big\rVert^2 = \int |f|^2 \, d\mu^E_x , \qquad \Big\lVert \int f \, dE \Big\rVert \le \sup |f| . $$ {#eq:spbd-pvm-norm}
:::

证明见@exr:spbd-pvm-integral：先用上述两条规则对简单函数验证一切，再取一致极限。

若$E$的支撑$L$有界，则它紧致，且$E(X \setminus L) = 0$，因为$X \setminus L$是可数个开集$U$的并，满足$E(U) = 0$。对$X$上连续的$f$，如$\lambda$或$z$，积分$\int f \, dE$此时指$\int f \chi_L \, dE$。由@eq:spbd-pvm-norm，任何满足$E$的紧集都给出同一个算子。

::: example ex:spbd-pvm-multiplication
在$L^2[0, 1]$上，令$E(\Omega)$为乘以$\chi_\Omega$的运算。每一个$E(\Omega)$都是正交投影，且@eq:spbd-pvm在$L^2$中由控制收敛定理成立。对于$f \in L^2[0, 1]$、$\mu^E_f(\Omega) = \int_\Omega |f|^2 \, dx$和$\int g \, dE = M_g$中的有界博雷尔函数$g$，由于两边具有相同的结构$\int g \, \overline{u} v \, dx$。特别地，$\int \lambda \, dE(\lambda) = M_x$成立。函数$E$的支撑是$[0, 1]$，但对于每一个$\lambda$，都有$E(\{\lambda\}) = 0$。
:::

函数$\lambda \mapsto \langle x, E((-\infty, \lambda]) x \rangle$是$\mu^E_x$的分布函数。当它是矩阵时，阶梯函数在特征值处有跳跃$\lVert P_j x \rVert^2$；而在@ex:spbd-pvm-multiplication情形之下，当$f = 1$时，它是$[0, 1]$上的斜坡函数$\lambda$（@fig:spbd-pvm）。

::: figure fig:spbd-pvm {fig=n12-spbd-pvm width=0.95}
分布函数$\lambda \mapsto \langle x, E((-\infty, \lambda]) x \rangle$。(a) 当$\operatorname{diag}(0.2, 0.5, 0.5, 0.9)$和$x = \frac12 (1, 1, 1, 1)$时：阶梯函数，跳跃为$\frac14, \frac12, \frac14$。(b) 当$M_x$作用在$L^2[0, 1]$上，函数为$1$时：斜坡函数$\lambda$，无跳跃。
:::

::: pitfall
级数@eq:spbd-pvm对每个$x$收敛，但不以算子范数收敛。在@ex:spbd-pvm-multiplication中，$[0, 1]$是$\{0\}$与区间$(2^{-n}, 2^{1-n}]$的不相交并集，但部分和与$I$的差为$E([0, 2^{-N}])$，该差的范数对每个$N$均为$1$。
:::

::: check chk:spbd-pvm
1. 证明：当$\Omega \subseteq \Omega'$时，$E(\mathbb{R} \setminus \Omega) = I - E(\Omega)$；且$E(\Omega) \le E(\Omega')$在二次型意义下成立。
2. 对于$A = \operatorname{diag}(0, 1, 1)$和$x = (1, 1, 1)$，求所有$\lambda$对应的$\langle x, E((-\infty, \lambda]) x \rangle$。
:::
