---
title: 套袋定理
---

弱收敛通过函数来定义。本节将其转化为关于集合的陈述。这种转化有五种等价形式，归纳成一个定理，称为**口袋定理**。口袋是一种旅行包，该定理将多个陈述包含其中。在定理之前，两个例子说明了集合上可能出现的问题。

## 两个例子

::: example ex:wconv-shrinking-normal (正态分布趋于一个点)
设$\mu_s$为正态分布$N(0, s^2)$。当$s \to 0$$\mu_s \Rightarrow \delta_0$时，点质量在$0$处：对$f \in C_b(\mathbb{R})$$Z$的标准正态分布，由控制收敛定理得$\int f \, d\mu_s = \mathbb{E}[f(sZ)] \to f(0)$。

取闭集 $F = [0, 1]$ 和开集 $G = (0, 1)$。两者都具有质量 $\mu_s(F) = \mu_s(G) = \Phi(1/s) - \frac12$。这是 $0.4772$ 对于 $s = 0.5$，并四舍五入为 $0.5000$ 对于 $s = 0.2$ 和 $s = 0.08$。极限给出 $F$ 的质量 $1$，以及 $G$ 的质量 $0$。所以
$$ \lim_{s \to 0} \mu_s(F) = \tfrac12 < 1 = \delta_0(F) , \qquad \lim_{s \to 0} \mu_s(G) = \tfrac12 > 0 = \delta_0(G) . $$
:::

@fig:wconv-portmanteau将$\mu_s$的密度与集合$F$和$G$一起绘制出来。

::: figure fig:wconv-portmanteau {fig=p3-wconv-portmanteau width=1.0 panels=2}
$N(0, s^2)$的密度对于$s = 0.5$、$0.2$和$0.08$，在高度$2$处截断。极限$\delta_0$位于$0$。 (a) 闭集$F = [0, 1]$，端点填满，包含$0$：其质量在极限下跃升。 (b) 开集$G = (0, 1)$，端点为空心，遗漏$0$：其质量在极限下下降。
:::

::: example ex:wconv-point-masses (质点的运动)
设$x_n \to x$在度量空间中。则$\delta_{x_n} \Rightarrow \delta_x$，因为$\int f \, d\delta_{x_n} = f(x_n) \to f(x)$对每个有界连续函数$f$成立。取$x_n = 1/n$和$x = 0$在直线上，以及集合$A = (0, 1]$。则$\delta_{1/n}(A) = 1$对每个$n$成立，但$\delta_0(A) = 0$。$A$的边界是$\{0, 1\}$，极限将其全部质量集中在该边界上。
:::

@fig:wconv-boundary绘制点质量、集合$A$以及值$\delta_{1/n}(A)$。

::: figure fig:wconv-boundary {fig=p3-wconv-boundary width=1.0 panels=2}
(a) 分布律$\delta_{1/n}$的原子$1/n$，集合$A = (0, 1]$在$0$处是开的，以及极限$\delta_0$在边界点$0$处的原子。(b) 值$\delta_{1/n}(A) = 1$（实心），它们不趋于$\delta_0(A) = 0$（虚线），以及连续函数$f(x) = \max(0, 1 - 2x)$的值$f(1/n)$（空心），它们趋于$f(0) = 1$。
:::

在两个例子中，问题都出在集合的边界上。在闭集上，极限的质量至少等于质量的极限；在开集上，极限的质量至多等于质量的极限。那些在边界上没有极限质量的集合表现良好。

::: definition def:wconv-continuity-set (连续集)
设$\mu$是度量空间$S$上的一个概率分布。Borel集$A \subseteq S$若其边界$\partial A = \overline{A} \setminus A^\circ$满足$\mu(\partial A) = 0$，则称它是$\mu$的一个**连续集**。
:::

对于分布函数为$F$的$\mathbb{R}$型分布律，区间$(a, b]$是连续点集，当且仅当$F$在$a$和$b$处连续。对于具有密度的分布律，每个区间都是连续点集；对于在$\mathbb{R}^d$上具有密度的分布律，$\mathbb{R}^d$中的每个球也是连续点集。

## 定理

