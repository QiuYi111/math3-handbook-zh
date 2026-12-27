---
title: 拉普拉斯算子与旗流形
---

$V(\lambda)$的矩阵系数是$G$上一个微分算子的特征函数，其中一些构成$V(\lambda)$的一个副本。

## Casimir 算子

在$\mathfrak{g}$上选一个被$\operatorname{Ad}(G)$保持的数量积，再选一组标准正交基$X_1, \dots, X_d$。这个数量积的平移给出$G$上一个从两侧都不变的黎曼度量。向量$X \in \mathfrak{g}$作为左不变向量场作用在光滑函数上，在$s = 0$处等于$(Xf)(g) = \frac{d}{ds}f(g\exp sX)$。Casimir 算子为
$$ \Omega f = \sum_{k=1}^d X_k(X_kf) . $$ {#eq:wint-omega}
它不依赖于基的选择，因为从一组标准正交基到另一组的矩阵是正交矩阵。它就是该度量的 Laplace–Beltrami 算子：$X_k$的流是右平移，右平移保持 Haar 测度，所以$\operatorname{div} X_k = 0$，从而@prop:sutw-casimir的证明适用。有了@eq:mtor-form，数量积就在$i\mathfrak{t}$上和$i\mathfrak{t}^*$上给出数量积。本节中记作$|\mu|^2 = (\mu, \mu)$。

::: proposition prop:wint-laplacian (拉普拉斯算子的特征值) {lean="none: the statement uses the Laplace operator of a compact Lie group, which Mathlib does not have"}
每个矩阵元素$\varphi$的$V(\lambda)$满足
$$ -\Omega\varphi = c_\lambda\varphi , \qquad c_\lambda = |\lambda + \rho|^2 - |\rho|^2 = |\lambda|^2 + 2(\lambda, \rho) . $$ {#eq:wint-casimir}
此外 $c_\lambda > 0$ 对于 $\lambda \ne 0$。
:::

::: proof
对于$\varphi(g) = \langle v, gw \rangle$，有$X\varphi(g) = \langle v, gXw \rangle$。所以$\Omega\varphi$是$v$与$Cw$作为$V(\lambda)$上（取$C = \sum_k X_k^2$）的系数。对于$g \in G$，元素$\operatorname{Ad}(g)X_k$也是一组标准正交基，所以$gCg^{-1} = C$。由 Schur 引理，$C$是一个数。在权为$\lambda$的向量$v_\lambda \ne 0$上计算它。

*环面。* 设$H_1, \dots, H_r$为$i\mathfrak{t}$的一个正交归一基。$iH_j$是$\mathfrak{t}$的一个正交归一基，且$\sum_j (iH_j)^2v_\lambda = -\sum_j \lambda(H_j)^2v_\lambda = -|\lambda|^2v_\lambda$。

*根.* $\mathfrak{t}$的正交补是平面$\mathfrak{g} \cap (\mathfrak{g}_\alpha \oplus \mathfrak{g}_{-\alpha})$与$\alpha \in \Phi^+$的正交和。取$E = Y + iZ$和$F = -\sigma E = -Y + iZ$如@thm:mtor-su2-root所示。对于标量积的双线性扩展$B$，有$B(E, E) = 0$，因为$\operatorname{Ad}(T)$保持了$B$和$2\alpha \ne 0$。所以$Y \perp Z$和$|Y| = |Z|$。定理的证明给出$|Y|^2 + |Z|^2 = 2/(\alpha, \alpha)$。因此$\sqrt{(\alpha, \alpha)}\,Y$和$\sqrt{(\alpha, \alpha)}\,Z$是该平面的一组标准正交基。由$Y = \frac12(E - F)$和$Z = \frac1{2i}(E + F)$可得$Y^2 + Z^2 = -\frac12(EF + FE)$。现在$Ev_\lambda = 0$，因为$\lambda + \alpha$不是权重。所以$EFv_\lambda = [E, F]v_\lambda = \lambda(\alpha^\vee)v_\lambda$，且该平面贡献
$$ (\alpha, \alpha)(Y^2 + Z^2)v_\lambda = -\tfrac12(\alpha, \alpha)\lambda(\alpha^\vee)v_\lambda = -(\lambda, \alpha)v_\lambda . $$
所有平面的贡献之和是$-2(\lambda, \rho)v_\lambda$。由此得到$c_\lambda$。因为$\lambda$是支配权，$(\lambda, \rho) \ge 0$。所以$c_\lambda \ge |\lambda|^2$。
:::

由@thm:pewe-peter-weyl，这些系数张成$L^2(G)$的一个稠密子空间。所以数$c_\lambda$正好是$-\Omega$的全部特征值，并且$V(\lambda)$对$c_\lambda$的重数贡献$d_{V(\lambda)}^2$。

::: example ex:wint-casimir ($SU(2)$和$SU(3)$)
取$\langle X, Y \rangle = -2\operatorname{tr}(XY)$。则对每个根有$(\alpha, \alpha) = 1$。对于$SU(2)$和$\lambda = m\frac\alpha2$，得到$c_\lambda = \frac14(m + 1)^2 - \frac14 = \frac14m(m + 2)$，如@prop:sutw-casimir所示。对于$SU(3)$和$\lambda = a\omega_1 + b\omega_2$
$$ c_\lambda = \tfrac13(a^2 + ab + b^2) + a + b . $$ {#eq:wint-casimir-su3}
对于维度为$3$、$8$、$6$、$10$和$27$的表示，数$c_\lambda$分别是$\frac43$、$3$、$\frac{10}3$、$6$和$8$。除$0$外的最小特征值是$\frac43$，其重数为$9 + 9 = 18$，来源于$V(1, 0)$和$V(0, 1)$。
:::

## 作为函数空间的表示

对于$\lambda \in X^*(T)$，设$\Gamma(\lambda)$为光滑函数$f \colon G \to \mathbb{C}$的空间，且
$$ f(gt) = e^{-\lambda}(t)f(g) \;\; (t \in T) , \qquad Zf = 0 \;\; (Z \in \mathfrak{g}_{-\alpha}, \; \alpha \in \Phi^+) . $$ {#eq:wint-sections}
这里 $(X + iY)f = Xf + i(Yf)$。该群通过 $(af)(g) = f(a^{-1}g)$作用。

::: theorem thm:wint-borel-weil (Borel–Weil 定理) {lean="none: the statement uses holomorphic sections of line bundles on the flag manifold, which Mathlib does not have"}
如果$\lambda$是支配的，那么$\Gamma(\lambda) \cong V(\lambda)$。如果$\lambda$不是支配的，那么$\Gamma(\lambda) = 0$。
:::

::: proof
设$V = V(\mu)$。由@thm:pewe-frobenius，从$V$到满足第一个条件的函数的每个$G$-映射都具有形式$u \mapsto f_u$、$f_u(g) = \langle w, g^{-1}u \rangle$，其中$w \in V$。关于$T$的条件说明$tw = e^\lambda(t)w$。对$X \in \mathfrak{g}$，得到$Xf_u(g) = \langle w, -Xg^{-1}u \rangle = \langle Xw, g^{-1}u \rangle$。所以$Zf_u(g) = \langle (\sigma Z)w, g^{-1}u \rangle$，因为数量积对第一个变量是反线性的。$g^{-1}u$张成$V$，且$\sigma\mathfrak{g}_{-\alpha} = \mathfrak{g}_\alpha$。因此，所有$f_u$都在$\Gamma(\lambda)$中，当且仅当$w$有权重$\lambda$，且对所有$\alpha \in \Phi^+$都有$\mathfrak{g}_\alpha w = 0$。

设$w \ne 0$是这样的向量。在@prop:wint-laplacian的证明中，对$v_\lambda$可以取$w$，于是$C$以$-(|\lambda + \rho|^2 - |\rho|^2)$的方式作用在$w$上。但$C$是数$-(|\mu + \rho|^2 - |\rho|^2)$。所以$|\lambda + \rho| = |\mu + \rho|$。向量$w$被$E$消去，所以在属于$\alpha$的$SU(2)$表示中，它是权为$\lambda(\alpha^\vee) \ge 0$的权向量。因此$\lambda$是支配的。设$\kappa = \mu - \lambda$。则$\kappa \ge 0$，且$|\mu + \rho|^2 = |\lambda + \rho|^2 + 2(\lambda + \rho, \kappa) + |\kappa|^2$。后两项是$\ge 0$，所以$\kappa = 0$。因此，当$\lambda$是支配的时，$\Gamma(\lambda)$恰好包含一个$V(\lambda)$，不再包含其他$V(\mu)$。

还需证明$\Gamma(\lambda)$中没有其他元素。设$f \in \Gamma(\lambda)$。对于$V = V(\mu)$，函数$f_V = d_V\int_G \overline{\chi_V(a)}\,(af) \, da$也在$\Gamma(\lambda)$中，因为两个条件都是线性的且与作用可交换。它是$f$在$\mathcal{M}(\overline V)$中的部分，是$V$在$G$作用下的若干个副本的和（@thm:pewe-plancherel）。所以$f_V = 0$对$\mu \ne \lambda$成立，且$f$位于$V(\lambda)$的一个副本中，或等于$0$。
:::

::: example ex:wint-borel-weil (多项式)
设$G = SU(2)$和$\lambda = m\frac\alpha2$，所以$e^\lambda(d(t)) = e^{imt}$。矩阵$g$的第一列由第二列$z \in S^3$决定，所以$G$上的函数是$S^3$上的函数$h(z)$。第一个条件就是$h(e^{-it}z) = e^{-imt}h(z)$。空间$\mathfrak{g}_{-\alpha}$由$F$张成。不含$\bar z_1, \bar z_2$的$z_1, z_2$中多项式$h$，是矩阵$g$的全纯函数，在$SL(2, \mathbb{C})$上也成立。所以$Ff(g)$是$h$沿$g\exp(sF)$方向在$s = 0$处的导数。这个矩阵的第二列与$g$相同，所以$Ff = 0$。$m$次齐次多项式满足这两个条件，其维数是$m + 1$。由定理，它们正好组成$\Gamma(\lambda)$。作用$h(a^{-1}z)$就是@eq:sutw-action的作用。所以$\Gamma(\lambda)$就是第6章的空间$V_m$。当$m < 0$时，不存在这样的多项式，且$\Gamma(\lambda) = 0$。
:::

第一个条件说明$f$是定义在$G/T$上的线丛的一个截面，如同第7.8节所述。流形$G/T$称为旗流形，因为对于$U(n)$，其上的每一点都是满足$\dim L_k = k$的子空间链$L_1 \subset \dots \subset L_n = \mathbb{C}^n$。我们不加证明地陈述该定理的通常形式（Knapp@knapp2023，Bröcker 和 tom Dieck@broeckertomdieck1985）。流形$G/T$以及线丛都具有复结构，第二个条件说明该截面是全纯的。因此$V(\lambda)$是全纯截面的空间。

::: check chk:wint-laplacian
1. 求 $c_\lambda$，其中 $SO(3)$，以及 $3 \times 3$矩阵的标量积 $-\frac12\operatorname{tr}(XY)$，使得 $(\alpha, \alpha) = 1$。同时求每个特征值在 $L^2(SO(3))$上的重数。
2. $\Gamma(0)$是什么？
3. 若在$\mathfrak{g}$中的标量积乘以$s > 0$，则@prop:wint-laplacian会发生什么变化？
:::
