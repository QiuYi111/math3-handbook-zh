---
title: 韦朗斯基行列式与阿贝尔公式
---

由@thm:lvar-dimension，$n$个解构成基本解系，当且仅当它们在某一点的取值线性无关，而这一点可以用行列式来检验。阿贝尔公式说明了这个行列式如何随时间变化。它不需要知道具体的解，只需要知道$A$的迹。

## 韦朗斯基行列式

::: definition def:lvar-wronskian (韦朗斯基行列式)
$n$个函数$\mathbf{x}_1, \dots, \mathbf{x}_n \colon J \to \mathbb{R}^n$的**韦朗斯基行列式**（Wronskian）是一个函数
$$ W(t) = \det \big[ \mathbf{x}_1(t) \; \cdots \; \mathbf{x}_n(t) \big] . $$
$C^{n-1}$类的$n$个函数$y_1, \dots, y_n \colon J \to \mathbb{R}$的韦朗斯基行列式是
$$ W(y_1, \dots, y_n)(t) = \det \begin{bmatrix} y_1(t) & \cdots & y_n(t) \\ y_1'(t) & \cdots & y_n'(t) \\ \vdots & & \vdots \\ y_1^{(n-1)}(t) & \cdots & y_n^{(n-1)}(t) \end{bmatrix} . $$ {#eq:lvar-wronskian-scalar}
:::

::: lean def:lvar-wronskian
:::

第二种形式就是向量$(y_k, y_k', \dots, y_k^{(n-1)})$的第一种形式，这些向量是伴随系统的状态。对于两个函数，$W(y_1, y_2) = y_1 y_2' - y_1' y_2$。对于$\mathbb{R}^n$中的$n$个向量，行列式是它们张成的平行六面体的有向体积，因此$W(t)$是解向量在时刻$t$张成的平行六面体的有向体积。

## 阿贝尔公式

::: theorem thm:lvar-abel (阿贝尔公式) {lean="none: this library has only the formula for two solutions of an equation of second order, not for a linear system"}
设$X$是$X' = A(t) X$在$J$上的解，且$W = \det X$。对于$s, t \in J$，
$$ W(t) = W(s) \exp \int_s^t \operatorname{tr} A(r) \, dr . $$ {#eq:lvar-abel}
对于@eq:lvar-order-n的$n$个解$y_1, \dots, y_n$，若$g = 0$，则
$$ W(y_1, \dots, y_n)(t) = W(y_1, \dots, y_n)(s) \exp \Big( -\int_s^t p_{n-1}(r) \, dr \Big) . $$ {#eq:lvar-abel-order-n}
:::

::: proof
第一个陈述是第四章的@lem:dep-det，它按行对行列式求导。对于第二个陈述，向量$(y_k, \dots, y_k^{(n-1)})$解伴随系统。伴随矩阵在对角线上方有元素$1$，最后一行是$(-p_0, \dots, -p_{n-1})$，因此它唯一的非零对角元素是$-p_{n-1}$，它的迹是$-p_{n-1}$。
:::

对于二阶方程 $y'' + p(t) y' + q(t) y = 0$，公式为
$$ y_1 y_2' - y_1' y_2 = C \exp\Big( -\int p \Big) , $$ {#eq:lvar-abel-two}
这就是阿贝尔发现的形式（@exr:lvar-abel-direct）。系数$q$不出现。特别地，若$p = 0$，例如$y'' + q(t) y = 0$，则两个解的韦朗斯基行列式是常数。

::: proposition prop:lvar-wronskian-zero (解的韦朗斯基行列式要么恒不为零，要么恒为零。) {lean="none: this library has only the case of two solutions of an equation of order two, not the general case"}
设$\mathbf{x}_1, \dots, \mathbf{x}_n$是@eq:lvar-homogeneous在$J$上的解，韦朗斯基行列式为$W$。要么对所有$t \in J$都有$W(t) = 0$，要么对所有$t \in J$都有$W(t) \ne 0$。第二种情形成立，当且仅当$\mathbf{x}_1, \dots, \mathbf{x}_n$构成基本解系。对阶数为$n$的齐次方程的$n$个解，同样成立。
:::

::: proof
@eq:lvar-abel中的指数不为零，因此只要有一个$t$使$W(t) = 0$，就处处有$W = 0$。由@thm:lvar-dimension，解构成基，当且仅当它们在某一点的取值构成$\mathbb{R}^n$的基，即$W$在该点不为零。对阶数为$n$的方程，把这一点用于伴随系统。
:::

::: example ex:lvar-airy-wronskian (艾里函数的韦朗斯基行列式)
艾里方程$y'' - ty = 0$有$p_1 = 0$，所以$W(\mathrm{Ai}, \mathrm{Bi})$是常数。在$t = 0$处，它等于
$$ \mathrm{Ai}(0) \, \mathrm{Bi}'(0) - \mathrm{Ai}'(0) \, \mathrm{Bi}(0) = 0.35503 \cdot 0.44829 + 0.25882 \cdot 0.61493 = 0.31831 , $$
这是$1/\pi$的近似值，精确到五位数字。第六章从精确值证明了$W(\mathrm{Ai}, \mathrm{Bi}) = 1/\pi$。这是$c_1, c_2$在@sec:lvar-solution-space中的方程组的行列式。当$t > 0$很大时，该恒等式说明：$\mathrm{Bi}$必须以与$\mathrm{Ai}$衰减速率相同的速度增长，因为$\mathrm{Ai}\,\mathrm{Bi}' - \mathrm{Ai}'\,\mathrm{Bi}$始终等于$1/\pi$。
:::

@fig:lvar-wronskian展示了$y'' + \frac{t}{4} y' + y = 0$公式的意义。这里$p = t/4$，因此$W(t) = W(0) e^{-t^2/8}$。由两个解向量张成的平行四边形会旋转并改变形状，其面积恰好缩小这个倍数。

::: figure fig:lvar-wronskian {fig=n4-lvar-wronskian width=0.95}
$y_1$、$y_2$是$y'' + \frac{t}{4} y' + y = 0$满足$(y_1, y_1')(0) = (1, 0)$和$(y_2, y_2')(0) = (0, 1)$的解。每幅图分别在$t = 0$、$1.5$和$3$时，画出$(y, y')$平面中的向量$(y_1, y_1')$和$(y_2, y_2')$，以及它们张成的平行四边形。面积分别是$1$、$0.755$和$0.325$，即$e^{-t^2/8}$的值，正如阿贝尔公式所预测的。
:::

## 不是解的函数

对于任意函数，只有一个方向成立。若在某一点有$W(y_1, \dots, y_n)(t_0) \ne 0$，则这些函数线性无关。若在$J$上有关系$\sum c_k y_k = 0$，可以求导$n - 1$次。这就得到一个关于$c_k$的线性方程组，其矩阵中的元素是@eq:lvar-wronskian-scalar在$t_0$处的值，因此所有$c_k = 0$都成立。反之不成立。

::: example ex:lvar-wronskian-counter (具有零韦朗斯基行列式的独立函数)
设$y_1(t) = t^3$，$y_2(t) = t^2 |t|$在$\mathbb{R}$上。两者都属于$C^2$类，且$y_2' = 3t|t|$，$y_2'' = 6|t|$。它们的韦朗斯基行列式是
$$ t^3 \cdot 3t|t| - 3t^2 \cdot t^2 |t| = 0 \qquad \text{for all } t . $$
但它们在$\mathbb{R}$上线性无关：当$t > 0$时$y_2 = y_1$，当$t < 0$时$y_2 = -y_1$，所以没有单一常数$c$能使$y_2 = c y_1$成立。由@prop:lvar-wronskian-zero，它们不可能是同一个方程$y'' + p y' + q y = 0$的两个解，该方程在$\mathbb{R}$上有连续的$p$和$q$。
:::

::: check chk:lvar-wronskian
1. 计算 $W(1, t, t^2)$。
2. $y'' + \frac{1}{t} y' + q(t) y = 0$在$(0, \infty)$上的两个解具有$W(1) = 2$。求$W(t)$。
3. $\sin t$ 和 $t \sin t$ 能否是同一个方程 $y'' + p(t) y' + q(t) y = 0$ 在 $\mathbb{R}$ 上的解，且具有连续的 $p$ 和 $q$？
:::
