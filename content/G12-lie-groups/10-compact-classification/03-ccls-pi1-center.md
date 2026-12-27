---
title: 基本群与中心
---

紧致群中哪些回路可以收缩为一点？看$SO(3)$，其中绕一根轴的所有旋转构成一个极大环面$T$。从$I$到$I$的完整一圈旋转作为一条旋转路径，是一个不能收缩的回路。但连续两圈旋转得到的回路却可以收缩。原因是这连续两圈是$SU(2)$中某条回路的像，而$SU(2)$是单连通的。这连续两圈旋转属于一个余根。下面我们证明，余根给出了$T$中回路之间的所有关系。

对于$H \in X_*(T)$，设$\ell_H$为带$0 \le s \le 2\pi$的环$\ell_H(s) = \exp(isH)$。对于余根，由@eq:mtor-phi-torus给出$\ell_{\alpha^\vee}(s) = \varphi_\alpha(d(s))$。这是$SU(2)$中一个环的像，因此在$G$（@fig:ccls-loop）中收缩为一点。

::: figure fig:ccls-loop {fig=g12-ccls-loop width=1.0}
为什么余根的环会收缩。左图：从$0$到$\alpha^\vee$在$i\mathfrak{t}$中的路径，在$T$中给出一个闭曲线。中图：$T$中的曲线是$d(s)$中的矩阵在球面$SU(2)$上的大圆的像。右图：在球面上，这个圆通过经过$I$的圆收缩为一点。
:::

## 单连通群的余根格

::: lemma lem:ccls-simply-connected-lattice (单连通群的余特征) {lean="none: the statement uses the coroots of a compact Lie group, which this library has not defined yet"}
设$\widetilde S$是紧致单连通李群，极大环面为$T$，$\{\alpha_1, \dots, \alpha_\ell\}$是$\Phi$的一个基。则$X_*(T) = \mathbb{Z}\Phi^\vee$，且$\alpha_1^\vee, \dots, \alpha_\ell^\vee$是这个格的一组基。
:::

::: proof
设$\mathfrak{s}$是$\widetilde S$的李代数。由@cor:ccls-semisimple知该群是半单的。所以$\alpha_1^\vee, \dots, \alpha_\ell^\vee$是$i\mathfrak{t}$的一个基。由@thm:mtor-su2-root知所有余根都在$X_*(T)$中。设$H \in X_*(T)$。基本权$\omega_1, \dots, \omega_\ell$满足$\omega_i(\alpha_j^\vee) = \delta_{ij}$，所以$H = \sum_i \omega_i(H)\alpha_i^\vee$。我们证明$\omega_i(H)$是整数。权$\omega_i$是支配的，所以存在$\mathfrak{s}_{\mathbb{C}}$的有限维不可约模，其最高权为$\omega_i$（@cor:hwm-finite-classification）。由于$\widetilde S$单连通，这个模是$\widetilde S$的表示$\rho$的导数（@thm:lcor-integrate）。对于权为$\omega_i$的向量$v \ne 0$，我们得到$v = \rho(e)v = \rho(\exp(2\pi iH))v = e^{2\pi i\omega_i(H)}v$。所以$\omega_i(H) \in \mathbb{Z}$。
:::

## 基本群

