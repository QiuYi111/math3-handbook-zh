---
title: 三个高度引理
---

本节证明了朴素高度下降定理的性质（b）和（c），以及证明$h(2P)$时所需的一个上界@sec:mord-canonical。证明将加法和倍点公式视为分数之间的映射，并按位数进行计数。

## 一个整数模型

每条定义在$\mathbb{Q}$上的椭圆曲线都有一个形状方便的模型。先用合适的整数$N$按$[1/N, 0, 0, 0]$伸缩，使每个$a_i$乘以$N^i$，并让所有$a_i$都变成整数。然后作变换
$$ X = 4x , \qquad Y = 4(2y + a_1x + a_3) . $$
将@eq:glaw-square乘以16得到
$$ Y^2 = X^3 + b_2X^2 + 8b_4X + 16b_6 . $$
这是可容许变换$[\tfrac12, 0, -\tfrac{a_1}{2}, -\tfrac{a_3}{2}]$，所以它给出群的同构（@def:glaw-change）。对$y^2 + y = x^3 - x$它给出$Y^2 = X^3 - 16X + 16$，即@sec:mord-statement的模型。

因此我们可以假设 $E$ 是
$$ y^2 = f(x) = x^3 + ax^2 + bx + c , \qquad a, b, c \in \mathbb{Z} , $$ {#eq:mord-integral}
其中$f$没有重根。下降定理只涉及群，所以对莫德尔定理来说，一个带有自身朴素高度的模型就足够了。

朴素高度确实会随模型改变，但只改变一个有界的量。可容许变换具有$x = u^2x' + r$，其中有理数$u \neq 0$且$r$。将$u^2 = s/t$和$r = s'/t$用整数$s, s', t$表示。对最简形式$x' = p/q$，有$x = (sp + s'q)/(tq)$，因此$H(x) \leq (|s| + |s'| + |t|)H(x')$。逆变换具有相同的形式。所以$|h(x) - h(x')|$被一个只依赖于$u$和$r$的常数有界。对于上面的变换，有$H(x)/4 \leq H(4x) \leq 4H(x)$。

## 有理点的形状

::: lemma lem:mord-shape (有理点的分母)
设$P = (x, y)$是@eq:mord-integral上具有有理坐标的点。则存在整数$m$、$n$、$e$，满足$e > 0$和$\gcd(m, e) = 1$，使得
$$ x = \frac{m}{e^2} , \qquad y = \frac{n}{e^3} . $$
此外$H(x) = \max(|m|, e^2)$，且$|n| \leq K H(x)^{3/2}$，其中$K = \sqrt{1 + |a| + |b| + |c|}$。
:::

::: proof
@lem:tors-denominators的证明对每个素数$p$都适用，其中$v$是$p$的指数：若$v(x) < 0$，则$v(ax^2 + bx + c) \geq 2v(x) > 3v(x)$，所以$x^3$仍占主导。因此$v(x) = -2\nu_p$且$v(y) = -3\nu_p$，再由$e = \prod_p p^{\nu_p}$得到该形式。

分数$m/e^2$已化为最简形式，所以$H(x) = \max(|m|, e^2)$。将方程两边乘以$e^6$得
$$ n^2 = m^3 + am^2e^2 + bme^4 + ce^6 , $$
每一项最多是系数乘以$H(x)^3$。所以$n^2 \leq K^2H(x)^3$。
:::

所以$x$控制着整个点，这就是朴素高度只看$x$的原因。

## 引理

::: theorem thm:mord-height-lemmas (高度引理)
设$E$为曲线@eq:mord-integral，其朴素高度为$h$。

（a）对每一个$Q \in E(\mathbb{Q})$，存在一个常数$\kappa_Q$，使得$h(P + Q) \leq 2h(P) + \kappa_Q$对所有$P \in E(\mathbb{Q})$成立。

（b）存在一个常数 $\kappa$，对所有 $P \in E(\mathbb{Q})$有 $h(2P) \geq 4h(P) - \kappa$。

（c）存在一个常数 $\kappa''$，对所有 $P \in E(\mathbb{Q})$有 $h(2P) \leq 4h(P) + \kappa''$。

这些常数依赖于$a$、$b$、$c$，而$\kappa_Q$也依赖于$Q$。证明给出了具体的数值。
:::

利用@prop:mord-finite-height，(a) 和 (b) 就是下降定理的性质 (a) 和 (b)。

::: proof
（a）对于$Q = O$取$\kappa_O = 0$。设$Q = (x_0, y_0)$，写作$x_0 = m_0/e_0^2$和$y_0 = n_0/e_0^3$（由@lem:mord-shape得出）。设$P = (x, y) = (m/e^2, n/e^3)$，其中$P \neq \pm Q$。过点$P$和$Q$的弦的斜率为$\lambda = (y - y_0)/(x - x_0)$，且$x(P + Q) = \lambda^2 - a - x - x_0$由@prop:glaw-formulas得出。消去分母，并使用$y^2 = f(x)$和$y_0^2 = f(x_0)$。这得到
$$ x(P + Q) = \frac{-2y_0y + x_0x^2 + (b + 2ax_0 + x_0^2)x + bx_0 + 2c}{(x - x_0)^2} . $$ {#eq:mord-add-x}
将分子和分母同时乘以 $e^4e_0^4$。分母变为 $(e_0^2m - m_0e^2)^2$，分子变为
$$ -2n_0e_0\,ne + m_0e_0^2\,m^2 + (be_0^4 + 2am_0e_0^2 + m_0^2)\,me^2 + (bm_0e_0^2 + 2ce_0^4)\,e^4 . $$
两者都是整数。记$H = H(P)$，则$|m| \leq H$，$e^2 \leq H$且$|n| \leq KH^{3/2}$。$m$、$e^2$和$ne$中的每个单项式至多是其系数的$H^2$倍。一个分数的高度至多等于表示它的任何分子和分母中较大者，所以$H(P + Q) \leq C_QH^2$，其中
$$ C_Q = \max\bigl(2|n_0|e_0K + |m_0|e_0^2 + |be_0^4 + 2am_0e_0^2 + m_0^2| + |bm_0e_0^2 + 2ce_0^4| ,\ (e_0^2 + |m_0|)^2\bigr) . $$
还剩三个点：$P = O$、$P = Q$和$P = -Q$，其中$h(P + Q)$取$h(Q)$、$h(2Q)$和0。所以
$$ \kappa_Q = \max\bigl(\log C_Q,\ h(Q),\ h(2Q) - 2h(Q)\bigr) $$
对每一个$P$都成立。

(b) 设 $P = (x, y)$代入$y \neq 0$，得 $2P \neq O$。切线的斜率为 $\lambda = f'(x)/(2y)$，且 $x(2P) = \lambda^2 - a - 2x$。以 $4y^2 = 4f(x)$为分母，则为
$$ x(2P) = \frac{f'(x)^2 - (8x + 4a)f(x)}{4f(x)} = \frac{\Phi(x, 1)}{\Psi(x, 1)} , $$
其中$\Phi$和$\Psi$是二元四次型
$$ \Phi(X, Z) = X^4 - 2bX^2Z^2 - 8cXZ^3 + (b^2 - 4ac)Z^4 , \qquad \Psi(X, Z) = 4Z(X^3 + aX^2Z + bXZ^2 + cZ^3) . $$ {#eq:mord-phi-psi}
对于$x = m/e^2$而言，其形式是四次齐次式，因此$x(2P) = \Phi(m, e^2)/\Psi(m, e^2)$为整数之比。

首先，$\Phi$与$\Psi$没有公因子。在由$f$的根$e_1, e_2, e_3$生成的域上，$\Psi$的因子是$Z$和$X - e_iZ$。但$\Phi(1, 0) = 1$，且$\Phi(e_i, 1) = f'(e_i)^2 \neq 0$，因为$f$没有重根。

接下来考虑从二元三次形式对到二元七次形式的线性映射$L(u, v) = u\Phi + v\Psi$。这两个空间在$\mathbb{Q}$上的维数均为8。若$u\Phi = -v\Psi$，则$\Phi$整除$v\Psi$，因此$\Phi$整除$v$，且由次数可知$v = 0$。所以$L$是单射的，其整数$8 \times 8$矩阵$S$的行列式为$R \neq 0$。此矩阵（至多转置）是A5的赛尔维斯特矩阵（@exr:splf-sylvester），而$R$是$\Phi$与$\Psi$作为形式的判别式。矩阵$S$的伴随矩阵具有整数元素，并满足$\operatorname{adj}(S)S = R \cdot I$。因此存在系数为整数的二元三次形式$f_1, g_1, f_2, g_2$和
$$ f_1\Phi + g_1\Psi = R\,Z^7 , \qquad f_2\Phi + g_2\Psi = R\,X^7 . $$ {#eq:mord-sylvester}
把$X = m$和$Z = e^2$放在一起。$\Phi(m, e^2)$与$\Psi(m, e^2)$的一个公因数$g$也整除$Re^{14}$和$Rm^7$，因此整除$R$，因为$\gcd(m, e) = 1$。另一方面，设$s(F)$为一个形式$F$的所有系数绝对值之和。则@eq:mord-sylvester给出
$$ |R|\,H^7 = |R|\max(|m|^7, e^{14}) \leq C\,H^3\max\bigl(|\Phi(m, e^2)|, |\Psi(m, e^2)|\bigr) , $$
用$C = \max(s(f_1) + s(g_1), s(f_2) + s(g_2))$。除以$g \leq |R|$得$H(2P) \geq H^4/C$，即$h(2P) \geq 4h(P) - \log C$。

具有$y = 0$的点是$O$以及阶为2的点$T$，其中$h(2T) = 0$。所以
$$ \kappa = \max\bigl(\log C,\ 4h(T) \text{ for the rational points } T \text{ of order } 2\bigr) $$
对每一个$P$都成立。

(c) 对于$y \neq 0$，相同的分数界限$H(2P)$从上方成立：$|\Phi(m, e^2)| \leq (1 + 2|b| + 8|c| + |b^2 - 4ac|)H^4$和$|\Psi(m, e^2)| \leq 4(1 + |a| + |b| + |c|)H^4$。因此$\kappa''$可以是较大系数的对数。对于$y = 0$，我们有$h(2P) = 0$。
:::

所以加倍无法显著抵消：分数$x(2P)$的分子与分母的公因数会整除固定的整数$R$。

::: example ex:mord-double-three-five (曲线 \(y^2 = x^3 - 2\) 上的倍点运算)
这里$a = b = 0$和$c = -2$，所以$\Phi = X^4 + 16XZ^3$和$\Psi = 4X^3Z - 8Z^4$。对于$P = (3, 5)$、$\Phi(3, 1) = 129$和$\Psi(3, 1) = 100$，所以$2P$有$x = \tfrac{129}{100}$，如同@prop:cubc-fermat-tangent。行列式是$R = 2985984 = 1728^2$，且$\Delta = -1728$适用于这条曲线。(c)的界限是$\kappa'' = \log 17$。
:::

一般地，对模型@eq:mord-integral，有$R = \Delta^2$，其中$\Delta = 16\operatorname{disc}(f)$，但证明只用到$R \neq 0$。对于$y^2 = x^3 - x$，可得$R = 4096 = 64^2$。

::: check chk:mord-height-lemmas
1. 使用@eq:mord-add-x求$x(P + Q)$在$y^2 = x^3 - 2$上的值，作为$Q = (3, 5)$关于$x$和$y$的函数。
2. 为什么在证明$\Phi$与$\Psi$没有公因数的证明中需要$\Phi(1, 0) = 1$？
3. 为何$\kappa$包含点$T$的阶为2的值$4h(T)$？
:::
