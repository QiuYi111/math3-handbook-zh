---
title: 解析数据
---

对于系数为解析函数的常微分方程，初值给出了解的幂级数。柯西-科瓦列夫斯卡娅定理在非特征曲面上也实现这一点。

## 多复变函数

设$\Omega \subseteq \mathbb{C}^n$为开集。我们称$v \colon \Omega \to \mathbb{C}$是全纯的，如果它连续，并且当其他变量固定时，它是关于每个变量$x_j$的全纯函数。在$\mathbb{R}^n$中$0$附近的实解析函数可延拓为在$\mathbb{C}^n$中$0$附近的全纯函数，因为它的幂级数在那里收敛。对于$r > 0$，令
$$ P_r = \{ x \in \mathbb{C}^n : |x_j| < r \text{ for } j = 1, \dots, n \} , \qquad \lVert v \rVert_r = \sup_{x \in P_r} \max_i |v_i(x)| $$
对于$v \colon P_r \to \mathbb{C}^N$。设$A$是$N \times N$的矩阵函数，令$\lVert A \rVert_r = \sup_{x \in P_r} \max_i \sum_l |A_{il}(x)|$。则$\lVert Av \rVert_r \le \lVert A \rVert_r \lVert v \rVert_r$。

::: lemma lem:pcl-loss (导数花费了半径的一部分) {lean="none: this library has it only in one complex variable, not on a polydisc"}
设$v \colon P_r \to \mathbb{C}^N$全纯，且设$0 < \varepsilon < r$。则每个$v_{x_j}$在$P_r$上全纯。若$\lVert v \rVert_r < \infty$，则$\lVert v_{x_j} \rVert_{r - \varepsilon} \le \frac{1}{\varepsilon} \lVert v \rVert_r$。
:::

::: proof
先证明这个估计。设$\lVert v \rVert_r < \infty$、$x \in P_{r - \varepsilon}$和$0 < \rho < \varepsilon$。对每个分量$v_i$，把它只看作变量$x_j$的函数，它在包含以$x_j$为圆心、半径为$\rho$的闭圆盘的开集上全纯。柯西估计（@thm:cif-estimates）给出$|\partial_{x_j} v_i(x)| \le \lVert v \rVert_r / \rho$。令$\rho \to \varepsilon$。再证第一个结论。设$x$接近点$x^0 \in P_r$。由@thm:cif-derivative-formula，取以$x^0_j$为圆心的固定小圆周$\Gamma$，
$$ v_{x_j}(x) = \frac{1}{2\pi i} \oint_\Gamma \frac{v(x_1, \dots, \zeta, \dots, x_n)}{(\zeta - x_j)^2} \, d\zeta , $$
其中把$j$换成$\zeta$。被积函数关于$(\zeta, x)$连续，关于每个$x_l$全纯。所以积分关于$x$连续，并且由@prop:cif-integral-holomorphic知它关于每个$x_l$全纯。
:::

## 定理

