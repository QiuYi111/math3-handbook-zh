---
title: 链接：作为作用于塔特模的自同态的环
---

本节讨论$\operatorname{End}(E)$作为 A6 意义下的模自同态环，如何作用于塔特模。

## End(E) 作用于塔特模 {#sec:isog-endomorphism-modules link=A6}

A6 第 1 章定义了模的（自）同态环$\operatorname{End}_R(M)$（@def:lmod-endomorphism-ring），并证明了$\operatorname{End}_R(R^n) \cong M_n(R^{\mathrm{op}})$（@thm:lmod-end-free）；对交换环$R$而言，这即是$M_n(R)$。设$\ell \neq p$为素数。自同态$\alpha$与$\ell$可交换，所以$\alpha_\ell(P_k) = (\alpha P_k)$是$T_\ell(E)$上的$\mathbb{Z}_\ell$-线性映射。由于$T_\ell(E) \cong \mathbb{Z}_\ell^2$，我们得到环同态
$$ \operatorname{End}(E) \to \operatorname{End}_{\mathbb{Z}_\ell}(T_\ell(E)) \cong M_2(\mathbb{Z}_\ell) , \qquad \alpha \mapsto \alpha_\ell . $$ {#eq:isog-tate-rep}
它是单射。若$\alpha_\ell = 0$，则$\alpha$消去每个阶为$\ell$的幂的点，因为每个这样的点都可写成某个$P_k$。非零同源的核有限，所以$\alpha = 0$。

取相容基并得到$\zeta_k = e_{\ell^k}(P_k, Q_k)$。@thm:isog-weil-properties的第5部分给出$\zeta_k^{\deg \alpha} = e_{\ell^k}(\alpha P_k, \alpha Q_k)$，且@prop:isog-galois-gl2证明中的计算得到$\zeta_k^{\det \alpha_\ell}$。因此，对每一个$k$，有$\det \alpha_\ell \equiv \deg \alpha$模$\ell^k$，且
$$ \det \alpha_\ell = \deg \alpha , \qquad \operatorname{tr} \alpha_\ell = \alpha + \hat{\alpha} . $$
对于迹，把第一个公式应用于$1 - \alpha$。这里对 2×2 矩阵$A$有$\det(I - A) = 1 - \operatorname{tr} A + \det A$，而由@thm:isog-endomorphism-classification的证明得$\deg(1 - \alpha) = 1 - (\alpha + \hat{\alpha}) + \deg \alpha$。所以$\alpha_\ell$的特征多项式就是该定理中的多项式$T^2 - tT + \deg \alpha$。对于定义在$\mathbb{F}_q$上的曲线的弗罗贝尼乌斯自同态，
$$ \#E(\mathbb{F}_q) = \deg(1 - \varphi) = \det(I - \varphi_\ell) . $$

对于$y^2 = x^3 - x$上的$[i]$，矩阵$A = [i]_2$满足$A^2 = -I$，迹为 0，行列式为 1。模 2 时，它作用于$E[2]$，交换$(1, 0)$和$(-1, 0)$。取基$P_1 = (1, 0)$、$Q_1 = (-1, 0)$，得$A \equiv \bigl(\begin{smallmatrix} 0 & 1 \\ 1 & 0 \end{smallmatrix}\bigr)$。其平方为$I$，模 2 时等于$-I$，与预期相符。

@eq:isog-tate-rep的单射性可推广到映射$\operatorname{End}(E) \otimes \mathbb{Z}_\ell \to M_2(\mathbb{Z}_\ell)$[@silverman2009，定理 III.7.4]。由于$M_2(\mathbb{Z}_\ell)$的秩为 4，这给出$\operatorname{End}(E)$的秩至多为 4，这是@thm:isog-endomorphism-classification第二部分的第一步。

::: check chk:isog-link-a6
1. 在$\mathbb{F}_5$上，对$y^2 = x^3 + x + 1$求系数$\varphi_\ell$的行列式$\det$和迹$\operatorname{tr}$。
2. 为什么没有自同态能通过矩阵$2I$作用于$T_\ell(E)$，除非它是$[2]$？
:::
