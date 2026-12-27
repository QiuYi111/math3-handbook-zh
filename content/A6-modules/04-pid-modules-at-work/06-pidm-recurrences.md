---
title: 递推关系与微分方程
---

## 序列作为模

设$k$是域，$S = k^{\mathbb{N}}$是序列$a = (a_0, a_1, a_2, \dots)$的空间。移位$\sigma(a) = (a_1, a_2, \dots)$是线性的，所以$S$是$k[x]$-模，其中$x \cdot a = \sigma(a)$，如@def:canf-module-of-operator所示。对于首一多项式$f = x^d + c_{d-1}x^{d-1} + \dots + c_0$，
$$ (f \cdot a)_n = a_{n+d} + c_{d-1}a_{n+d-1} + \dots + c_0 a_n . $$
因此，满足线性递推$a_{n+d} = -c_{d-1}a_{n+d-1} - \dots - c_0a_n$的序列就是子模
$$ S_f = \{ a \in S : f \cdot a = 0 \} . $$
$S_f$中的序列由它的前$d$项确定，并且任意前$d$项都可以出现，所以$S_f$是$k$上维数为$d$的向量空间。A1用特征向量（@prop:eig-recurrence）解过这样的递推，@ex:eig-repeated-root表明重根需要更多的解。

::: lemma lem:pidm-primary (分解被乘积零化的模)
设$F$是域，$M$是$F[x]$-模，$f = f_1 f_2 \cdots f_s$，其中$f_1, \dots, f_s \in F[x]$两两互素。如果$fM = 0$，那么
$$ M = M_1 \oplus \dots \oplus M_s, \qquad M_i = \{ m \in M : f_i m = 0 \} . $$
:::

::: proof
这是@thm:minp-primary-decomposition第1部分的证明，只用到$f$零化该模。设$q_i = f / f_i$。没有不可约多项式整除所有$q_i$，所以存在$s_i$使$s_1q_1 + \dots + s_sq_s = 1$。设$e_i = s_iq_i$。每个$m \in M$都是$m = \sum e_i m$，且$f_i e_i m = s_i f m = 0$，所以$e_i m \in M_i$。如果$m_1 + \dots + m_s = 0$且$m_i \in M_i$，乘以$e_j$：对$i \neq j$，$f_i$整除$q_j$，所以$e_j m_i = 0$，且$e_j m_j = m_j - \sum_{i \neq j} e_i m_j = m_j$。因此$m_j = 0$，且和为直和。
:::

::: lean lem:pidm-primary
:::

## 线性递推的解

::: theorem thm:pidm-recurrence (线性递推) {lean="none: this library has not stated the form of the solutions and their basis yet"}
设$k$是特征为$0$的域，并设$f = (x - \lambda_1)^{m_1} \cdots (x - \lambda_s)^{m_s}$，其中$\lambda_i \in k$是非零且互异的。

1. $S_f = S_{(x - \lambda_1)^{m_1}} \oplus \dots \oplus S_{(x - \lambda_s)^{m_s}}$.
2. 对$\lambda \neq 0$和$m \geq 1$，$S_{(x - \lambda)^m} = \{ (p(n)\lambda^n)_{n \geq 0} : p \in k[t], \ \deg p < m \}$，其中$\deg 0 = -\infty$。
3. 序列$(n^j \lambda_i^n)_n$，其中$1 \leq i \leq s$且$0 \leq j < m_i$，构成$S_f$的一个基。
:::

::: proof
1. 因子$(x - \lambda_i)^{m_i}$两两互素，因为$\lambda_i$互不相同。对$M = S_f$应用@lem:pidm-primary。

2. 由于$\lambda \neq 0$，每个序列都有形式$a_n = \lambda^n b_n$，其中$b$是一个序列。设$\Delta b = (b_{n+1} - b_n)_n$为这个序列。则
$$ ((x - \lambda) \cdot a)_n = \lambda^{n+1}b_{n+1} - \lambda^{n+1}b_n = \lambda^{n+1}(\Delta b)_n , $$
并由归纳法得$((x - \lambda)^m \cdot a)_n = \lambda^{n+m}(\Delta^m b)_n$。所以$a \in S_{(x - \lambda)^m}$当且仅当$\Delta^m b = 0$。设$\binom{t}{j} = t(t - 1) \cdots (t - j + 1)/j!$，它是$k[t]$中次数为$j$的多项式，需要$j! \neq 0$在$k$中。Pascal法则给出$\Delta \binom{n}{j} = \binom{n}{j - 1}$，对$j \geq 1$成立，且$\Delta \binom{n}{0} = 0$。次数小于$m$的多项式以$\binom{t}{j}$（其中$j < m$）为基，所以$\Delta^m$零化$(p(n))_n$当且仅当$\deg p < m$。反之，设$\Delta^m b = 0$。对$m = 1$，$b$是常数。对$m > 1$，由归纳法$\Delta b = \sum_{j < m - 1} c_j \binom{n}{j}$，且
$$ b_n = b_0 + \sum_{l < n} (\Delta b)_l = b_0 + \sum_{j < m - 1} c_j \binom{n}{j + 1} , $$
由和$\sum_{l < n} \binom{l}{j} = \binom{n}{j + 1}$得到。所以$b_n = p(n)$，其中$\deg p < m$。

