---
title: 分数 e
---

T1 陈述了 **$e$的连分数**，但没有给出证明（@sec:cfr-famous）。本节的证明引出了贯穿本卷的一种方法：考虑很小的积分，它们是$1$与$e$的整系数线性组合。

::: theorem thm:dcfr-e ($e$的连分数) {lean="none: Mathlib has no continued fraction of e"}
我们有$e = [2; 1, 2, 1, 1, 4, 1, 1, 6, 1, \dots]$。这意味着$a_0 = 2$，并且对$n \geq 1$有$a_{3n-2} = a_{3n} = 1$和$a_{3n-1} = 2n$。
:::

## 三类积分族

设$p_j/q_j$是定理中分数的收敛项，$\xi$是它的值。我们还不知道$\xi = e$。令$d_j = q_je - p_j$。递推关系对$d_j$也适用，所以对$j \geq 1$有$d_j = a_jd_{j-1} + d_{j-2}$，其中$d_{-1} = -1$和$d_0 = e - 2$。对于$n \geq 0$，考虑积分
$$ \begin{aligned} A_n &= \int_0^1 \frac{x^n(x-1)^n}{n!}\,e^x\,dx, \\ B_n &= \int_0^1 \frac{x^{n+1}(x-1)^n}{n!}\,e^x\,dx, \\ C_n &= \int_0^1 \frac{x^n(x-1)^{n+1}}{n!}\,e^x\,dx . \end{aligned} $$ {#eq:dcfr-integrals}

证明分四步。

1. 辅助函数是三个被积函数（@fig:dcfr-e-integrals）。
2. 分部积分得到递推关系，它们正是$d_j$的递推关系。所以每个$\pm d_j$都是这些积分之一。
3. 积分很小，因为$\lvert x(x-1)\rvert \leq \frac14$在$[0, 1]$和$n!$上很大。
4. 所以$q_je - p_j \to 0$，且$e$是其收敛项的极限。

::: figure fig:dcfr-e-integrals {fig=t8-dcfr-e-integrals width=0.95}
@eq:dcfr-integrals在$n = 1$和$n = 2$时的三个被积函数。虚线标出了它们大小的界限$e/(n!\,4^n)$。两个竖直轴的刻度不同。
:::

::: proof
*递推关系。* 我们证明对$n \geq 1$
$$ A_n = -B_{n-1} - C_{n-1}, \qquad B_n = -2nA_n + C_{n-1}, \qquad C_n = B_n - A_n . $$ {#eq:dcfr-e-recurrences}
第三个等式对被积函数成立，因为$x^n(x-1)^{n+1} = x^{n+1}(x-1)^n - x^n(x-1)^n$。对于第一个等式，函数$\frac{1}{n!}x^n(x-1)^ne^x$在$0$和$1$处都为$0$，所以其导数在区间上的积分为$0$。导数为
$$ \frac{x^{n-1}(x-1)^n}{(n-1)!}e^x + \frac{x^n(x-1)^{n-1}}{(n-1)!}e^x + \frac{x^n(x-1)^n}{n!}e^x , $$
三个部分的积分分别为$C_{n-1}$、$B_{n-1}$和$A_n$。对于第二部分，我们同样使用$\frac{1}{n!}x^n(x-1)^{n+1}e^x$。在第一部分中，用$x^{n-1}(x-1)^{n+1}/(n-1)!$写出$(x-1)^{n+1} = x(x-1)^n - (x-1)^n$。其积分是$nA_n - C_{n-1}$。其他两个部分分别给出$(n+1)A_n$和$C_n = B_n - A_n$。总和是$2nA_n - C_{n-1} + B_n = 0$。

*比较。* 我们断言，对于
$$ d_{3n-2} = A_n \ (n \geq 1), \qquad d_{3n-1} = -B_n, \qquad d_{3n} = -C_n \ (n \geq 0) . $$ {#eq:dcfr-e-errors}
对于$n = 0$这一点成立，因为$B_0 = \int_0^1xe^x\,dx = 1 = -d_{-1}$和$C_0 = \int_0^1(x-1)e^x\,dx = 2 - e = -d_0$。设$n \geq 1$，并假设该命题对$n - 1$成立。由@eq:dcfr-e-recurrences以及定理的带余除法商数，依次可得
$$ \begin{aligned} d_{3n-2} &= d_{3n-3} + d_{3n-4} = -C_{n-1} - B_{n-1} = A_n, \\ d_{3n-1} &= 2n\,d_{3n-2} + d_{3n-3} = 2nA_n - C_{n-1} = -B_n, \\ d_{3n} &= d_{3n-1} + d_{3n-2} = -B_n + A_n = -C_n . \end{aligned} $$

*极限。* 在$[0, 1]$上，有$\lvert x(x-1)\rvert \leq \frac14$和$e^x \leq e$。所以三个积分的绝对值都不超过$\frac{e}{n!\,4^n}$，因而$d_j \to 0$。由于$q_j \geq 1$，$\lvert e - p_j/q_j\rvert = \lvert d_j\rvert/q_j \to 0$。所以$e = \lim p_j/q_j = \xi$。
:::

积分$A_1 = e - 3$、$-B_1 = 3e - 8$和$-C_1 = 4e - 11$分别属于收敛项$3$、$\frac83$和$\frac{11}{4}$。在大商数之前的收敛项是最佳的。它们属于$A_n$：当$n = 2, 3, 4$时，分别为$\frac{19}{7}$、$\frac{193}{71}$、$\frac{2721}{1001}$。

## 分数能以多快的速度逼近 e

::: corollary cor:dcfr-e-error (误差的精确阶数) {lean="none: Mathlib has no continued fraction of e"}
设$\ell(q) = \log\log q/\log q$，其中$q \geq 3$。存在一个数$c > 0$，使得对所有整数$p$和$q \geq 3$都有$\lvert e - p/q\rvert > c\,\ell(q)/q^2$。若$c' > \frac12$，则不等式$\lvert e - p/q\rvert < c'\ell(q)/q^2$有无穷多个解；若$c' < \frac12$，则只有有限多个解。
:::

::: proof
设$3m - 2 \leq j \leq 3m$。含部分商$1$的那一步把分母乘以$1$与$2$之间的因子，含$2i$的那一步则乘以$2i$与$2i + 1$之间的因子。所以$\log q_j = \log m! + O(m) = m\log m + O(m)$，且$\log\log q_j = \log m + O(\log\log m)$。因此$m\,\ell(q_j) \to 1$。

对于$j = 3m - 2$，下一个部分商是$2m$。根据@thm:cfr-error，$q_j^2\lvert e - p_j/q_j\rvert$介于$\frac{1}{2m+2}$与$\frac{1}{2m}$之间。因此其除以$\ell(q_j)$趋近于$\frac12$。这为每个$c' > \frac12$给出了无穷多个分数。对于另一个$j$，下一个部分商是$1$，且$q_j^2\lvert e - p_j/q_j\rvert > \frac13$，而$\ell(q_j) \to 0$。

现在设 $c' < \frac12$ 和 $\lvert e - p/q\rvert < c'\ell(q)/q^2$ 以 $p/q$ 为最简形式。由于 $\ell(q) \leq e^{-1} < 1$，误差小于 $\frac{1}{2q^2}$。由 @thm:cfr-legendre-criterion 知 $p/q$ 是收敛项，且根据上一段内容，这样的收敛项是有限个。若 $p/q = (sp_j)/(sq_j)$ 与 $s \geq 2$，则 $q^2\lvert e - p/q\rvert = s^2q_j^2\lvert e - p_j/q_j\rvert$。函数 $\ell$ 在 $q \geq 16$ 上单调递减，因此当 $q_j$ 足够大时，有 $\ell(sq_j) \leq \ell(q_j)$。所以再次只有有限个 $j$ 是可能的。对于每一个这样的项，$s^2q_j^2\lvert e - p_j/q_j\rvert < 1$ 只留下有限个 $s$。

因此，除有限个例外外，第一个不等式对$c = \frac14$成立。这些误差为正，因为$e$是无理数。所以对所有情形，较小的$c > 0$都成立。
:::

收敛很慢。对于好的收敛项，当$q = 7$时，$q^2\lvert e - p/q\rvert/\ell(q)$为$0.572$；当$q = 71$时，为$0.415$；当$q = 1001$时，为$0.395$。

## 帕德逼近式

如果在积分中把$e^x$换成$e^{zx}$，我们会得到在$e^z$附近接近的有理函数。

::: definition def:dcfr-pade (帕德逼近式)
设$f(z) = \sum_{k \geq 0} c_kz^k$是幂级数，且设$m, n \geq 0$。**帕德逼近式**是指$f$的$(m, n)$型逼近式，即多项式之商$P/Q$，满足$\deg P \leq m$、$\deg Q \leq n$和$Q \neq 0$，并且幂级数$Q(z)f(z) - P(z)$中没有$k \leq m + n$的项$z^k$。
:::

它存在：关于为$k > m$所设的条件，构成关于$Q$的$n + 1$个系数的$n$个线性方程。它们有解$Q \neq 0$，并且$P$是$Qf$中到$z^m$为止的部分。唯一性：若$P_1/Q_1$是另一个，则$QP_1 - Q_1P = Q_1(Qf - P) - Q(Q_1f - P_1)$只含高于$z^{m+n}$的项。但它的次数不超过$m + n$，所以它们是同一个多项式，即$0$。

::: proposition prop:dcfr-pade-exp (指数函数的帕德逼近式) {lean="none: Mathlib has no approximants of Padé"}
设$m, n \geq 0$和$g(x) = x^n(x-1)^m$。令$N = m + n$，以及
$$ Q(z) = \sum_{k=0}^{N}(-1)^kg^{(k)}(1)\,z^{N-k}, \qquad P(z) = \sum_{k=0}^{N}(-1)^kg^{(k)}(0)\,z^{N-k} . $$
则$P/Q$是$e^z$的类型为$(m, n)$的近似式，且
$$ Q(z)e^z - P(z) = z^{N+1}\int_0^1 g(x)\,e^{zx}\,dx . $$
:::

::: proof
分部积分$N + 1$次。对于$z \neq 0$，这给出$\int_0^1ge^{zx}\,dx = \sum_{k=0}^{N}(-1)^kz^{-k-1}\bigl(g^{(k)}(1)e^z - g^{(k)}(0)\bigr)$，因为$g^{(N+1)} = 0$。再乘以$z^{N+1}$。函数$g$在$1$处有$m$重零点，所以$Q$中只出现$k \geq m$项，从而$\deg Q \leq N - m = n$。同理，$\deg P \leq m$。含$k = N$的项是$Q(0) = (-1)^NN! \neq 0$。该积分是$z$的幂级数，所以右边从$z^{N+1}$项开始，或者从更后面的项开始。
:::

当$z = 1$时，积分$A_n$、$B_n$和$C_n$分别属于类型$(n, n)$、$(n, n+1)$和$(n+1, n)$。因此，将$e^z$的逼近式在对角线附近于$1$处取值，就得到$e$的收敛项。第10章用$(1 - z)^{1/3}$的逼近式来求关于$\sqrt[3]{2}$的一个界。

::: check chk:dcfr-e
1. 依定理计算$e$的连分数近似值，直到$\frac{19}{7}$。
2. 计算$e^z$的$(1, 1)$型帕德逼近，并代入$z = 1$。
3. 为什么@thm:dcfr-e的证明不需要使用$e$是无理数这一事实？该定理对此有何说明？
:::
