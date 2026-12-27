---
title: 再次讨论奇异积分
---

一个卡尔德隆-齐格蒙德算子将$L^1$仅映射到弱$L^1$。在$H^1$上，该界是强的。

::: theorem thm:hhs-singular (从$H^1$到$L^1$) {lean="none: new; Mathlib has no singular integrals and no Hardy spaces"}
设$T$是$L^2(\mathbb{R}^n)$上的线性算子，满足$\lVert Tf \rVert_2 \le A \lVert f \rVert_2$，其非对角核$K$以同一常数$A$满足霍尔曼德条件。对于$f \in H^1(\mathbb{R}^n)$，令$Tf$为$T$到$L^1(\mathbb{R}^n)$的延拓值（@thm:hcz-weak）。则
$$ \lVert Tf \rVert_1 \le C_n \, A \, \lVert f \rVert_{H^1} , \qquad C_n = 1 + (2 \sqrt n)^{n/2} . $$ {#eq:hhs-singular}
:::

由@eq:hcz-kernel-hormander可知，该定理对每个Calderón-Zygmund算子成立，特别是对$H$以及Riesz变换$R_j$成立。对于原子，我们在其立方体附近使用$L^2$的界，在其外部使用$\int a = 0$的界。第二步是从原子推广到有限和。

::: proof
*原子。* 设$a$是闭立方体$Q$上的一个原子，其中心为$z$。则$\lVert a \rVert_2 \le |Q|^{-1/2}$。由柯西-施瓦茨不等式得$\int_{Q^*} |Ta| \, dx \le |Q^*|^{1/2} \, A \, \lVert a \rVert_2 \le (2 \sqrt n)^{n/2} A$。

设$x \notin Q^*$和$y \in Q$。则$|x - z| > \sqrt n \, \ell(Q) \ge 2 |y - z|$。对几乎每个这样的$x$，由@eq:hcz-off-diagonal得$Ta(x) = \int_Q K(x, y) a(y) \, dy$。由于$\int a = 0$，我们可以从$K(x, y)$中减去$K(x, z)$。因此由 Tonelli 定理和@eq:hcz-hormander
$$ \int_{\mathbb{R}^n \setminus Q^*} |Ta| \, dx \le \int_Q |a(y)| \int_{|x - z| > 2|y - z|} |K(x, y) - K(x, z)| \, dx \, dy \le A \, \lVert a \rVert_1 \le A . $$
对每个原子合起来有$\lVert Ta \rVert_1 \le C_n A$。

*和。* 设$f = \sum_j c_j a_j$为原子分解，设$f_m$为前$m$项之和。则$f_m \to f$在$L^1$中成立，所以由@lem:hcz-extension知$Tf_m \to Tf$依测度成立。另一方面，$Tf_m = \sum_{j \le m} c_j Ta_j$，且它在$L^1$中收敛到一个函数$g$，满足$\lVert g \rVert_1 \le C_n A \sum_j |c_j|$。依测度收敛的极限唯一，所以$Tf = g$。对所有分解取下确界。
:::

## 为何对原子的界还不够

设$T$在原子的有限线性组合上是线性的，且对所有原子$a$都有$\lVert Ta \rVert_1 \le 1$。若$f = \sum_j c_j a_j$是有限和，则$\lVert Tf \rVert_1 \le \sum_j |c_j|$。但$\lVert f \rVert_{H^1}$也是对无穷和取下确界，而有限和的下确界可能大得多。Bownik 给出了一个例子@bownik2005：$H^1$的一个稠密子空间上的线性泛函，它在所有原子上都被同一个常数界住，却无法有界延拓到$H^1$。因此还需要第二个事实，用来给出无穷和的$T \big( \sum_j c_j a_j \big) = \sum_j c_j T a_j$。对奇异积分，这个事实就是对$L^1$的弱界。仅对$L^2$的界还不够，因为$f_m$未必在$L^2$中收敛。

::: check chk:hhs-singular
1. 证明中使用了$\int a = 0$的地方在哪里？
2. 将@thm:hhs-singular应用于恒等式。它说明了什么？
3. 设$f \in H^1(\mathbb{R})$。为何当$R$很大时$\int_{|x| > R} |Hf| \, dx$很小，但一般情况下它并不具有$\frac1R$的大小？
:::
