---
title: 共轭点与最短曲线
---

从现在起，$\gamma \colon [0, b] \to M$是从$p = \gamma(0)$出发的单位速度测地线。只要还没有共轭点，雅可比场就能解决一个极小问题。

## 指标引理

::: lemma lem:svar-index-lemma (指标引理)
假设满足$0 < t \le b$的点$\gamma(t)$都不是$p$沿$\gamma$的共轭点。设$V$是沿$\gamma$的分段光滑场，且$V \perp \gamma'$；设$J$是满足$J(0) = V(0)$和$J(b) = V(b)$的雅可比场。则
$$ I(J, J) \le I(V, V) , $$ {#eq:svar-index-lemma}
等号仅当$V = J$时成立。特别地，对$\mathcal{V}$中每个$V \ne 0$，都有$I(V, V) > 0$。
:::

::: proof
*计划：用常数变易法，把$V$与从$0$出发的雅可比场作比较。被积函数变成一个平方加一个导数。*

由@exr:jac-boundary-values，场$J$存在且唯一。由@eq:jac-tangential，$\langle J, \gamma' \rangle$关于$t$是线性的，且在两端为$0$，所以$J \perp \gamma'$。

*情形$V(0) = 0$。*在与$\gamma'$正交的空间中取平行正交标架$E_1, \dots, E_{n-1}$，写$V = \sum_a v_a E_a$，其中$v$是向量函数。设$r$是$R_\gamma$的矩阵，$A$是@eq:jac-matrix的矩阵，则$A'' + rA = 0$、$A(0) = 0$和$A'(0) = 1$成立。没有共轭点，所以对$0 < t \le b$，$A(t)$可逆；写$v = Aw$，其中$w = A^{-1}v$。函数$w$在$(0, b]$上分段光滑。它在$0$处也光滑：在那里$A$和$v$光滑且为零，所以有光滑的$B$和$v_1$使$A(t) = tB(t)$和$v(t) = tv_1(t)$成立，且$B(0) = A'(0) = 1$。因此在$0$附近$w = B^{-1} v_1$。

我们有$v' = A'w + Aw'$。由@eq:jac-lagrange得$\langle Aw, A'w' \rangle = \langle A'^{\mathsf{T}} A w, w' \rangle = \langle A^{\mathsf{T}} A' w, w' \rangle = \langle A'w, Aw' \rangle$。因此$\langle Aw, A'w \rangle' = |A'w|^2 + 2 \langle A'w, Aw' \rangle - \langle rAw, Aw \rangle$，且
$$ |v'|^2 - \langle rv, v \rangle = |Aw'|^2 + \langle Aw, A'w \rangle' . $$ {#eq:svar-square}
函数$\langle Aw, A'w \rangle$连续，且在$t = 0$处为$0$。所以
$$ I(V, V) = \int_0^b |Aw'|^2 \, dt + \langle v(b), A'(b) w(b) \rangle . $$ {#eq:svar-index-square}
场$J$是把$w$换成常数函数$w(b)$得到的，因为$Aw(b)$给出了一个在$0$和$b$处取值正确的雅可比场。所以$I(V, V) - I(J, J) = \int_0^b |Aw'|^2 \, dt \ge 0$。若它是$0$，则$w' = 0$，所以$w = w(b)$，且$V = J$。当$V(b) = 0$时，有$J = 0$，最后的结论由此得出。

*一般情形。*场$W = V - J$属于$\mathcal{V}$。由@eq:svar-parts得$I(J, W) = 0$，所以$I(V, V) = I(J, J) + I(W, W)$。由第一种情形得$I(W, W) \ge 0$，等号仅当$W = 0$时成立。
:::

混合项是导数，因为$A'^{\mathsf{T}} A$是对称的。第9章在$V(0) = 0$的情形下用到这个引理。

## 在第一个共轭点之前

::: proposition prop:svar-near (在邻近曲线中长度最短)
假设满足$0 < t \le b$的点$\gamma(t)$都不是$p$沿$\gamma$的共轭点。则存在$\varepsilon > 0$，使得对每条从$\gamma(0)$到$\gamma(b)$的分段光滑曲线$c \colon [0, b] \to M$，只要对所有$t$都有$d(c(t), \gamma(t)) < \varepsilon$，就有$L(c) \ge b$。
:::

::: proof
*计划：把邻近曲线提升到切空间，并在那里用高斯引理。*设$\xi = \gamma'(0)$，并在$\exp_p$的定义域内，对$u$设$\Phi(t, u) = (t, \exp_p u)$。由@thm:jac-conjugate-critical，在满足$0 \le t \le b$的每个$t\xi$处，$\exp_p$的导数可逆。所以$\Phi$在紧集$C = \{(t, t\xi) : 0 \le t \le b\}$的每一点处都是局部微分同胚，并且在$C$上是单射。

则$\Phi$在包含$C$的某个开集上是单射的。若不然，则存在点$x_k \ne y_k$满足$\Phi(x_k) = \Phi(y_k)$，其到$C$的距离趋于$0$。对于一个子列$x_k \to x \in C$和$y_k \to y \in C$，有$\Phi(x) = \Phi(y)$和$x = y$。但$\Phi$在$x$附近是单射的，矛盾。所以$\Phi$将开集$U \supset C$微分同胚地映射到开集$W$。集合$W$包含点$(t, \gamma(t))$的紧致集。因此，对某个$\varepsilon > 0$，它包含所有满足$(t, q)$且$0 \le t \le b$和$d(q, \gamma(t)) < \varepsilon$的点。

对命题中所述的一条曲线$c$，设$(t, u(t)) = \Phi^{-1}(t, c(t))$。则$u$是$T_pM$中的分段光滑曲线，满足$c = \exp_p \circ \, u$、$u(0) = 0$和$u(b) = b\xi$。在$u \ne 0$处，高斯引理给出$|c'| \ge \big| |u|' \big|$，如@thm:rgeo-locally-shortest的证明中那样。在$u$的最后一个零点之后，函数$|u|$从$0$变到$b$，所以$L(c) \ge b$。
:::

“邻近”这个条件是必要的。在圆柱面$S^1 \times \mathbb{R}$上，没有测地线有共轭点。但绕行超过半圈的圆周，比从另一侧走的路径长。

## 在第一个共轭点之后

::: theorem thm:svar-jacobi (雅可比)
设$\gamma(t_0)$是$\gamma(0)$沿$\gamma$的共轭点，且$0 < t_0 < b$。则对每个$\varepsilon > 0$，存在一条从$\gamma(0)$到$\gamma(b)$的曲线$c$，它比$\gamma$短，且对所有$t$满足$d(c(t), \gamma(t)) < \varepsilon$。特别地，$d(\gamma(0), \gamma(b)) < b$成立。
:::

::: proof
*计划：一个先沿雅可比场运动到$t_0$，之后变为$0$的区域具有$I = 0$和一个拐角。通过剪去这个拐角，我们可以获益。*

设$J \ne 0$为雅可比场，满足$J(0) = 0$和$J(t_0) = 0$。因为$J \ne 0$，它与$\gamma'$正交，且与$J'(t_0) \ne 0$正交。在$[0, t_0]$上设$V = J$，在$[t_0, b]$上设$V = 0$。则$V \in \mathcal{V}$成立，其唯一的跃变是$\Delta V'(t_0) = -J'(t_0)$。由@eq:svar-parts知，对$W \in \mathcal{V}$有$I(V, W) = \langle J'(t_0), W(t_0) \rangle$，因此$I(V, V) = 0$成立。选取$W \in \mathcal{V}$，使其满足$W(t_0) = -J'(t_0)$。则$I(V + \eta W, V + \eta W) = -2\eta \, |J'(t_0)|^2 + \eta^2 I(W, W)$成立；当$\eta > 0$较小时，它是负的。由@cor:svar-minimum知，当$s \ne 0$较小时，曲线$\exp(s(V + \eta W))$比$\gamma$短。当$s \to 0$时，它们关于$t$一致趋于$\gamma$。
:::

在球面上，这个论证很直观（@fig:svar-corner）。沿另一条半大圆走到$-p$，再沿$\gamma$继续前进。这条折线的长度等于$\gamma$，我们可以在$-p$处切掉它的拐角。

::: figure fig:svar-corner {fig=g8-svar-corner width=1.0}
(a) $S^2$上的测地线$\gamma$长度为$4$，它经过共轭点$-p$。虚线曲线沿另一个半圆到达$-p$，与$\gamma$成角$0.5$。它与$\gamma$的其余部分一起，长度也是$4$。这条捷径使它变短。(b) 沿$\gamma$方向和横跨方向的坐标中的角，以及三部分的长度。
:::

在共轭点本身，当$b = t_0$时，什么也无法确定。$S^2$上的一个半大圆是最短曲线。但取一个曲面和一个方向$\alpha$，使得到第一个共轭点$c(\alpha)$的距离$\rho(\alpha)$满足$\rho'(\alpha) \ne 0$。由@eq:jac-envelope，一条邻近的测地线接上共轭轨迹的一部分，可到达$c(\alpha)$，长度同为$\rho(\alpha)$。共轭轨迹在那里不是测地线；否则所有与它相切的测地线都将是同一条。因此这条曲线可以变短，$\gamma_\alpha$不是到$c(\alpha)$为止的近曲线中最短的。

::: check chk:svar-jacobi
1. 在$\mathbb{R}^n$的指标引理中，$A(t) = t$。对于$[0, 1]$上的$V(t) = t^2 E$，$w$是什么？$I(V, V)$和$I(J, J)$又是什么？
2. $\mathbb{C}P^2$中一条单位速度的测地线长度为$1.6$。它是最短曲线吗？
3. 一个完备流形满足$K \le 0$。它的一条测地线能否在两端之间不是最短的？它能否在近曲线中不是最短的？
:::
