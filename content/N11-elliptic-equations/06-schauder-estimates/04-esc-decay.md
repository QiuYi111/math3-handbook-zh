---
title: 常系数
---

## 球上的衰减

设 $A_0$ 为满足 $A_0 \xi \cdot \xi \ge a_0 |\xi|^2$ 和 $|A_0 \xi| \le a_1 |\xi|$ 的常数矩阵。方程 $-\operatorname{div}(A_0 \nabla v) = 0$ 的解是光滑的，因此它在小球内几乎为常数。下一个引理将这一点写成振荡积分形式。

::: lemma lem:esc-decay (常系数的衰减)
设 $v \in L^2(B_R)$ 属于 $H^1(B_\rho)$，并且对每个 $\rho < R$，它是 $-\operatorname{div}(A_0 \nabla v) = 0$ 在 $B_\rho$ 中的弱解。则对 $0 < r \le R$
$$ \int_{B_r} v^2 \, dx \le C \Big( \frac rR \Big)^n \int_{B_R} v^2 \, dx , \qquad J(v, B_r) \le C \Big( \frac rR \Big)^{n+2} J(v, B_R) . $$ {#eq:esc-decay}
常数$C$仅依赖于$n$、$a_0$和$a_1$。
:::

::: proof
函数 $v(Rx)$ 满足系数仍为 $A_0$ 的方程，因此可设 $R = 1$。对 $r > \frac12$，不等式以 $C = 2^{n+2}$ 成立，因为积分随半径增大而增加。令 $r \le \frac12$。

由 @thm:edq-interior-smooth 可知 $v$ 在 $B_1$ 中是光滑的。因为 $A_0$ 是常数，所有导数 $\partial^\alpha v$ 都满足相同的方程。取相等距离处的半径 $1 > \rho_0 > \rho_1 > \dots > \rho_k = \frac12$，并用 @prop:edq-caccioppoli 表示 $v$，表示其一阶导数，依此类推。每一步都在更小的球上对 $L^2$ 的一个更高阶导数进行估计。因此，$\lVert v \rVert_{H^k(B_{1/2})} \le C \lVert v \rVert_{L^2(B_1)}$ 的常数仅依赖于 $n$、$k$、$a_0$ 和 $a_1$。对于 $k > \frac n2 + 1$ 部分，@thm:esm-embedding 的第 3 条给出
$$ \sup_{B_{1/2}} \big( |v| + |\nabla v| \big) \le C \lVert v \rVert_{L^2(B_1)} . $$ {#eq:esc-smooth-bound}
@eq:esc-decay的第一个不等式成立，因为$\int_{B_r} v^2 \, dx \le \omega_n r^n \sup_{B_{1/2}} v^2$。对于第二个不等式，将@eq:esc-smooth-bound应用于$v - m$，其中$m$是$v$在$B_1$上的平均值。这也是一个解。根据@eq:esc-oscillation-rules中的第一条规则。
$$ J(v, B_r) \le \int_{B_r} |v - v(0)|^2 \, dx \le \omega_n r^n \cdot r^2 \sup_{B_{1/2}} |\nabla v|^2 \le C r^{n+2} \int_{B_1} |v - m|^2 \, dx . $$
:::

若$v$是$H^1(B_R)$中的解，则每个$\partial_i v$都是$L^2(B_R)$中的解。因此，该引理也适用于$\nabla v$的各个分量，其中$|\nabla v|^2$和$J(\nabla v, \cdot)$代替了$v^2$和$J(v, \cdot)$。对于调和函数，可利用平均值证明@eq:esc-decay，并得到最佳常数（@exr:esc-harmonic-decay）。

## 比较

现在设$w$是这样一个方程的解：矩阵相同，但方程右边不同。在每个球中，把$w$分解为齐次方程的解和一个在球面上取值$0$的余项。

::: lemma lem:esc-comparison (与齐次方程的比较)
设$g \in L^2(B_R)$和$F \in L^2(B_R)$取值于$\mathbb{R}^n$、$R > 0$。设$w \in H^1(B_R)$是$-\operatorname{div}(A_0 \nabla w) = g - \operatorname{div} F$在$B_R$中的弱解，即
$$ \int_{B_R} A_0 \nabla w \cdot \nabla \varphi \, dx = \int_{B_R} (g \varphi + F \cdot \nabla \varphi) \, dx \qquad \text{for all } \varphi \in H_0^1(B_R) . $$ {#eq:esc-divergence-source}
然后对于$0 < r \le R$，存在一个仅依赖于$n$、$a_0$和$a_1$的常数$C$，使得
$$ J(\nabla w, B_r) \le C \Big( \frac rR \Big)^{n+2} J(\nabla w, B_R) + C \, J(F, B_R) + C R^2 \int_{B_R} g^2 \, dx , $$ {#eq:esc-comparison}
$$ \int_{B_r} |\nabla w|^2 \, dx \le C \Big( \frac rR \Big)^n \int_{B_R} |\nabla w|^2 \, dx + C \, J(F, B_R) + C R^2 \int_{B_R} g^2 \, dx . $$ {#eq:esc-comparison-size}
:::

::: proof
由@thm:ewk-existence可知存在$z \in H_0^1(B_R)$，且具有$-\operatorname{div}(A_0 \nabla z) = g - \operatorname{div} F$。然后$v = w - z$求解齐次方程。设$F_{B_R}$为$F$的平均值。对于$\varphi \in H_0^1(B_R)$，$F_{B_R} \cdot \nabla \varphi$的积分等于$0$。因此用$z$检验得
$$ a_0 \int_{B_R} |\nabla z|^2 \, dx \le \int_{B_R} |F - F_{B_R}| \, |\nabla z| \, dx + \int_{B_R} |g| \, |z| \, dx . $$
由庞加莱不等式 @prop:psv-poincare $\lVert z \rVert_{L^2(B_R)} \le 2R \lVert \nabla z \rVert_{L^2(B_R)}$。因此 $\int_{B_R} |\nabla z|^2 \, dx \le C J(F, B_R) + C R^2 \int_{B_R} g^2 \, dx$。

依规则@eq:esc-oscillation-rules及规则@lem:esc-decay对于$\nabla v$
$$ J(\nabla w, B_r) \le 2 J(\nabla v, B_r) + 2 \int_{B_r} |\nabla z|^2 \, dx \le C \Big( \frac rR \Big)^{n+2} J(\nabla v, B_R) + 2 \int_{B_R} |\nabla z|^2 \, dx , $$
以及 $J(\nabla v, B_R) \le 2 J(\nabla w, B_R) + 2 \int_{B_R} |\nabla z|^2 \, dx$。这就是 @eq:esc-comparison。将 $J(\nabla v, \cdot)$ 换成 $\int |\nabla v|^2 \, dx$ 后，@eq:esc-comparison-size 的证明相同。
:::

当球变小时，第一项变得很小。其他各项不含因子$\frac rR$，但如果$R$很小，则它们也变得很小。对尺度的求和必须将这两部分结合起来。

## 迭代引理

::: lemma lem:esc-iteration (逐尺度迭代)
设$0 < b < a$和$A \ge 1$。存在仅依赖于$A$、$a$和$b$的常数$\varepsilon_0 > 0$和$C$，具有如下性质：设$\varphi \colon (0, R_0] \to [0, \infty)$为递增函数，设$B \ge 0$和$0 \le \varepsilon \le \varepsilon_0$，且
$$ \varphi(r) \le A \Big( \Big( \frac rR \Big)^a + \varepsilon \Big) \varphi(R) + B R^b \qquad \text{for all } 0 < r \le R \le R_0 . $$ {#eq:esc-iteration-hypothesis}
然后
$$ \varphi(r) \le C \Big( \Big( \frac rR \Big)^b \varphi(R) + B r^b \Big) \qquad \text{for all } 0 < r \le R \le R_0 . $$ {#eq:esc-iteration}
:::

增益出现在最后一项：$R^b$已变为$r^b$。第一项的指数现在是$b$，这是我们可以接受的损失。@fig:esc-iteration显示了对数尺度上的数值。

::: figure fig:esc-iteration {fig=n11-esc-iteration width=0.85}
$a = 2$、$b = 1$、$A = 1$、$B = 1$、$\varepsilon = 0$和$\theta = \frac14$在半径$\theta^k$处的迭代，以对数尺度表示。点表示若满足$\varphi(1) = 4$，递推允许的最大值。虚线斜率为$2$，点线斜率为$1$。最终，这些点会跟随点线。
:::

::: proof
设 $c = \frac{a+b}{2}$。选取 $\theta \in (0, 1)$ 与 $2A \theta^a \le \theta^c$，并令 $\varepsilon_0 = \theta^a$。对于 $R \le R_0$，假设结合 $r = \theta R$ 可得
$$ \varphi(\theta R) \le 2A \theta^a \varphi(R) + B R^b \le \theta^c \varphi(R) + B R^b . $$
用于$R$、$\theta R$、$\theta^2 R$等处。用数学归纳法
$$ \varphi(\theta^k R) \le \theta^{kc} \varphi(R) + B R^b \theta^{(k-1)b} \sum_{j=0}^{k-1} \theta^{j(c - b)} \le \theta^{kb} \varphi(R) + \frac{\theta^{-b}}{1 - \theta^{c-b}} \, B \, (\theta^k R)^b . $$
对于$0 < r \le R$取$k \ge 0$与$\theta^{k+1} R < r \le \theta^k R$。然后$\varphi(r) \le \varphi(\theta^k R)$和$\theta^k R < r / \theta$。这得到@eq:esc-iteration。
:::

::: example ex:esc-iteration-numbers (一个数列的递推关系)
设$\varphi(r) \le \big( \frac rR \big)^2 \varphi(R) + R$，则$a = 2$，$b = 1$，$A = B = 1$和$\varepsilon = 0$，在$(0, 1]$上成立。取$\theta = \frac14$时，值$y_k = 4^k \varphi(4^{-k})$满足
$$ y_{k+1} \le 4^{k+1} \Big( \frac{1}{16} \, \varphi(4^{-k}) + 4^{-k} \Big) = \frac14 \, y_k + 4 . $$
固定点是 $\frac{16}{3}$。所以 $\varphi(4^{-k}) \le \big( \frac{16}{3} + 4^{-k} \varphi(1) \big) 4^{-k}$。初始值被遗忘，而 $\varphi$ 最多是 $r$ 的倍数。

若$b = a$，同样的计算给出$y_{k+1} \le y_k + C$。这时$\varphi(r) \le C r^a (1 + |\log r|)$，对数又回来了。严格不等式$b < a$正是本章设$\gamma < 1$的原因：我们将取$a = n + 2$和$b = n + 2\gamma$。
:::

::: check chk:esc-decay
1. 求当$v = x_1$和$v = x_1^2 - x_2^2$在平面中时$J(v, B_r)$的取值。哪一个表明@eq:esc-decay中的指数$n + 2$是最优的？
2. 在@lem:esc-comparison的证明中，为何可以减去$F$的均值？
3. 假设@eq:esc-iteration-hypothesis结合$B = 0$和$\varepsilon = \frac{1}{10 A}$：对每一个$A \ge 1$，是否推出$\varphi(r) \to 0$？
4. @lem:esc-decay是否成立，如果$A_0$不具备对称性？
:::
