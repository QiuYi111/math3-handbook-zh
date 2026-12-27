---
title: 弗雷德霍姆二择一定理
---

## 一个带有数据条件的方程

没有平移时，狄利克雷问题可能无解。但无解的方式是有规律的。

::: example ex:ewk-resonance (共振)
设$U = (0, 1)$和$Lu = -u'' - \pi^2 u$。函数$s(x) = \sin \pi x$满足$Ls = 0$且具有$s(0) = s(1) = 0$。因此解不唯一。设$u \in H_0^1(0, 1)$满足$Lu = f$且具有$f \in L^2(0, 1)$。将此方程代入$s$，并将方程$Ls = 0$代入$u$：
$$ \int_0^1 f s \, dx = \int_0^1 (u' s' - \pi^2 u s) \, dx = 0 . $$
所以$f$必须与$s$正交。对于$f = 1$没有解，因为$\int_0^1 \sin \pi x \, dx = \frac2\pi$。对于$f = x - \frac12$，积分等于$0$，并且有解：
$$ u(x) = \frac{1}{\pi^2} \Big( \frac12 - x - \frac12 \cos \pi x \Big) + t \sin \pi x , \qquad t \in \mathbb{R} . $$
:::

一般情况相同，采用伴随形式 $a^*(v, u) = a(u, v)$。对于光滑系数，它属于算子 $L^* v = -\operatorname{div}(A^T \nabla v) - \operatorname{div}(b v) + c v$。设
$$ N = \{ u \in H_0^1(U) : a(u, v) = 0 \text{ for all } v \in H_0^1(U) \} , \quad N^* = \{ v \in H_0^1(U) : a(u, v) = 0 \text{ for all } u \in H_0^1(U) \} . $$
$N$是$Lu = 0$的解集，$N^*$是$L^* v = 0$的解集。

::: theorem thm:ewk-fredholm (椭圆算子的弗雷德霍姆二择一定理)
设$U$有界，且$L$是一致椭圆的，系数有界。

1. 要么对每个$\ell \in H^{-1}(U)$，$Lu = \ell$有且仅有一个弱解$u \in H_0^1(U)$，要么$N \ne \{0\}$。
2. $\dim N = \dim N^* < \infty$.
3. 方程$Lu = \ell$存在弱解$u \in H_0^1(U)$当且仅当$\ell(v) = 0$对所有$v \in N^*$成立。
4. 若$N = \{0\}$，则存在常数$C$，使得对所有$u \in H_0^1(U)$有$\lVert u \rVert_{H^1(U)} \le C \lVert Lu \rVert_{H^{-1}(U)}$。该常数仅依赖于$U$以及$L$的系数。
:::

::: proof
思路：先用一个大的$\mu$把$L + \mu$求逆，再把项$\mu u$看作紧扰动。

*紧算子。* 固定$\mu = \beta + \frac{a_0}{2} > 0$。由@thm:ewk-existence，方程$L + \mu$有有界解算子$G \colon H^{-1}(U) \to H_0^1(U)$。对$g \in L^2(U)$令$K g = \mu G g$。这是从$L^2(U)$到$H_0^1(U)$的有界映射。由@thm:esm-rellich-kondrachov，$H_0^1(U)$到$L^2(U)$的嵌入是紧的，所以$K$是$L^2(U)$上的紧算子。

