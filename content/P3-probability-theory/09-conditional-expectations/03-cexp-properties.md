---
title: 计算规则
---

条件期望很少直接用定义计算，通常使用规则。每条规则都由@eq:cexp-defining和唯一性推出。对于骰子，取划分$\{1, 3, 5\}, \{2, 4, 6\}$，其中$\mathbb{E}[X \mid \mathcal{G}]$在奇数结果上取$3$，在偶数结果上取$4$，你可以逐条手动验证每条规则。

## 基本规则

本节中$X$和$X'$可积，$a, b \in \mathbb{R}$，$\mathcal{H} \subseteq \mathcal{G} \subseteq \mathcal{F}$均为σ-代数。

::: theorem thm:cexp-properties (条件期望的性质)
1. 线性：$\mathbb{E}[aX + bX' \mid \mathcal{G}] = a \, \mathbb{E}[X \mid \mathcal{G}] + b \, \mathbb{E}[X' \mid \mathcal{G}]$。
2. 单调性：如果 $X \le X'$，则 $\mathbb{E}[X \mid \mathcal{G}] \le \mathbb{E}[X' \mid \mathcal{G}]$，且 $\lvert \mathbb{E}[X \mid \mathcal{G}] \rvert \le \mathbb{E}[\lvert X \rvert \mid \mathcal{G}]$。
3. 均值：$\mathbb{E}\big[\mathbb{E}[X \mid \mathcal{G}]\big] = \mathbb{E}[X]$。
4. 取出已知量：若$Z$是$\mathcal{G}$-可测的，且$ZX$可积，则$\mathbb{E}[ZX \mid \mathcal{G}] = Z \, \mathbb{E}[X \mid \mathcal{G}]$。
5. 塔式法则：$\mathbb{E}\big[\mathbb{E}[X \mid \mathcal{G}] \bigm| \mathcal{H}\big] = \mathbb{E}[X \mid \mathcal{H}] = \mathbb{E}\big[\mathbb{E}[X \mid \mathcal{H}] \bigm| \mathcal{G}\big]$。

所有等式与不等式几乎必然成立。
:::

::: proof
1. 右边是$\mathcal{G}$-可测且可积的，并由$\mathbb{E}$的线性性满足@eq:cexp-defining。由唯一性，它是左边的一个版本。

2. 由第1部分得$\mathbb{E}[X' \mid \mathcal{G}] - \mathbb{E}[X \mid \mathcal{G}] = \mathbb{E}[X' - X \mid \mathcal{G}]$，再由@thm:cexp-existence-l1得$\ge 0$。因为$\pm X \le \lvert X \rvert$，第二个结论成立。

3. 取 $G = \Omega$ 代入 @eq:cexp-defining。

4. 设 $Y = \mathbb{E}[X \mid \mathcal{G}]$。若 $Z = \mathbf{1}_{G_0}$ 且 $G_0 \in \mathcal{G}$，则对 $G \in \mathcal{G}$，
$$ \mathbb{E}[ZX \mathbf{1}_G] = \mathbb{E}[X \mathbf{1}_{G_0 \cap G}] = \mathbb{E}[Y \mathbf{1}_{G_0 \cap G}] = \mathbb{E}[ZY \mathbf{1}_G] , $$
因为$G_0 \cap G \in \mathcal{G}$。由线性性，结论对简单的$\mathcal{G}$-可测$Z$也成立。现在设$X \ge 0$和$Z \ge 0$，取简单的$\mathcal{G}$-可测变量$Z_n \ge 0$，使其递增趋于$Z$（N6，@thm:mfn-simple-approx）。于是$Y \ge 0$，在两边应用单调收敛定理得$\mathbb{E}[ZX \mathbf{1}_G] = \mathbb{E}[ZY \mathbf{1}_G]$。取$G = \Omega$时，这说明$ZY$可积，因此$ZY$是$\mathbb{E}[ZX \mid \mathcal{G}]$的一个版本。一般情况下，写$Z = Z^+ - Z^-$和$X = X^+ - X^-$，再把四个乘积相加。每个乘积都可积，因为$\lvert Z^\pm X^\pm \rvert \le \lvert ZX \rvert$。

5. 第一个等式是N6（@prop:radn-tower）。第二个等式：因为$\mathbb{E}[X \mid \mathcal{H}]$是$\mathcal{H}$-可测的，所以它也是$\mathcal{G}$-可测的；对变量$1$应用第4部分，取$Z = \mathbb{E}[X \mid \mathcal{H}]$，即可得证。
:::

在骰子上，第4部分说明$\mathbb{E}[X \mathbf{1}_{\text{even}} \mid \mathcal{G}] = \mathbf{1}_{\text{even}} \, \mathbb{E}[X \mid \mathcal{G}]$，它在偶数结果上取$4$，在奇数结果上取$0$。第3部分说明$\frac12 \cdot 3 + \frac12 \cdot 4 = 3.5$。用猜测来说，塔式法则的意思是：基于较少信息、由基于更多信息的猜测得出的猜测，就是基于较少信息的猜测。总是较小的σ-代数胜出。

