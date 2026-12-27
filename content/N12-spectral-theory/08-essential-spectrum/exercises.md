---
title: 练习
---

::: exercise exr:essp-projection {level=1}
设$P$为一个正交投影。当$P$的像空间和核空间具有有限或无限维时，求$\sigma(P)$、$\sigma_d(P)$和$\sigma_{ess}(P)$的所有四种情况。
:::

::: exercise exr:essp-compact {level=1}
设 $T$ 是无限维空间上的紧自伴算子。证明 $\sigma_{ess}(T) = \{0\}$：先由 @thm:essp-weyl 证明，再由 @prop:essp-characterization 的第 2 部分和 $T$ 的特征值证明。
:::

::: exercise exr:essp-multiplication {level=1}
设 $A = M_x$ 作用在 $L^2(0, 1)$ 上，且 $\lambda \in [0, 1]$。证明 $x_n = \sqrt n \, \chi_{I_n}$（其中 $I_n$ 是 $[0, 1]$ 中长度为 $\frac1n$、包含 $\lambda$ 的区间）是 $\lambda$ 的奇异 Weyl 序列。由此推出 $\sigma_{ess}(A) = [0, 1]$。
:::

::: exercise exr:essp-free-band {level=1}
在 @eq:essp-jacobi 中令 $v = 0$。用三种方法证明 $\sigma(H) = [-2, 2]$：由 $H(\theta) = 2 \cos\theta$，由 $\Delta(E) = E$，以及由 @ex:essp-period-two（取 $a = 0$）。
:::

::: exercise exr:essp-characterization {level=2}
证明 @prop:essp-characterization。第 1 部分利用 @prop:spub-spectrum-support 的第 1、2 部分，并缩小 $\varepsilon$ 使 $E((\lambda - \varepsilon, \lambda + \varepsilon)) = E(\{\lambda\})$ 成立。第 3 部分证明第 2 部分中的 $\lambda$ 构成的集合是闭集。
:::

::: exercise exr:essp-compact-resolvent {level=2}
用 @thm:spub-compact-resolvent 证明 @cor:essp-compact-resolvent。若 $\sigma_{ess}(A) = \emptyset$，仿照 @prop:essp-characterization 第 2 部分，用有限多个区间覆盖 $[-n, n]$，并证明 $E([-n, n])$ 是有限秩的。然后构造完备的标准正交特征向量组。
:::

::: exercise exr:essp-confining {level=2}
证明@thm:essp-confining，其后列出步骤。证明在$Q(q)$中满足@eq:essp-tails且平移有界条件的有界集在$L^2(\mathbb{R}^n)$中是完全有界的，并由此推出$(H + c + 1)^{-1/2}$，所以$(H + c + 1)^{-1}$是紧集。
:::

::: exercise exr:essp-fredholm {level=2}
证明 @prop:essp-fredholm。对于 $\lambda \in \sigma_d(A)$，用谱定理说明 $A - \lambda$ 的值域是 $\operatorname{ran} E(\{\lambda\})^\perp$。对于 $\lambda \in \sigma_{ess}(A)$ 且 $\ker(A - \lambda)$ 为有限维的情形，取一个与 $\ker(A - \lambda)$ 正交的奇异 Weyl 序列，证明 $A - \lambda$ 的值域不可能是闭的。
:::

::: exercise exr:essp-sech-one {level=2}
设$H = -\frac{d^2}{dx^2} - 2 \operatorname{sech}^2 x$。验证$u = (\tanh x - ik) e^{ikx}$满足$H u = k^2 u$，且$\operatorname{sech} x$是唯一具有负特征值的特征函数。比较$u$在$x \to \pm\infty$时的值，说明势阱不反射波：两侧都没有$e^{-ikx}$项。
:::

::: exercise exr:essp-sech-family {level=3}
设 $H_n = -\frac{d^2}{dx^2} - n(n + 1) \operatorname{sech}^2 x$ 和 $a_n = \frac{d}{dx} + n \tanh x$。证明 $a_n^* a_n = H_n + n^2$ 与 $a_n a_n^* = H_{n-1} + n^2$，且 $a_n$ 的核由 $\operatorname{sech}^n x$ 张成。由此由归纳法得 $\sigma_d(H_n) = \{ -1, -4, \ldots, -n^2 \}$，每个特征值单重，且 $\sigma_{ess}(H_n) = [0, \infty)$。
:::

::: exercise exr:essp-step {level=3}
设 $V = -\chi_{(0, \infty)}$ 在 $\mathbb{R}$ 上。证明 $M_V$ 相对于 $H_0 = -\frac{d^2}{dx^2}$ 有相对界 $0$，但 $\sigma_{ess}(H_0 + V) = [-1, \infty)$ 不成立。使用在 $+\infty$ 和 $H_0 + V \ge -1$ 处的韦伊序列。为何 $M_V$ 不相对于 $H_0$ 相对紧？
:::

::: exercise exr:essp-jacobi-limit {level=3}
设$(H u)(n) = a_n u(n + 1) + a_{n-1} u(n - 1) + b_n u(n)$在$\ell^2(\mathbb{Z})$上，具有实$a_n \to 1$和$b_n \to b$作为$|n| \to \infty$。证明$H$与$H_b = H_{free} + b$之差为紧算子，且$\sigma_{ess}(H) = [b - 2, b + 2]$。同样地，在$\ell^2(\mathbb{N})$上，通过将$H_{free}$在$\ell^2(\mathbb{Z})$上的表达式与其在两条半轴上的限制进行比较来完成。
:::