*在$L^2$中的方程。* 函数$u \in H_0^1(U)$是$Lu = \ell$的解，当且仅当$(L + \mu) u = \ell + \mu u$，即
$$ u - K u = G \ell . $$ {#eq:ewk-integral-equation}
反之，若$u \in L^2(U)$满足@eq:ewk-integral-equation，则$u \in H_0^1(U)$，因为$G$的值在那里。所以$N = \ker(1 - K)$。由@thm:fred-alternative，$1 - K$是满射当且仅当它是单射，而且这时它的逆有界。这就是第1条：若$N = \{0\}$，解@eq:ewk-integral-equation；若$N \ne \{0\}$，解不唯一。

*估计。* 若$N = \{0\}$，则$\lVert u \rVert \le C \lVert G\ell \rVert \le C' \lVert \ell \rVert_{H^{-1}(U)}$。由$u = G(\ell + \mu u)$可得$H^1(U)$中的界。这是第4条。

*伴随算子。* 伴随形式加上$\mu \int_U uv \, dx$后仍然有界，而且强制常数不变，所以它有解算子$G^*$。对$f, g \in L^2(U)$，令$u = Gf$和$v = G^* g$。则
$$ \int_U (Gf) \, g \, dx = a(u, v) + \mu \int_U uv \, dx = \int_U f \, (G^* g) \, dx . $$
所以$K^* = \mu G^*$是$K$在$L^2(U)$中的伴随，并且和前面一样有$N^* = \ker(1 - K^*)$。对实标量，里斯-费雷歇定理把转置$K'$和$K^*$等同起来。由@thm:fred-alternative的第2部分，这两个维数都是有限的，并且相等。这是第2条。

*可解性。* 由@prop:fred-solvability，方程@eq:ewk-integral-equation有解当且仅当$\int_U (G \ell) \, v \, dx = 0$对所有$v \in N^*$成立。对这样的$v$，有$v = \mu G^* v$。取$w = G\ell$时
$$ \int_U w v \, dx = a(w, G^* v) + \mu \int_U w \, G^* v \, dx = \ell(G^* v) = \frac1\mu \ell(v) . $$
所以条件是 $\ell(v) = 0$ 对所有 $v \in N^*$ 成立。
:::

换句话说：*唯一性蕴含存在性*。要证明一个问题对所有数据都有解，只需证明$Lu = 0$只有解$0$。第五章的极大值原理会对$c \ge 0$和任意有界$b$做到这一点。

在第3部分中，这个条件对任何线性方程都是必要的，因为$\ell(v) = a(u, v) = 0$。定理说明不会再有别的出错方式。

## 哪些数是例外

::: corollary cor:ewk-spectrum (例外值)
设$U$和$L$如@thm:ewk-fredholm所述。设$\Sigma$为所有这样的$\mu \in \mathbb{R}$组成的集合：使得$Lu = \mu u$在$H_0^1(U)$中有解$u \ne 0$。则$\Sigma \subset (-\beta, \infty)$，并且每个有界区间只含$\Sigma$的有限多个点。对$\mu \notin \Sigma$，方程$Lu - \mu u = \ell$对每个$\ell \in H^{-1}(U)$恰有一个弱解$u \in H_0^1(U)$。
:::

::: proof
设$\mu \le -\beta$和$Lu = \mu u$满足$u \in H_0^1(U)$。由@eq:ewk-energy，$0 = a(u, u) - \mu \lVert u \rVert^2 \ge \frac{a_0}{2} \lVert \nabla u \rVert^2$，所以由@eq:ewk-poincare得$u = 0$。因此$\Sigma \subset (-\beta, \infty)$。

设$\mu_0 = \beta + \frac{a_0}{2}$，令$G$是$L + \mu_0$的解算子。则$Lu = \mu u$意味着$u = (\mu + \mu_0) G u$。所以对$\mu \in \Sigma$，数$\frac{1}{\mu + \mu_0}$是紧算子$G$在$L^2(U)$上（或其复版本上）的特征值。由@thm:fred-spectrum，只有有限多个特征值满足$\frac{1}{\mu + \mu_0} \ge \varepsilon$。最后一条结论是：对$L - \mu$，@thm:ewk-fredholm成立。
:::

对于$L = -\Delta$，集合$\Sigma$是N9（@thm:psv-eigenfunctions）的特征值集合$\lambda_k$。@fig:ewk-fredholm展示了当$\mu$接近异常数时解的增长情况。第八章研究了$\Sigma$在一般$L$情形下的情况。

::: figure fig:ewk-fredholm {fig=n11-ewk-fredholm width=0.95}
方程$-u'' - \mu u = f$、$u(0) = u(1) = 0$的解在$L^2(0, 1)$中的范数$\lVert u \rVert$，随$\frac{\mu}{\pi^2}$变化的曲线（纵轴取对数坐标）。(a) 对$f = x$，在每个特征值$\pi^2 k^2$处都有一个极点。(b) 对$f = 1$，在$\mu = 4\pi^2$处没有极点，因为$\int_0^1 \sin 2\pi x \, dx = 0$。
:::

::: check chk:ewk-fredholm
1. 对哪些$m \ge 1$，方程$-u'' - 4\pi^2 u = \sin m \pi x$在$H_0^1(0, 1)$中有解？
2. 设$U$有界，且$N = \{0\}$。那么$N^* = \{0\}$是否成立？
3. 证明@thm:ewk-fredholm的哪一步用到了$U$有界这一条件？
4. 证明：对每个$f \in L^2(0, 1)$，方程$-u'' + 3u' = f$在$H_0^1(0, 1)$中恰有一个解（提示：利用唯一性）。
:::