## 独立性

如果信息与$X$无关，就不会改变猜测。回想：若对所有$A \in \mathcal{A}$和$B \in \mathcal{B}$（@def:indep-sigma-algebras）都有$\mathbb{P}(A \cap B) = \mathbb{P}(A)\mathbb{P}(B)$，则σ-代数$\mathcal{A}$和$\mathcal{B}$独立。

::: proposition prop:cexp-independent (独立信息)
1. 如果$\sigma(X)$和$\mathcal{G}$相互独立，那么$\mathbb{E}[X \mid \mathcal{G}] = \mathbb{E}[X]$。
2. 如果$\mathcal{K}$与$\sigma\big(\sigma(X), \mathcal{G}\big)$相互独立，则$\mathbb{E}[X \mid \sigma(\mathcal{G}, \mathcal{K})] = \mathbb{E}[X \mid \mathcal{G}]$。
:::

::: proof
1. 常数是$\mathcal{G}$-可测的。对$G \in \mathcal{G}$，变量$X$和$\mathbf{1}_G$独立，因此由@prop:indep-mean-product得$\mathbb{E}[X \mathbf{1}_G] = \mathbb{E}[X] \mathbb{P}(G)$。

2. 设$Y = \mathbb{E}[X \mid \mathcal{G}]$，它是$\sigma(\mathcal{G}, \mathcal{K})$-可测的。先设$X \ge 0$且$\mathbb{E}[X] > 0$。对$G \in \mathcal{G}$和$K \in \mathcal{K}$，变量$\mathbf{1}_K$与$X \mathbf{1}_G$独立，也与$Y \mathbf{1}_G$独立，所以
$$ \mathbb{E}[X \mathbf{1}_{G \cap K}] = \mathbb{E}[X \mathbf{1}_G] \, \mathbb{P}(K) = \mathbb{E}[Y \mathbf{1}_G] \, \mathbb{P}(K) = \mathbb{E}[Y \mathbf{1}_{G \cap K}] . $$
集合$G \cap K$构成一个π系统，它生成$\sigma(\mathcal{G}, \mathcal{K})$并包含$\Omega$。映射$A \mapsto \mathbb{E}[X \mathbf{1}_A]/\mathbb{E}[X]$和$A \mapsto \mathbb{E}[Y \mathbf{1}_A]/\mathbb{E}[X]$都是概率，且在该π系统上相等，因此由@thm:pspace-law-unique，它们在$\sigma(\mathcal{G}, \mathcal{K})$上也相等。这说明@eq:cexp-defining对$\sigma(\mathcal{G}, \mathcal{K})$成立。若$\mathbb{E}[X] = 0$，则$X = 0$几乎必然成立，无需再证。对一般的$X$，将$X = X^+ - X^-$拆分。
:::

第2部分用于马尔可夫链和鞅：可以加入与过去独立、也与$X$独立的噪声。

## 詹森不等式与收敛性

@fig:cexp-jensen在$\varphi(x) = x^2$和两个单元上展示了詹森不等式的条件形式。在每个单元中，点$(\mathbb{E}[X \mid \mathcal{G}], \mathbb{E}[\varphi(X) \mid \mathcal{G}])$是$\varphi$图像上各点的质心。因为$\varphi$是凸函数，质心位于图像上方。

::: figure fig:cexp-jensen {fig=p3-cexp-jensen width=1.0 panels=2}
$\varphi(x) = x^2$和开篇的函数$X$的条件詹森不等式，单元为$[0, \frac12)$和$[\frac12, 1)$。(a)$\varphi(X)$（细曲线）、它在两单元上的平均$\mathbb{E}[\varphi(X) \mid \mathcal{G}]$（实线阶梯）以及$\varphi(\mathbb{E}[X \mid \mathcal{G}])$（虚线阶梯），后者位于其下方。(b) 各单元中$\omega$对应的点$(X(\omega), X(\omega)^2)$，它们位于抛物线上；这些点的质心（大黑点）位于抛物线上方。
:::

::: theorem thm:cexp-conditional-jensen (条件詹森不等式)
设$\varphi \colon \mathbb{R} \to \mathbb{R}$为凸函数，且$X$与$\varphi(X)$可积。则
$$ \varphi\big(\mathbb{E}[X \mid \mathcal{G}]\big) \le \mathbb{E}[\varphi(X) \mid \mathcal{G}] \qquad \text{almost surely.} $$
:::

::: proof
对于每个有理数$q$，令$\ell_q(x) = \varphi(q) + \varphi'_+(q)(x - q)$，其中$\varphi'_+$是右导数。由凸性得$\ell_q \le \varphi$。此外，对任意$x$都有$\varphi(x) = \sup_q \ell_q(x)$：取有理数$q_n \to x$在一个有界区间内。在该区间内的斜率$\varphi'_+(q_n)$是有界的，因为$\varphi'_+$是非减的，且$\varphi$是连续的，所以$\ell_{q_n}(x) \to \varphi(x)$。

