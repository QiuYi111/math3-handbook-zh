---
title: 权重格
---

所有有限维模的权重都位于$H^*$中的一个格中。

## 取整数值的权重

对$\lambda \in H^*$和$\alpha \in \Phi$，记$\langle\lambda, \alpha\rangle = \lambda(h_\alpha)$。当$\lambda$是根时，由@eq:rtsp-cartan-integer可知，此即第7章中的整数$\langle\lambda, \alpha\rangle$。因此由线性性，它就是第7章中在根所张成的实空间$E$上的配对。反射$s_\alpha(\lambda) = \lambda - \langle\lambda, \alpha\rangle\alpha$可延拓到$H^*$，$W$的作用也同样延拓。

::: definition def:hwm-weight-lattice (权重格)
$\Phi$的**权重格**是$\Lambda = \{\lambda \in H^* : \langle\lambda, \alpha\rangle \in \mathbb{Z} \text{ for all } \alpha \in \Phi\}$。
:::

::: lean def:hwm-weight-lattice
:::

$\Lambda$是$H^*$的一个子群。它包含根格$Q$（@thm:rtsp-euclidean）。

简单根的余根$h_{\alpha_1}, \dots, h_{\alpha_\ell}$构成$H$的一组基。因为基灵型的同构$H \cong H^*$把$h_{\alpha_i}$映到$2\alpha_i/(\alpha_i, \alpha_i)$，而$\Delta$是$H^*$的一组基。所以对偶基存在。

::: definition def:hwm-fundamental-weight (基本权重)
**基本权重**$\omega_1, \dots, \omega_\ell \in H^*$是满足$\langle\omega_i, \alpha_j\rangle = \delta_{ij}$的$1 \leq i, j \leq \ell$。
:::

::: lean def:hwm-fundamental-weight
:::

::: proposition prop:hwm-lattice-basis (权重格的基) {lean="none: needs the existence of the fundamental weights, which Mathlib does not give"}
元素$\lambda \in H^*$属于$\Lambda$当且仅当对所有$i$有$\langle\lambda, \alpha_i\rangle \in \mathbb{Z}$。因此，$\Lambda$是以$\omega_1, \dots, \omega_\ell$为基的自由阿贝尔群。它包含在$E$中，且$W$把它映到自身。
:::

::: proof
设$\Lambda'$为所有$\lambda$，且对任意$i$满足$\langle\lambda, \alpha_i\rangle \in \mathbb{Z}$。对每一个$\lambda \in H^*$都有$\lambda = \sum_i \langle\lambda, \alpha_i\rangle\omega_i$，因此$\omega_i$是群$\Lambda'$的一组基。特别地，$\alpha_i = \sum_j \langle\alpha_i, \alpha_j\rangle\omega_j$成立。这些整数的矩阵可逆，因为$\Delta$也是$H^*$的一组基。所以每个$\omega_i$都可以表示为$\Delta$的有理系数线性组合，且$\Lambda' \subseteq E$成立。

若$\lambda \in \Lambda'$，则$s_i\lambda = \lambda - \langle\lambda, \alpha_i\rangle\alpha_i$属于$\Lambda'$，因为$\alpha_i \in \Lambda'$。因此，对所有$w \in W$有$w\Lambda' = \Lambda'$（@thm:wgrp-generated）。设$\beta$是一个正根。由@prop:rsys-add-simple，存在$w \in W$和$i$，使得$\beta = w\alpha_i$。由@prop:wgrp-finite，$\langle\lambda, \beta\rangle = \langle w^{-1}\lambda, \alpha_i\rangle \in \mathbb{Z}$。由于$\langle\lambda, -\beta\rangle = -\langle\lambda, \beta\rangle$，这给出$\Lambda' = \Lambda$。
:::

因此，$\Lambda$中的点是一列$\ell$个整数$p_i = \langle\lambda, \alpha_i\rangle$。我们常把$p_1\omega_1 + \dots + p_\ell\omega_\ell$写成$(p_1, \dots, p_\ell)$。在$\mathfrak{sl}_n$中，有$\langle\varepsilon_k, \alpha_i\rangle = \delta_{ki} - \delta_{k,i+1}$，所以对$1 \leq k \leq n - 1$，有$\omega_k = \varepsilon_1 + \dots + \varepsilon_k$。

