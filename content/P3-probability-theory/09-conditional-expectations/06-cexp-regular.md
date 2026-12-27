---
title: 条件分布律
---

许多模型是分两步构建的：首先绘制 $Y$，然后根据依赖于 $Y$ 值的规律绘制 $X$。设 $Y$ 在 $(0, \infty)$ 上具有密度 $y e^{-y}$，且在给定 $Y = y$ 的条件下，$X$ 服从速率为 $y$ 的指数分布。函数 `KernelPair` 以种子 $4$ 生成 $400\,000$ 对这样的样本对。它在样本对中发现 $X > 1$ 占 $0.24984$ 的比例，$X > 3$ 占 $0.06264$ 的比例。本节展示 $\mathbb{P}(X > x) = (1 + x)^{-2}$，它给出了 $0.25$ 和 $0.0625$。在给定 $Y = y$ 的条件下，$X$ 的分布构成一个分布族，每个对应一个 $y$，其恰当的对象是核。

::: definition def:cexp-kernel (概率核)
设$(E, \mathcal{E})$和$(D, \mathcal{D})$为可测空间。从$E$到$D$的**概率核**是映射$\kappa \colon E \times \mathcal{D} \to [0, 1]$，满足以下条件：

1. 对每一个$y \in E$，$B \mapsto \kappa(y, B)$是定义在$(D, \mathcal{D})$上的概率。
2. 对每个$B \in \mathcal{D}$，$y \mapsto \kappa(y, B)$是$\mathcal{E}$-可测的。

用$\kappa(y, dx)$表示分布$\kappa(y, \cdot)$。
:::

可数集$S$上的马尔可夫链，其转移矩阵$P$是从$S$到$S$的核，且$\kappa(i, B) = \sum_{j \in B} P(i, j)$。在上述例子中，$\kappa(y, dx) = y e^{-yx} \, dx$定义在$(0, \infty)$上，且$y \mapsto \kappa(y, (x, \infty)) = e^{-yx}$连续。@fig:cexp-kernel把这个核画成一组密度。

::: figure fig:cexp-kernel {fig=p3-cexp-kernel width=1.0 panels=2}
两步模型：$Y$的密度为$y e^{-y}$；给定$Y = y$时，变量$X$服从速率为$y$的指数分布。（a）核在$y = \frac12, 1, 2, 4$处的密度$y e^{-yx}$。（b）$X$的$20\,000$个值的直方图，以及分解公式给出的密度$2(1 + x)^{-3}$。
:::

::: definition def:cexp-regular (条件分布律)
设$X$是$(D, \mathcal{D})$中的一个随机元素，$Y$是$(E, \mathcal{E})$中的一个随机元素。$X$关于$Y$的**条件分布律**是一个从$E$到$D$的概率核$\kappa$，满足
$$ \kappa(Y, B) = \mathbb{P}(X \in B \mid Y) \qquad \text{almost surely, for each } B \in \mathcal{D} . $$
它也称为正则条件分布。
:::