::: theorem thm:ccls-fundamental-group (从共根出发的基本群) {lean="none: the statement uses the coroots of a compact Lie group, which this library has not defined yet"}
设$T$是紧连通李群$G$的极大环面。映射$H \mapsto [\ell_H]$是从$X_*(T)$到$\pi_1(G, e)$的满同态，其核为$\mathbb{Z}\Phi^\vee$。所以
$$ \pi_1(G) \cong X_*(T)/\mathbb{Z}\Phi^\vee . $$ {#eq:ccls-pi1}
:::

::: proof
设$\mathfrak{g} = \mathfrak{z} \oplus \mathfrak{s}$，并设$p \colon \widetilde S \to G$如@thm:ccls-structure中所述。群$\widehat G = \mathfrak{z} \times \widetilde S$是单连通的，$q(Z, k) = \exp(Z)p(k)$是到$G$的同态，且其导数是双射。所以$q$是$G$的万有覆盖，我们可以用李代数$\mathfrak{g}$来处理$\widehat G$。设$\widehat{\exp}$是$\widehat G$的指数映射。设$\mathfrak{t}_{\mathfrak{s}} = \mathfrak{t} \cap \mathfrak{s}$，并设$T_S$是$\widetilde S$的李代数为该李代数的极大环面。

*$\ell_H$的提升。* 路径$s \mapsto \widehat{\exp}(isH)$是起点为$e$的$\ell_H$的提升。由@thm:lcor-universal-cover-group可知，把闭路类映到其提升终点的映射是$\pi_1(G, e)$到$\ker q$的同构。因此我们必须研究从$X_*(T)$到$\ker q$的映射$H \mapsto \widehat{\exp}(2\pi iH)$。它是同态，因为$\mathfrak{t}$是阿贝尔群。

*核。* 把$H = H_1 + H_2$写成$H_1 \in i\mathfrak{z}$与$H_2 \in i\mathfrak{t}_{\mathfrak{s}}$之和。则$\widehat{\exp}(2\pi iH)$是$2\pi iH_1$和$\exp(2\pi iH_2) \in \widetilde S$组成的对。它恰好是单位元，当且仅当$H_1 = 0$且$H_2 \in X_*(T_S)$。由@lem:ccls-simply-connected-lattice可知，这意味着$H \in \mathbb{Z}\Phi^\vee$。

*满射。* $\ker q$中的元素在$\widehat G$中是中心的。由@cor:mtor-center知$\widehat G$的中心是$\mathfrak{z} \times Z(\widetilde S)$，且$Z(\widetilde S) \subseteq T_S$。所以$\ker q$中的每个元素都是$\widehat{\exp}(2\pi iH)$，其中$H \in i\mathfrak{t}$。由于$q$把它映到$e$，我们在$G$中有$\exp(2\pi iH) = e$，所以$H \in X_*(T)$。
:::

::: corollary cor:ccls-simply-connected (单连通群) {lean="none: the statement uses the coroots of a compact Lie group, which this library has not defined yet"}
紧连通李群$G$单连通，当且仅当$X_*(T) = \mathbb{Z}\Phi^\vee$，也当且仅当$G$是半单的且$X^*(T) = P$。
:::

::: proof
第一个命题是@eq:ccls-pi1。如果$X_*(T) = \mathbb{Z}\Phi^\vee$，则余根张成$i\mathfrak{t}$，所以$i\mathfrak{t}$中没有$H \ne 0$是所有根的零点，且$\mathfrak{z} = 0$。对于半单的$G$，由@eq:ccls-weight-lattice知格$P$是$\mathbb{Z}\Phi^\vee$的对偶，且$X^*(T)$是$X_*(T)$的对偶。所以这两个方程等价。
:::

::: example ex:ccls-classical-pi1 (经典群)
我们使用@ex:mtor-classical-tori的坐标，所以对$U(n)$、$SO(2n)$、$SO(2n + 1)$和$Sp(n)$有$X_*(T) = \mathbb{Z}^n$。设$\mathbf{e}_1, \dots, \mathbf{e}_n$为标准基。如果一个根在对偶坐标中是$\alpha$，那么关于标准内积有$\alpha^\vee = 2\alpha/(\alpha, \alpha)$，而$W$保持这个内积。

- $U(n)$：余根是$\mathbf{e}_j - \mathbf{e}_k$。它们生成坐标和为$0$的整数向量。所以由坐标之和可得$\pi_1(U(n)) \cong \mathbb{Z}$。
- $SU(n)$：这里$X_*(T)$由坐标和为$0$的整数向量组成。所以$\pi_1(SU(n)) = 0$。
- $SO(2n + 1)$：根$\pm\mathbf{e}_j \pm \mathbf{e}_k$就是自身的余根，而$\pm\mathbf{e}_j$的余根是$\pm2\mathbf{e}_j$。它们生成坐标和为偶数的整数向量。所以$\pi_1 \cong \mathbb{Z}/2$。
- $SO(2n)$（$n \ge 2$）：余根$\pm\mathbf{e}_j \pm \mathbf{e}_k$生成同一个格，且$\pi_1 \cong \mathbb{Z}/2$。对于$n = 1$，没有余根，且$\pi_1(SO(2)) \cong \mathbb{Z}$。
- $Sp(n)$：根 $\pm2\mathbf{e}_j$ 的共根是 $\pm\mathbf{e}_j$。因此 $\mathbb{Z}\Phi^\vee = \mathbb{Z}^n$ 和 $\pi_1(Sp(n)) = 0$。

这些是@thm:gsub-pi1-classical中的群，它们来自球面和正合序列。
:::

## 中心

设$P^\vee = \{H \in i\mathfrak{t} : \alpha(H) \in \mathbb{Z} \text{ for all } \alpha \in \Phi\}$。若$G$是半单的，则这就是$\mathbb{Z}\Phi$的对偶格。

::: theorem thm:ccls-center (由根求中心) {lean="none: the statement uses the roots of a compact Lie group, which this library has not defined yet"}
设$T$是紧连通李群$G$的一个极大圆子群。

1. $Z(G) \cong \operatorname{Hom}(X^*(T)/\mathbb{Z}\Phi, U(1))$，且$H \mapsto \exp(2\pi iH)$给出同构$P^\vee/X_*(T) \cong Z(G)$。
2. 如果$G$是半单的，则$|Z(G)| \cdot |\pi_1(G)| = [P : \mathbb{Z}\Phi]$。这个数是卡坦矩阵的行列式。
3. 设$\widetilde S$是紧致单连通的，其格为$\mathbb{Z}\Phi \subseteq P$。对每个满足$\mathbb{Z}\Phi \subseteq L \subseteq P$的格$L$，恰好存在一个$Z(\widetilde S)$的子群$\Gamma$，使得$\widetilde S/\Gamma$的极大环面的特征格是$L$。所以这些商群对应于$P/\mathbb{Z}\Phi$的子群。
:::

::: proof
*第一部分。* 第一个命题是@lem:ccls-center-bound。对于$t = \exp(2\pi iH)$，我们有$e^\alpha(t) = e^{2\pi i\alpha(H)}$。所以$t$是中心的，当且仅当$H \in P^\vee$；而$t = e$是单位元，当且仅当$H \in X_*(T)$。

*第 2 部分。* 对同秩的两个格$M \subseteq N$，存在$N$的一组基$n_1, \dots, n_r$和整数$d_j \ge 1$，使得$d_1n_1, \dots, d_rn_r$是$M$的一组基（@prop:snf-stacked）。所以$N/M$以及对偶格的商$M^*/N^*$都同构于$\bigoplus_j \mathbb{Z}/d_j$。取$M = \mathbb{Z}\Phi^\vee$和$N = X_*(T)$，得到$|\pi_1(G)| = [P : X^*(T)]$。由于$|Z(G)| = [X^*(T) : \mathbb{Z}\Phi]$，乘积是$[P : \mathbb{Z}\Phi]$。由@prop:hwm-index，这个指数是行列式。

*第三部分。* 由第一部分和@lem:ccls-simply-connected-lattice可知$Z(\widetilde S) \cong P^\vee/\mathbb{Z}\Phi^\vee$。所以子群$\Gamma$对应于满足$\mathbb{Z}\Phi^\vee \subseteq L' \subseteq P^\vee$的格$L'$，而$L'$是$\widetilde S/\Gamma$的余特征格。其对偶$L$是特征格，且$L' \mapsto L$是到$\mathbb{Z}\Phi$与$P$之间的格的映射，且是双射。
:::

最大的格$L = P$给出$\widetilde S$，最小的格$L = \mathbb{Z}\Phi$给出$\widetilde S/Z(\widetilde S)$，它的中心是平凡的。不同的格可以给出同构的群，如@prop:ccls-four-groups所示。

::: proposition prop:ccls-centers (单连通群的中心) {lean="none: the proof is long and is left to a later pass"}
设$\Phi$不可约。对于类型$A_n$，群$P/\mathbb{Z}\Phi$是阶为$n + 1$的循环群；对于$B_n$和$C_n$，它的阶为$2$。对于$D_n$，若$n$为奇数，则它是$\mathbb{Z}/4$；若$n$为偶数，则它是$\mathbb{Z}/2 \times \mathbb{Z}/2$。对于$E_6$，它的阶为$3$；对于$E_7$，它的阶为$2$；对于$E_8$、$F_4$和$G_2$，它是平凡群。
:::

::: proof
这些阶是@prop:dynk-det中的行列式。阶为$1$、$2$或$3$的群是循环群。对于$A_n$，该群对偶于$SU(n + 1)$的中心，而该中心是循环的（@prop:mtor-classical）。设类型为$D_n$，$n \ge 4$。格$\mathbb{Z}\Phi$由和为偶数的$m \in \mathbb{Z}^n$组成。向量$\lambda$属于$P$，当且仅当所有满足$j \ne k$的$\lambda_j \pm \lambda_k$都是整数。所以要么所有$\lambda_j$都是整数，要么都在$\tfrac{1}{2} + \mathbb{Z}$中。用$\mathbf{s} = \tfrac{1}{2}(1, \dots, 1)$，四个类分别是$0$、$\mathbf{e}_1$、$\mathbf{s}$和$\mathbf{s} + \mathbf{e}_1$的类。这里$2\mathbf{e}_1 \in \mathbb{Z}\Phi$。向量$2\mathbf{s} = (1, \dots, 1)$的和为$n$，所以它属于$\mathbb{Z}\Phi$，当且仅当$n$为偶数。若$n$为奇数，则$\mathbf{s}$的类的阶为$4$。若$n$为偶数，则所有类的阶至多为$2$。
:::

::: example ex:ccls-su4 ($\mathfrak{su}(4)$的三个群)
这里$P/\mathbb{Z}\Phi$是阶为$4$的循环群，因此它有三个子群。它们给出$SU(4)$（$\pi_1 = 0$）、$SU(4)/\{\pm I\}$（$\pi_1 \cong \mathbb{Z}/2$）和$PSU(4) = SU(4)/Z(SU(4))$（$\pi_1 \cong \mathbb{Z}/4$）。这三个基本群不同，所以这三个群不同构。第二个群是$SO(6)$：由@thm:lcor-low-rank知它的代数是$\mathfrak{su}(4)$，其基本群的阶为$2$。
:::

::: check chk:ccls-pi1
1. 对于$SO(3)$，在满足$X_*(T) = \mathbb{Z}$的坐标中，余根和$X_*(T)$是什么？
2. 为什么$T$中的余根环在$G$中可缩，而在$T$中不可缩？
3. 如果$G$是环面，@thm:ccls-center关于$Z(G)$说明了什么？
:::
