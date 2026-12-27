---
title: 一般定义
---

第 1 节到第 3 节涵盖两种情形：$X$是离散型，或$(X, Y)$具有联合密度。许多随机变量对都不属于这两种情形。在第 2 节的反例中，$X$在$(0, 1)$上服从均匀分布，且$Y = X$；这对随机变量没有联合密度。或者设等待时间为$W = \max(U, \frac12)$，其中$U$在$(0, 1)$上服从均匀分布：它以概率$\frac12$取值$\frac12$，并且在$\frac12$以上有密度，所以它既不是离散型，也不是连续型。在这些情形下，我们仍然希望定义$\mathbb{E}[Y \mid X]$，并且希望它保持第 3 节到第 5 节的规则。

塔式法则指明了方法。取@thm:tower-rule中的$h = \mathbf{1}_B$，即博雷尔集$B$的指示函数。则$h(X) = \mathbf{1}_{\{X \in B\}}$，定理表明
$$ \mathbb{E}\big[Y \, \mathbf{1}_{\{X \in B\}}\big] = \mathbb{E}\big[g(X) \, \mathbf{1}_{\{X \in B\}}\big] \quad \text{for each Borel set } B . $$
换句话说：在每个$X$能决定的事件上，变量$g(X)$与$Y$的总和相同。对离散的$X$和$B = \{x\}$，这就是$\mathbb{E}[Y \mathbf{1}_{\{X = x\}}] = g(x) \, p_X(x)$，即$g(x)$的定义。所以该性质在我们两种情形下都成立，对每一对都成立。1933年，柯尔莫哥洛夫把它定为定义[@kolmogorov1933, 第五章]。

## 定义与定理

::: definition def:ce-general (一般条件期望)
设$X$为一个随机变量，设$Y$为一个可积的随机变量（@def:expectation-general）。当随机变量$Z$是$Y$在给定$X$条件下的条件期望时，

1. $Z = g(X)$，其中$g$是博雷尔函数，$Z$可积，且
2. $\mathbb{E}[Y \, \mathbf{1}_{\{X \in B\}}] = \mathbb{E}[Z \, \mathbf{1}_{\{X \in B\}}]$ 对每个贝氏集 $B$。

这样的$Z$也称为$\mathbb{E}[Y \mid X]$的一个版本。
:::

::: lean def:ce-general
:::

::: theorem thm:conditional-expectation-exists (条件期望的存在性与唯一性)
设$X$是随机变量，$Y$可积。则$Y$在给定$X$下的条件期望存在。其中任意两个以概率1相等。当$X$离散或$(X, Y)$有联合密度时，$\mathbb{E}[Y \mid X]$就是@def:conditional-expectation的一个版本。
:::

::: proof
我们证明唯一性和最后一句话；存在性在N6中用拉东–尼科迪姆定理证明，在P3中也会再证。设$Z_1 = g_1(X)$和$Z_2 = g_2(X)$都满足定义，$B = \{x : g_1(x) > g_2(x)\}$是博雷尔集。对$Z_1$和$Z_2$应用性质2，得
$$ \mathbb{E}\big[(Z_1 - Z_2) \, \mathbf{1}_{\{X \in B\}}\big] = \mathbb{E}\big[Y \, \mathbf{1}_{\{X \in B\}}\big] - \mathbb{E}\big[Y \, \mathbf{1}_{\{X \in B\}}\big] = 0 . $$
变量$D = (Z_1 - Z_2) \mathbf{1}_{\{X \in B\}}$非负且期望为0。由马尔可夫不等式（@thm:markov-inequality）可知，$\mathbb{P}(D \ge \frac1n) \le n \, \mathbb{E}[D] = 0$对每个$n$成立，且由概率的连续性得$\mathbb{P}(D > 0) = 0$。但$D > 0$当且仅当$Z_1 > Z_2$。因此$\mathbb{P}(Z_1 > Z_2) = 0$，同样地$\mathbb{P}(Z_2 > Z_1) = 0$。

至于最后一句话，$\mathbb{E}[Y \mid X] = g(X)$是$X$的博雷尔函数，性质2就是@thm:tower-rule中$h = \mathbf{1}_B$的情形，正如我们在上面所见。
:::

::: lean thm:conditional-expectation-exists
:::

唯一性是有代价的：条件期望只在概率为0的事件之外确定。因此，我们可以修改集合$B$上的$g$，其中$\mathbb{P}(X \in B) = 0$，得到$\mathbb{E}[Y \mid X]$的另一个版本。这就是为什么在第3节中，我们可以在$f_X(x) = 0$的地方取$g(x) = 0$。条件期望之间的等式，例如独立$X$和$Y$的$\mathbb{E}[Y \mid X] = \mathbb{E}[Y]$，以概率1成立，而不是在每个结果上成立。

::: example ex:ce-general-examples (由定义求条件期望)
1. 若$Y = h(X)$，其中$h$是博雷尔函数且$Y$可积，则$Z = h(X)$满足两个性质，因此$\mathbb{E}[Y \mid X] = Y$。这涵盖了开头的$Y = X$这一对，它没有联合密度。
2. 设$X$为常数，$X = c$。则$\{X \in B\}$为$\Omega$或$\emptyset$，性质2只说明$\mathbb{E}[Z] = \mathbb{E}[Y]$。常数的函数仍是常数，所以$\mathbb{E}[Y \mid X] = \mathbb{E}[Y]$。常数什么信息也不告诉你。
3. 设$W = \max(U, \frac12)$如开头所述，且$Y = U$。变量$g(W)$在$g(w) = w$下对$w > \frac12$和$g(\frac12) = \frac14$具有$\mathbb{E}[U \mid W]$的形式。在$\{W > \frac12\}$上已知$U = W$，在$\{W = \frac12\}$上变量$U$在$(0, \frac12)$上均匀分布，其均值为$\frac14$。@exr:ce-general-check要求你验证性质2。
:::

