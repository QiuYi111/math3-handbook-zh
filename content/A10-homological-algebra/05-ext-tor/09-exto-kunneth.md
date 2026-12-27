---
title: 万有系数与Künneth公式
---

## 张量积的上同调

设$R$是主理想整环，$C$和$D$是$R$-模的复形。$H(C)$和$H(D)$是否决定$H(C \otimes_R D)$？若$R$是域，则$H^n(C \otimes D) \cong \bigoplus_{p+q=n} H^p(C) \otimes H^q(D)$。一般情况下，Tor给出第二项，且不再有更多项，因为$\operatorname{Tor}_i$对$i \geq 2$为$0$。

::: theorem thm:exto-kunneth (复形的 Künneth 定理) {lean="none: the statement uses the tensor product of complexes, which Mathlib does not have"}
设$C$是主理想整环$R$上的平坦模复形，$D$是$R$-模的复形。对每个$n$，存在自然的正合列
$$ 0 \to \bigoplus_{p+q=n} H^p(C) \otimes_R H^q(D) \to H^n(C \otimes_R D) \to \bigoplus_{p+q=n+1} \operatorname{Tor}_1^R(H^p(C), H^q(D)) \to 0 . $$ {#eq:exto-kunneth}
当所有模$C^p$和$D^q$均为投射模时，它分裂。这就是**复形的 Künneth 定理**。
:::

::: proof
设$Z^p \subseteq C^p$为余循环，$B^p$为上边界。主理想整环$R$上平坦模的子模是无挠的，因此也是平坦的（@thm:injf-flat-torsion-free）。设$Z$和$B$分别是以这些模为项、微分为零的复形。除$d$在$B[1]$上的符号为$0$外，$C$的微分给出复形的正合列
$$ 0 \to Z \to C \xrightarrow{\ d\ } B[1] \to 0 . $$ {#eq:exto-zb}
模$B^{p+1}$平坦，因此在$- \otimes_R D$之后序列仍正合。模$Z^p$平坦且$Z$的微分为零，所以$H^n(Z \otimes_R D) = \bigoplus_{p+q=n} Z^p \otimes_R H^q(D)$，同理$H^n(B[1] \otimes_R D) = \bigoplus_{p+q=n+1} B^p \otimes_R H^q(D)$。

连接映射$H^n(B[1] \otimes_R D) \to H^{n+1}(Z \otimes_R D)$由包含映射$B^p \to Z^p$诱导。事实上，设$b = dc \in B^p$，设$z \in D^q$为余循环。则$c \otimes z$提升$b \otimes z$，且$d(c \otimes z) = dc \otimes z = b \otimes z$。

序列$0 \to B^p \to Z^p \to H^p(C) \to 0$是$H^p(C)$的平坦分解。因此$B^p \otimes_R H^q(D) \to Z^p \otimes_R H^q(D)$的余核为$H^p(C) \otimes_R H^q(D)$，核为$\operatorname{Tor}_1^R(H^p(C), H^q(D))$（@thm:exto-tor-balance）。长正合列说明：$H^n(C \otimes_R D)$是次数$n$的连接映射的核被次数$n - 1$的连接映射的余核扩张所得。这就是@eq:exto-kunneth。所有步骤对$C$和$D$都是自然的。

*分裂。* 设所有$C^p$为投射模。则$B^{p+1}$为投射模（@cor:exto-pid），因此对子模$L^p$有$C^p = Z^p \oplus L^p$。定义$\rho\colon C \to H(C)$为先投影到$Z^p$，再复合$Z^p \to H^p(C)$，其中$H(C)$的微分为零。则$\rho d = 0$，所以$\rho$是复形态射，且在同调上诱导恒等映射。类似地取$\rho'\colon D \to H(D)$。则$\rho \otimes \rho'$诱导映射$H^n(C \otimes_R D) \to \bigoplus H^p(C) \otimes_R H^q(D)$，它分裂第一个映射。
:::

用上同调指数时，$H_n(C \otimes_R D)$的Tor项有$p + q = n - 1$（@fig:exto-kunneth）。

::: figure fig:exto-kunneth {fig=a10-exto-kunneth width=0.95}
同调的Künneth定理中的两个和，其中$C = D$是射影平面的复形。位于$(p, q)$处的点是$H_p$与$H_q$的张量积，计入$n = p + q$。有色环是它们的$\operatorname{Tor}_1$，计入$n = p + q + 1$。
:::

::: example ex:exto-projective-planes (两个射影平面)
设$C$为同调度数$2, 1, 0$中的复$\mathbb{Z} \xrightarrow{2} \mathbb{Z} \xrightarrow{0} \mathbb{Z}$。它计算了实射影平面的同调：$H_0 = \mathbb{Z}$，$H_1 = \mathbb{Z}/2$和$H_2 = 0$。在@fig:exto-kunneth中我们读到
$$ H_0(C \otimes C) = \mathbb{Z}, \quad H_1 = (\mathbb{Z}/2)^2, \quad H_2 = \mathbb{Z}/2, \quad H_3 = \operatorname{Tor}_1(\mathbb{Z}/2, \mathbb{Z}/2) = \mathbb{Z}/2, \quad H_4 = 0 . $$
$H(C)$与自身的张量积无法观测到$H_3$。
:::

## 通用系数

::: theorem thm:exto-universal-coefficients (通用系数) {lean="none: the statement uses the tensor product of complexes, which Mathlib does not have"}
设$R$是主理想整环，$M$是$R$-模，$C$是投射$R$-模的复形。对每个$n$，存在关于$C$和$M$自然的正合列，
$$ 0 \to H_n(C) \otimes_R M \to H_n(C \otimes_R M) \to \operatorname{Tor}_1^R(H_{n-1}(C), M) \to 0 , $$ {#eq:exto-uct-homology}
$$ 0 \to \operatorname{Ext}_R^1(H_{n-1}(C), M) \to H^n(\operatorname{Hom}^\bullet(C, M)) \to \operatorname{Hom}_R(H_n(C), M) \to 0 . $$ {#eq:exto-uct-cohomology}
两者都分裂。这就是**复形的泛系数定理**。
:::

::: proof
第一个序列是@eq:exto-kunneth取$D = M$在次数$0$的情形。最后一个证明中的映射$\rho \otimes 1$使其分裂，即使$M$不是投射模。

对于第二项，记同调次数$n$中的模、循环和边界分别为$C_n$、$Z_n$和$B_n$。它们都是投射模，因此在每一度@eq:exto-zb都分裂。函子$\operatorname{Hom}(-, M)$给出复形的正合列，其各项为
$$ 0 \to \operatorname{Hom}(B_{n-1}, M) \to \operatorname{Hom}(C_n, M) \to \operatorname{Hom}(Z_n, M) \to 0 , $$
且外层复形的微分为零。除符号外，连接映射$\operatorname{Hom}(Z_n, M) \to \operatorname{Hom}(B_n, M)$是限制：将$f\colon Z_n \to M$延拓到$C_n$，再与$d$复合。由投射分解$0 \to B_n \to Z_n \to H_n(C) \to 0$可知，其核为$\operatorname{Hom}(H_n(C), M)$，余核为$\operatorname{Ext}_R^1(H_n(C), M)$。长正合列给出@eq:exto-uct-cohomology。与$\rho$复合，将$\operatorname{Hom}(H_n(C), M)$映到$H^n(\operatorname{Hom}^\bullet(C, M))$中的类，并分裂第二个映射。
:::

当$M = \mathbb{Z}/m$且$R = \mathbb{Z}$时，序列@eq:exto-uct-homology是@eq:lexh-bockstein的@sec:lexh-bockstein。定理还说明它分裂。

::: example ex:exto-not-natural (这些分裂不是自然的)
设$C$是次数$1$和$0$中的复形$\mathbb{Z} \xrightarrow{2} \mathbb{Z}$，$C'$是次数$1$中的$\mathbb{Z}$。次数$1$中的恒等映射是态射$f\colon C \to C'$。有$H_1(C) = 0$和$H_0(C') = 0$，因此$f$在同调上为$0$。但$H_1(C \otimes \mathbb{Z}/2) \to H_1(C' \otimes \mathbb{Z}/2)$是$\mathbb{Z}/2$的恒等映射。若有自然分裂，$f \otimes \mathbb{Z}/2$会在两个直和项上通过$f$在同调上诱导的映射作用，因而它是$0$。
:::

所以$C$的同调群决定带系数的同调群，但同调上的映射不决定带系数的映射。

::: check chk:exto-kunneth
1. 设$C$为射影平面的复形。对所有$n$，求$H_n(C \otimes \mathbb{Z}/2)$和$H^n(\operatorname{Hom}^\bullet(C, \mathbb{Z}))$。
2. 设$C$和$D$为自由阿贝尔群的复形，且满足$H(C) = \mathbb{Z}/3$和$H(D) = \mathbb{Z}/5$，各自只在一个次数非零。求$H(C \otimes D)$。
3. 证明中哪里用到了$R$是主理想整环？
:::
