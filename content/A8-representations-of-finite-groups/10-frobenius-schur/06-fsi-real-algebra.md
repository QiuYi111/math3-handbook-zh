---
title: 实群代数与舒尔指数
---

## 实模及其复化

由@thm:msk-maschke可知，$\mathbb{R}[G]$是半单的。A6 得到了$\mathbb{R}[S_3] \cong \mathbb{R} \times \mathbb{R} \times M_2(\mathbb{R})$（A6，@prop:artw-cs3）和$\mathbb{R}[Q_8] \cong \mathbb{R}^4 \times \mathbb{H}$（A6，@prop:artw-rq8）。这三种类型解释了这些因子。

对于实表示$W$，令$W_{\mathbb{C}} = \mathbb{C} \otimes_{\mathbb{R}} W$。$W$的实基也是$W_{\mathbb{C}}$的复基，且矩阵相同，因此特征相同。缠结映射$U \to W$满足线性方程组$f\rho_U(g) = \rho_W(g)f$，这些方程组的系数是实数。实系数线性方程组的复解，是其实解的复线性组合。所以
$$ \operatorname{Hom}_{\mathbb{C}G}(U_{\mathbb{C}}, W_{\mathbb{C}}) \cong \mathbb{C} \otimes_{\mathbb{R}} \operatorname{Hom}_{\mathbb{R}G}(U, W) , $$ {#eq:fsi-hom-complex}
并且对$U = W$，这是一个代数同构。

::: theorem thm:fsi-real-wedderburn (实群代数) {lean="none: Mathlib has the Wedderburn-Artin theorem but not the decomposition of the real group algebra of a finite group, and the proof is left to a later pass"}
设$\chi_1, \dots, \chi_a$为$G$的实型不可约特征，$\psi_1, \dots, \psi_b$为四元数型不可约特征，$\{\theta_1, \overline{\theta_1}\}, \dots, \{\theta_c, \overline{\theta_c}\}$为复型配对。则
$$ \mathbb{R}[G] \cong \prod_{s = 1}^{a} M_{\chi_s(1)}(\mathbb{R}) \times \prod_{t = 1}^{b} M_{\psi_t(1)/2}(\mathbb{H}) \times \prod_{u = 1}^{c} M_{\theta_u(1)}(\mathbb{C}) . $$
:::

::: proof
由A6，@thm:artw-artin-wedderburn，$\mathbb{R}[G] \cong \prod_i M_{n_i}(D_i)$，其中$W_i$遍历单模，$n_i$是$\mathbb{R}[G]$中$W_i$的个数，而$D_i$是除环$E_i = \operatorname{End}_{\mathbb{R}G}(W_i)$的反环。由A6，@thm:csa-frobenius，$E_i$是$\mathbb{R}$、$\mathbb{C}$或$\mathbb{H}$，且它们都与自己的反环同构，对$\mathbb{H}$通过共轭实现。对于单模$W$，设$E = \operatorname{End}(W)$，@eq:fsi-hom-complex给出$\operatorname{End}(W_{\mathbb{C}}) \cong \mathbb{C} \otimes E$。若$W_{\mathbb{C}} \cong \bigoplus_k V_k^{m_k}$，其中$V_k$互异且不可约，则其维数为$\sum_k m_k^2$。

若$E = \mathbb{R}$，则$\sum m_k^2 = 1$，所以$W_{\mathbb{C}}$是不可约的。它有实矩阵，因此属于实类型。

若$E = \mathbb{C}$，则$\sum m_k^2 = 2$，所以$W_{\mathbb{C}} = V_1 \oplus V_2$带有$V_1 \not\cong V_2$。映射$c(z \otimes w) = \overline{z} \otimes w$是反线性的，与$G$可交换，并且恰好固定$W$。因此$c(V_1)$是一个子表示，其特征标为$\overline{\chi_{V_1}}$。若$\chi_{V_1}$为实数，则$c(V_1) = V_1$，且$W \cap V_1$将是$W$的实子表示。它包含$v + c(v)$和$i(v - c(v))$（对应于$v \in V_1$），因此不是$0$，也不是$W$，因为$W$张成$W_{\mathbb{C}}$。这不可能，因为$W$是不可约的。所以$V_1$具有复类型，且$\chi_{V_2} = \overline{\chi_{V_1}}$。

若$E = \mathbb{H}$，则由A6得$\operatorname{End}(W_{\mathbb{C}}) \cong \mathbb{C} \otimes \mathbb{H} \cong M_2(\mathbb{C})$，@prop:csa-h-tensor-c。此代数不具备交换性，故$W_{\mathbb{C}} \cong V \oplus V$，且$V$具有实特征$\frac{1}{2}\chi_W$。

每个不可约$V$都出现在$\mathbb{C}[G] = \bigoplus_i (W_i)_{\mathbb{C}}^{n_i}$中，由@eq:fsi-hom-complex知它只出现在一个$(W_i)_{\mathbb{C}}$中。若$V$是实型，则$V = U_{\mathbb{C}}$，其中$U$单且$\operatorname{End}(U) = \mathbb{R}$。因此情形$E = \mathbb{H}$中的$V$属于四元数型，三种情形对应三种类型。由@thm:msk-regular知，$V$在$\mathbb{C}[G]$中出现$\chi_V(1)$次。所以前两种情形有$n_i = \chi_V(1)$，第三种情形有$2n_i = \chi_V(1)$。
:::

对于$Q_8$，由此得到$\mathbb{R}[Q_8] \cong \mathbb{R}^4 \times \mathbb{H}$（如A6中那样）和$\mathbb{C}[Q_8] \cong \mathbb{C}^4 \times M_2(\mathbb{C})$（@fig:fsi-real-algebra）。也有$\mathbb{R}[C_3] \cong \mathbb{R} \times \mathbb{C}$，其中$\mathbb{C}$作用在@fig:fsi-rotation所在的平面上。对于$A_4$，得到$\mathbb{R}[A_4] \cong \mathbb{R} \times \mathbb{C} \times M_3(\mathbb{R})$和$12 = 1 + 2 + 9$。

::: figure fig:fsi-real-algebra {fig=a8-fsi-real-algebra width=0.95}
$\mathbb{R}[Q_8] \cong \mathbb{R}^4 \times \mathbb{H}$的块（上）和$\mathbb{C}[Q_8] \cong \mathbb{C}^4 \times M_2(\mathbb{C})$的块（下）。在$\mathbb{C}$上，$\psi$的块$\mathbb{H}$变为$M_2(\mathbb{C})$。
:::

## 实形式是唯一的

$V$的一个*实形式*是一个实表示$U$，满足$U_{\mathbb{C}} \cong V$。设$V$是不可约的实型表示，它有两个实形式$\rho, \rho' : G \to \mathrm{GL}_n(\mathbb{R})$，把它们扩展到代数同态$f, f' : \mathbb{R}[G] \to M_n(\mathbb{R})$。由$e_\chi$确定的@thm:chor-central-idempotents中的幂等元是实的，$f$和$f'$都把它映到$1$。因此$f(x) = f(e_\chi x)$，$f'$也一样。理想$A = e_\chi\mathbb{R}[G]$是@thm:fsi-real-wedderburn中关于$\chi$的因子$M_n(\mathbb{R})$，因为$e_\chi$和该因子的单位元在每个不可约表示上的作用相同。对$A$上作用的$f$和$f'$应用斯科伦-诺特（Skolem-Noether）定理（A6，@thm:csa-skolem-noether），存在$u \in \mathrm{GL}_n(\mathbb{R})$，使得在$A$上$f'(x) = uf(x)u^{-1}$。结合$x = e_\chi g$便得到$\rho'(g) = u\rho(g)u^{-1}$。

## 施尔指数

在$\mathbb{C}$的子域$F$上，一个表示可能无法用$F$上的矩阵写出，即使$F$包含其特征标的所有值。Schur用一个整数[@schur1906]来衡量这种失败。

::: definition def:fsi-schur-index (施尔指数)
设$\chi$是$G$的一个不可约特征，设$F \subseteq \mathbb{C}$是一个包含$\chi$所有值的域。**舒尔指数**$m_F(\chi)$是最小的$m \ge 1$，使得$m\chi$是定义在$F$上的一个表示的特征。
:::

::: lean def:fsi-schur-index
:::

这样的$m$存在，且$m_F(\chi) \le \chi(1)$。确实$\chi(g^{-1}) = \overline{\chi(g)} \in F$，因此$e_\chi \in F[G]$。左理想$F[G]e_\chi$是关于$F$的表示。在$\mathbb{C}$上它变为$\mathbb{C}[G]e_\chi$，这包含$\chi(1)$个$V$由@thm:chor-central-idempotents和@thm:msk-regular构成。施图姆证明了$m_F(\chi)$整除$\chi(1)$[@schur1906]。

对实值的$\chi$，$m_{\mathbb{R}}(\chi)$在实型时为$1$，在四元数型时为$2$，其中$W_{\mathbb{C}} \cong V \oplus V$。对$F \subseteq \mathbb{R}$，$m_F(\chi) \ge m_{\mathbb{R}}(\chi)$。

取 $\psi$ 的 $Q_8$ 和 $F = \mathbb{Q}$。由于 $\nu(\psi) = -1$，我们有 $m_{\mathbb{Q}}(\psi) \ge 2$。有理四元数 $a + bi + cj + dk$ 满足 $a, b, c, d \in \mathbb{Q}$ 构成 $Q_8$ 在 $\mathbb{Q}$ 上的一个维数为 $4$ 的表示，其中 $Q_8$ 通过左乘作用。左乘以 $-1$ 的迹为 $-4$，而左乘以 $\pm i$，$\pm j$，$\pm k$ 的迹为 $0$。因此其特征标为 $2\psi$，且 $m_{\mathbb{Q}}(\psi) = 2$。在 $\mathbb{Q}(i)$ 上，@sec:fsi-opening 的矩阵 $\sigma$ 给出 $m_{\mathbb{Q}(i)}(\psi) = 1$。

## 有限域

设$k$是特征不整除$|G|$的有限域。由@thm:msk-maschke和A6，@thm:artw-artin-wedderburn，$k[G] \cong \prod_i M_{n_i}(D_i)$，其中$D_i$是有限除环。由韦德伯恩小定理（A6，@thm:csa-little-wedderburn），每个$D_i$都是域。所以不会出现像$\mathbb{H}$这样的东西，从这个意义上说，有限域上的舒尔指数都是$1$。例如，取前言中$\mathrm{SL}_2(\mathbb{F}_3)$里的$Q_8$。它的矩阵$1$、$i$、$j$、$k$张成$M_2(\mathbb{F}_3)$，且$\mathbb{F}_3[Q_8] \cong \mathbb{F}_3^4 \times M_2(\mathbb{F}_3)$。

::: check chk:fsi-real-algebra
1. 将$\mathbb{R}[C_4]$表示为域的乘积。
2. 验证@thm:fsi-real-wedderburn中的维度相加是否等于$|G|$。
3. 为$Q_8$的每一个不可约特征$\chi$求$m_{\mathbb{R}}(\chi)$。
:::