性质2仅通过事件$\{X \in B\}$使用$X$。这些事件构成一个σ-代数，即信息$X$所形成的σ-代数$\sigma(X)$。因此$\mathbb{E}[Y \mid X]$依赖于$X$所提供的信息，而不依赖于其具体取值：$\mathbb{E}[Y \mid X] = \mathbb{E}[Y \mid 2X + 1]$，因为$X$和$2X + 1$决定了相同的事件。一般情况下，是关于σ-代数$\mathcal{G}$在$\mathcal{F}$中的条件化：$\mathbb{E}[Y \mid \mathcal{G}]$是变量$Z$，其事件$\{Z \le z\}$属于$\mathcal{G}$，且对每个$G \in \mathcal{G}$满足$\mathbb{E}[Y \mathbf{1}_G] = \mathbb{E}[Z \mathbf{1}_G]$。对于$\mathbb{E}[Y^2] < \infty$，其存在性是第5节在无限维空间中的投影，正如@rem:ce-link-a1所示。

## 在概率为0的事件上进行条件化

一般定义中不做除法，任何版本都可以在满足$\mathbb{P}(X = x) = 0$的点$x$处改变$g(x)$的值。下面的注记表明，这不是技术细节。

::: remark rem:ce-borel-kolmogorov (博雷尔与柯尔莫哥洛夫悖论)
在地球表面（一个球面）上均匀选取一点。已知它在某个固定的大圆上，它在该圆上的分布是什么？对称性表明是均匀分布。埃米尔·博雷尔在1909年讨论过这个问题[@borel1909elements]，1933年柯尔莫哥洛夫解释了这个悖论[@kolmogorov1933, 第五章]：答案取决于如何描述这个圆。

用经度$\Lambda \in [-\pi, \pi)$和纬度$\Phi \in [-\frac{\pi}{2}, \frac{\pi}{2}]$来描述该点。在半径为1的球面上，一小块区域的面积是$\cos \varphi \, d\lambda \, d\varphi$，整个球面的总面积是$4\pi$。因此，该点对具有密度$\frac{1}{4\pi} \cos \varphi$，经度服从均匀分布，纬度的密度为$\frac12 \cos \varphi$。

先考虑赤道，$\{\Phi = 0\}$。由@def:conditional-density，$f_{\Lambda \mid \Phi}(\lambda \mid 0) = \frac{1/(4\pi)}{1/2} = \frac{1}{2\pi}$：赤道上的点是均匀分布的。再考虑通过两极的大圆，由子午线$\Lambda = 0$和$\Lambda = -\pi$构成。已知$\Lambda = 0$，纬度的条件密度为$\frac{\cos \varphi/(4\pi)}{1/(2\pi)} = \frac12 \cos \varphi$，另一半同样成立。因此，在这个大圆上，点的分布并不均匀：它更常出现在赤道附近，而非靠近两极。

@fig:ce-paradox说明了原因。在$\Phi = 0$上条件化，是在带状区域$|\Phi| < \varepsilon$上条件化的极限，该带各处宽度相同。在经线上条件化，是在一对楔形区域$|\Lambda| < \varepsilon$或$|\Lambda + \pi| < \varepsilon$上条件化的极限，它们在赤道处宽，在两极处窄。事件“点在圆上”的概率为0，两种描述通过不同的事件趋近它。给定一个概率为0的事件时，条件分布本身没有意义；它需要我们知道其取值的那个随机变量。
:::

::: figure fig:ce-paradox {fig=p1-conditioning-paradox width=1}
博雷尔与柯尔莫哥洛夫悖论。(a) 赤道附近宽度恒定的纬度带$|\Phi| < \varepsilon$，取极限时，点在圆上均匀分布。(b) 绕通过两极的大圆的一对经度楔形，在赤道处宽，在两极处窄。(c) 沿大圆的两个条件密度，横轴为距赤道的角$\psi$：$\frac{1}{2\pi}$对应纬度带，$\frac14 |\cos \psi|$对应楔形。
:::

::: pitfall pit:ce-condition-on-variable (对变量条件化，而不是对零概率事件条件化)
当$\mathbb{P}(X = x) = 0$时，“给定$X = x$”属于变量$X$，而非事件$\{X = x\}$。如果两个变量$X$和$X'$具有$\{X = x\} = \{X' = x'\}$，则给定$X = x$和给定$X' = x'$的规律仍可能不同。在对连续量的精确值进行条件化之前，需明确你测量的是哪个变量。
:::

::: check chk:ce-general
1. 设 $X$ 为离散的。证明当 $p_X(x) > 0$ 成立时，@def:ce-general 对所有集合 $B = \{x\}$ 的性质 2 可推出 $g(x) = \mathbb{E}[Y \mid X = x]$。
2. 解释为什么$\mathbb{E}[Y \mid X] = \mathbb{E}[Y \mid X^3]$，而$\mathbb{E}[Y \mid X]$和$\mathbb{E}[Y \mid X^2]$可能不同。
3. 在注记中，求点落在带状区域$|\Phi| < \varepsilon$及扇形区域中的概率。
:::
