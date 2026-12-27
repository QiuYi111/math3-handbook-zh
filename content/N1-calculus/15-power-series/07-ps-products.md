---
title: 幂级数的乘积
---

第四章将几何级数平方，得到了$\sum (n + 1) x^n = 1/(1 - x)^2$（@ex:ser-cauchy-geometric），它与@sec:ps-termwise中的导数级数相同。其背后的规则是柯西乘积；对于幂级数，它在两个收敛半径内都成立。

::: proposition prop:ps-product (幂级数的乘积)
设$f(x) = \sum a_n x^n$的半径为$R_1$，$g(x) = \sum b_n x^n$的半径为$R_2$，并令
$$ d_n = \sum_{k=0}^n a_k b_{n-k} = a_0 b_n + a_1 b_{n-1} + \dots + a_n b_0 . $$
则$\sum d_n x^n$在$|x| < \min(R_1, R_2)$内收敛，其和为$f(x) g(x)$。它的收敛半径至少为$\min(R_1, R_2)$。
:::

::: proof
设 $|x| < \min(R_1, R_2)$。由 @prop:ps-radius，两个级数在 $x$处绝对收敛。它们的柯西乘积（@def:cauchy-product）的项为
$$ \sum_{k=0}^n a_k x^k \, b_{n-k} x^{n-k} = d_n x^n , $$
并且由@thm:cauchy-product可知它收敛，其和为$f(x) g(x)$。因为对满足$|x| < \min(R_1, R_2)$的每个$x$，它都收敛，所以半径至少为这个最小值。
:::

::: lean prop:ps-product
:::

::: example ex:ps-product-examples (乘积)
1. 由$a_n = 1$和$b_n = (-1)^n$得：$d_n = \sum_{k=0}^n (-1)^{n-k}$，其值在$n$为偶数时为1，在$n$为奇数时为0。因此$\frac{1}{1 - x} \cdot \frac{1}{1 + x} = \sum x^{2n}$，这是$\frac{1}{1 - x^2}$的几何级数，这符合预期。
2. $\sum x^n$与$\sum_{n \ge 1} x^n/n$的乘积，当$n \ge 1$时，系数为$d_n = 1 + \frac12 + \dots + \frac1n$，即调和和$H_n$。因此当$|x| < 1$时，$\sum H_n x^n = \frac{1}{1 - x} \sum_{n \ge 1} \frac{x^n}{n}$。第二个因子由@eq:ps-log-series和第16章得出，为$-L(-x) = -\ln(1 - x)$。
:::

在端点处，该规律可能失效：$\sum (-1)^n x^n/\sqrt{n + 1}$的平方在$x = 1$处发散（@ex:ser-cauchy-fails）。

该乘积也给出一个商的级数。假设$g(x) = \sum b_n x^n$有$b_0 \ne 0$，且$1/g$在0处有级数$\sum e_n x^n$。则乘积为级数$1$，因此$b_0 e_0 = 1$和$\sum_{k=0}^n b_k e_{n-k} = 0$适用于$n \ge 1$。这给出了系数逐个的计算方法：
$$ e_0 = \frac{1}{b_0} , \qquad e_n = -\frac{1}{b_0} \sum_{k=1}^n b_k e_{n-k} \quad (n \ge 1) . $$ {#eq:ps-reciprocal}

::: example ex:ps-fibonacci (具有斐波那契系数的级数)
求$1/(1 - x - x^2)$的幂级数。

这里$b_0 = 1$，$b_1 = b_2 = -1$，且当$n \ge 3$时$b_n = 0$。由@eq:ps-reciprocal得$e_0 = 1$，以及当$n \ge 2$时$e_1 = e_0 = 1$和$e_n = e_{n-1} + e_{n-2}$。这些是斐波那契数：$e_n = F_{n+1}$，其中$1, 1, 2, 3, 5, 8, 13, \dots$。

我们假设了级数存在，所以必须验证。由归纳法，$F_{n+1} \le 2^n$，所以$\sum F_{n+1} x^n$在$|x| < \frac12$内收敛，与$\sum (2|x|)^n$作比较即可。多项式$1 - x - x^2$的收敛半径为$\infty$，因此由@prop:ps-product可知，当$|x| < \frac12$时，
$$ (1 - x - x^2) \sum_{n=0}^\infty F_{n+1} x^n = \sum_{n=0}^\infty (F_{n+1} - F_n - F_{n-1}) x^n = 1 , $$
再由递推关系得$F_0 = F_{-1} = 0$。所以当$|x| < \frac12$时，$\sum F_{n+1} x^n = 1/(1 - x - x^2)$。@exr:ps-fibonacci表明收敛半径为$(\sqrt 5 - 1)/2 \approx 0.618$，即$1 - x - x^2$最靠近0的零点。
:::

::: remark rem:ps-reciprocal
若$g$是某个幂级数的和，且$g(0) \ne 0$，则$1/g$也是@eq:ps-reciprocal在0附近的级数和。收敛半径为正的证明按@ex:ps-fibonacci那样估计$e_n$，用复数会更简便（N5）。所以，解析函数的和、积、商和复合函数，在其有定义的地方都是解析的。
:::

::: pitfall pit:ps-product-not-termwise
两个幂级数的乘积不是$\sum a_n b_n x^n$。若$\sum x^n$乘以自身，得到的仍是$\sum x^n = \frac{1}{1 - x}$，而不是$\frac{1}{(1 - x)^2}$。乘积的每个系数$d_n$都汇集了所有幂相加为$n$的乘积$a_k b_{n-k}$。
:::

::: check chk:ps-product
1. 求$\sum x^n$与$\sum x^{2n}$乘积的前四个系数。
2. 使用@eq:ps-reciprocal求$1/(1 - x + x^2)$的级数的前四项系数。
3. 设$\sum a_n x^n$和$\sum b_n x^n$的收敛半径分别为2和3。关于它们乘积的收敛半径，你能得出什么结论？
:::
