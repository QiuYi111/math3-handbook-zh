---
title: 弱对偶性
---

每个对偶函数的值都是$p^*$的一个下界。最好的下界是新问题的值。

::: definition def:ldual-dual-problem (对偶问题)
原问题的**对偶问题**是
$$ \text{maximize } q(\lambda, \nu) \quad \text{subject to} \quad \lambda \ge 0 . $$ {#eq:ldual-dual-problem}
一对 $(\lambda, \nu)$ 在 $\lambda \ge 0$ 和 $q(\lambda, \nu) > -\infty$ 的条件下是对偶可行的。对偶问题的最优值为 $d^* = \sup \{ q(\lambda, \nu) : \lambda \ge 0 \}$，能够达到该值的一对解称为对偶最优解。
:::

::: lean def:ldual-dual-problem
:::

对偶问题是第3章意义下的凸问题：它在凸集上最大化一个凹函数，这等价于最小化凸函数$-q$。原问题是不是凸问题，这一点都成立。对偶问题有$m + p$个变量，每个约束对应一个变量，并且只有符号约束$\lambda \ge 0$。条件$q > -\infty$常常给出更多约束，见@prop:ldual-lp-dual。在那里，线性规划的对偶变成“最大化$-\langle b, \nu \rangle$，满足$A^{\mathsf T} \nu + c \ge 0$”，因为$\lambda = c + A^{\mathsf T} \nu$必须$\ge 0$。取$y = -\nu$时，这就是线性规划
$$ \text{maximize } \langle b, y \rangle \quad \text{subject to} \quad A^{\mathsf T} y \le c , $$ {#eq:ldual-lp-dual}
第5章的对偶问题。

::: theorem thm:ldual-weak (弱对偶性)
$d^* \le p^*$.
:::

::: proof
若 $x$ 可行且 $\lambda \ge 0$，则 $\lambda_i g_i(x) \le 0$ 和 $h_j(x) = 0$，所以
$$ q(\lambda, \nu) \le \mathcal{L}(x, \lambda, \nu) = f(x) + \sum_i \lambda_i g_i(x) + \sum_j \nu_j h_j(x) \le f(x) . $$
对可行的 $x$ 取下确界，对 $\lambda \ge 0$ 和 $\nu$ 取上确界。
:::

::: lean thm:ldual-weak
:::

这个不等式称为**弱对偶性**。它对任何问题都成立，无论是不是凸问题，也完全不需要任何假设。若$p^* = -\infty$，则得$d^* = -\infty$，因此对偶问题没有可行点。若对偶问题无上界，则原问题不可行。

::: definition def:ldual-gap (对偶间隙)
问题的**对偶间隙**是$p^* - d^*$（当两者都有限时）。对于可行的$x$和对偶可行的$(\lambda, \nu)$，数$f(x) - q(\lambda, \nu) \ge 0$是这一对的间隙。
:::

::: lean def:ldual-gap
:::

一对解的间隙是程序可以算出的数，它从两边给出到最优值的距离，即同时给出到最优值的误差大小的界。

::: corollary cor:ldual-certificate (对偶点作为证书)
设$x$可行且$(\lambda, \nu)$对偶可行。则
$$ q(\lambda, \nu) \le d^* \le p^* \le f(x) , $$
所以$x$离最优值最多$f(x) - q(\lambda, \nu)$。若这对解的间隙为$0$，则$x$是原问题最优解，$(\lambda, \nu)$是对偶问题最优解，且有$p^* = d^*$。
:::

::: lean cor:ldual-certificate
:::

一个声称找到近似极小值的程序可以附带一个对偶可行对作为证明。任何人都可以通过计算两个数值来验证该声明。程序@sec:ldual-function为二次规划问题计算这样的下界$q(\lambda)$，第9章中的方法在一对的差距小于容差时停止。

## 一个难题的上界

弱对偶性在原问题很难时最有用。对于划分问题，@prop:ldual-partition-bound用一个特征值给出界$n \lambda_{\min}$。取$n = 10$，以及元素为
$$ W_{ij} = (ij \bmod 7) - 3 \quad (i \ne j) , \qquad W_{ii} = 0 , $$
其中$ij \bmod 7$是$ij$除以$7$的余数。程序遍历所有$2^{10} = 1024$个符号向量，得到$p^* = -94$。$W$的最小特征值约为$-10.04$，由此得到界$-100.4$。最好的对偶界更小：在$\nu$上对$q$做数值最大化，并令$W + \operatorname{diag} \nu$半正定，得到的$d^*$接近$-95.45$。所以间隙约为$1.45$，并且为正。当$n = 40$时，搜索需要$2^{40} \approx 10^{12}$步，而特征值界只需计算一次特征值，并且$d^*$是关于$40$个变量的凸问题。

划分问题的对偶问题是一个半定规划，第9章用内点法计算这类对偶问题。戈门斯（M. Goemans）和威廉姆森（D. Williamson）用一个密切相关的半定规划的解舍入，得到了一个好的划分。

::: check chk:ldual-weak
对于“最小化$x^2 + 1$，满足$(x - 2)(x - 4) \le 0$”，点$x = 2.1$可行。用$\lambda = 1.8$给出$f(2.1)$与$p^*$相差多少的界，而不需要知道$p^*$。
:::