所以，正则条件分布就是为所有条件概率$\mathbb{P}(X \in B \mid Y)$各选一个版本，使它对$Y$的每个取值都是概率分布。这正是@ex:cexp-bad-versions所要求的、对各取值都合适的选择。由@eq:cexp-defining和 Doob-Dynkin 引理，$\kappa$是正则条件分布，当且仅当
$$ \mathbb{P}(X \in B, Y \in A) = \int_A \kappa(y, B) \, \mathbb{P}_Y(dy) \qquad \text{for all } A \in \mathcal{E}, \ B \in \mathcal{D} , $$ {#eq:cexp-regular}
其中$\mathbb{P}_Y$是$Y$的分布。若$Y$是离散的，则在$\mathbb{P}(Y = y) > 0$时取$\kappa(y, B) = \mathbb{P}(X \in B \mid Y = y)$，对其余$y$取一个固定的分布。若$(X, Y)$有联合密度，则由 P1（@def:conditional-density）的条件密度得到$\kappa(y, dx) = f_{X \mid Y}(x \mid y) \, dx$；在其未定义处仍取一个固定的分布。在两步模型中，@eq:cexp-regular就是模型的定义方式。

## 实随机变量的存在性

::: theorem thm:cexp-regular-exists (正则条件分布的存在性)
设$X$是实随机变量，$Y$是$(E, \mathcal{E})$中的随机元素。则$X$在给定$Y$时有正则条件分布。其中任意两个，$\kappa$和$\kappa'$，对$\mathbb{P}_Y$-几乎每个$y$都相同：$\kappa(y, \cdot) = \kappa'(y, \cdot)$在一个$\mathbb{P}_Y$-零集之外成立。
:::

::: proof
对每个有理数$q$，取$\mathbb{P}(X \le q \mid Y)$的一个取值在$[0, 1]$中的版本；由 Doob-Dynkin 引理，得到可测函数$g_q \colon E \to [0, 1]$，使$g_q(Y)$等于它。由@thm:cexp-properties和@prop:cexp-convergence，以下各项对有理数$q < r$几乎必然成立：

1. $g_q(Y) \le g_r(Y)$;
2. $g_{q + 1/n}(Y) \to g_q(Y)$等于$n \to \infty$；
3. 当$n \to \infty$时，$g_{-n}(Y) \to 0$和$g_n(Y) \to 1$。

第2部分中，$\{X \le q + 1/n\}$的示性函数递减到$\{X \le q\}$的示性函数，由条件控制收敛可得（@prop:cexp-convergence）。第3部分类似。这些条件总共只有可数多个。令$N \in \mathcal{E}$为满足以下条件的$y$的集合：某个不等式$g_q(y) \le g_r(y)$不成立，或某个极限不成立。它是可测的，因为每个条件都是关于可数多个可测函数的可测条件，且$\mathbb{P}_Y(N) = 0$。

对$y \notin N$，令$F(y, x) = \inf_{q > x} g_q(y)$。由这三个条件，$F(y, \cdot)$非减、右连续，并且在$-\infty$和$\infty$处分别趋于$0$和$1$。因此由 N6（@thm:omeas-stieltjes），它是某个唯一概率分布$\kappa(y, \cdot)$的分布函数。对$y \in N$，令$\kappa(y, \cdot)$为集中在$0$处的点质量（狄拉克测度）。

对$B = (-\infty, x]$，函数$y \mapsto \kappa(y, B)$是$g_{q_n}(y)$在有理数$q_n \downarrow x$上取极限得到的，在$N$之外成立，因此可测。由条件控制收敛得$\kappa(Y, B) = \lim_n \mathbb{P}(X \le q_n \mid Y) = \mathbb{P}(X \le x \mid Y)$。所以，满足$y \mapsto \kappa(y, B)$可测且$\kappa(Y, B) = \mathbb{P}(X \in B \mid Y)$成立的 Borel 集$B$的集合族包含所有半直线。由线性性和条件单调收敛可知，它在真差和递增并下封闭。半直线构成 π 系，因此由 π-λ 定理（N6，@thm:salg-pi-lambda），该集合族包含所有 Borel 集。

关于唯一性：对每个有理数$q$，$\kappa(Y, (-\infty, q]) = \kappa'(Y, (-\infty, q])$几乎必然成立。所以，除一个$\mathbb{P}_Y$-零集外，$\kappa(y, \cdot)$和$\kappa'(y, \cdot)$的分布函数在所有有理数上相等。它们右连续，因而处处相等，所以分布相同。
:::

同样的证明稍加修改，对取值在$\mathbb{R}^d$中的$X$也成立。它也适用于与$\mathbb{R}$中某个 Borel 子集可通过可测双射及其可测逆一一对应的任何空间，例如完备可分度量空间。在给定$\mathcal{G}$而非$Y$时取条件，就是在$(E, \mathcal{E}) = (\Omega, \mathcal{G})$中取$Y(\omega) = \omega$的情形。

## 分解

有了正则条件分布，就能分两步计算$(X, Y)$的期望：先在给定$x$时求条件期望，再对$y$求期望。

::: theorem thm:cexp-disintegration (分解)
设$\kappa$是给定$Y$时$X$的正则条件分布，且$f \colon E \times D \to \mathbb{R}$是可测函数，其中$\mathcal{E} \otimes \mathcal{D}$。若$f \ge 0$或$f(Y, X)$可积，则
$$ \mathbb{E}[f(Y, X)] = \int_E \int_D f(y, x) \, \kappa(y, dx) \, \mathbb{P}_Y(dy) . $$ {#eq:cexp-disintegration}
如果 $f(Y, X)$ 可积，则 $\mathbb{E}[f(Y, X) \mid Y] = h(Y)$ 在 $h(y) = \int_D f(y, x) \, \kappa(y, dx)$ 处成立，其中 $\int_D \lvert f(y, x) \rvert \, \kappa(y, dx) < \infty$ 和 $h(y) = 0$ 在 $E$ 的其余部分上几乎处处成立，属于一个 $\mathbb{P}_Y$-零集。
:::

::: proof
设$\mathcal{C}$为满足以下条件的集合$C \in \mathcal{E} \otimes \mathcal{D}$构成的类：函数$y \mapsto \kappa(y, C_y)$可测，其中$C_y = \{x : (y, x) \in C\}$，且取$f = \mathbf{1}_C$时@eq:cexp-disintegration成立。对矩形$C = A \times B$，有$\kappa(y, C_y) = \mathbf{1}_A(y) \kappa(y, B)$，且@eq:cexp-disintegration即@eq:cexp-regular。由线性性和单调收敛可知，类$\mathcal{C}$对真差和递增并封闭。矩形构成生成$\mathcal{E} \otimes \mathcal{D}$的 π 系，所以由 π-λ 定理得$\mathcal{C} = \mathcal{E} \otimes \mathcal{D}$。由线性性，@eq:cexp-disintegration对简单函数$f \ge 0$成立；再由单调收敛，对非负可测函数$f \ge 0$成立；对可积函数$f(Y, X)$，把$f = f^+ - f^-$拆分后也成立。这里$h$作为可测函数的极限是可测的。对于条件形式，把@eq:cexp-disintegration用于$f(y, x) \mathbf{1}_A(y)$。这就给出$\mathbb{E}[f(Y, X) \mathbf{1}_{\{Y \in A\}}] = \mathbb{E}[h(Y) \mathbf{1}_{\{Y \in A\}}]$，对$\sigma(Y)$它即@eq:cexp-defining。
:::

用测度的语言说：@eq:cexp-disintegration取$f = \mathbf{1}_C$时表明$(Y, X)$的联合分布是$\mathbb{P}_Y \otimes \kappa$，即在$C \mapsto \int \kappa(y, C_y) \, \mathbb{P}_Y(dy)$处取值的测度。把乘积空间上的分布拆成第一个坐标的分布和一个核，这种拆分称为**分解**。当$X$和$Y$独立时，常数核$\kappa(y, \cdot) = \mathbb{P}_X$可用，此时该定理就是乘积分布的 Tonelli 定理。

在两步模型中，取$f(y, x) = \mathbf{1}\{x > t\}$。则$h(y) = e^{-yt}$，且
$$ \mathbb{P}(X > t) = \int_0^\infty e^{-yt} \, y e^{-y} \, dy = \frac{1}{(1 + t)^2} . $$
所以$X$的密度为$2(1 + t)^{-3}$，如@fig:cexp-kernel所示。由$f(y, x) = x$可得$\mathbb{E}[X \mid Y] = 1/Y$和$\mathbb{E}[X] = \mathbb{E}[1/Y] = \int_0^\infty e^{-y} \, dy = 1$。

## 波莱尔与柯尔莫哥洛夫悖论重现

一个正则条件分布只在$\mathbb{P}_Y$-零集之外唯一确定。所以如果$\mathbb{P}(Y = y_0) = 0$，它在$y_0$处的取值就不确定，单独说“给定$Y = y_0$”的分布没有意义。连续性会选定一个值。

::: proposition prop:cexp-borel-kolmogorov (给定零事件的分布)
设$\kappa$是$X$关于实变量$Y$的正则条件分布，且对任意$\varepsilon > 0$有$\mathbb{P}(\lvert Y - y_0 \rvert < \varepsilon) > 0$。

1. 如果$\kappa'$与$\kappa$只差在$\kappa'(y_0, \cdot)$处取了另一个分布，且$\mathbb{P}(Y = y_0) = 0$，那么$\kappa'$也是$X$给定$Y$的正则条件分布。
2. 如果$y \mapsto \kappa(y, B)$在$y_0$处连续，那么当$\varepsilon \to 0$时，$\mathbb{P}(X \in B \mid \lvert Y - y_0 \rvert < \varepsilon) \to \kappa(y_0, B)$。
:::

::: proof
1. 两个核仅在$\{y_0\}$处不同，这是一个$\mathbb{P}_Y$-零测集，因此@eq:cexp-regular中的积分相等。

2. 由@eq:cexp-regular与$A = (y_0 - \varepsilon, y_0 + \varepsilon)$，条件概率是$\kappa(y, B)$在$A$上对分布$\mathbb{P}_Y$取的平均值。当$\varepsilon$很小时，被积函数在$A$上与$\kappa(y_0, B)$的差可以任意小，所以平均值也是如此。
:::

在@rem:ce-borel-kolmogorov的球面上，给定纬度时经度的核在每个纬度上都是均匀的，给定经度时纬度的核在每个经度上都有密度$\frac12 \cos \varphi$。两个核都连续，第2部分选出了赤道上的均匀分布和经线$\Lambda = 0$上的分布$\frac12 \cos \varphi \, d\varphi$。这正是 P1 求得的极限。两个答案对应两个不同的变量$\Phi$和$\Lambda$，正如@pit:ce-condition-on-variable所提醒的。

::: check chk:cexp-regular
1. 设$Y$在$(0, 1)$上服从均匀分布，给定$Y = y$时$X$在$(0, y)$上服从均匀分布。写出核，并由@eq:cexp-disintegration计算$\mathbb{E}[X]$。
2. 证明：若$X$与$Y$相互独立，则常数核$\kappa(y, \cdot) = \mathbb{P}_X$是一个正则条件分布。
3. 在两步模型中，求$\mathbb{P}(X > 1 \mid Y)$。
:::
