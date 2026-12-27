---
title: 短时间内最短
---

正规坐标保持从$p$出发的每条射线的长度。它们改变其他方向上的长度，但保持射线与这些方向之间的直角。这就是高斯引理，它决定了哪些曲线最短。

::: theorem thm:rgeo-gauss-lemma (高斯引理)
设$v \in \mathcal{E}_p$和$w \in T_pM$，且设$A = d(\exp_p)_v \colon T_pM \to T_{\exp_p v}M$。则
$$ \langle A v, A w \rangle = \langle v, w \rangle . $$ {#eq:rgeo-gauss}
:::

::: proof
集合$\mathcal{E}_p$是开集且为星形，因此$f(s, t) = \exp_p(t(v + sw))$对$0 \le t \le 1$和小$|s|$有定义。对固定的$s$，它是一条测地线，在$t = 0$处的速度为$v + sw$。在$(s, t) = (0, 1)$处有$\partial_t f = Av$和$\partial_s f = Aw$。令$h(t) = \langle \partial_t f, \partial_s f \rangle$在$s = 0$处。联络是度量联络，$D_t \partial_t f = 0$，并且由@eq:lcc-symmetry有$D_t \partial_s f = D_s \partial_t f$。所以
$$ h'(t) = \langle \partial_t f, D_s \partial_t f \rangle = \tfrac12 \, \partial_s |\partial_t f|^2 = \tfrac12 \, \partial_s |v + sw|^2 \big|_{s = 0} = \langle v, w \rangle . $$
这里我们利用了测地线速度恒定的性质。由于$f(s, 0) = p$，我们有$h(0) = 0$。因此$\langle Av, Aw \rangle = h(1) = \langle v, w \rangle$。
:::

设$U = \exp_p(B_\rho(0))$为正规球。在$U$上定义$r(\exp_p v) = |v|$，在$U \setminus \{p\}$上令$\partial_r$为从$p$出发、单位速度的测地线的速度场。在$\exp_p v$处它的值为$A(v/|v|)$。对于该点处的切向量$u = Aw$，有$dr(u) = \langle v, w \rangle / |v| = \langle \partial_r, u \rangle$。所以
$$ \operatorname{grad} r = \partial_r , \qquad |\partial_r| = 1 . $$ {#eq:rgeo-grad-r}
从$p$出发的测地线垂直于测地球面$r = \text{const}$，如图@fig:rgeo-gauss所示。

::: figure fig:rgeo-gauss {fig=g8-rgeo-gauss width=1.0}
测地圆与径向测地线。（a）在$2$、$1.5$和$1$为半轴的椭球上，绕一点所作的半径为$0.3, 0.6, \dots, 1.5$的测地圆。（b）在半平面中绕$p = (0, 1)$所作的半径为$0.4, 0.8, 1.2$的测地圆。它们是中心不同的欧几里得圆。两幅图中，这两族曲线都垂直相交。
:::

::: theorem thm:rgeo-locally-shortest (径向测地线最短)
设$U = \exp_p(B_\rho(0))$为正规球，并设$q = \exp_p v$，其中$|v| < \rho$。

1. 从$p$到$q$、位于$M$中的每条分段光滑曲线的长度都至少为$|v|$。仅当曲线为$\exp_p(\tau v)$时取等，其中$\tau$从$0$变到$1$且单调不减。因此$d(p, q) = |v|$。
2. $U$是所有满足$d(p, q') < \rho$的$q' \in M$组成的集合。
:::

::: proof
当$v = 0$时，第1部分显然成立。设$v \ne 0$且$R = |v|$，并设$c \colon [0, 1] \to M$为从$p$到$q$的曲线。设$b$是$c$首次离开$\exp_p(B_R(0))$的时刻。则$c(b)$位于紧集$\exp_p(\overline{B_R(0)}) \subset U$中，且不在$\exp_p(B_R(0))$中，所以$r(c(b)) = R$。设$a < b$是不超过$b$且满足$c(a) = p$的最后一个时刻。在$(a, b)$上，曲线位于$U \setminus \{p\}$中，并且
$$ L(c) \ge \int_a^b |c'| \, dt \ge \int_a^b \langle c', \partial_r \rangle \, dt = \int_a^b (r \circ c)' \, dt = R . $$ {#eq:rgeo-shortest}

假设$L(c) = R$。则$c$在$[0, a]$上和$[b, 1]$上为常数，所以$c(b) = q$。另外在$(a, b)$上有$|c'| = \langle c', \partial_r \rangle$，所以$c' = \lambda \partial_r$，其中$\lambda = |c'| \ge 0$。记$c = \exp_p(\tilde{c})$。则$\tilde{c}' = \lambda \tilde{c}/|\tilde{c}|$，所以方向$\tilde{c}/|\tilde{c}|$为常数。在时刻$b$它等于$v/|v|$。所以$\tilde{c} = \tau v$，其中$\tau = |\tilde{c}|/R$，并且$\tau' = \lambda/R \ge 0$。

对于2，由第1部分，$U$中的点到$\rho$的距离更小。设$q' \notin U$。从$p$到$q'$的曲线对每个$R < \rho$都离开$\exp_p(B_R(0))$。证明的第一部分给出$L(c) \ge R$对所有这样的$R$成立，因此$d(p, q') \ge \rho$。
:::

从现在起，$B_\rho(p)$表示由距离$d$定义的球。第2部分说明，当该球存在时，它就是正规球。

::: corollary cor:rgeo-shortest-is-geodesic (测地线与最短曲线)
1. 设$\gamma \colon I \to M$是一条测地线，且$t_0 \in I$。当$t_1 < t_2$充分接近$t_0$时，$\gamma$是从$\gamma(t_1)$到$\gamma(t_2)$的最短曲线。
2. 一条速度恒定的分段光滑曲线，若在其两端点之间是最短曲线，则它是测地线。特别地，它是光滑的。
:::

::: proof
取@lem:rgeo-uniformly-normal中的$W$和$\varepsilon$，对应于点$\gamma(t_0)$。对于1，令$t_1 < t_2$充分接近$t_0$，使得$q = \gamma(t_1) \in W$和$(t_2 - t_1)|\gamma'| < \varepsilon$。则$\gamma(t_2) = \exp_q((t_2 - t_1)\gamma'(t_1))$位于以$q$为中心、半径为$\varepsilon$的正规球内，且@thm:rgeo-locally-shortest适用。

对于2，设$c$为曲线，并取对应于点$c(t_0)$的$W$。当$t_1 \le t_0 \le t_2$接近$t_0$时，$c(t_1)$和$c(t_2)$都在$W$中。$c$在这两点之间的部分是短的，否则用更短的部分替换它会得到更短的整体曲线。点$c(t_2)$位于以$c(t_1)$为中心的正规球内，所以由定理，该部分形如$\exp(\tau v)$，其中$\tau$不减小。速度恒定，所以$\tau$是线性的，从而$c$在$t_0$附近是测地线。若$t_0$是区间端点，则取$t_1 = t_0$或$t_2 = t_0$。
:::

该推论并未说明最短曲线存在。在$\mathbb{R}^2 \setminus \{0\}$中，不存在从$(-1, 0)$到$(1, 0)$的最短曲线。第6章给出了存在性的条件。

## 单射半径

::: definition def:rgeo-injectivity-radius (单射半径)
**射影半径** $\operatorname{inj}(p) \in (0, \infty]$在$p$处是所有满足$\rho > 0$的数中，使得$\exp_p$在$B_\rho(0)$上有定义且将其同胚映射到其像集的最大值。$M$的射影半径是$\operatorname{inj}(M) = \inf_{p} \operatorname{inj}(p)$。
:::

若$d(p, q) < \operatorname{inj}(p)$，则从$p$到$q$的最短测地线在忽略参数化的情况下唯一。

::: proposition prop:rgeo-injectivity-compact (紧致流形)
如果$M$是紧致的，则$\operatorname{inj}(M) > 0$。
:::

::: proof
对每个$p \in M$，取$W_p$和$\varepsilon_p$@lem:rgeo-uniformly-normal。则对一切$q \in W_p$有$\operatorname{inj}(q) \ge \varepsilon_p$。有限多个集合$W_p$覆盖$M$，且$\operatorname{inj}(M)$至少是这些$\varepsilon_p$中的最小值。
:::

::: example ex:rgeo-injectivity (四个单射半径)
*单位球面* 有 $\operatorname{inj} = \pi$。由 @eq:rgeo-exp-sphere，点 $q = \exp_p v \ne \pm p$ 带有 $|v| < \pi$ 可得 $|v| = \arccos \langle p, q \rangle$ 和方向 $v/|v|$，即沿 $q - \langle p, q \rangle p$ 的单位向量。因此 $\exp_p$ 在 $|v| < \pi$ 上是单射的，其导数在射线上具有因子 $1$，在射线外具有因子 $\sin|v|/|v| > 0$。所有 $v$ 具有 $|v| = \pi$ 都映射到 $-p$。

*射影空间*$\mathbb{RP}^n$有$\operatorname{inj} = \frac{\pi}{2}$。假设$|v|, |w| < \frac{\pi}{2}$给出同一个点。则$\exp_p v = \pm \exp_p w$成立，其中$S^n$。与$p$作内积得$\cos|v| > 0$和$\pm\cos|w|$，所以正负号$+$，从而$v = w$。但当$|v| = \frac{\pi}{2}$时，$v$和$-v$给出$S^n$的一对对径点，而它们在$\mathbb{RP}^n$中是同一个点。

*平方环面*$\mathbb{R}^2/\mathbb{Z}^2$有$\operatorname{inj} = \frac12$。对$|v|, |w| < \frac12$，其差的长度为$|v - w| < 1$，因此只有当$v = w$时才属于$\mathbb{Z}^2$。向量$(\pm\frac12, 0)$给出同一个点。

*复射影空间*$\mathbb{CP}^n$有$\operatorname{inj} = \frac{\pi}{2}$。我们在@ex:rgeo-cpn中证明这一点。
:::

::: pitfall pit:rgeo-injectivity-zero (下确界可以是零)
每个$\operatorname{inj}(p)$都为正，但当$M$不紧致时，$\operatorname{inj}(M)$可以为$0$。在$\mathbb{R}^2$的开单位圆盘中，$\exp_p$只在$B_\rho(0)$上有定义，且仅当$\rho \le 1 - |p|$。所以$\operatorname{inj}(p) = 1 - |p|$。当所有测地线都能对一切时间延伸时，也可能发生这种情况，例如$\mathbb{R} \times S^1$带有度量$dr^2 + e^{-2r} d\theta^2$时（@exr:rgeo-cylinder）。
:::

::: check chk:rgeo-gauss
1. 在$\mathbb{R}^n$中，高斯引理是显然的。为什么？
2. 对$p \in S^2$和$|v| = 1$，$w \perp v$，计算高斯引理中的$|Aw|^2$。$A$是等距吗？
3. 求$\mathbb{R}^2/(\mathbb{Z} \oplus 3\mathbb{Z})$的单射半径。
:::
