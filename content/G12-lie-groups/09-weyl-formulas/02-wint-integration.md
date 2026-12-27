---
title: Weyl 积分公式
---

一个关于$G$的类函数由其在$T$上的取值决定。因此，它在$G$上的积分必须是$T$上的积分。但共轭类的大小不同。映射
$$ q \colon G/T \times T \to G , \qquad q(gT, t) = gtg^{-1} , $$
@eq:mtor-q告诉我们大小。

## 权重函数

对于$t \in T$设
$$ J(t) = \prod_{\alpha \in \Phi^+} |1 - e^{-\alpha}(t)|^2 = \prod_{\alpha \in \Phi} (1 - e^{\alpha}(t)) . $$ {#eq:wint-density}
两个乘积一致，因为$\overline{e^\alpha(t)} = e^{-\alpha}(t)$。由@lem:mtor-regular可知，$J(t) = 0$当且仅当$t$是奇异的。我们需要$J$的总质量，为此需使用A9的分母恒等式。

::: lemma lem:wint-denominator (扭环面的分母) {lean="none: the statement uses the Weyl denominator, which this library has not defined yet"}
对于$w \in W$，设$\det(w) = \pm1$为$w$在$i\mathfrak{t}$上的行列式。则$w\rho - \rho$是根的和，因此它属于$X^*(T)$，且
$$ \prod_{\alpha \in \Phi^+} (1 - e^{-\alpha}) = \sum_{w \in W} \det(w)\, e^{w\rho - \rho} \quad \text{on } T , \qquad \int_T J(t) \, dt = |W| . $$ {#eq:wint-denominator}
:::

::: proof
如果$\Phi$是空集，那么所有项都是$1$。否则，我们利用@prop:mtor-roots-a9和@thm:mtor-weyl-roots转到 A9 的根系上。$\alpha_i$的反射$s_i$把$\alpha_i$变成$-\alpha_i$，并置换其余的正根（@lem:wgrp-simple-permutes）。所以$s_i\rho = \rho - \alpha_i$，因此$\rho(\alpha_i^\vee) = 1$。$s_i$生成$W$，而$W$置换根，所以对每个$w$，$w\rho - \rho$都是根的线性组合。

第一个方程是@prop:wchf-denominator乘以$e^{-\rho}$。A9的符号$\varepsilon(w)$等于$\det(w)$，因为每个反射的行列式都是$-1$。相乘后，方程两边都是$e^\beta$的组合，其中$\beta$属于根格$\mathbb{Z}\Phi \subseteq X^*(T)$。把$e^\beta$对应到$T$上的函数$e^\beta$的映射保持和与积，因此该方程对$T$上的函数成立。

设$H_\rho \in i\mathfrak{t}$是具有$(H_\rho, H) = \rho(H)$的元素，关于标量积@eq:mtor-form。由于$\rho(\alpha_i^\vee) > 0$对所有$i$成立，它位于室$C$中，因此仅$w = e$固定$\rho$（@thm:mtor-weyl-roots）。所以$|W|$的权重$w\rho - \rho$互不相同。对于不同的权重$\mu, \nu$，在$T$上的$e^\mu\overline{e^\nu} = e^{\mu - \nu}$的平均值为$0$，而对于$\mu = \nu$，其值为$1$。因此，和的绝对值平方的平均值为$|W|$，而该平方值为$J$。
:::

## 公式

群$G$作用在$G/T$上。设$d(gT)$是$G/T$上的测度，它是$dg$在映射$G \to G/T$下的像。这个测度不变，总质量为$1$，并且
$$ \int_{G/T} F(gT) \, d(gT) = \int_G F(gT) \, dg . $$ {#eq:wint-quotient}

::: theorem thm:wint-integration (Weyl 积分公式) {lean="none: the proof needs the conjugacy of maximal tori, which this library has not stated yet"}
设$G$是一个紧致连通李群，其最大阿贝尔子群为$T$。对每个连续函数$f \colon G \to \mathbb{C}$
$$ \int_G f(x) \, dx = \frac{1}{|W|}\int_T \Big( \int_{G/T} f(gtg^{-1}) \, d(gT) \Big) \prod_{\alpha \in \Phi^+} |1 - e^{-\alpha}(t)|^2 \, dt . $$ {#eq:wint-integration}
该公式也适用于每一个博雷尔函数$f \ge 0$，以及每一个$f \in L^1(G)$。若$f$是类函数，则
$$ \int_G f(x) \, dx = \frac{1}{|W|}\int_T f(t)\, J(t) \, dt . $$ {#eq:wint-class}
:::

这是**韦伊积分公式**。

::: proof
如果 $G = T$，则两边都是 $\int_T f(t) \, dt$。所以令 $T \ne G$。

*形式。* 我们使用分裂 $\mathfrak{g} = \mathfrak{m} \oplus \mathfrak{t}$ 和证明 @thm:mtor-conjugacy 中的定向。在 $\mathfrak{m}$ 和 $\mathfrak{t}$ 上分别选取体积元素以确定这些定向，再取它们在 $\mathfrak{g}$ 上的乘积。左平移将这些形式变为最高阶的不变形式：$\omega_G$ 在 $G$ 上，$\omega_T$ 在 $T$ 上，以及 $\omega_{G/T}$ 在 $G/T$ 上。最后一个形式是良定义的，因为 $\operatorname{Ad}(s)|_{\mathfrak{m}}$ 在 $s \in T$ 下的行列式为 $1$。以每种形式进行积分得到一个不变测度，且这三个总质量均为正。在 $G$ 和 $T$ 上，这些测度是哈亚测度的倍数。在 $G/T$ 上，设 $\nu$ 为一个总质量为 $1$ 的不变测度。对连续函数 $F$ 和每个 $g \in G$，有 $\int F(gx) \, d\nu(x) = \int F \, d\nu$。我们对 $g$ 取平均，并交换积分顺序。对每个 $x$，$F(gx)$ 的平均值为 $\int_G F(gT) \, dg$，因此 $\nu = d(gT)$。

*雅可比式。* 由@eq:mtor-jacobian可知，拉回$q^*\omega_G$等于$\omega_{G/T}$与$\omega_T$乘以$\operatorname{Ad}(t^{-1}) - 1$在$\mathfrak{m}$上的行列式。我们在$\mathfrak{m}_{\mathbb{C}}$上计算它。该空间在$T$下不变，且是$\mathfrak{t}_{\mathbb{C}}$的一个补空间，因此它是$\mathfrak{g}_\alpha$（@eq:mtor-root-spaces）的和。它们的维数为$1$（@prop:mtor-roots-a9），且$\operatorname{Ad}(t^{-1})$作用于$\mathfrak{g}_\alpha$的方式为$e^{-\alpha}(t)$。因此行列式为
$$ \prod_{\alpha \in \Phi} (e^{-\alpha}(t) - 1) = \prod_{\alpha \in \Phi^+} |e^{-\alpha}(t) - 1|^2 = J(t) . $$

*次数*。设$f$为光滑的。$q$的次数是$|W|$（@eq:mtor-degree），因此$q^*(f\omega_G)$的积分是$|W|$倍的$f\omega_G$的积分（@def:drc-degree）。以一个常数$c > 0$来合并三个总质量，则有
$$ |W|\int_G f(x) \, dx = c\int_T\int_{G/T} f(gtg^{-1})\, J(t) \, d(gT) \, dt . $$
对于$f = 1$，右边由@lem:wint-denominator乘以$c|W|$，所以$c = 1$。每个连续函数都是光滑函数的均匀极限，且当$f$变化很小时，两边变化也很小。因此该公式对连续的$f$成立。

*博雷尔函数。* 式@eq:wint-integration的右边是定义在$G$上的有限博雷尔测度对式$f$的积分，即式$q$下测度$|W|^{-1}J(t) \, d(gT) \, dt$的像。它与哈亚测度在连续函数上的积分相同。因此两个测度一致（@thm:rmk-riesz），且该公式对博雷尔函数$f \ge 0$以及可积函数$f$成立。

*类函数。* 如果$f$是类函数，则$f(gtg^{-1}) = f(t)$，且内积分是$f(t)$。
:::

::: example ex:wint-so3 (旋转与单位四元数)
*$SO(3)$。* 设$T$由绕$z$轴的旋转$R(\theta)$组成。由@ex:mtor-coroots，根是$\pm\alpha$，其中$e^\alpha(R(\theta)) = e^{i\theta}$。所以$J = |1 - e^{-i\theta}|^2 = 2 - 2\cos\theta$，并且$|W| = 2$。对类函数
$$ \int_{SO(3)} f = \frac12 \int_{-\pi}^{\pi} f(R(\theta))\,(2 - 2\cos\theta) \, \frac{d\theta}{2\pi} = \int_0^\pi f(R(\theta))\, \frac{1 - \cos\theta}{\pi} \, d\theta , $$
因为$R(\theta)$和$R(-\theta)$是共轭的。这是@eq:lhaa-angle中角的密度。

*$SU(2)$.* 这里 $e^\alpha(d(t)) = e^{2it}$，因此 $J = |1 - e^{-2it}|^2 = 4\sin^2t$。我们得到在 $[0, \pi]$上的密度 $\frac2\pi\sin^2t$，如 @thm:sutw-integration所示。
:::

## 随机酉矩阵的特征值

::: corollary cor:wint-eigenvalues (随机酉矩阵的特征值) {lean="none: the proof needs the Weyl integration formula, which this library has not stated yet"}
设$f$是在$U(1)^n$上的连续函数，且其论元经任意置换后值不变。对于$g \in U(n)$，令$f(g)$为其在$g$的特征值（计重数）处的取值。则
$$ \int_{U(n)} f(g) \, dg = \frac{1}{n!\,(2\pi)^n}\int_{[0, 2\pi]^n} f(e^{i\theta_1}, \dots, e^{i\theta_n}) \prod_{j<k} |e^{i\theta_j} - e^{i\theta_k}|^2 \, d\theta_1 \cdots d\theta_n . $$ {#eq:wint-eigenvalues}
:::

::: proof
设$T$为对角李群。函数$f$在$T$上连续且$W = S_n$保持其连续性，因此由@cor:mtor-classes可知，它可延拓为一个连续类函数，且该函数为$f(g)$。正根为$\theta_j - \theta_k$与$j < k$，且$|1 - e^{-i(\theta_j - \theta_k)}| = |e^{i\theta_j} - e^{i\theta_k}|$。现在使用@eq:wint-class与$|W| = n!$。
:::

所以这些角度$(\theta_1, \dots, \theta_n)$，顺序随机，具有密度$\frac{1}{n!(2\pi)^n}\prod_{j<k} |e^{i\theta_j} - e^{i\theta_k}|^2$。对于$n = 2$，这是$\frac{1}{4\pi^2}(1 - \cos(\theta_1 - \theta_2))$，见@fig:wint-density。

::: figure fig:wint-density {fig=g12-wint-density width=0.72}
一个随机矩阵$U(2)$在正方形$[0, 2\pi]^2$上的两个角的密度。它在对角线$\theta_1 = \theta_2$上为$0$，在$\theta_1 = \theta_2 \pm \pi$处达到最大值。这些点是$400$个随机矩阵的角，每个矩阵的两个角以随机顺序出现。
:::

设$0 < \varepsilon < \pi$。一个$U(2)$中的随机矩阵，其特征值的两个辐角之差$\psi$在$[-\pi, \pi]$上有密度$\frac{1}{2\pi}(1 - \cos\psi)$。所以$|\psi| < \varepsilon$的概率是$\frac1\pi(\varepsilon - \sin\varepsilon)$；当$\varepsilon$很小时，这大约是$\frac{\varepsilon^3}{6\pi}$。对两个独立的点，概率是$\frac\varepsilon\pi$。人们说特征值相互排斥（@fig:wint-spacing）。

::: figure fig:wint-spacing {fig=g12-wint-spacing width=0.95}
左：一个$U(20)$维随机矩阵的$20$个特征值。右：$20$个独立的随机点。特征值分布更均匀。
:::

::: pitfall pit:wint-weight (两个容易被忽略的因素)
如果你省略$J$，就会得到对$T$的平均值，而不是对$G$的平均值。对于$U(2)$，$|\operatorname{tr} t|^2$对$T$的平均值是$2$，但对$G$的平均值是$1$。如果你省略$\frac{1}{|W|}$，那么函数$1$的平均值是$|W|$。先用$f = 1$检验每一个这样的公式。
:::

::: check chk:wint-integration
1. 用角度$\theta_1, \theta_2, \theta_3$和$\theta_1 + \theta_2 + \theta_3 = 0$写出$J$关于$SU(3)$的表达式。
2. 计算密度$\psi$在$U(2)$上的$|\operatorname{tr} g|^4$的平均值。
3. 如果$G$是一个环面，那么@thm:wint-integration怎么说？
:::
