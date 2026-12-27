---
title: 一个不为零的值
---

图埃计划的第三步可能失败。取$P = 2x^3 + 2 - 3x^2y$，并利用@ex:dsie-cube-root和本章前两个分数。由于牛顿法将$\frac54$映射到$\frac{63}{50}$，我们有
$$ P\bigl(\tfrac54, \tfrac{63}{50}\bigr) = 0 . $$
所以两个良好的分数可以落在曲线$P = 0$上。$x$中的导数对此有帮助。我们有$\partial_{10}P = 6x(x - y)$，它在该点的值是$-\frac3{40}$。@fig:dsie-wronskian展示了$\alpha$附近的情况。

::: figure fig:dsie-wronskian {fig=t8-dsie-wronskian width=0.85}
$P = 2x^3 + 2 - 3x^2y$的两幅图。多项式$P(x, \alpha)$（虚线）在$\alpha = \sqrt[3]{2}$处有二重零点。多项式$P(x, \frac{63}{50})$在它附近有两个单零点，其中一个是$\frac54$。纵轴已放大。
:::

我们只是由西格尔引理知道$P$。要得到多少阶导数，才有一个不为零？答案来自行列式
$$ W = P_0P_1' - P_0'P_1 . $$ {#eq:dsie-wronskian}
它是$P_0$和$P_1$的*朗斯基行列式*。它不含$y$，并且作为固定的整系数多项式，它在分母很大的分数处不能有高阶零点。

::: lemma lem:dsie-determinant (行列式) {lean="none: Mathlib has Polynomial.wronskian, but not this bound for its coefficients"}
设$P_0$、$P_1$、$k$和$c$如@prop:dsie-thue-polynomial所述。则$W \in \mathbb{Z}[x]$不等于$0$，且$H(W) \leq c^{3m}$。
:::

::: proof
由性质4，$P_1 \neq 0$。若$W = 0$，则$P_0/P_1$的导数为$-W/P_1^2 = 0$。因此它是有理常数，这与性质4矛盾。

$W$中$x^l$的系数是$\sum(i' - i)g_ih_{i'}$除以满足$i + i' = l + 1$的配对之和。这样的配对至多有$k + 1$个，且$\lvert i' - i\rvert \leq k$。由$k + 1 \leq nm \leq 2^{nm}$，得
$$ H(W) \leq (k+1)k\,c^{2m} \leq 4^{nm}c^{2m} \leq c^{3m} , $$
因为$c \geq 8^n$。
:::

::: lemma lem:dsie-nonvanishing (一个不为零的导数) {lean="none: Mathlib has Gauss's lemma and Polynomial.wronskian, but no auxiliary polynomials in two variables"}
设$P = P_0 - yP_1$和$c$如@prop:dsie-thue-polynomial所述。设$p_1/q_1$为最简分数且$q_1 \geq 2$，设$p_2/q_2$为任意分数。则存在整数$j$，使得
$$ 0 \leq j \leq 1 + \frac{3\log c}{\log q_1}\,m \qquad\text{and}\qquad \partial_{j0}P\Bigl(\frac{p_1}{q_1}, \frac{p_2}{q_2}\Bigr) \neq 0 . $$ {#eq:dsie-order}
:::

::: proof
*$W$的阶。* 设$t \geq 0$为$W$在$p_1/q_1$处的零点阶数。则$(q_1x - p_1)^t$在$\mathbb{Q}[x]$中整除$W$。多项式$q_1x - p_1$是本原的，其幂也是本原的，由高斯引理（A4，@thm:pring-gauss-lemma）。因此$(q_1x - p_1)^t$在$\mathbb{Z}[x]$中整除$W$（@lem:pring-divides-primitive）。比较最高次项系数：$q_1^t$整除一个绝对值不超过$H(W)$的非零整数。所以
$$ q_1^t \leq c^{3m}, \qquad t \leq \frac{3\log c}{\log q_1}\,m . $$ {#eq:dsie-gauss}

*从$W$到$P$。* 设$\eta = p_2/q_2$和$R(x) = P(x, \eta) = P_0(x) - \eta P_1(x)$。则
$$ RP_1' - R'P_1 = P_0P_1' - P_0'P_1 = W , $$
由于含$\eta$的项相互抵消。假设$\partial_{j0}P(p_1/q_1, \eta) = 0$对所有$j \leq t + 1$成立。则$R$在$p_1/q_1$处有阶数至少为$t + 2$的零点，$R'$有阶数至少为$t + 1$的零点。因此$W$在该点有阶数至少为$t + 1$的零点，这与$t$的选择矛盾。故存在$j \leq t + 1$使得$\partial_{j0}P(p_1/q_1, \eta) \neq 0$。
:::

若$\log q_1$相对于$\log c$很大，则$j$的界只是$m$的一小部分。

::: example ex:dsie-determinant (2的立方根的行列式)
对于$P_0 = 2x^3 + 2$和$P_1 = 3x^2$，我们得到
$$ W = (2x^3 + 2)6x - 6x^2 \cdot 3x^2 = -6x(x^3 - 2) . $$
它唯一的有理零点是$0$，且为单零点。因此，在$p_1 \neq 0$处，无论$p_2/q_2$取何值，多项式$P$或$\partial_{10}P$都不为零。对于$p_1 = 0$，有$P(0, y) = 2$。
:::

因子$x^3 - 2$并非偶然。用$\alpha$代替$\eta$时，证明给出$R = P_0 - \alpha P_1$成立时的$W = RP_1' - R'P_1$，因此$f^{m-1}$整除$W$，且$W$在$p_1/q_1$处的阶至多为$\deg W - n(m - 1)$。这种次数计数在多变量时失效，但高斯引理在那里仍然成立，第八章需要它。

::: check chk:dsie-wronskian
1. 对$P_0 = x^4 + 4x$和$P_1 = 2x^3 + 2$计算$W$，并将其因式分解。
2. 证明中在哪里用到了$p_1/q_1$是最简分数？
3. 设$q_1 \geq c^{30}$。当$m = 100$时，$j$最大可以是多少？
:::
