---
title: 再次看能量空间
---

## 一个空间的两个名称

N9 在 $V(U)$ 的能量空间 @def:psv-energy 中解决了狄利克雷问题，并预告了更好的描述。下面就是这个描述。

::: proposition prop:esb-energy-space (能量空间)
对每个开集 $U$，都有 $V(U) = H_0^1(U)$，且 N9（能量空间）的梯度就是弱梯度。
:::

::: proof
设 $u \in V(U)$，测试函数 $v_j \to u$ 和 $\partial_i v_j \to g_i$ 都在 $L^2(U)$ 中。由 @thm:esb-complete 证明的第二步，$g_i$ 是弱导数 $\partial_i u$。所以 $v_j \to u$ 在 $H^1(U)$ 中成立，且 $u \in H_0^1(U)$。反过来，在 $H^1(U)$ 中收敛，意味着函数本身及其一阶导数都在 $L^2(U)$ 中收敛。
:::

从现在起，我们记作 $H_0^1(U)$。N9 关于 $V(U)$ 的所有结果对它都成立。特别地，对任意有界 $U$，积分 $\int_U |\nabla u|^2 \, dx$ 是一个范数的平方，这个范数与 $H^1(U)$ 的范数等价（@prop:psv-poincare）。

## 切割与比较

::: proposition prop:esb-zero-rules (零边界值的规则)
设 $1 \le p < \infty$。

1. 若$u_j \to u$在$W^{1,p}(U)$中，则$(u_j)_+ \to u_+$在$W^{1,p}(U)$中。
2. 若$u \in W_0^{1,p}(U)$，则$u_+$、$u_-$和$|u|$属于$W_0^{1,p}(U)$，$(u - k)_+$和$\min(u, k)$也属于$k \ge 0$。
3. 若$0 \le v \le u$几乎处处成立，且$v \in W^{1,p}(U)$与$u \in W_0^{1,p}(U)$，则$v \in W_0^{1,p}(U)$。
:::

::: proof
*第一部分.* 只需让每个子列都有一个子列这样收敛即可。因此可以假设$u_j \to u$几乎处处成立。由于$|s_+ - t_+| \le |s - t|$，函数在$L^p(U)$中收敛。对于梯度，由@lem:esb-truncation可得
$$ \nabla (u_j)_+ - \nabla u_+ = \mathbf{1}_{\{u_j > 0\}} (\nabla u_j - \nabla u) + \big( \mathbf{1}_{\{u_j > 0\}} - \mathbf{1}_{\{u > 0\}} \big) \nabla u . $$
第一项在$L^p(U)$中趋于$0$。第二项至多为$|\nabla u|$。它在$u \ne 0$处趋于$0$，并且在$\{ u = 0 \}$上几乎处处为$0$，因为在那里$\nabla u = 0$。由控制收敛定理，证明完成。

*第二部分.* 设$\varphi_j$为测试函数，且$\varphi_j \to u$。则由第一部分，$(\varphi_j)_+ \to u_+$；由@prop:esb-local-approximation，$(\varphi_j)_+ \in W_0^{1,p}(U)$，因为它在紧集之外是$0$。所以$u_+ \in W_0^{1,p}(U)$，$u_- = (-u)_+$和$|u| = u_+ + u_-$也同样成立。函数$(\varphi_j - k)_+$在$\varphi_j$的支集之外也是$0$，并且收敛到$(u - k)_+$。梯度的收敛与第一部分相同，只是把$0$换成$k$。最后，$\min(u, k) = u - (u - k)_+$。

*第三部分.* 取测试函数 $\varphi_j \to u$，令 $w_j = \min(v, (\varphi_j)_+) = v - (v - (\varphi_j)_+)_+$。每个 $w_j$ 都属于 $W^{1,p}(U)$，且在紧集外是 $0$，所以 $w_j \in W_0^{1,p}(U)$。由第一部分，$w_j \to v - (v - u)_+ = v$。
:::