3. 多项式$t^j$，$j < m$，构成次数小于$m$的多项式的基。映射$p \mapsto (p(n)\lambda^n)_n$是一一的：如果$p(n) = 0$对所有$n \in \mathbb{N}$成立，那么$p$有无穷多个根，因为$0, 1, 2, \dots$在特征为$0$的域中互不相同，且$p = 0$。所以$(n^j\lambda^n)_n$（其中$j < m$）构成$S_{(x - \lambda)^m}$的基，第1部分把这些基联系起来。
:::

当$f$在$k$上不分裂时，该定理在扩域中取$\lambda_i$仍然成立；在$\mathbb{Q}$上，可以取$\lambda_i \in \mathbb{C}$。

::: example ex:pidm-recurrence (二重根)
递推$a_{n+2} = 4a_{n+1} - 4a_n$在@ex:eig-repeated-root中有$f = x^2 - 4x + 4 = (x - 2)^2$。由定理，其解为$a_n = (c_0 + c_1n)2^n$。初值$a_0 = 1$、$a_1 = 4$给出$c_0 = 1$和$2(1 + c_1) = 4$，所以$a_n = (1 + n)2^n$：$1, 4, 12, 32, 80, \dots$。初值$a_0 = 0$、$a_1 = 2$给出$a_n = n2^n$，是那里找到的解$n2^{n-1}$的两倍。
:::

@fig:pidm-recurrence画出除以$2^n$后的两个解。

::: figure fig:pidm-recurrence {fig=a6-pidm-recurrence width=0.9}
$a_{n+2} = 4a_{n+1} - 4a_n$的项（对$n = 0, \dots, 8$）除以$2^n$，对应初值$(1, 4)$和$(0, 2)$。商$1 + n$和$n$在直线上：在$a_n = p(n)2^n$中，多项式$p$的次数小于$2$，即根$2$的重数。
:::

## 线性微分方程

同样的论证适用于函数。设$C^\infty$为光滑函数空间$\mathbb{R} \to \mathbb{C}$，它是$\mathbb{C}[x]$-模，带有$x \cdot g = g'$，即导数，记作$D$。

::: proposition prop:pidm-exp-jordan ($(D - \lambda)^m g = 0$的解) {lean="none: the proof needs the Jordan normal form, which Mathlib does not have"}
对于$\lambda \in \mathbb{C}$和$m \geq 1$，
$$ \{ g \in C^\infty : (D - \lambda)^m g = 0 \} = \{ p(t)e^{\lambda t} : p \in \mathbb{C}[t], \ \deg p < m \} . $$
对于首一多项式$f = \prod (x - \lambda_i)^{m_i}$且根互异$\lambda_i$的情况，方程$f(D)g = 0$的解构成以$t^je^{\lambda_it}$、$0 \leq j < m_i$为基的向量空间，其维数为$\deg f$。
:::

::: proof
令$g = e^{\lambda t}h$。则$(D - \lambda)g = \lambda e^{\lambda t}h + e^{\lambda t}h' - \lambda e^{\lambda t}h = e^{\lambda t}h'$，由归纳法得$(D - \lambda)^m g = e^{\lambda t}h^{(m)}$。所以$(D - \lambda)^m g = 0$当且仅当$h^{(m)} = 0$，也就是，当$h$是次数小于$m$的多项式时。最后一步：定义在$\mathbb{R}$上、导数为$0$的函数是常数。我们分别对实部和虚部这样做，并积分$m$次。对于第二个结论，对模$\{g : f(D)g = 0\}$应用@lem:pidm-primary，使它成为$(D - \lambda_i)^{m_i}$的核的直和。由第一个结论，关于$\lambda_i$的核是所有满足$\deg p < m_i$的$p(t)e^{\lambda_it}$的集合。在这个核中，满足$j < m_i$的$t^je^{\lambda_it}$线性无关：如果对所有$t$都有$p(t)e^{\lambda_it} = 0$，则对所有实数$t$有$p(t) = 0$，因为$e^{\lambda_it} \neq 0$，所以$p = 0$。把这些直和项的基合起来，就得到直和的基。
:::

对于系统$u' = Au$，其中$A$是$n \times n$复矩阵，模的观点在任何计算之前就给出了解的形状。设$u$是一个解。则对每个$j$有$D^ju = A^ju$，所以对每个多项式$p$有$p(D)u = p(A)u$。取$p = m_A$为极小多项式，则$m_A(D)u = 0$，所以$u$的每个坐标都被$m_A(D)$零化。若$m_A = \prod (x - \lambda_i)^{e_i}$，由@prop:pidm-exp-jordan，每个解的每个坐标都是$t^je^{\lambda_it}$的（$j < e_i$）的线性组合。指数$e_i$是$\lambda_i$的最大Jordan块的大小，这与@thm:jor-exp-block一致。A1中@thm:linear-ode的证明在$\mathbb{C}$上同样成立，该定理给出以给定初值出发的解为$e^{tA}u(0)$。

::: check chk:pidm-recurrences
1. 用$a_0 = 1$和$a_1 = 6$解$a_{n+2} = 6a_{n+1} - 9a_n$。
2. 给出$g''' - 3g'' + 3g' - g = 0$的解的基。
3. 一个$3 \times 3$矩阵$A$有$m_A = (x - 1)^2$。哪些函数可以作为$x' = Ax$的解的坐标？
:::
