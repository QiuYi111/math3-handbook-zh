---
title: 粗糙算子的格林函数
---

## 一个点电荷在粗糙介质中

Holder连续性比较解的两个值。这里给出一个点源情形的类似结果。本节中矩阵$A$是对称的，且$n \ge 3$。我们陈述这些结果而不予证明。后续章节不再使用它们。

::: example ex:edg-green-constant (一个常数矩阵)
设$A$为一个常数、对称且正定的矩阵。代入$x = A^{1/2} y$可将$\operatorname{div}(A \nabla u)$转化为$y$中的拉普拉斯算子。因此，$-\operatorname{div}(A \nabla)$在$\mathbb{R}^n$上的基本解为
$$ \Phi_A(x) = \frac{1}{n (n - 2) \, \omega_n \sqrt{\det A}} \, \big( A^{-1} x \cdot x \big)^{\frac{2 - n}{2}} . $$ {#eq:edg-constant-green}
它的等值面是椭球面。如果$a_0 |\xi|^2 \le A \xi \cdot \xi \le a_1 |\xi|^2$，则$\frac{|x|^2}{a_1} \le A^{-1} x \cdot x \le \frac{|x|^2}{a_0}$。所以$\Phi_A$位于$|x|^{2-n}$的两个倍数之间，且因子仅依赖于$n$、$a_0$和$a_1$。
:::

对于一个随点而变化的矩阵，并没有公式。但两个边界依然存在。

::: remark rem:edg-green (格林函数的界)
设$U$有界且连通。存在一个函数$G_A(x, y) > 0$，对$x \ne y$∈$U$成立，使得对每个有界集$f$，方程$-\operatorname{div}(A \nabla u) = f$的弱解$u \in H_0^1(U)$为$u(x) = \int_U G_A(x, y) f(y) \, dy$。该函数具有对称性，且对$x \ne y$∈$U$成立。
$$ c \, |x - y|^{2 - n} \le G_A(x, y) \le C \, |x - y|^{2 - n} , \qquad \text{the left inequality if } |x - y| \le \tfrac12 \operatorname{dist}(y, \partial U) . $$ {#eq:edg-green}
常数$c, C > 0$仅依赖于$n$、$a_0$和$a_1$。兰兰、斯坦帕奇亚和韦因伯格于1963年证明了这类界限[@littman1963]。以形式@eq:edg-green出现时，这些结果见于格鲁特和维德曼的论文[@gruterwidman1982]。
:::

$u$的霍尔德指数依赖于$A$，且可能非常小。奇点的指数$2 - n$与$A$完全无关。原因如下：单位电荷通过围绕$y$的每一个小球的通量是$1$，哈纳克不等式使得$G_A(\cdot, y)$在每个小球$\{ |x - y| = r \}$上保持为常数（至一个有界因子）。若该处的大小为$s(r)$，则半径$r$到$2r$之间的能量约为$r^{n-2} s(r)^2$。同样的能量也是$G_A$乘以通量所得，因此约为$s(r)$。当$s(r)$约为$r^{2-n}$时，两者一致。

## 相同的规则点

边界点$x_0 \in \partial U$对$-\operatorname{div}(A \nabla)$是*正则*的，如果解在$x_0$处取值为$g(x_0)$，对每个连续函数$g$成立。根据维纳准则（@rem:pgn-wiener），$\Delta$的正则点由集合$E_j = \{ y \notin U : |y - x_0| \le 2^{-j} \}$的容量决定。对于紧集$E$，令
$$ \operatorname{cap}_A(E) = \inf \int_{\mathbb{R}^n} A \nabla v \cdot \nabla v \, dx , $$
其中$v$遍历$C_c^\infty(\mathbb{R}^n)$中的函数，且在$E$上满足$v \ge 1$。对于$A = I$，这便是N9的能量形式的容量，且
$$ a_0 \operatorname{cap}(E) \le \operatorname{cap}_A(E) \le a_1 \operatorname{cap}(E) . $$ {#eq:edg-capacity}
维纳级数对$\operatorname{cap}_A$和$\operatorname{cap}$要么同时收敛，要么同时发散。[@littman1963]中的另一个定理指出，维纳准则也适用于$-\operatorname{div}(A \nabla)$。因此，*一个点对$-\operatorname{div}(A \nabla)$是正则的，当且仅当它对$\Delta$是正则的*。如果一个特定形状的房间用某种材料时没有冷区，那么用任何混合材料时也没有冷区。

一个厚补远不止维纳需要。如果$|E_j| \ge \theta \, 2^{-jn}$，则对函数$v$有@thm:esm-sobolev，从而得到$\operatorname{cap}(E_j) \ge c \, |E_j|^{(n-2)/n} \ge c' \, 2^{-j(n-2)}$，且级数的每一项至少为$c'$。

## 纳什的方法

纳什通过热方程的另一种方法得到了关于霍尔德连续性的定理 $\partial_t u = \operatorname{div}(A \nabla u)$。设 $u$为在 $\mathbb{R}^n$上的解，其热初始条件从一个点出发：在 $u \ge 0$处，且对所有 $t > 0$有 $\int u \, dx = 1$。设 $E(t) = \int u^2 \, dx$。则
$$ E'(t) = -2 \int A \nabla u \cdot \nabla u \, dx \le -2 a_0 \lVert \nabla u \rVert^2 . $$
纳什不等式 $\lVert v \rVert^{2 + 4/n} \le C \lVert \nabla v \rVert^2 \, \lVert v \rVert_{L^1}^{4/n}$ 将此转化为 $E' \le -c E^{1 + 2/n}$。因此 $E(t) \le C t^{-n/2}$。这是热核的衰减性质，对每个可测集 $A$ 成立。@exr:edg-nash 验证了这些步骤。纳什论文中的难点是下界估计：热扩散不会停留在狭窄区域。由此他推导出 $u$ 是霍尔德连续的。

兰兰于1967年完成这幅画@aronson1967。设$p_t(x, y)$为在时间$t$时点$x$处的温度，若一单位热量从$y$出发，则
$$ c \, t^{-n/2} e^{-|x - y|^2 / (ct)} \le p_t(x, y) \le C \, t^{-n/2} e^{-|x - y|^2 / (Ct)} . $$ {#eq:edg-aronson}
热量通过每种粗糙介质的传播，如同通过均匀介质一样，仅相差常数。一个静止电荷的势能是所有时刻上点源产生的热量之和。对于每个 $b > 0$
$$ \int_0^\infty t^{-n/2} e^{-b r^2 / t} \, dt = b^{1 - n/2} \, \Gamma \big( \tfrac n2 - 1 \big) \, r^{2 - n} , $$ {#eq:edg-time-integral}
谁用$s = b r^2 / t$来看。因此@eq:edg-aronson给出了$r^{2-n}$在全空间上的两个边界@eq:edg-green。

::: check chk:edg-green
1. 在@eq:edg-constant-green中令$A = 4I$和$n = 3$。将$\Phi_A$与$\Phi$进行比较。
2. 为什么@eq:edg-green中的左不等式需要$y$中的条件？
3. 当$t$很大时，$E' = -c E^{1 + 2/n}$对$t$的幂次是多少，如果$n = 3$？
4. @eq:edg-capacity是否表明兰兰的勒贝格脊顶对每个$A$都是不规则的？
:::