这些规则让我们能在任意开集的边界上比较两个函数。对$u, v \in W^{1,p}(U)$，如果$(u - v)_+ \in W_0^{1,p}(U)$，我们就说$u \le v$在$\partial U$上成立。对利普希茨域，由@thm:esb-trace-kernel和@exr:esb-max，这表示$Tu \le Tv$在$\partial U$上几乎处处成立。第五章在不存在迹算子的域中使用这个定义。

## 在边界上为零的连续函数

@prop:psv-classical 曾证明：对 $C^2$ 类的函数，只要边界上的值 $0$，它们就属于能量空间。截断引理对所有函数、所有有界开集都给出了这一结论。

::: proposition prop:esb-zero-boundary (在每个边界点处值为零)
设 $U$ 有界且为开集，并设 $1 \le p < \infty$。若 $u \in W^{1,p}(U)$ 在 $\bar U$ 上连续，且 $u = 0$ 在 $\partial U$ 上成立，则 $u \in W_0^{1,p}(U)$。
:::

::: proof
设 $\varepsilon > 0$。集合 $K = \{ x \in \bar U : u(x) \ge \varepsilon \}$ 是紧集，且不与 $\partial U$ 相交。函数 $(u - \varepsilon)_+$ 在 $K$ 之外是 $0$，所以由 @prop:esb-local-approximation 可知它属于 $W_0^{1,p}(U)$。设 $\varepsilon \to 0$。那么 $(u - \varepsilon)_+ \to u_+$ 一致成立，且它的梯度 $\mathbf{1}_{\{u > \varepsilon\}} \nabla u$ 由控制收敛定理在 $L^p(U)$ 中收敛到 $\mathbf{1}_{\{u > 0\}} \nabla u = \nabla u_+$。所以 $u_+ \in W_0^{1,p}(U)$。对 $-u$ 作同样的证明可得 $u_-$，从而 $u = u_+ - u_-$。
:::

::: example ex:esb-distance (到边界的距离)
设 $U$ 为任意有界开集，$d(x)$ 为 $x$ 到 $\partial U$ 的距离。那么 $|d(x) - d(y)| \le |x - y|$，所以 $|\nabla d| \le 1$ 几乎处处成立，且 $d = 0$ 在 $\partial U$ 上成立。由 @prop:esb-zero-boundary，对所有 $p < \infty$，无论边界多么不规则，都有 $d \in W_0^{1,p}(U)$。所以 $H_0^1(U)$ 中总有在整个 $U$ 上都为正的函数。
:::

::: pitfall pit:esb-point (逆命题不成立)
取 $U = B_1 \setminus \{0\}$ 作为 $\mathbb{R}^n$ 的子集，其中 $n \ge 2$。点 $0$ 属于 $\partial U$。取 $\varphi \in C_c^\infty(B_1)$，满足 $\varphi(0) = 1$。那么 $\varphi \in H_0^1(U)$，尽管 $\varphi$ 在边界点 （@exr:esb-point-capacity）处等于 $1$。空间 $H_0^1$ 看不到单个点。在利普希茨域中，这种情况不会发生：由 @thm:esb-trace-kernel，$H_0^1(U)$ 中在 $\bar U$ 上连续的函数，在每个边界点处都等于 $0$。
:::

::: check chk:esb-energy-space
1. $1 - |x|$是否在$H_0^1(B_1)$中？是否在$\sqrt{1 - |x|}$中？
2. 设 $u \in H_0^1(U)$，且 $u \ge 0$。证明存在 $\varphi_j \ge 0$ 属于 $C_c^\infty(U)$，使得 $\varphi_j \to u$ 在 $H^1(U)$ 中成立。
3. 在 $1$ 维时，设 $U = (-1, 1) \setminus \{0\}$。函数 $1 - |x|$ 属于 $H_0^1(U)$ 吗？
:::
