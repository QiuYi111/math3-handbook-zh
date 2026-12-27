---
title: 补充阅读
---

## 历史

勒让德于1808年提出用$\frac{x}{\log x - 1.08366}$来估计$\pi(x)$[@legendre1808]。切比雪夫于1852年证明了数量级的正确性和贝尔特朗公设[@chebyshev1852]。黎曼于1859年将$\zeta(s)$解析延拓，并把它的零点与素数联系起来[@riemann1859]。J. Hadamard[@hadamard1896]和Ch.-J. de la Vallée Poussin[@vallee1896]于1896年证明了素数定理。Hadamard的论文证明$\zeta(s)$在直线$\sigma = 1$上没有零点，并由此推出素数定理。E. Landau于1903年给出了一个新证明[@landau1903]。S. 池原于1931年由N. Wiener的工作推出素数定理[@ikehara1931]，而Wiener的一般定理发表于1932年[@wiener1932]。初等证明发表于1949年[@selberg1949; @erdos1949]。D. J. Newman于1980年发表了他使用的围道[@newman1980]。我们采用D. Zagier的积分版本[@zagier1997]。

## 本章内容在全书中的位置

第5章用@thm:anpt-tauberian证明等差数列中的素数定理。第6章在直线$\sigma = 1$左侧找到一个没有零点的区域。第7章把它变成误差项，把误差与$\zeta(s)$的零点联系起来，并陈述Littlewood定理。第12章会回到$M(x)$。

## 其他书籍

@korevaar1982是纽曼方法的简要叙述。@montgomeryvaughan2007第8.1至8.3节给出了定理的形式、一个初等证明以及维纳与伊凯哈拉的定理。@ingham1932第1和第2章是一本经典著作。

Mathlib有素数定理[@mathlib2026]：`Chebyshev.tendsto_psi_div_atTop`、`Chebyshev.isEquivalent_theta_id`和`Nat.isEquivalent_primeCounting`。对于素数$p_n$，它只有$p_{n + 1} \sim p_n$，记作`Nat.isEquivalent_nth_prime_succ`。证明中用到`WienerIkehara.tendsto_sum_div`。从$\theta$到$\pi$的一步是`Chebyshev.primeCounting_eq_theta_div_log_add_integral`。我们在其中没有找到纽曼定理或塞尔伯格公式。本章的Lean模块可以是`Math3/T3/Ch03PrimeNumberTheorem.lean`。