::: exercise exr:essp-kronig-limit {level=3}
在克罗尼格-彭内模型中，设$\alpha > 0$，令$f(k) = \cos k + \frac{\alpha}{2k} \sin k$。证明$k \in ((m - 1)\pi, m\pi]$满足$|f(k)| \le 1$，包含$m\pi$，且位于$[m\pi - \varepsilon_m(\alpha), m\pi]$内，其范围为$\varepsilon_m(\alpha) \to 0$，作为$\alpha \to \infty$。因此能带收缩至能量$m^2 \pi^2$，即$(0, 1)$的狄利克雷本征值。借助极限情形下的条件$u(n) = 0$可解释此现象。
:::

::: exercise exr:essp-period-three {level=3}
设$p = 3$。写出$H(\theta)$，直接验证@thm:essp-floquet-bloch的第一部分，并证明$\det (E - H(\theta)) = \Delta(E) - 2 \cos\theta$与$\Delta(E) = (E - v_0)(E - v_1)(E - v_2) - (E - v_0) - (E - v_1) - (E - v_2)$。对$v = (0, 0, c)$，证明当$c = 0$时能带相切，当$c \ne 0$时存在三个能带，被两个间隙隔开。方程$\Delta \mp 2$的根为二重根，当且仅当$H(0)$或$H(\pi)$有二重特征值。
:::

::: exercise exr:essp-weyl-form {level=4 source=weyl1909}
韦伊[@weyl1909]研究了有界自伴算子$A$谱的极限点集合，以及其无限重数的特征值。他证明了加上一个紧自伴算子后，这个集合不变。

1. 证明这个集合是$\sigma_{ess}(A)$，并从@thm:essp-weyl推导出韦伊的结果。
2. 令$r_1, r_2, \ldots$列出$[0, 1]$中的有理数，令$D$是对角算子，其特征值为$r_j$。证明$\sigma_{ess}(D) = \sigma_{ess}(M_x) = [0, 1]$在$L^2(0, 1)$上成立，尽管$D$有一组由正交向量构成的特征向量基，而$M_x$没有特征值。
3. 韦伊还证明了可以选取$D$，使得$M_x - U D U^{-1}$对于某个酉算子$U$是紧的。解释为什么这不与@thm:essp-weyl矛盾。
:::

::: exercise exr:essp-kronig-wells {level=4 source=kronigpenney1931}
克罗尼格和彭尼[@kronigpenney1931]在每个周期$1$中取高度为$V_0$、宽度为$b$的势垒。

1. 对满足$k = \sqrt E$和$\kappa = \sqrt{V_0 - E}$的$0 < E < V_0$，证明
$$ \Delta(E) = 2 \cos (k(1 - b)) \cosh (\kappa b) + \frac{\kappa^2 - k^2}{k \kappa} \sin (k(1 - b)) \sinh (\kappa b) . $$
2. 设 $b \to 0$，其中 $V_0 b = \alpha$ 固定，证明 $\Delta(E) \to 2 \cos k + \frac{\alpha}{k} \sin k$，这得到 @eq:essp-kronig-penney。
3. 在极限模型中，证明对$\alpha \ge 0$而言，低于$0$没有谱；对$\alpha < 0$而言，最低能带从$-\kappa^2 < 0$开始，满足$2 \cosh \kappa + \frac{\alpha}{\kappa} \sinh \kappa = 2$。
:::

::: exercise exr:essp-box-sech {level=2 compute=true}
结合`BoxEigenvalues`和`examples/N12/essential`，在$(-L, L)$上计算$-\frac{d^2}{dx^2} - 6 \operatorname{sech}^2 x$的四个最低特征值，取$h = 10^{-3}$，$L = 5, 10, 20, 40$。证明前两个收敛到$-4$和$-1$，并将其余的与$\big( \frac{m\pi}{2(L - 3/2)} \big)^2$、$m = 1, 2$比较。用解$(3 \tanh^2 x - 3ik \tanh x - 1 - k^2) e^{ikx}$解释数$\frac32$。
:::

::: exercise exr:essp-lean-compact {level=2 lean=true}
用 Lean 和 Mathlib 证明：在$\mathbb{C}$上的赋范空间中，对连续线性映射$S$、$T$，若$S$和$T - S$是紧的，则$T$是紧的，且满足`IsCompactOperator.add`。然后证明“$C - A$是紧的”是传递关系。由@thm:essp-weyl，该关系每一类中的有界自伴算子有相同的本质谱。
:::

## 讨论一下

- 本质谱是稳定的，离散谱则不是。实验测量的是哪一个，计算机求出的是哪一个？
- 衰减的势不改变$[0, \infty)$，增长的势会消去它，周期势会在其上切出间隙。在一侧增长、另一侧衰减的势会怎样？
- 项目：结合`Bands`和`examples/N12/essential`，计算分数$q/p$（$p \le 30$）时$v(n) = 2 \cos (2\pi n q/p)$的能带，并画出它们随$q/p$的变化。将所得图像与@sec:essp-periodic中提到的马蒂厄算子作比较。
