---
title: 标准型
---

测试@thm:bif-saddle-node只在一个点用到了$f_{xx}$和$f_\mu$。其他泰勒系数不会改变整体图景：两个不动点相遇并消失。本节将对此进行精确描述。具有相同图景的两个族称为等价的，能代表所有具有给定分岔的族的简单族称为它的正规形。主要工具是庞加莱方法：通过多项式变量变换，可消去泰勒展开中所有非共振项。

## 等价族

::: definition def:bif-normal-form (等价族、正规形)
设$f(x, \mu)$和$g(y, \nu)$是$\mathbb{R}^n$上的两族映射，定义在$(0, 0)$附近。称它们**局部拓扑等价**，如果存在同胚$\nu = \varphi(\mu)$把$\mathbb{R}$中$0$的两个邻域映到彼此，满足$\varphi(0) = 0$，并且存在$0$在$\mathbb{R}^n$中邻域上的同胚$h_\mu$，关于$\mu$连续，满足
$$ h_\mu \circ f_\mu = g_{\varphi(\mu)} \circ h_\mu $$
凡两边都有定义之处均成立。对于流族，要求$h_\mu$把$f_\mu$的轨道映射到$g_{\varphi(\mu)}$的轨道上，并保持时间方向。**分岔的正规形**是这样一个多项式族：所有满足该分岔条件的族，都在局部拓扑等价于它。
:::

对于流而言，该定义允许改变速度，这正如流的拓扑等价（@sec:sst-peixoto）一样。这是必要的：在折叠附近，通过瓶颈所需的时间依赖于族，但轨道本身不依赖。

::: example ex:bif-straighten-fold (拉直折叠)
族$x' = \mu - x^2 + x^3$的平衡点位于曲线$\mu = x^2 - x^3$上。当$x < 1$时，令$y = x\sqrt{1 - x}$，于是$y^2 = x^2 - x^3$。此时$x' = \mu - y^2$，且
$$ y' = \frac{dy}{dx} \, x' = k(y) \, (\mu - y^2) , \qquad \frac{dy}{dx} = \frac{2 - 3x}{2\sqrt{1 - x}} , $$
其中$k(y) > 0$在$x < \frac23$时成立。因子$k$改变速度，但不改变轨道及其方向。因此，当$x < \frac23$时，该族局部拓扑等价于$y' = \mu - y^2$，其中对每个$\mu$都有$\varphi(\mu) = \mu$，且$h_\mu(x) = x\sqrt{1 - x}$。平衡点曲线变为抛物线$\mu = y^2$（@fig:bif-normal-form）。
:::

::: figure fig:bif-normal-form {fig=n10-bif-normal-form panels=2 width=1.0}
(a) $x' = \mu - x^2 + x^3$在曲线$\mu = x^2 - x^3$上的平衡点，吸引（加粗）和排斥（虚线），以及位于$x$值处的水平线，在这些值处$y = x\sqrt{1 - x}$取$-0.6, -0.4, \ldots, 0.2$的值。(b) 在变量$y$下的同一图景：曲线变为正规形的抛物线$\mu = y^2$，水平线等间距分布。
:::

表格列出了本章所讲分岔的正规形。对每一种分岔，每个通过该分岔检验的族都在局部拓扑等价于@kuznetsov2004所述两种符号之一 [第3章和第4章]。本章证明与不动点和周期轨道有关的部分；同胚$h_\mu$的存在性我们采用 Kuznetsov 的结果。

| 分岔 | 正规形 | 检验 |
|:--|:--|:--|
| 流的折叠 | $x' = \nu \pm x^2$ | @prop:foe-saddle-node |
| 映射的折叠 | $x \mapsto x + \nu \pm x^2$ | @thm:bif-saddle-node |
| 转折点 | $x' = \nu x \pm x^2$ | @prop:bif-transcritical |
| 音叉分岔 | $x' = \nu x \pm x^3$ | @exr:bif-pitchfork-theorem |
| 霍普夫 | $r' = \nu r \pm r^3$, $\theta' = 1$ | @thm:bif-hopf |
| 倍周期分岔 | $x \mapsto -(1 + \nu)x \pm x^3$ | @thm:bif-flip |
| 尼马克-萨克尔 | $r \mapsto (1 + \nu) r \pm r^3$, $\theta \mapsto \theta + \theta_0$（到此阶）| @thm:bif-neimark-sacker |

