---
title: 损失与风险
---

在估计和检验中，一个人先看到数据，然后采取行动，代价取决于真实的分布。

## 问题及其规则

::: definition def:dcsn-problem (决策问题与决策规则)
一个**统计决策问题**包含三个部分：

1. 一个模型$\{P_\theta : \theta \in \Theta\}$，它是欧几里得空间的博雷尔子集$\mathcal{X}$上的模型；
2. 一个非空的博雷尔子集$A$，它位于欧几里得空间中，是动作的集合；
3. 一种损失 $L \colon \Theta \times A \to [0, \infty)$，使得对每个 $\theta$，$a \mapsto L(\theta, a)$是可测的。

一个**决策规则**是可测映射 $\delta \colon \mathcal{X} \to A$。一个**随机化决策规则**是概率核 $\delta(x, da)$，从 $\mathcal{X}$ 到 $A$。
:::

一个人按随机规则先看到$x$，再按分布$\delta(x, \cdot)$抽取一个动作。当$\delta(x, \cdot)$是位于$\delta(x)$处的单位质量时，就是决策规则的情形。"规则"一词兼指这两种情况，不进行随机抽样的规则称为*非随机化的*。

::: definition def:dcsn-risk (风险函数)
规则$\delta$的**风险函数**是
$$ R(\theta, \delta) = E_\theta L(\theta, \delta(X)) = \int_{\mathcal{X}} \int_A L(\theta, a) \, \delta(x, da) \, P_\theta(dx) , \qquad \theta \in \Theta , $$ {#eq:dcsn-risk}
取值于$[0, \infty]$。
:::

为了估计$\mathbb{R}^k$中的参数，取$A = \mathbb{R}^k$。在平方损失$L(\theta, a) = \lvert a - \theta \rvert^2$下，风险就是均方误差。要检验$\Theta_0$对$\Theta_1 = \Theta \setminus \Theta_0$，取$A = \{0, 1\}$，其中$1$表示我们拒绝$\Theta_0$，并令错误决策的损失为$1$，正确决策的损失为$0$。此时一个规则是函数$\phi(x) = \delta(x, \{1\})$，即看到$x$后我们拒绝的概率。这是随机化检验，并且
$$ R(\theta, \phi) = E_\theta \, \phi(X) \ \text{ for } \theta \in \Theta_0 , \qquad R(\theta, \phi) = 1 - E_\theta \, \phi(X) \ \text{ for } \theta \in \Theta_1 . $$ {#eq:dcsn-test-risk}

::: definition def:dcsn-admissible (更好的规则与可采纳规则)
若对所有$\theta \in \Theta$都有$R(\theta, \delta') \le R(\theta, \delta)$，且至少有一个$\theta$使不等式严格成立，则规则$\delta'$*优于*规则$\delta$。**可采纳规则**是指不存在任何规则（无论是否随机化）优于它的规则。其他规则称为*不可采纳的*。
:::

一个可接受的规则可能是无用的。设$X$服从规律$N(\theta, 1)$且具有$\theta \in \mathbb{R}$，损失函数为平方误差。常数规则$\delta = 3$忽略了数据。假设规则$\delta'$对所有$\theta$满足$R(\theta, \delta') \le R(\theta, 3)$。在$\theta = 3$处，这给出$R(3, \delta') = 0$，因此$\delta'(X) = 3$几乎必然地在$P_3$下成立。所有规律$N(\theta, 1)$具有相同的零测集。故$\delta'(X) = 3$几乎必然地在每个$P_\theta$下成立，因而$\delta'$并不更好。

## 凸损失无需随机抽样

P2证明了实变量和平方损失下的@thm:pest-rao-blackwell。它对向量和所有凸损失都成立。我们需要对只在凸集上定义的函数使用詹森不等式。

::: lemma lem:dcsn-jensen (向量上的詹森不等式) {lean="none: Mathlib has ConvexOn.map_integral_le, for a continuous function on a closed convex set"}
设$A \subseteq \mathbb{R}^k$为凸的博雷尔集，设$Z$为取值于$A$的随机向量，且$\mathbb{E} \lvert Z \rvert < \infty$。

1. 平均数$m = \mathbb{E} Z$位于$A$。
2. 如果$\phi \colon A \to [0, \infty)$是可测且凸的，则$\phi(m) \le \mathbb{E} \, \phi(Z)$。
3. 若$\phi$是严格凸的且$\phi(m) = \mathbb{E} \, \phi(Z) < \infty$，则$Z = m$几乎必然成立。
:::

::: proof
设$H$是$\mathbb{R}^k$中满足$\mathbb{P}(Z \in H) = 1$、且维数最小的仿射子空间。一个对$Z$几乎必然成立的线性等式，对其均值也成立，因此$m \in H$。若$H$是一个点，则$Z = m$几乎必然成立，三个命题便都成立。设$\dim H = r \ge 1$。集合$C = A \cap H$是凸的，且$\mathbb{P}(Z \in C) = 1$。由$H$的选取，不存在更小的仿射子空间包含$C$。因此$C$包含$r + 1$个张成$H$的点，从而包含一个单纯形。所以$C$在$H$中的内部$C^\circ$非空。

*均值在$C^\circ$中。* 假设不然。集合$C^\circ$和$\{m\}$都是凸集，且互不相交；$C^\circ$在$H$中是开集。由@thm:hahn-separation-open，在空间$H - m$上存在线性函数$\ell$，使得对所有$z \in C^\circ$有$\ell(z - m) < 0$。每个点$z \in C$都是$C^\circ$中点的极限，这些点位于从$z$到$C^\circ$中某点的线段上。因此$\ell(z - m) \le 0$对所有$C$成立。变量$\ell(Z - m)$至多为$0$，而其均值为$0$，所以它几乎必然为$0$。于是$Z$几乎必然落在更小的子空间$\{z \in H : \ell(z - m) = 0\}$中，这与$H$的选取矛盾。这就证明了$m \in C^\circ \subseteq A$。

*$\phi$下方的仿射函数。* 考虑凸集$G = \{(z, s) : z \in C, \, s \ge \phi(z)\}$在$H \times \mathbb{R}$中。在$\phi$上，其值不超过顶点处的最大值$M$。因此$G$包含一个开集，即满足$z$位于单纯形内部且$s > M$的点$(z, s)$。点$(m, \phi(m))$不在$G$的内部，因为当$s < \phi(m)$时$(m, s) \notin G$成立。如前，@thm:hahn-separation-open在$H - m$上给出线性函数$\ell$和一个数$b$，二者不同时为$0$。
$$ \ell(z - m) + b \, (s - \phi(m)) \le 0 \qquad \text{for all } (z, s) \in G . $$
这里$s$可以任意大，所以$b \le 0$。若$b = 0$，则$\ell(z - m) \le 0$在$C$上，其中包含以$m$为中心、半径为$H$的球，因此$\ell = 0$也成立。这与假设矛盾，所以$b < 0$。除以$\lvert b \rvert$并取$s = \phi(z)$。具有$\ell' = \ell/\lvert b \rvert$
$$ \phi(z) \ge \phi(m) + \ell'(z - m) \qquad \text{for all } z \in C . $$ {#eq:dcsn-support}
把$z = Z$代入并求平均值：$\mathbb{E} \, \phi(Z) \ge \phi(m)$。

*等号情形。* 设$\phi$严格凸，$z \in C$满足$z \ne m$。由中点处的@eq:dcsn-support，得$\phi(m) + \frac12 \ell'(z - m) \le \phi(\frac{z + m}{2}) < \frac12 \phi(z) + \frac12 \phi(m)$。因此对$z \ne m$，@eq:dcsn-support中的不等号是严格的。若当$z = Z$时两边有相同的有限均值，则$Z = m$几乎必然成立。
:::

::: theorem thm:dcsn-rao-blackwell (凸损失函数的 Rao-Blackwell 定理) {lean="none: Mathlib has no decision rule that is the mean of a kernel"}
设动作集合$A \subseteq \mathbb{R}^k$是凸集，且对每个$\theta$，$a \mapsto L(\theta, a)$是凸集。

1. 设$\delta$为随机化规则，对所有$\theta$满足$\int \int \lvert a \rvert \, \delta(x, da) \, P_\theta(dx) < \infty$。固定$a_0 \in A$。令$\bar\delta(x) = \int a \, \delta(x, da)$（其中$\int \lvert a \rvert \, \delta(x, da) < \infty$），其余情况令$\bar\delta(x) = a_0$。则$\bar\delta$是非随机化规则，且对所有$\theta$有$R(\theta, \bar\delta) \le R(\theta, \delta)$。
2. 设$T$为充分统计量，$\delta$为非随机化规则，对所有$\theta$有$E_\theta \lvert \delta(X) \rvert < \infty$。则存在可测函数$\eta \colon \mathcal{T} \to A$，使得对每个$\theta$有$\eta(T) = E_\theta(\delta(X) \mid T)$，$P_\theta$几乎必然成立，且对所有$\theta$有$R(\theta, \eta(T)) \le R(\theta, \delta)$。
3. 在第2部分中，设$L(\theta, \cdot)$严格凸，且对某个$\theta$有$R(\theta, \delta) < \infty$。若$R(\theta, \eta(T)) = R(\theta, \delta)$，则$\delta(X) = \eta(T)$，且$P_\theta$几乎必然成立。
:::

::: proof
*第1部分。* 函数$x \mapsto \int \lvert a \rvert \, \delta(x, da)$可测，$\bar\delta$也可测。由@lem:dcsn-jensen，对所有$x$有$\bar\delta(x) \in A$。人为规定$\bar\delta(x) = a_0$的那些点组成的集合，对每个$P_\theta$都是零测集。对其余的$x$，引理给出$L(\theta, \bar\delta(x)) \le \int L(\theta, a) \, \delta(x, da)$。再关于$P_\theta$积分。

*第2部分。* 设$\kappa$为@def:smod-sufficient的核，它对所有$\theta$都相同。令$\kappa_\delta(t, B) = \kappa(t, \delta^{-1}(B))$。在每个$P_\theta$下，这是$\delta(X)$在给定$T$时的正则条件分布。对$a = \delta(X)$的函数$\lvert a \rvert$和$L(\theta, a)$，由@thm:cexp-disintegration
$$ E_\theta \lvert \delta(X) \rvert = \int \int \lvert a \rvert \, \kappa_\delta(t, da) \, P_\theta^T(dt) , \qquad R(\theta, \delta) = \int \int L(\theta, a) \, \kappa_\delta(t, da) \, P_\theta^T(dt) . $$ {#eq:dcsn-rb-proof}
所以$\kappa_\delta$是数据为$T$的问题的随机化规则，其风险与$\delta$相同。设$\eta$为其均值，如同第1部分；第1部分的证明对任意可测空间中的数据都成立。这就给出了风险的不等式。对每个坐标，@thm:cexp-disintegration说明$\eta(T)$是$E_\theta(\delta(X) \mid T)$的一个版本。

*第三部分.* 如果两个风险相等且有限，则$\int L(\theta, a) \, \kappa_\delta(t, da) - L(\theta, \eta(t))$是$t$的函数，该函数是$\ge 0$，关于$P_\theta^T$的积分是$0$。因此，它在几乎每一个$t$上都是$0$。根据引理第3部分，$\kappa_\delta(t, \cdot)$对于这些$t$而言是点质量$\eta(t)$。然后$P_\theta(\delta(X) \ne \eta(T)) = \int \kappa_\delta(t, A \setminus \{\eta(t)\}) \, P_\theta^T(dt) = 0$。
:::

这是 Rao-Blackwell 定理的一般形式。设损失严格凸。若$\delta$在$\theta$处的风险有限，且在$P_\theta$下$\delta(X)$几乎必然不是$T$的函数，则$\eta(T)$在该$\theta$处的风险严格更小。

凸性是必需的。设$X = \pm 1$以概率$\frac12$出现的分布为唯一的分布，损失在$\lvert a \rvert \ge 1$时为$0$，其余情况为$1$。规则$X$的风险为$0$。这里的常数统计量是充分的，其均值$\eta = 0$的风险为$1$。

## 每一种损失：充分性已足够

::: proposition prop:dcsn-sufficient-rules (仅使用$T$的规则) {lean="none: Mathlib has no sufficient statistics"}
设$T$为充分统计量，其核为$\kappa$，设$\delta$为任意损失对应的决策规则。则
$$ \delta'(t, B) = \int_{\mathcal{X}} \delta(x, B) \, \kappa(t, dx) $$ {#eq:dcsn-delta-prime}
是一个只使用$t = T(x)$的随机化规则，且对所有$\theta \in \Theta$有$R(\theta, \delta') = R(\theta, \delta)$。
:::

::: proof
对每个$B$，函数$t \mapsto \delta'(t, B)$可测，且$\delta'(t, \cdot)$是$A$上的概率测度。所以$\delta'$是核。先对指示函数，再对$A$上每个可测的$f \ge 0$，由@eq:dcsn-delta-prime得$\int f(a) \, \delta'(t, da) = \int \int f(a) \, \delta(x, da) \, \kappa(t, dx)$。取$f = L(\theta, \cdot)$，关于$t$积分。由@thm:cexp-disintegration
$$ R(\theta, \delta') = \int \int \Big( \int L(\theta, a) \, \delta(x, da) \Big) \kappa(t, dx) \, P_\theta^T(dt) = R(\theta, \delta) . $$
:::

一个人可以对$\delta'$进行@prop:smod-simulate：从$T(X)$和一个随机数构造出符合规律$P_\theta$的新数据$X'$，然后对$X'$应用$\delta$。因此，在每一个决策问题中，我们可以用充分统计量替代数据。

::: check chk:dcsn-risk
1. 设$X$为$n$次抛掷中正面向上的次数。对“$p \le \frac12$对$p > \frac12$”的检验在$X = n$时拒绝。写出损失为$0$或$1$时的风险函数。
2. 对$n$次抛掷，设$\delta$为第一次抛掷的结果（$1$或$0$），作为$p$的估计。用@thm:dcsn-rao-blackwell的第2部分，对$T = X$（正面向上的次数）会得到什么规则？比较平方损失下的风险。
3. 平方损失的规则对所有$\theta$都有有限风险。为什么@thm:dcsn-rao-blackwell的第一部分适用于它？
:::
