---
title: 相对熵
---

设$\mu$是可测空间上的概率测度，设$Y \ge 0$是具有$\int Y \, d\mu = 1$的函数。则$Y$是另一个概率测度$\nu$的密度。因此$\operatorname{Ent}(Y)$比较两个分布。

::: definition def:lsi-relative-entropy (相对熵作为熵)
设$\nu$和$\mu$是同一个可测空间上的概率测度。若$\nu$具有密度$h = d\nu / d\mu$，则
$$ D(\nu \Vert \mu) = \operatorname{Ent}_\mu(h) = \int h \log h \, d\mu = \int \log h \, d\nu , $$ {#eq:lsi-relative}
其中$\operatorname{Ent}_\mu$是概率$\mu$的熵。若$\nu$没有密度，则$D(\nu \Vert \mu) = \infty$。
:::

这是P3的相对熵，写作$H(\nu \mid \mu)$（@def:ldev-relative-entropy）。它非负，仅在$\nu = \mu$时等于$0$。它不具备对称性。如果$\nu$和$\mu$是乘积，则密度的对数是和，因此$D(\nu_1 \otimes \nu_2 \Vert \mu_1 \otimes \mu_2) = D(\nu_1 \Vert \mu_1) + D(\nu_2 \Vert \mu_2)$。

熵的对偶公式现在将相对熵与指数平均值联系起来。

::: theorem thm:lsi-variational (变分公式) {lean="none: planned with InformationTheory.klDiv"}
设$\mu$是概率测度，$f$有界且可测。则
$$ \log \int e^f \, d\mu = \sup_\nu \Big( \int f \, d\nu - D(\nu \Vert \mu) \Big) , $$ {#eq:lsi-variational}
其中$\nu$遍历所有概率测度。上确界在测度$\nu$处取得，其密度为$e^f / \int e^f \, d\mu$。
:::

@exr:lsi-variational由@thm:lsi-entropy-dual证明这一点。@fig:lsi-dual给出了两点上概率分布的被取上确界的表达式。

::: figure fig:lsi-dual {fig=p8-lsi-dual width=0.75 panels=1}
两点上的概率分布$\nu$，其中$\mu = (\frac12, \frac12)$，$f = (2, 0)$。横轴是第一个点的质量$p$。虚线是$\int f \, d\nu = 2p$，实线是$2p - D(\nu \Vert \mu)$。圆点是最大值$\log \frac{e^2 + 1}{2} = 1.434$，在$p = \frac{e^2}{e^2 + 1} = 0.881$处（细线）。
:::

两个测度律在任意可测空间上的总变差距离是
$$ d_{TV}(\nu, \mu) = \sup_A \lvert \nu(A) - \mu(A) \rvert , $$ {#eq:lsi-tv}
其中$A$遍历可测集合。相对熵对其进行控制。

::: theorem thm:lsi-pinsker (Pinser 不等式) {lean="none: not found in Mathlib"}
对同一可测空间上的概率测度$\nu$和$\mu$，
$$ d_{TV}(\nu, \mu)^2 \le \tfrac12 D(\nu \Vert \mu) . $$ {#eq:lsi-pinsker}
:::

把某个集合的示性函数的倍数代入$f$，**Pinsker 不等式**就由变分公式得出。

::: proof
设$A$为可测集，$p = \mu(A)$，$s = \nu(A) - p$。若$s < 0$，改取$A$的补集。所以设$s \ge 0$。取$f = \lambda \mathbf{1}_A$，对$\lambda \ge 0$用@eq:lsi-variational。由@lem:lln-hoeffding-lemma对变量$\mathbf{1}_A - p$成立，其取值落在长度为$1$的区间内，
$$ \lambda \nu(A) - D(\nu \Vert \mu) \le \log \int e^{\lambda \mathbf{1}_A} \, d\mu \le \lambda p + \frac{\lambda^2}{8} . $$
所以 $D(\nu \Vert \mu) \ge \lambda s - \lambda^2/8$。对于 $\lambda = 4s$，右边是 $2s^2$。对 $A$ 取上确界。
:::

::: example ex:lsi-coins (两枚硬币)
一枚公平硬币和一枚正面概率为$0.6$的硬币已知。第二个分布相对于第一个分布：答案“有偏向”可能改为“第二个分布相对于第一个分布”，但原文相对熵对象明确，保留。相对熵为$D = \log 2 + 0.6 \log 0.6 + 0.4 \log 0.4 = 0.0201$。一次抛掷时，Pinsker 不等式的界$\sqrt{D/2}$为$0.1003$，真实距离为$0.1$。抛掷$10$次时，相对熵为$10D$，界为$0.317$，真实距离为$0.256$。因此，对每个只能看到$10$次抛掷的检验，两枚硬币给出“有偏向”这一答案的概率之差至多为这个距离。
:::

::: check chk:lsi-relative
1. 找出$\{0, 1\}$上的两个分布$\nu$和$\mu$，使$D(\nu \Vert \mu) < \infty$且$D(\mu \Vert \nu) = \infty$。
2. @eq:lsi-variational对常数函数$f$说了什么？
:::
