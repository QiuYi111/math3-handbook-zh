---
title: 练习
---

::: exercise exr:oar-compute-sums {level=1}
计算每个序数，并以康托正常形式写出它。

1. $3 + \omega + 5$
2. $\omega + 3 + \omega^2$
3. $(\omega + 1) + (\omega + 1)$
4. $2 \cdot \omega \cdot 3$
5. $\omega \cdot 2 \cdot \omega$
6. $(\omega \cdot 2 + 1) \cdot 2$
7. $(\omega + 5) \cdot \omega$
8. $\omega \cdot (\omega + 5)$
:::

::: exercise exr:oar-normal-forms {level=1}
1. 化为康托正常形式：$\omega \cdot 3 + \omega^2 \cdot 2 + \omega^3 + 4$；$(\omega^2 + \omega + 1) \cdot 3$；$(\omega + 2)^2$；$\omega^{1 + \omega} \cdot 2 + \omega^{\omega + 1}$。
2. 用康托正常形式写出，其中$2^\omega = \omega$：$2^{\omega + 3}$和$2^{\omega \cdot 2 + 1}$。
3. 用$2$进制的正规形写出$\omega + 5$。
:::

::: exercise exr:oar-which-equalities {level=1}
下列哪些命题对所有序数$\alpha$、$\beta$和$\gamma$都成立？对于每一个不成立的命题，给出反例序数。

1. $\alpha + \beta = \beta + \alpha$
2. $(\alpha + \beta) \cdot \gamma = \alpha \cdot \gamma + \beta \cdot \gamma$
3. $\alpha \cdot (\beta + \gamma) = \alpha \cdot \beta + \alpha \cdot \gamma$
4. $(\alpha \cdot \beta)^\gamma = \alpha^\gamma \cdot \beta^\gamma$
5. $\alpha^{\beta + \gamma} = \alpha^\beta \cdot \alpha^\gamma$
6. 如果 $\beta + \alpha = \gamma + \alpha$，那么 $\beta = \gamma$
7. 如果 $\alpha < \beta$，那么 $\alpha + \gamma < \beta + \gamma$
8. $\alpha^2 = \alpha \cdot \alpha$
:::

::: exercise exr:oar-order-pictures {level=1}
给出每个良序的序型。

1. $\mathbb{N}$之后接着一个$\{0, 1, 2\}$的副本。
2. $\{0, 1, 2\}$之后接着一个$\mathbb{N}$的副本。
3. $\mathbb{N} \times \{0, 1, 2\}$，先按第一个坐标排序，再按第二个坐标排序；同一集合按第二个坐标排序，再按第一个坐标排序。
4. 集合$\{m - \tfrac{1}{n} : m, n \ge 1\}$，配备$\mathbb{Q}$的通常序。
5. 集合$\mathbb{N}^3$，按第一个坐标、然后第二个坐标、再第三个坐标排序。
6. $\mathbb{N}$的有限子集，当对称差$(A \setminus B) \cup (B \setminus A)$的最大元素在$B$中时，记作$A < B$。
:::

::: exercise exr:oar-left-cancellation {level=2}
1. 从第3部分证明@prop:oar-add-laws的第4部分，从第4部分证明@prop:oar-mul-laws的第5部分。
2. 找出所有满足$\xi + \omega = \omega$的序数$\xi$，以及所有满足$\xi \cdot \omega = \omega$的序数$\xi$。
3. 可得，对两种运算而言，右消去都不成立。
:::

::: exercise exr:oar-omega-plus-one-squared {level=2}
1. 计算$(\omega + 1)^2$的康托尔标准型。将其与$\omega^2 + \omega \cdot 2 + 1$比较，后者是自然数的二项式公式所给出的值。
2. 证明对每个自然数 $n \ge 1$，有 $\omega^n \le (\omega + 1)^n < \omega^{n + 1}$，并由此得出 $(\omega + 1)^\omega = \omega^\omega$。
3. 计算 $(\omega + 1)^{\omega + 1}$。
:::

::: exercise exr:oar-absorption {level=2}
1. 设 $\alpha < \omega^\gamma \le \beta$。证明 $\alpha + \beta = \beta$。提示：将 $\beta = \omega^\gamma + \delta$ 由 @thm:oar-division 表示，并使用 @lem:oar-absorb。
2. 证明$\alpha + \beta = \beta$成立当且仅当$\alpha \cdot \omega \le \beta$成立。
:::

::: exercise exr:oar-two-to-omega {level=2}
1. 由@def:oar-exponentiation证明$2^\omega = \omega$，然后对每个自然数$n \ge 2$证明$n^\omega = \omega$。
2. 计算 $2^{\omega + 1}$、$2^{\omega \cdot 2}$ 和 $4^\omega$。
3. 将$(2^2)^\omega$与$2^{2 \cdot \omega}$相比，并与$2^{\omega \cdot 2}$相比。第3部分的@prop:oar-exp-laws给出哪一个？
:::

::: exercise exr:oar-no-right-division {level=2}
1. $\xi$的解是$\xi + \omega = \omega \cdot 2$的序数$\omega + n$，对于$n \in \omega$。因此，当右差存在时，它不必唯一。
2. 证明每个$\xi$对应的$\xi \cdot \omega$都是$0$或$\omega$的幂。由此推出$\xi \cdot \omega = \omega \cdot 2$无解。
3. 证明不存在序数$q$和$r < 2$满足$\omega = q \cdot 2 + r$。因此，除数在右边的除法不成立。
:::

::: exercise exr:oar-compute-goodstein {level=2 compute=true}
使用包`examples/F3/cnf`或自己的程序。

