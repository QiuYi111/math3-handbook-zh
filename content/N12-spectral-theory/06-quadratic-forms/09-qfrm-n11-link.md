---
title: 域上的索伯列夫空间
---

## N11 中的相同空间 {#sec:qfrm-link-n11 link=N11}

N11 将$H_0^1(U)$定义为$C_c^\infty(U)$在$H^1(U)$中的闭包（@def:esb-sobolev-space）。用$0$延拓后，检验函数的范数保持不变，因此$Q_U = H_0^1(U)$；再由@prop:esb-energy-space，它就是 N9 的能量空间。在 Lipschitz 区域上，@thm:esb-trace-kernel将其刻画为迹为$0$的$u \in H^1(U)$组成的集合。当$p = 2$时，@prop:esb-zero-rules的第 2、3 部分包含了@lem:qfrm-lattice第 1、3 部分中的归属结论。将其应用于大球$B$对应的$U \cap B$，@prop:esb-zero-boundary包含第 2 部分的第二个结论。本章再次证明这些事实，因为 N11 不在 N12 闭包的覆盖范围内。

对于有界区域$U$，N11 用 Lax–Milgram 定理（@thm:ewk-existence的第 2 部分）在$H_0^1(U)$中求解$-\Delta u = f$。该弱解为$u = (-\Delta_U)^{-1} f$。如果$U$有界且边界属$C^2$类，则@thm:edq-boundary给出$u \in H^2(U)$，所以
$$ D(-\Delta_U) = H^2(U) \cap H_0^1(U) , $$
由@eq:edq-global，图范数等价于$H^2(U)$的范数。凸区域$U$也成立（@thm:edq-convex）。在内角处不成立：@prop:edq-corner讨论了@sec:qfrm-opening中的函数，而@ex:edq-l-shape就是我们的 L 形区域。

N11 证明了@lem:qfrm-compact-embedding，即 Rellich–Kondrachov 定理（@thm:esm-rellich-kondrachov）；在 Lipschitz 区域上，对$H^1(U)$也成立。它用@sec:qfrm-extensions中的形式（@thm:ewk-neumann，@prop:ewk-robin）处理 Neumann 问题和 Robin 问题，并估计有限元的误差（@thm:ewk-fem）。

N11 第 8 章继续讨论@thm:qfrm-dirichlet-compact。@thm:eei-spectrum给出极小极大公式。@cor:eei-monotone的第 3 部分对任意有界集上的$\lambda_k$成立，其中包含了@prop:qfrm-domain-inclusion对有界集的不等式。在有光滑边界的有界连通区域上，@thm:eei-principal表明第一特征值是单的，且有正的特征函数。由 Faber–Krahn 不等式（@eq:eei-faber-krahn），面积为$3$的 L 形区域满足$\lambda_1 \ge 18.168 / 3 = 6.056$。

::: check chk:qfrm-link-n11
1. 证明：用$0$延拓，将 N11 的$H_0^1(U)$等距映到$Q_U$上。
2. 正方形$(0, 1)^2$是凸的。根据@thm:edq-convex，正方形中哪些函数$u \in H_0^1$属于$-\Delta_U$的定义域？
:::