::: proposition prop:hwm-index (根格的指数) {lean="none: the index of the root lattice in the weight lattice is a determinant; Mathlib does not state it"}
设$A = (\langle\alpha_i, \alpha_j\rangle)$。则$\Lambda/Q$是一个有限群，阶为$\det A$。
:::

::: proof
$A$的各行是各$\alpha_i$在基$(\omega_j)$下的坐标。由@thm:fab-smith，存在$\Lambda$的基和$Q$的基，使该矩阵为$\operatorname{diag}(d_1, \dots, d_\ell)$，其中各$d_i \geq 0$是整数，且$\det A = \pm d_1 \cdots d_\ell$。由于$\det A \neq 0$，商群$\Lambda/Q$是各群$\mathbb{Z}/d_i$的直和，其阶为$\lvert\det A\rvert$。矩阵$A$等于Gram矩阵$((\alpha_i, \alpha_j))$乘以对角线上元素为$2/(\alpha_j, \alpha_j) > 0$的对角矩阵。基的Gram矩阵的行列式为正，所以$\det A > 0$。
:::

::: example ex:hwm-lattice-rank-two (秩为二的情形)
对于$A_2$，$A$的各行是$(2, -1)$和$(-1, 2)$，因此指数是$3$。这里$\omega_1 = \tfrac13(2\alpha_1 + \alpha_2)$和$\omega_2 = \tfrac13(\alpha_1 + 2\alpha_2)$。@fig:hwm-lattice-a2画出了这两个格。

对于$B_2$，我们取$\alpha_1 = \varepsilon_1 - \varepsilon_2$和$\alpha_2 = \varepsilon_2$（@ex:rsys-b2-base）。行是$(2, -2)$和$(-1, 2)$，索引是$2$。这里$\omega_1 = \varepsilon_1$和$\omega_2 = \tfrac12(\varepsilon_1 + \varepsilon_2)$（@fig:hwm-fundamental-b2）。

对于$G_2$，短根为$\alpha_1$，行是$(2, -1)$和$(-3, 2)$。索引是$1$，所以$\Lambda = Q$，具有$\omega_1 = 2\alpha_1 + \alpha_2$和$\omega_2 = 3\alpha_1 + 2\alpha_2$。
:::

::: figure fig:hwm-lattice-a2 {fig=a9-hwm-lattice-a2 width=0.72}
$A_2$ 的权重格。大点是根格 $Q$。小点和小环是其在 $\Lambda$ 中的另外两个陪集，分别属于 $\omega_1$ 和 $\omega_2$。箭头表示简单根和基本权重。
:::

::: figure fig:hwm-fundamental-b2 {fig=a9-hwm-fundamental-b2 width=0.62}
$B_2$的根与基本权重。阴影区域是基本室。点是$\Lambda$的点，其中较大的点属于$Q$。
:::

## 有限维模的权重

::: proposition prop:hwm-weights-integral (有限维模的权重) {lean="none: needs Weyl's theorem and the modules of sl2, which Mathlib does not have"}
设$V$是$\mathfrak{g}$-模，维数有限，$\mu$是$V$和$\alpha \in \Phi$的权。

1. $\mu \in \Lambda$.
2. $\dim V_{w\mu} = \dim V_\mu$ 对所有 $w \in W$ 成立。因此，$W$ 对 $V$ 的权重进行排列，且保持其重数。
3. 若$m = \langle\mu, \alpha\rangle \geq 0$，则$\dim V_{\mu - k\alpha} \geq \dim V_\mu$对$0 \leq k \leq m$成立。所以$\mu, \mu - \alpha, \dots, \mu - m\alpha$是权重。
:::