## 去除非必要项

设$f$是$C^{k+1}$映射，其在$\mathbb{R}^n$中的不动点$0$附近满足$A = Df(0)$，并展开
$$ f(x) = Ax + f_2(x) + f_3(x) + \cdots + f_k(x) + O(\lVert x \rVert^{k+1}) , $$
其中$f_m$是次数为$m$的齐次多项式映射。尝试变量替换$x = h(y) = y + h_m(y)$，其中$h_m$是次数为$m \ge 2$的齐次多项式。它在$0$附近可逆，且有$h^{-1}(z) = z - h_m(z) + O(\lVert z \rVert^{2m - 1})$。在新变量下，映射为$g = h^{-1} \circ f \circ h$。将它计算到次数$m$为止。首先，$f(h(y)) = Ay + A h_m(y) + f_2(y) + \cdots + f_m(y) + O(\lVert y \rVert^{m+1})$。含$j \ge 2$的项$f_j(y + h_m(y))$与$f_j(y)$只在次数$j - 1 + m \ge m + 1$上不同。然后作用以$h^{-1}$，会减去$h_m(Ay) + O(\lVert y \rVert^{m+1})$。所以
$$ g(y) = Ay + f_2(y) + \cdots + f_{m-1}(y) + \big( f_m(y) + A h_m(y) - h_m(Ay) \big) + O(\lVert y \rVert^{m+1}) . $$ {#eq:bif-homological}
次数小于$m$的项不变，次数为$m$的项改变$L_A h_m = A h_m - h_m \circ A$。方程$L_A h_m = -f_m$是**同调方程**。如果它有解，次数为$m$的项就消失。

当$A$为对角阵时，$L_A$在单项式上的计算较为简便。设$\lambda_1, \ldots, \lambda_n$为特征值，$e_i$为基向量，且$y^\alpha = y_1^{\alpha_1} \cdots y_n^{\alpha_n}$满足$|\alpha| = \alpha_1 + \cdots + \alpha_n$。对于$h_m(y) = y^\alpha e_i$，
$$ L_A (y^\alpha e_i) = \lambda_i y^\alpha e_i - (\lambda_1 y_1)^{\alpha_1} \cdots (\lambda_n y_n)^{\alpha_n} e_i = (\lambda_i - \lambda^\alpha) \, y^\alpha e_i , $$
其中$\lambda^\alpha = \lambda_1^{\alpha_1} \cdots \lambda_n^{\alpha_n}$。因此$L_A$在单项式基下是对角的，除非$\lambda_i = \lambda^\alpha$，否则它能消去单项式$y^\alpha e_i$。这正是@def:hgr-resonance意义下的共振。

::: theorem thm:bif-normal-form (庞加莱正规形)
设$f$是$C^{k+1}$映射，其不动点$0$位于$\mathbb{R}^n$中，并设$A = Df(0)$为对角矩阵，可以在$\mathbb{C}$上。存在一个多项式变量替换$x = y + h_2(y) + \cdots + h_k(y)$，替换后
$$ g(y) = Ay + g_2(y) + \cdots + g_k(y) + O(\lVert y \rVert^{k+1}) , $$
其中每个$g_m$是共振单项式之和：即满足$|\alpha| = m$和$\lambda_i = \lambda^\alpha$的单项式$y^\alpha e_i$。对于向量场$x' = f(x)$，同样的结论在共振条件$\lambda_i = \alpha_1 \lambda_1 + \cdots + \alpha_n \lambda_n$下成立。
:::

::: proof
依次取$m = 2, 3, \ldots, k$。在第$m$步，把当前次数为$m$的项写成单项式$c_{\alpha, i} y^\alpha e_i$之和。对每个非共振单项式，把$-c_{\alpha, i}/(\lambda_i - \lambda^\alpha)$乘以$y^\alpha e_i$放入$h_m$，并作用变换$y + h_m(y)$。由@eq:bif-homological，次数为$m$的非共振单项式消失，共振单项式保留，低次项不变。高次项会改变，但将在后续步骤中处理。对于向量场，变换$x = y + h_m(y)$把$x' = Ax + \cdots$变为
$$ y' = \big( I + Dh_m(y) \big)^{-1} f(y + h_m(y)) = Ay + \cdots + \big( f_m(y) + A h_m(y) - Dh_m(y) \, Ay \big) + O(\lVert y \rVert^{m+1}) , $$
并且当$h_m = y^\alpha e_i$时$Dh_m(y) Ay = \langle \alpha, \lambda \rangle y^\alpha e_i$。其余部分相同。
:::

当$A$有一对复特征值时，可以在$\mathbb{C}$上对角化，并以$z$和$\bar z$为两个变量来讨论。此时变换可选为使共轭点映到共轭点，因此它来自实的变量变换。对于族$f(x, \mu)$，只要被消去的单项式远离共振，同样的步骤也适用，系数依赖于$\mu$：此时$\lambda_i(\mu) - \lambda(\mu)^\alpha$在小的$\mu$下与$0$保持有界远离。

## 三个例子

*一维中乘子为$1$的情形。*这里对每个$m$都有$\lambda = 1$，且$\lambda^m = 1$，所以每个单项式都是共振的，什么也消不掉。事实上，变换$x = y + cy^2$在次数$3$以内（@exr:bif-normal-form-cubic）保持$x \mapsto x + ax^2 + bx^3$不变。剩下的做法是缩放$x$和改变参数，这样就把折叠化为$x \mapsto x + \nu \pm x^2$。

*乘子为$-1$的情形。*这里$\lambda^m = (-1)^m$，它只对奇数$m$等于$\lambda = -1$。所以二次项可以消去，三次项不能。对于$f(x) = -x + ax^2 + bx^3 + O(x^4)$，次数为$2$的同调方程是$(\lambda - \lambda^2)c = -2c = -a$，所以$c = a/2$。变换$x = y + \frac a2 y^2$给出
$$ g(y) = -y + (a^2 + b) \, y^3 + O(y^4) . $$ {#eq:bif-flip-normal}
系数$a^2 + b$在倍周期分岔定理中再次出现。

*平面向量场的一对$\pm i\omega$。*在复变量$z = x + iy$中，线性部分是$z' = i\omega z$，第二个变量$\bar z$的特征值为$-i\omega$。$z$的方程中的单项式$z^p \bar z^q$当$i\omega = p \, i\omega - q \, i\omega$时是共振的，即$p = q + 1$。因此，共振单项式是$z|z|^2, z|z|^4, \ldots$，所有偶次单项式都可以消去。对于特征值为$\lambda(\mu) = \alpha(\mu) \pm i\omega(\mu)$且满足$\alpha(0) = 0$的族，这给出
$$ z' = \lambda(\mu) z + c_1(\mu) \, z|z|^2 + O(|z|^5) . $$ {#eq:bif-hopf-normal}
写$z = re^{i\theta}$。然后$r' + ir\theta' = e^{-i\theta} z'$，实部和虚部分别得到
$$ r' = \alpha(\mu) r + a(\mu) r^3 + O(r^5) , \qquad \theta' = \omega(\mu) + b(\mu) r^2 + O(r^4) , $$ {#eq:bif-hopf-polar}
其中$a = \operatorname{Re} c_1$，$b = \operatorname{Im} c_1$。这是@thm:lzn-hopf的极坐标形式，而$a(0)$决定霍普夫分岔。

::: check chk:bif-normal-forms
1. 平面的映射具有对角线线性部分，其特征值为$\frac12$和$\frac14$。哪些次数为$2$和$3$的单项式是共振的？
2. 求出变换 $x = y + cy^2$，使其消去 $x \mapsto -x + x^2$中的二次项，并求出新映射的三次项系数。
3. 对于一个平面向量场，其特征值为$\pm i\omega$，在$z$的方程中，$z^2 \bar z$是共振的吗？$z^3$是共振的吗？
:::