设 $R > 0$。设 $A_1, \dots, A_n$ 和 $B$ 为元素是定义在 $P_R$ 上的有界全纯函数的 $N \times N$ 阶矩阵。设
$$ Lv = \sum_{j=1}^{n} A_j(x) v_{x_j} + B(x) v . $$ {#eq:pcl-operator}

::: theorem thm:pcl-kovalevskaya (柯西-科瓦列夫斯卡娅，线性系统) {lean="none: Mathlib has no Cauchy-Kovalevskaya theorem and no majorant method for power series in several variables"}
设$u_0 \colon P_R \to \mathbb{C}^N$全纯且有界，设$0 < \delta < R$，并设
$$ C = \sum_{j=1}^{n} \lVert A_j \rVert_R + \delta \lVert B \rVert_R , \qquad T = \frac{\delta}{eC} \quad (T = \infty \text{ if } C = 0) . $$

1. 这个级数
$$ u(t, x) = \sum_{k=0}^{\infty} \frac{t^k}{k!} L^k u_0(x) $$ {#eq:pcl-exponential-series}
若$T' < T$，则它对$|t| < T$、$x \in P_{R - \delta}$收敛，并在$|t| \le T'$上一致收敛。其和在$(t, x)$内全纯，满足$|u_i(t, x)| \le \frac{\lVert u_0 \rVert_R}{1 - |t|/T}$，并且
$$ u_t = Lu , \qquad u(0, x) = u_0(x) . $$ {#eq:pcl-system}
2. 设$w$对$|t| < T_1$、$x \in P_{r}$全纯，其中$r \le R - \delta$，并设$w$在该处满足@eq:pcl-system。则$w = u$对$|t| < \min(T, T_1)$、$x \in P_r$成立。
:::

这是线性系统情形下的**柯西-科瓦列夫斯卡娅定理**。对于矩阵 $L$，级数为 $e^{tL} u_0$，且它总是收敛的。其中 $L$包含导数，而 @fig:pcl-radius展示了证明中如何处理这些导数。

::: figure fig:pcl-radius {fig=n9-pcl-radius width=0.85}
对于$k = 5$，证明中半径的损失。每次使用$L$都会进入一个更小的多圆盘。$k$步中的每一步长度为$\delta/k$，并把半径从$R$缩小到$R - \delta$。
:::

::: proof
该方案分四步。第1步给出一次使用$L$的界。第2步把损失$\delta$分摊到$k$步上，从而给出$L^k u_0$的界。第3步对级数求和。第4步证明唯一性。

第一步：设$v$在$P_r$上全纯且有界，满足$r \le R$，且设$0 < \varepsilon < r$。由@lem:pcl-loss知，$Lv$在$P_r$上全纯，且
$$ \lVert Lv \rVert_{r - \varepsilon} \le \Big( \frac{1}{\varepsilon} \sum_j \lVert A_j \rVert_R + \lVert B \rVert_R \Big) \lVert v \rVert_r . $$

第2步。固定$k \ge 1$，令$\varepsilon = \delta/k$。由于$\varepsilon \lVert B \rVert_R \le \delta \lVert B \rVert_R$，第1步中的因子至多为$C/\varepsilon = Ck/\delta$。对$i = 0, \dots, k$，令$r_i = R - i\delta/k$。函数$L^i u_0$在$P_R$上全纯。在第1步中取$v = L^i u_0$、$r = r_i$，得
$$ \lVert L^{i+1} u_0 \rVert_{r_{i+1}} \le \frac{Ck}{\delta} \lVert L^i u_0 \rVert_{r_i} , \qquad i = 0, \dots, k - 1 . $$
由前面的不等式，$L^i u_0$在$P_{r_i}$上有界。经过$k$步后
$$ \lVert L^k u_0 \rVert_{R - \delta} \le \Big( \frac{Ck}{\delta} \Big)^k \lVert u_0 \rVert_R . $$ {#eq:pcl-power-bound}

第3步。级数$e^k = \sum_m k^m/m!$的一项为$k^k/k!$，因此$k^k \le e^k k!$。利用@eq:pcl-power-bound，对$x \in P_{R - \delta}$，
$$ \Big| \frac{t^k}{k!} (L^k u_0)_i(x) \Big| \le \frac{|t|^k}{k!} \cdot \frac{C^k e^k k!}{\delta^k} \lVert u_0 \rVert_R = \Big( \frac{|t|}{T} \Big)^k \lVert u_0 \rVert_R . $$ {#eq:pcl-term-bound}
这也适用于$k = 0$。对$|t| \le T' < T$，该级数有一个收敛的几何级数作为优级数。因此它一致收敛，其和连续，并满足第1部分中的界。由@cor:cif-series可知，其和在$t$内以及每个$x_j$内全纯，并且可以逐项求导。$t$处的导数为
$$ u_t = \sum_{k=1}^{\infty} \frac{t^{k-1}}{(k-1)!} L^k u_0 = \sum_{k=0}^{\infty} \frac{t^k}{k!} L (L^k u_0) = L u . $$
在最后一个等式中，我们把$L$从求和中提出。这是允许的，因为$L$中只含关于$x_j$的一阶导数以及与$x$的函数的乘积。在$t = 0$处，其和为$u_0$。

第4步。设$w$如第2部分所述。由@lem:pcl-loss可知，$w$的所有导数都全纯，因此它们连续，且求导次序无关紧要。$L$的系数不含$t$。所以$\partial_t (Lw) = L(\partial_t w)$，由归纳法得$\partial_t^k w = L^k w$。在$t = 0$处，这等于$\partial_t^k w(0, x) = L^k u_0(x)$。因此，对固定的$x$，$t$的函数$w$和$u$在$0$处有相同的泰勒级数，由@thm:cif-analytic可知它们在$|t| < \min(T, T_1)$内相等。
:::

通过平移，可以在任意点$x^0$附近得到该定理。若系数和$u_0$在$x$为实数时取实数值，则所有$L^k u_0$也是如此，且$u$在$t$为实数时取实数值。因此，$\mathbb{R}^n$中一点附近的实解析数据，会给出该点附近的实解析解。

::: example ex:pcl-laplace-system (拉普拉斯方程作为一个系统)
设$p = u_x$、$q = u_y$，其中$u(x, y)$是调和函数，并让$y$扮演$t$的角色。则$p_y = q_x$、$q_y = -p_x$。因此$w = (p, q)$满足$w_y = A w_x$，其中$A = \begin{bmatrix} 0 & 1 \\ -1 & 0 \end{bmatrix}$。这里$\lVert A \rVert = 1$、$B = 0$，故对每个$\delta$都有$C = 1$。若数据在$|x| < R$上全纯且有界，则解在$|x| < R - \delta$、$|y| < \delta/e$中存在。这与@prop:pcl-hadamard并不矛盾。该定理的界用的是$\mathbb{C}$中的圆盘$|x| < R$；在那里，哈达玛的数据很大：$|\sin nx|$在$x = iR$附近接近$\frac12 e^{nR}$。
:::

## 更一般的方程

::: remark rem:pcl-time-dependent (依赖$t$的系数，以及右端项)
设系数为全纯函数$A_j(t, x)$、$B(t, x)$。再引入一个变量$s$，求解
$$ W_t = -W_s + \sum_j A_j(s, x) W_{x_j} + B(s, x) W , \qquad W(0, s, x) = u_0(x) . $$
其系数不含$t$。则$u(t, x) = W(t, t, x)$满足$u_t = W_t + W_s = \sum_j A_j(t, x) u_{x_j} + B(t, x) u$、$u(0, x) = u_0(x)$。右端项$f(t, x)$需要再引入一个未知函数：将它写成$f \cdot u_{N+1}$，满足方程$\partial_t u_{N+1} = 0$和数据$u_{N+1} = 1$。
:::

::: corollary cor:pcl-second-order (二阶方程) {lean="none: follows from the Cauchy-Kovalevskaya theorem, which Mathlib does not have"}
设$a_{ij}$、$b_i$、$e_i$、$d$、$g$为在$P_R$上的有界全纯函数，设$u_0$、$u_1$在$P_R$上全纯，且$u_0$、$\nabla u_0$、$u_1$有界。则对每个$r < R$，存在一个$T > 0$，使得该问题
$$ u_{tt} = \sum_{i,j} a_{ij} u_{x_i x_j} + \sum_i e_i u_{t x_i} + \sum_i b_i u_{x_i} + d u_t + g u , \qquad u(0, x) = u_0 , \ u_t(0, x) = u_1 $$ {#eq:pcl-ck-second}
对$|t| < T$、$x \in P_r$有且仅有一个全纯解。
:::

::: proof
设$q = u_t$、$p_i = u_{x_i}$。方程@eq:pcl-ck-second的解，可导出如下方程组的解
$$ u_t = q , \qquad (p_i)_t = q_{x_i} , \qquad q_t = \sum_{i,j} a_{ij} (p_i)_{x_j} + \sum_i e_i q_{x_i} + \sum_i b_i p_i + d q + g u $$ {#eq:pcl-first-order-system}
其数据为$u_0$、$\partial_{x_i} u_0$、$u_1$。该方程组具有形式@eq:pcl-system，其中$N = n + 2$，所以由@thm:pcl-kovalevskaya（取$\delta = R - r$）可知，它恰有一个全纯解。因此@eq:pcl-ck-second至多有一个解。反之，设$(u, p, q)$满足该方程组。则$(p_i - u_{x_i})_t = q_{x_i} - q_{x_i} = 0$，在$t = 0$处有$p_i = u_{x_i}$，所以对所有$t$都有$p_i = u_{x_i}$。把这二者与$q = u_t$一起代入最后一个方程，便得@eq:pcl-ck-second。
:::

阶数为$2$的方程可以解出$u_{tt}$，当且仅当$u_{tt}$的系数不为$0$，即曲面$t = 0$不是特征曲面。同样的方法适用于阶数$m$。非特征的解析曲面经解析变量替换可变为平面。

::: remark rem:pcl-nonlinear (非线性定理)
设$F(t, x, u, p_1, \dots, p_n)$在$(0, 0, u_0(0), \nabla u_0(0))$附近实解析，设$u_0$在$0$附近实解析。则系统$u_t = F(t, x, u, u_{x_1}, \dots, u_{x_n})$在$u(0, x) = u_0(x)$下，在$(0, 0)$附近有且仅有一个实解析解。证明的做法是把幂级数与一个系数更大的更简单问题的级数作比较。证明见@evans2010第4.6节和@john1982第3章，@exr:pcl-majorants处理线性情形。
:::

::: check chk:pcl-kovalevskaya
1. 对于$u_t = 3u_x$与$n = N = 1$及$\delta = 1$，求$C$和$T$。
2. 证明中哪里用到了$L$只含关于$x$的$1$阶导数这一点？
3. 热方程$u_t = u_{xx}$能否在$x = 0$附近求解，数据是$u(0, t)$和$u_x(0, t)$在$x = 0$上的解析函数？
:::