一个函数$f : S \to \mathbb{R}$是*利普希茨*的，如果$|f(x) - f(y)| \le L \, d(x, y)$对某个常数$L$以及所有$x, y$成立。对于一个闭集$F$和$k \ge 1$，该函数
$$ f_k(x) = \max\big(0, \; 1 - k \, d(x, F)\big) $$ {#eq:wconv-fk}
是Lipschitz的，Lipschitz常数为$L = k$，取值于$[0, 1]$，在$F$上等于$1$，在与$F$的距离至少为$1/k$处等于$0$。由于$F$是闭集，对$x \notin F$有$d(x, F) > 0$，所以当$k \to \infty$时，$f_k$递减到$\mathbf{1}_F$。

::: theorem thm:wconv-portmanteau (套袋定理)
设$\mu_n$和$\mu$是度量空间$S$上的法则。下列条件等价。

1. $\mu_n \Rightarrow \mu$.
2. $\int f \, d\mu_n \to \int f \, d\mu$ 对每个有界Lipschitz函数$f$。
3. $\limsup_n \mu_n(F) \le \mu(F)$ 对每个闭集 $F$。
4. $\liminf_n \mu_n(G) \ge \mu(G)$ 对每个开集 $G$。
5. 对于每个连续集合$\mu_n(A) \to \mu(A)$，$A$属于$\mu$。
:::

::: proof
(1) ⇒ (2)。有界利普希茨函数是有界且连续的。

(2) ⇒ (3)。设 $F$ 为闭集，$f_k$ 如 @eq:wconv-fk 所述。由于 $\mathbf{1}_F \le f_k$，
$$ \limsup_n \mu_n(F) \le \lim_n \int f_k \, d\mu_n = \int f_k \, d\mu . $$
如$k \to \infty$，由控制收敛定理得$\int f_k \, d\mu \to \mu(F)$。

(3) 当且仅当 (4)。开集的补集是闭集，且$\mu_n(G) = 1 - \mu_n(G^c)$。

(3) 和 (4) 推出 (5)。设 $A$为一个连续集。则 $\mu(\overline{A}) = \mu(A^\circ) = \mu(A)$，因为三个集合仅相差 $\partial A$的子集。所以
$$ \limsup_n \mu_n(A) \le \limsup_n \mu_n(\overline{A}) \le \mu(\overline{A}) = \mu(A) = \mu(A^\circ) \le \liminf_n \mu_n(A^\circ) \le \liminf_n \mu_n(A) . $$

(5) ⇒ (1)。设 $f \in C_b(S)$。在进行变量替换 $f \mapsto af + b$，引入常数 $a > 0$ 和 $b$ 后，可假设 $0 < f < 1$。对于 $t \in (0, 1)$，集合 $\{f > t\}$ 是开集，其闭包包含于闭集 $\{f \ge t\}$ 中，因此 $\partial \{f > t\} \subseteq \{f = t\}$。集合 $\{f = t\}$ 对不同的 $t$ 互不相交，故在测度 $\mu$ 下至多可数个具有正质量。对于其余的 $t$，$\{f > t\}$ 是连续点集，且 $\mu_n(f > t) \to \mu(f > t)$。由尾公式（@prop:fub-tail-formula），
$$ \int f \, d\mu_n = \int_0^1 \mu_n(f > t) \, dt \to \int_0^1 \mu(f > t) \, dt = \int f \, d\mu , $$
由 $[0, 1]$ 中的控制收敛定理：被积函数被 $1$ 有界，并且在 $t$ 的可数个点之外收敛，这些点的长度为 $0$。
:::

在@ex:wconv-shrinking-normal中，不等式（3）和（4）对$F = [0, 1]$和$G = (0, 1)$是严格的。在@ex:wconv-point-masses中，$A = (0, 1]$不是$\delta_0$的连续性集合，且（5）对其不成立。形式（2）在证明中很有用，因为利普希茨函数容易估计。在线上的形式（5），结合$A = (-\infty, x]$，是我们在最初证明的@prop:wconv-cdf的一半。

## 许多连续型集合

本章的证明需要足够多的连续集。球就能提供。设$x \in S$。开球$B(x, r) = \{y : d(x, y) < r\}$的边界包含在球面$\{y : d(x, y) = r\}$中。不同$r$对应的球面互不相交，所以在$\mu$下其中至多可数多个具有正质量。因此，对每个$x$，除至多可数多个$r > 0$外，球$B(x, r)$都是$\mu$的连续集。同样，若$f$连续，则除至多可数多个$t$外，$\{f > t\}$是连续集，这与证明最后一步相同。

$\mu$的连续性集合构成一个代数：$\partial(A^c) = \partial A$和$\partial(A \cup B) \subseteq \partial A \cup \partial B$。

::: example ex:wconv-binomial-interval (二项分布下的区间)
设$X_n$为@sec:wconv-histograms在$p = 0.3$下的标准化二项计数，且$Z$为标准正态分布。区间$[-1, 1]$是正态分布的连续集，因此$\mathbb{P}(|X_n| \le 1) \to \mathbb{P}(|Z| \le 1) = 0.6827$。Go程序给出$0.7004$、$0.6740$和$0.6830$分别对应于$n = 10$、$100$和$1000$。集合$A$包含@prop:wconv-lattice，其边界为$\mathbb{R}$，因为$A$及其补集均为稠密集，所以它不是连续集。
:::

::: check chk:wconv-portmanteau
1. 对于法则$\mu_s = N(0, s^2)$和@ex:wconv-shrinking-normal，找出一个闭集$F$，满足$\lim_s \mu_s(F) = 0$和$\delta_0(F) = 1$。
2. 哪些区间$(a, b]$是均值为$2$的泊松分布的连续性集合？
3. 在证明的(2)⇒(3)步中，为什么$F$必须是闭集？
:::