1. 计算$2$和$3$的Goodstein序列，并给出每项对应的序数$o_{k + 2}(g_k)$。
2. 计算$4$的高德斯坦序列的前12项，以及$g_9$和$g_{10}$对应的序数。在第几项时最后一位是$0$？
3. 计算序列$5$的前5项及其序号。
:::

::: exercise exr:oar-division-least {level=3}
本题给出@thm:oar-division第2部分的另一种证明，用最小元代替上确界。设$\beta > 0$。

1. 证明 $\alpha < \beta \cdot (\alpha + 1)$，因此存在一个最小的 $\xi$，满足 $\alpha < \beta \cdot \xi$。称它为 $\xi_0$。
2. 证明 $\xi_0$ 不是 $0$，也不是极限。提示：使用 @prop:oar-mul-laws 的第8部分。
3. 写出 $\xi_0 = q + 1$。证明 $\beta \cdot q \le \alpha < \beta \cdot q + \beta$，并用左减法完成证明。
:::

::: exercise exr:oar-change-of-base {level=3}
1. 设$\alpha = 2^{\delta_1} + \dots + 2^{\delta_k}$为$\alpha$的$2$进制正规形，具有$\delta_1 > \dots > \delta_k$。将每个指数除以$\omega$，即得$\delta_i = \omega \cdot \eta_i + n_i$与$n_i < \omega$。证明$2^{\delta_i} = \omega^{\eta_i} \cdot 2^{n_i}$。
2. 将具有相同$\eta_i$的项分组，并证明结果是$\alpha$的康托正常形式。
3. 用此方法将$2^{\omega^2 + \omega \cdot 3 + 1} + 2^{\omega^2 + 4} + 2^{\omega + 2} + 2^{\omega}$写成康托正常形式。
4. 证明$b = \omega$中@thm:oar-cantor-normal-form的唯一性部分由@prop:oar-normal-compare得出。
:::

::: exercise exr:oar-weak-goodstein {level=3}
弱格罗斯坦序列$n$将每一项以普通方式写成$b$的进制，不将指数写成$b$的进制。因此，$h_0 = n$，若$h_k = \sum_i (k + 2)^{e_i} \cdot d_i$以$k + 2$为底，则写成$h_{k + 1} = \sum_i (k + 3)^{e_i} \cdot d_i - 1$，而$h_k > 0$。

1. 给$h_k$赋予序数$\sum_i \omega^{e_i} \cdot d_i$，并证明这些序数严格递减。得出每一条弱高德斯坦序列最终达到$0$，且其序数低于$\omega^\omega$。
2. 计算弱格罗蒂昌序列$4$，并证明它在$h_{21}$处达到$0$。
3. 说明证明@thm:oar-goodstein时为什么需要用到直到$\varepsilon_0$的序数，而本证明只用到小于$\omega^\omega$的序数。
:::

::: exercise exr:oar-epsilon-countable {level=3}
1. 证明当$\alpha$和$\beta$可数时，$\alpha + \beta$和$\alpha \cdot \beta$也可数。提示：@prop:oar-add-type和@prop:oar-mul-type。
2. 证明当$\alpha$和$\beta$可数时，$\alpha^\beta$也可数。提示：@prop:oar-finite-support。
3. 推出每个$e_n$的@eq:oar-epsilon-zero都是可数的。
4. 不使用选择公理，证明$\varepsilon_0$可数：用树形结构把每个小于$\varepsilon_0$的序数写成有限符号串，并使用@thm:oar-cantor-normal-form。
:::

::: exercise exr:oar-normal-product {level=3}
设 $\alpha > 0$ 和 $\alpha' > 0$ 的主指数为 $\beta_1$ 和 $\beta'_1$。

1. 证明@sec:oar-computing中乘积公式右边已处于康托正常形式，无需合并或吸收任何项，且$\alpha \cdot \alpha'$的最高次幂为$\beta_1 + \beta'_1$。
2. 推出对每个自然数$n \ge 1$，$\alpha^n$的首项指数都是$\beta_1 \cdot n$。
3. 证明当$\alpha \ge \omega$时，$\alpha^\omega = \omega^{\beta_1 \cdot \omega}$。求$(\omega^2 + 1)^\omega$和$(\omega^\omega + \omega)^\omega$。
:::

::: exercise exr:oar-cantor-paper {level=4 source=cantor1897}
阅读康托尔《Beiträge》第二部分第14至20节（[@cantor1897]），可读德文原文或Jourdain的英译本。康托尔如何定义两个序型的和与积？乘数写在哪一边？将他第19节的正规形与@thm:oar-cantor-normal-form比较，把他第20节的ε数与@def:oar-epsilon-number比较。他的理论涵盖哪些数？我们的理论又涵盖哪些数？
:::

::: exercise exr:oar-goodstein-paper {level=4 source=goodstein1944}
阅读Goodstein 1944年的论文[@goodstein1944]，以及Rathjen的叙述[@rathjen2015]。什么是受限序数定理？Goodstein证明了哪个关于自然数的命题与它等价？解释@thm:oar-goodstein的证明如何用这个等价关系的一个方向。为什么Gentzen的定理[@gentzen1936]使小于$\varepsilon_0$的序数在1944年受到关注？
:::

::: exercise exr:oar-kirby-paris {level=4 source=kirby1982}
阅读 Kirby 和 Paris 的论文@kirby1982。陈述他们关于 Goodstein 序列的结果，并说明该结果在何种理论中成立。描述他们的 Hydra 游戏，以及序数低于$\varepsilon_0$在其中所起的作用。为什么这一结果不与@thm:oar-goodstein相矛盾？
:::