由@thm:cexp-properties的第1部分和第2部分，在零测集$N_q$之外有$\ell_q(\mathbb{E}[X \mid \mathcal{G}]) = \mathbb{E}[\ell_q(X) \mid \mathcal{G}] \le \mathbb{E}[\varphi(X) \mid \mathcal{G}]$。在零测集$\bigcup_q N_q$之外，这对所有有理数$q$同时成立；再对$q$取上确界，即得结论。
:::

可数个直线的集合是证明的关键。每个条件期望之间的不等式仅在自身零测集之外成立，而不可数多个零测集的并集未必是零测集。

::: proposition prop:cexp-contraction ($L^p$的收缩)
设$1 \le p < \infty$且$X \in L^p$。则$\mathbb{E}\big[\lvert \mathbb{E}[X \mid \mathcal{G}] \rvert^p\big] \le \mathbb{E}\big[\lvert X \rvert^p\big]$。因此，若$L^p$中$X_n \to X$，则$L^p$中$\mathbb{E}[X_n \mid \mathcal{G}] \to \mathbb{E}[X \mid \mathcal{G}]$。
:::

::: proof
对凸函数$\lvert x \rvert^p$应用@thm:cexp-conditional-jensen，再用@thm:cexp-properties的第3部分取期望。对于第二个结论，对$X_n - X$应用第一部分，并用线性性。
:::

::: proposition prop:cexp-convergence (条件收敛定理)
设$X_n$和$X$可积。

1. 单调收敛：若 $0 \le X_n \uparrow X$，则 $\mathbb{E}[X_n \mid \mathcal{G}] \uparrow \mathbb{E}[X \mid \mathcal{G}]$。
2. 法图：如果$X_n \ge 0$和$\liminf_n X_n$可积，则$\mathbb{E}[\liminf_n X_n \mid \mathcal{G}] \le \liminf_n \mathbb{E}[X_n \mid \mathcal{G}]$。
3. 控制收敛：若$X_n \to X$和$\lvert X_n \rvert \le W$满足$W$可积，则$\mathbb{E}[X_n \mid \mathcal{G}] \to \mathbb{E}[X \mid \mathcal{G}]$。

所有命题几乎必然成立。
:::

::: proof
1. 由单调性可知，$Y_n = \mathbb{E}[X_n \mid \mathcal{G}]$几乎必然递增，且$Y_n \le Y = \mathbb{E}[X \mid \mathcal{G}]$。其极限$Y_\infty \le Y$是$\mathcal{G}$-可测的，且由单调收敛定理得$\mathbb{E}[Y_\infty \mathbf{1}_G] = \lim_n \mathbb{E}[X_n \mathbf{1}_G] = \mathbb{E}[X \mathbf{1}_G] = \mathbb{E}[Y \mathbf{1}_G]$。因此$\mathbb{E}[Y - Y_\infty] = 0$与$Y - Y_\infty \ge 0$相等，且$Y_\infty = Y$几乎必然成立。

2. 代入 $V_n = \inf_{m \ge n} X_m$。然后代入 $0 \le V_n \uparrow \liminf_m X_m$，并将 $V_n \le X_m$ 代入 $m \ge n$。由第1部分及单调性，得 $\mathbb{E}[\liminf_m X_m \mid \mathcal{G}] = \lim_n \mathbb{E}[V_n \mid \mathcal{G}] \le \liminf_m \mathbb{E}[X_m \mid \mathcal{G}]$。

3. 将第2部分应用于$W + X_n \ge 0$和$W - X_n \ge 0$。得到$\mathbb{E}[W \mid \mathcal{G}] \pm \mathbb{E}[X \mid \mathcal{G}] \le \mathbb{E}[W \mid \mathcal{G}] + \liminf_n \big(\pm \mathbb{E}[X_n \mid \mathcal{G}]\big)$。减去有限值$\mathbb{E}[W \mid \mathcal{G}]$。
:::

::: check chk:cexp-properties
1. 设$X$和$Z$相互独立且可积。求$\mathbb{E}[X + Z \mid Z]$和$\mathbb{E}[XZ \mid Z]$。
2. 使用@thm:cexp-conditional-jensen与$\varphi(x) = x^2$证明$\operatorname{Var}(X \mid \mathcal{G}) = \mathbb{E}[X^2 \mid \mathcal{G}] - \mathbb{E}[X \mid \mathcal{G}]^2 \ge 0$对$X \in L^2$成立。
3. 当$\mathcal{G} = \{\emptyset, \Omega\}$时，以及当$\mathcal{G} = \mathcal{F}$时，求$\mathbb{E}[X \mid \mathcal{G}]$。
:::
