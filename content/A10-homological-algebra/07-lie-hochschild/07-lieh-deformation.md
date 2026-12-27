---
title: 变形
---

## 零平方扩张

设$A$是$k$上的代数，$M$是$A$-双模。把$A$用$M$作**零平方扩张**，是指一个代数$E$连同满同态$p\colon E \to A$，其核为$M$，满足$M \cdot M = 0$，并且对$e \in E$和$m \in M$有$p(e)m = em$和$mp(e) = me$。等价是指一个在$M$和$A$上都是恒等映射的同构。若存在代数同态$s\colon A \to E$满足$ps = 1$，则称这个扩张*分裂*。

::: theorem thm:lieh-square-zero (零平方扩张与$HH^2$) {lean="none: the statement uses Hochschild cohomology, which Mathlib does not have"}
取$p$的线性截面$s$，令$f(a, b) = s(a)s(b) - s(ab) \in M$。映射$E \mapsto [f]$是从$A$用$M$作零平方扩张的等价类到$HH^2(A, M)$的双射。一个扩张分裂当且仅当其类为$0$。
:::

::: proof
对双线性映射$f\colon A \times A \to M$，在$M \oplus A$上取乘法
$$ (m, a)(n, b) = (mb + an + f(a, b), \, ab) . $$ {#eq:lieh-product}
在$\big((m, a)(n, b)\big)(l, c) - (m, a)\big((n, b)(l, c)\big)$中，含$m, n, l$的项相互抵消，$M$中剩下的是
$$ f(a, b)c + f(ab, c) - a f(b, c) - f(a, bc) = -(bf)(a, b, c) . $$ {#eq:lieh-associator}
因此，乘积满足结合律当且仅当$bf = 0$。此时，把$bf = 0$分别取在$(1, 1, a)$和$(a, 1, 1)$处，得到$f(1, a) = f(1, 1)a$和$f(a, 1) = af(1, 1)$，所以$(-f(1, 1), 1)$是单位元。于是得到零平方扩张$E_f$。

其余与@thm:lieh-extensions相同。截面$s$给出$E$与$E_f$之间的同构。另一截面$s + h$给出
$$ f'(a, b) = f(a, b) + a h(b) - h(ab) + h(a) b , $$
因为$h(a)h(b) = 0$。这是$f + bh$。两个满足$f' = f + bh$的扩张等价。扩张分裂当且仅当存在截面使$f = 0$，因为这时$s(1)$是$E_0$的单位元$(0, 1)$。
:::

## 依赖参数的乘法

::: definition def:lieh-deformation (变形) {lean="none: Mathlib has no first order deformations of an algebra"}
设$A$的**一阶变形**是$A[t]/(t^2) = A \oplus At$上的结合乘法，它关于$k[t]/(t^2)$双线性，且模$t$等于$A$的乘法。两个这样的变形*等价*，是指存在一个模$t$为恒等映射的$k[t]/(t^2)$-线性双射$A[t]/(t^2) \to A[t]/(t^2)$，把一个乘法变成另一个。类似地，*形式变形*是幂级数$A[[t]]$上的一个乘法，系数在$k[[t]]$中。
:::

在$k[t]/(t^2)$上的双线性乘法由它在$A$上的取值确定。如@eq:lieh-opening所示，这些取值为$a \ast b = ab + t\,m_1(a, b)$。

::: theorem thm:lieh-deformation (一阶变形与$HH^2$) {lean="none: the statement uses Hochschild cohomology, which Mathlib does not have"}
把$\ast$映到$m_1$的类的映射，是从$A$的一阶变形的等价类到$HH^2(A)$的双射。
:::

::: proof
由@eq:lieh-opening-cocycle，乘法满足结合律当且仅当$bm_1 = 0$。等价具有形式$\varphi(a) = a + t\varphi_1(a)$，其中$\varphi_1\colon A \to A$是线性映射。设$\varphi$把带$m_1'$的乘法变成带$m_1$的乘法。在$\varphi(a \ast' b) = \varphi(a) \ast \varphi(b)$中取$t$的系数，得到
$$ m_1'(a, b) + \varphi_1(ab) = m_1(a, b) + a\varphi_1(b) + \varphi_1(a)b , $$ {#eq:lieh-equivalence}
即$m_1' = m_1 + b\varphi_1$，其中微分是$b$。
:::

::: example ex:lieh-opening-answer (开头的问题)
对$A = k[x]/(x^2)$，设$\ast$是满足$x \ast x = t$的乘法。开头已经说明，它的$m_1$不是上同调边界。所以它在$HH^2(A)$中的类不是$0$。@fig:lieh-table用表格列出了这些代数的乘法。对$A = M_2(k)$，由@thm:lieh-separable和@ex:lieh-separable得$HH^2(A) = 0$。因此$M_2(k)$的每个一阶变形都等价于$m_1 = 0$的变形。
:::

::: figure fig:lieh-table {fig=a10-lieh-table width=0.95}
$k[x]/(x^2)$的乘法表、它在$x^2 = t$下的变形的乘法表，以及$k \times k$在基$1$和$x = (1, -1)$下的乘法表（其中$2 \neq 0$在$k$中）。
:::

## 障碍

设$A[t]/(t^{n+1})$上的乘法$\ast$满足结合律，对应的映射为$m_1, \dots, m_n$。把同一个式子模$t^{n+2}$来看。此时*结合子*$(a \ast b) \ast c - a \ast (b \ast c)$等于$t^{n+1}o(a, b, c)$，其中
$$ o(a, b, c) = \sum_{i=1}^{n} \big( m_i(m_{n+1-i}(a, b), c) - m_i(a, m_{n+1-i}(b, c)) \big) . $$ {#eq:lieh-obstruction}

::: theorem thm:lieh-obstruction (障碍类) {lean="none: the statement uses Hochschild cohomology, which Mathlib does not have"}
映射$o$是$C^3(A, A)$中的余循环。双线性映射$m_{n+1}$使$\ast + t^{n+1}m_{n+1}$模$t^{n+2}$满足结合律，当且仅当$bm_{n+1} = o$。所以变形能延拓到$A[t]/(t^{n+2})$，当且仅当**障碍类**$[o] \in HH^3(A)$等于$0$。
:::

::: proof
记$\operatorname{as}(a, b, c) = (a \ast b) \ast c - a \ast (b \ast c)$。对每个双线性乘法
$$ \begin{aligned} & a \ast \operatorname{as}(b, c, d) - \operatorname{as}(a \ast b, c, d) + \operatorname{as}(a, b \ast c, d) \\ & \quad - \operatorname{as}(a, b, c \ast d) + \operatorname{as}(a, b, c) \ast d = 0 , \end{aligned} $$ {#eq:lieh-pentagon}
因为$a, b, c, d$的五个乘积各出现两次，符号相反（@fig:lieh-associativity）。这里$\operatorname{as} = t^{n+1}o$，$t^{n+2} = 0$。所以在@eq:lieh-pentagon中只有$A$的乘积起作用，左边是$t^{n+1}(bo)(a, b, c, d)$。因此$bo = 0$。由@eq:lieh-associator（取$f = m_{n+1}$），新项使结合子改变$-t^{n+1}bm_{n+1}$。
:::

::: figure fig:lieh-associativity {fig=a10-lieh-associativity width=0.85}
四个元素的五个乘积。五边形的每条边是一次使用结合律，边上的标签是衡量结合律失效程度的结合子。带符号绕五边形一周的和为@eq:lieh-pentagon。
:::

::: corollary cor:lieh-rigid (刚性代数) {lean="none: the statement uses Hochschild cohomology, which Mathlib does not have"}
若$HH^2(A) = 0$，则$A$的每个形式变形都等价于$A[[t]]$上满足所有$m_i = 0$的乘法。若$HH^3(A) = 0$，则每个一阶变形都能延拓为形式变形。
:::

::: proof
第二个结论由@thm:lieh-obstruction推出，依次对$t$的每个幂次应用。对第一个结论，令$m_1 = \dots = m_{n-1} = 0$。结合律中$t^n$的系数给出$bm_n = 0$，所以存在线性映射$\psi$使$m_n = b\psi$。正如@eq:lieh-equivalence中那样，双射$a \mapsto a + t^n\psi(a)$把乘法变成满足$m_1 = \dots = m_n = 0$的乘法。这些双射对$n = 1, 2, \dots$复合时，每个系数只涉及有限多个双射，所以复合有意义。
:::

因此$M_2(k)$不会改变，可分离代数也不会改变。

## 韦德伯恩主定理

设$A$在$k$上有限维，其雅各布森根为$J = \operatorname{rad} A$。则$J$是幂零的（@thm:jrad-artinian-nilpotent），且$A/J$是半单的。

::: theorem thm:lieh-wedderburn (韦德伯恩主定理) {lean="none: the proof needs Wedderburn's principal theorem, which Mathlib does not have"}
设$A$是有限维代数，且$A/J$可分离。则$A$有一个子代数$S$，使得作为向量空间有$A = S \oplus J$。因此$S \cong A/J$。
:::

::: proof
令$S_0 = A/J$。我们找代数同态$\sigma_n\colon S_0 \to A/J^n$，它们在模$J$下是恒等映射。取$\sigma_1 = 1$。设$\sigma_n$已给出且满足$n \geq 1$，并令
$$ E = \{(e, x) \in A/J^{n+1} \times S_0 : e \text{ and } \sigma_n(x) \text{ agree in } A/J^n\} . $$
投影 $E \to S_0$ 是满射。它的核是 $M = J^n/J^{n+1}$，且由 $2n \geq n + 1$ 可得 $M \cdot M = 0$。所以 $E$ 是 $S_0$ 的平方零扩张。由于 $S_0$ 是可分的，故 $HH^2(S_0, M) = 0$；又由 @thm:lieh-square-zero 可知 $E$ 是分裂的。分裂映射 $S_0 \to E$ 接上 $E \to A/J^{n+1}$ 得到 $\sigma_{n+1}$（@fig:lieh-wedderburn）。

对于$J^n = 0$，我们有$\sigma_n\colon S_0 \to A$与$\pi\sigma_n = 1$，其中$\pi\colon A \to A/J$。取$S = \sigma_n(S_0)$。
:::

::: figure fig:lieh-wedderburn {fig=a10-lieh-wedderburn width=0.9}
$A/J$ 沿根基幂次的提升。每向右一步，它的核都是平方为 $0$ 的 $J^n/J^{n+1}$。下一条虚线箭头的障碍是 $HH^2(A/J, J^n/J^{n+1})$ 中的一个类，而这个群为 $0$。
:::

::: example ex:lieh-wedderburn (一个选择，以及一次失败)
1. 在上三角 $2 \times 2$ 矩阵的代数中，有 $J = kE_{12}$。对每个 $c \in k$，元素 $1$ 和 $E_{11} + cE_{12}$ 张成一个子代数 $S_c \cong k \times k$，且 $A = S_c \oplus J$。所以 $S$ 不唯一。
2. 设 $k$ 的特征为 $p$，设 $t \in k$ 在 $k$ 中没有 $p$ 次根，并取 $A = k[x]/((x^p - t)^2)$。这里 $J = (x^p - t)$，且 $A/J$ 是 $K$ 域 @ex:lieh-separable。满足 $A = S \oplus J$ 的子代数 $S \cong K$ 含有元素 $y = x + (x^p - t)g$，且 $y^p = t$。但 $y^p = x^p + (x^p - t)^pg^p = x^p$，因为 $p \geq 2$。由于在 $A$ 中 $x^p \neq t$，这样的 $S$ 不存在。
:::

::: check chk:lieh-deformation
1. 证明 $A \oplus M$ 与 $f = 0$ 构成一个带单位元的代数。
2. 设$m_1$是一个上循环，且对所有$a, b, c$满足$m_1(m_1(a, b), c) = m_1(a, m_1(b, c))$。它给出$A$的何种变形？
3. 求$k$的所有一阶变形，直至等价。
:::