::: proof
设$S_\alpha$是由@eq:rtsp-triple的三元组$e_\alpha, h_\alpha, f_\alpha$张成的空间，它是$\mathfrak{sl}_2$的一个副本。空间$U = \sum_{k \in \mathbb{Z}} V_{\mu + k\alpha}$是有限维的$S_\alpha$-模，因为$e_\alpha$和$f_\alpha$使权改变$\pm\alpha$。元素$h_\alpha$在$V_{\mu + k\alpha}$上的作用为标量$m + 2k$，其中$m = \langle\mu, \alpha\rangle$。这些数随$k$不同而不同，所以$V_{\mu + k\alpha}$是$\mathfrak{sl}_2$的权$m + 2k$所对应的$U$的权空间。

由@prop:sltw-symmetric可知，$m$为整数，这证明了第一部分。权重$m$与$-m$在$U$中的重数相等，且$-m$属于$\mu - m\alpha = s_\alpha(\mu)$。反射生成$W$，因此第二部分得证。对于第三部分，设$0 \leq k \leq m$。权重$U$的重数从权重$-m$开始，以步长$2$递增，直至$0$或$1$，然后递减。因此，$m - 2k$的重数至少等于$m$的重数。
:::

::: definition def:hwm-dominant (主权重)
**主导权**也称主导整权，是满足$\langle\lambda, \alpha_i\rangle \geq 0$的$\lambda \in \Lambda$，其中$1 \leq i \leq \ell$。主导权的集合是$\Lambda^+$。
:::

::: lean def:hwm-dominant
:::

主导权重是闭合基本室$\overline{C}$中$\Lambda$的点，在@eq:wgrp-closed-chamber中。

## 权重的轨道

每条@prop:wgrp-fundamental-domain在$W$中的$\Lambda$轨道中恰好包含一个主导权。主导$\lambda$的轨道大小等于$\lvert W\rvert$除以稳定子的阶数。由@prop:wgrp-stabilizer可知，$s_i$与$\langle\lambda, \alpha_i\rangle = 0$生成稳定子。在$A_2$中，当$\lvert W\rvert = 6$成立时，$(a, b)$的轨道有$6$个点，对应于$a, b > 0$。当其中一数值为$0$时，轨道有$3$个点，而$0$的轨道仅有一个点。

下面的算法先找出主导权，然后只按顺序@eq:hwm-order向下进行，其中$\mu \leq \lambda$表示$\lambda - \mu$是单根之和。它用@eq:wgrp-point来计算$s_i\mu$。

::: algorithm alg:hwm-orbit (一个权重的轨道)
输入整数$\langle\alpha_i, \alpha_j\rangle$和其权重$\mu \in \Lambda$的数值$p_j$。输出轨道$W\mu$，以主导权重为首。

1. 只要某个$p_i$为负数，就把$\mu$换成$s_i\mu$。
2. 先建立一个列表，放入结果。按顺序考虑列表中的每个$\nu$，对每个满足$\langle\nu, \alpha_i\rangle > 0$的$i$，如果$s_i\nu$是新元素，就把它加入列表。
:::

若$p_i < 0$，则$s_i\mu = \mu - p_i\alpha_i > \mu$。轨道是有限的，所以步骤1会终止，并终止在轨道的主导权$\mu^+$处。特别地，$\mu \leq \mu^+$成立。现在设$\nu$是轨道上的任意一点。步骤1从$\nu$出发，一直上升到$\mu^+$。这条路径中从$\kappa$到$s_i\kappa$的每一步都满足$\langle\kappa, \alpha_i\rangle < 0$，所以$\langle s_i\kappa, \alpha_i\rangle > 0$。因此，步骤2可以沿这条路径返回，并找到$\nu$。函数`Orbit`在`examples/A9/weights`中就是这个算法。

::: check chk:hwm-weights
1. 将 $\mathfrak{sl}_3$ 的 $\varepsilon_1$、$\varepsilon_2$ 和 $\varepsilon_3$ 写成 $p_1\omega_1 + p_2\omega_2$ 的形式。其中哪些是主导的？
2. 求$A_2$、$B_2$和$G_2$在$-\omega_1$的轨道中的主导权重。
3. $\mu = \tfrac12\alpha_1$能否是$\mathfrak{sl}_2$的有限维模的权重？能否是$\mathfrak{sl}_3$的有限维模的权重？
:::
