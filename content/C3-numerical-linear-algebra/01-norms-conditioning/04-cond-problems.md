---
title: 问题的条件数
---

C1 定义了一个问题$f$在数据$x$处的相对条件数$\kappa_f(x)$（@def:flp-condition-number）。它是当数据发生很小的相对变化时，结果中这种变化可能放大的最大倍数（在变化趋于零的极限下）。当数据或结果是向量或矩阵时，我们用范数来衡量这些变化。本节求出线性代数三个基本问题的条件数：乘积$Ax$、方程$Ax = b$的解，以及求逆。

始终设$A$是阶为$n$的可逆方阵，$F^n$上的范数固定，矩阵上的范数取其算子范数。$A$的条件数是
$$ \kappa(A) = \lVert A \rVert \, \lVert A^{-1} \rVert , $$ {#eq:cond-kappa}
如同A1（@def:condition-number）和A2所示。我们记$\kappa_p(A)$为$p$-范数。始终有$\kappa(A) \ge \lVert A A^{-1} \rVert = 1$，且$\kappa(cA) = \kappa(A)$表示$c \ne 0$。例：对于$A$，其行是$(1, 2)$和$(3, 4)$，则$A^{-1}$的行是$(-2, 1)$和$(1.5, -0.5)$。因此有$\lVert A \rVert_\infty = 7$、$\lVert A^{-1} \rVert_\infty = 3$和$\kappa_\infty(A) = 21$。包`mat`中的测试`TestInverse`通过`mat.Inverse`来验证，该方法利用部分主元的LU分解求解。

## 乘积与求解

::: proposition prop:cond-matvec (乘积的条件数与解的条件数)
设$A$可逆。

1. $x \mapsto Ax$在$x \ne 0$处的条件数是$\lVert A \rVert \, \lVert x \rVert / \lVert Ax \rVert$，且至多为$\kappa(A)$。
2. $b \mapsto A^{-1} b$在$b \ne 0$处的条件数是$\lVert A^{-1} \rVert \, \lVert b \rVert / \lVert A^{-1} b \rVert$，且至多为$\kappa(A)$。

在这两种情况下，对某些数据，界$\kappa(A)$都能达到。
:::

::: proof
映射$f(x) = Ax$是线性的，所以$f(x + \Delta x) - f(x) = A \Delta x$，而@eq:flp-kappa中的商是
$$ \frac{\lVert A \Delta x \rVert / \lVert Ax \rVert}{\lVert \Delta x \rVert / \lVert x \rVert} . $$
它对$\Delta x \ne 0$的上确界是$\lVert A \rVert \, \lVert x \rVert / \lVert Ax \rVert$，对任意大小的变化都成立，因此@eq:flp-kappa中的极限就是这个值。由于$\lVert x \rVert = \lVert A^{-1} A x \rVert \le \lVert A^{-1} \rVert \, \lVert Ax \rVert$，它至多为$\kappa(A)$。当$\lVert A^{-1} w \rVert = \lVert A^{-1} \rVert \, \lVert w \rVert$对于某些$w = Ax$成立时取等号，这样的$w \ne 0$存在，因为@eq:cond-operator-norm中的最大值可以达到。第 2 部分就是矩阵$A^{-1}$的第 1 部分，因为$\kappa(A^{-1}) = \kappa(A)$。
:::

因此，同一个数$\kappa(A)$界定了乘积与解的条件数；但对于给定的$x$或$b$，问题的条件可能好得多。对于@fig:cond-opening的矩阵和$b = (1, 1)$，解为$x = (1, 0)$，第 2 部分的条件数是$\lVert A^{-1} \rVert_\infty = (2 + \delta)/\delta$，为$\kappa_\infty(A)$的一半，正如我们在那里看到的。

## 求逆

映射$A \mapsto A^{-1}$不是线性的，但它有相同的条件数。

::: proposition prop:cond-inverse-condition (求逆的条件数)
$A \mapsto A^{-1}$的相对条件数（$A$和$A^{-1}$的变化都用算子范数衡量）为$\kappa(A)$。
:::

::: proof
设$E$是一个矩阵，满足$\lVert A^{-1} \rVert \, \lVert E \rVert < 1$。由@lem:man-near-invertible可知$A + E$可逆，并且由$(A + E)^{-1} - A^{-1} = -(A + E)^{-1} E A^{-1}$得
$$ \lVert (A + E)^{-1} - A^{-1} \rVert \le \frac{\lVert A^{-1} \rVert^2 \, \lVert E \rVert}{1 - \lVert A^{-1} \rVert \, \lVert E \rVert} . $$
除以$\lVert A^{-1} \rVert$，再除以$\lVert E \rVert / \lVert A \rVert$。相对变化之比至多为$\kappa(A) / (1 - \lVert A^{-1} \rVert \, \lVert E \rVert)$，当$E \to 0$时它趋于$\kappa(A)$。

对于下界，选取单位向量$v$和$w$，使$\lVert A^{-1} v \rVert = \lVert A^{-1} w \rVert = \lVert A^{-1} \rVert$，并令$z$为$A^{-1} v$的一个对偶向量（@prop:cond-dual-dual），使得$z^* A^{-1} v = \lVert A^{-1} \rVert$和$\lVert z \rVert_D = 1$。令$E = t \, w z^*$，其中$t > 0$。由@lem:cond-rank-one得$\lVert E \rVert = t$。现在
$$ A^{-1} E A^{-1} v = t \, A^{-1} w \, (z^* A^{-1} v) = t \lVert A^{-1} \rVert \, A^{-1} w , $$
其范数为$t \lVert A^{-1} \rVert^2$。由于$(A + E)^{-1} E A^{-1} = A^{-1} E A^{-1} - (A + E)^{-1} E A^{-1} E A^{-1}$，且最后一项的范数为$t^2$阶，所以$\lVert (A + E)^{-1} - A^{-1} \rVert \ge t \lVert A^{-1} \rVert^2 - O(t^2)$。因此，当$t \to 0$时，相对变化之比至少趋于$\kappa(A)$。
:::

## 扰动定理

$Ax = b$的计算解，最好的情况是某个改变了$A$和$b$的方程组的精确解。A2 的扰动定理（@thm:man-perturbation）对其误差给出了界。我们在这里用一个参数$\varepsilon$同时表示两种变化的大小，重新证明这个定理，并说明这个界不能改进。

::: theorem thm:cond-perturbation (线性方程组的扰动)
设$A$可逆，$Ax = b$，其中$b \ne 0$，且
$$ (A + \Delta A)(x + \Delta x) = b + \Delta b , \qquad \lVert \Delta A \rVert \le \varepsilon \lVert A \rVert , \qquad \lVert \Delta b \rVert \le \varepsilon \lVert b \rVert , $$
满足$\varepsilon \kappa(A) < 1$。那么
$$ \frac{\lVert \Delta x \rVert}{\lVert x \rVert} \le \frac{\varepsilon}{1 - \varepsilon \kappa(A)} \Big( \kappa(A) + \frac{\lVert A^{-1} \rVert \, \lVert b \rVert}{\lVert x \rVert} \Big) \le \frac{2 \varepsilon \kappa(A)}{1 - \varepsilon \kappa(A)} . $$ {#eq:cond-perturbation}
对每个$A$和$\varepsilon$，只要满足$\varepsilon \kappa(A) < 1$，就存在$b$、$\Delta A$和$\Delta b$，使第一个不等式取等号。
:::

::: proof
由于$\lVert A^{-1} \rVert \, \lVert \Delta A \rVert \le \varepsilon \kappa(A) < 1$，由@lem:man-near-invertible可知矩阵$A + \Delta A$可逆，且$\Delta x$有定义。用改变后的方程组减去$Ax = b$：$A \Delta x = \Delta b - \Delta A \, x - \Delta A \, \Delta x$。乘以$A^{-1}$并取范数：
$$ \lVert \Delta x \rVert \le \lVert A^{-1} \rVert \big( \varepsilon \lVert b \rVert + \varepsilon \lVert A \rVert \, \lVert x \rVert + \varepsilon \lVert A \rVert \, \lVert \Delta x \rVert \big) . $$
把最后一项移到左边：$(1 - \varepsilon \kappa(A)) \lVert \Delta x \rVert \le \varepsilon ( \lVert A^{-1} \rVert \, \lVert b \rVert + \kappa(A) \lVert x \rVert )$。除以$\lVert x \rVert$，再除以$1 - \varepsilon \kappa(A)$。第二个不等式成立，因为$\lVert b \rVert = \lVert Ax \rVert \le \lVert A \rVert \, \lVert x \rVert$。

为达到等号，选取$w$，满足$\lVert w \rVert = 1$和$\lVert A^{-1} w \rVert = \lVert A^{-1} \rVert$，并令$b = w$，$x = A^{-1} w$。令$y$为$x$的一个对偶向量，使得$y^* x = \lVert x \rVert = \lVert A^{-1} \rVert$和$\lVert y \rVert_D = 1$。令
$$ \Delta A = -\varepsilon \lVert A \rVert \, w y^* , \qquad \Delta b = \varepsilon w . $$
由@lem:cond-rank-one得$\lVert \Delta A \rVert = \varepsilon \lVert A \rVert$和$\lVert \Delta b \rVert = \varepsilon \lVert b \rVert$。对一个数$c$，
$$ (A + \Delta A)(cx) = c \big( w - \varepsilon \lVert A \rVert \, w \, y^* x \big) = c \big( 1 - \varepsilon \kappa(A) \big) w . $$
当$c = (1 + \varepsilon)/(1 - \varepsilon \kappa(A))$时，这等于$b + \Delta b = (1 + \varepsilon) w$。所以$\Delta x = (c - 1) x$，并且
$$ \frac{\lVert \Delta x \rVert}{\lVert x \rVert} = c - 1 = \frac{\varepsilon (\kappa(A) + 1)}{1 - \varepsilon \kappa(A)} . $$
这里$\lVert A^{-1} \rVert \, \lVert b \rVert / \lVert x \rVert = 1$，因此这就是@eq:cond-perturbation的第一个界。
:::

第二个界是 A2 的界，其中$\lVert E \rVert / \lVert A \rVert$和$\lVert e \rVert / \lVert b \rVert$都不超过$\varepsilon$。第一个界更紧。它的两项分别对应两种误差来源：$\kappa(A)$来自$A$的变化，而$\lVert A^{-1} \rVert \, \lVert b \rVert / \lVert x \rVert$（即@prop:cond-matvec第 2 部分的条件数）来自$b$的变化。当只有$b$变化时，第一项不存在。

程序包`norms`中的函数`WorstPerturbation`按照证明构造出$\infty$-范数下的变化量。其中，$w$是$A^{-1}$中 1-范数最大的那一行的符号向量，$y$是$x$在$\infty$-范数下的对偶向量。对于行为$(1, 2)$和$(3, 4)$的$A$，$A^{-1}$的第一行 1-范数最大，因此$w = (-1, 1)$、$x = A^{-1} w = (3, -2)$和$y = (1, 0)$。取$\varepsilon = 10^{-3}$时，$x$的相对变化为$0.022/0.979 \approx 0.02247$。测试`TestWorstPerturbation`对 10 个阶为 4 的随机矩阵检验该等式是否精确到六位小数。

@fig:cond-perturbation将界与随机变化进行比较，后者的误差通常远低于该界。但这个界是唯一可靠的估计，它的大小由$\kappa(A)$决定。

::: figure fig:cond-perturbation {fig=c3-cond-perturbation width=0.8}
8 阶矩阵，满足$\kappa_2(A) = 1, 10, \dots, 10^7$，右端项随机，并按$\varepsilon = 10^{-8}$在$\infty$-范数下加以改变。图中画出$\lVert \Delta x \rVert_\infty / (\varepsilon \lVert x \rVert_\infty)$随$\kappa_\infty(A)$的变化。证明@thm:cond-perturbation中的变化（圆点）落在实线$\kappa$上，因为它们的界是$\kappa + 1$。每个矩阵的 20 个随机变化（圆圈）都位于其下方，多数低 3 到 100 倍。虚线是$2\kappa$，即@eq:cond-perturbation中的第二个界。
:::

::: check chk:cond-problems
1. 求 $\kappa_1(A)$ 的 $A$，使用行 $(1, 2)$ 和 $(3, 4)$。
2. 设$A = \operatorname{diag}(1, 10^{-6})$。求$b \mapsto A^{-1} b$在$b = (1, 0)$处和$b = (0, 1)$处关于$\infty$-范数的条件数。
3. 若$\kappa(A) = 10^4$和$\varepsilon = 10^{-8}$，则@eq:cond-perturbation对$\lVert \Delta x \rVert / \lVert x \rVert$给出什么结果？
:::
