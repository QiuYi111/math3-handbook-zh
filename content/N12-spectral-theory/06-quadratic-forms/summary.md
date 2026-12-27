---
title: 本章小结
---

- 在L形区域上，狄利克雷特征函数在内角处的行为类似于$r^{2/3} \sin \frac{2\theta}3$：不在$H^2$中，而具有有限能量（@sec:qfrm-opening）。
- 一个在下方有界的形式是闭的，当且仅当它的定义域在形式范数下完备（@def:qfrm-closed），即当且仅当它是下半连续的（@prop:qfrm-lower-semicontinuous）。形式 $|u(0)|^2$ 在 $L^2(\mathbb{R})$ 中不可闭（@ex:qfrm-point-form）。
- 闭形式 $q \ge m$ 恰好对应一个自伴算子 $A \ge m$，且 $Q(q) = D((A - m)^{1/2})$（@thm:qfrm-representation）。
- 对称算子 $S \ge m$ 的 Friedrichs 扩张 $A_F$ 就是形式 $\bar q_S$ 对应的算子。它保持该下界，并且是在 $Q(\bar q_S)$ 中取定义域的唯一自伴扩张（@thm:qfrm-friedrichs）。
- 狄利克雷拉普拉斯算子 $-\Delta_U$ 是 $-\Delta$ 在 $C_c^\infty(U)$ 上的 Friedrichs 扩张（@def:qfrm-dirichlet-laplacian）。当 $U$ 有界时，它有紧预解式（@thm:qfrm-dirichlet-compact），且随着 $U$ 增大，$\lambda_1$ 减小（@prop:qfrm-domain-inclusion）。
- $e^{-tA}$保持正函数当且仅当$q(|u|) \le q(u)$（@thm:qfrm-beurling-deny），且$|e^{t\Delta_U} f| \le e^{t\Delta_V} |f| \le K_t * |f|$对于$U \subset V$（@prop:qfrm-domination）。
- 狄利克雷型、诺伊曼型和罗宾型给出三个算子，后两个带有自然边界条件（@ex:qfrm-interval-forms）。克雷因扩张是最小的非负扩张（@thm:qfrm-krein）。
- 有限元给出递减的上界（@alg:qfrm-fem-eigen）；在L形域上，角点使收敛速度降至$\frac43$。
- 在N11中，$Q_U = H_0^1(U)$；且对良好的边界，$D(-\Delta_U) = H^2(U) \cap H_0^1(U)$。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $Q(q)$ | 形式 $q$ 的形式定义域 | @sec:qfrm-forms |
| $q(u)$ | $q(u, u)$的值 | @sec:qfrm-forms |
| $\lVert u \rVert_q$ | 形式范数 | @sec:qfrm-forms |
| $q_S$ | 半有界算子的形式 $S$ | @sec:qfrm-forms |
| $\bar q$ | 闭形式的闭包 $q$ | @sec:qfrm-forms |
| $A_F$ | 弗里德里希扩展 | @sec:qfrm-friedrichs |
| $-\Delta_U$ | $U$ 的狄利克雷拉普拉斯算子 | @sec:qfrm-dirichlet |
| $Q_U$ | 狄利克雷拉普拉斯算子的形式定义域 | @sec:qfrm-dirichlet |
| $q_U$ | 狄利克雷拉普拉斯算子的形式 | @sec:qfrm-dirichlet |
| $-\Delta_R^N$ | 盒 $R$ 的诺伊曼拉普拉斯算子 | @sec:qfrm-dirichlet |
| $q_D$ | 在 (0, 1) 上的狄利克雷型 | @sec:qfrm-extensions |
| $q_N$ | 在 (0, 1) 上的诺伊曼形式 | @sec:qfrm-extensions |
| $q_h$ | 在 (0, 1) 上的罗宾形式 | @sec:qfrm-extensions |
| $A_K$ | 克雷因扩展 | @sec:qfrm-extensions |
| $V_\ell$ | 网格宽度为 $\ell$ 的分段线性函数 | @sec:qfrm-computing |
| $\lambda_\ell$ | 该网格上的有限元特征值 | @sec:qfrm-computing |
