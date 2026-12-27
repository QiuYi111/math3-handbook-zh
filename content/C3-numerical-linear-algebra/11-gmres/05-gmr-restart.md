---
title: 重启与短递推
---

GMRES 的第$k$步需要全部$k$个基向量，$k$步约需$2 n k^2$次运算。对于大型矩阵和缓慢的收敛来说，这太多了，所以实际中会重启。

::: definition def:gmr-restarted (重启的 GMRES)
**重启的 GMRES**，即 GMRES($m$)：从$x_0$出发运行$m$步 GMRES，用$x_m$替换$x_0$，然后重复。每$m$步形成一个循环。
:::

存储量为$m + 1$个向量，一个循环除$m$次乘积外约需$2 n m^2$次运算。残差仍不会增加，因为每个循环都从上一个迭代值开始。但每个循环都会丢掉前一个循环的 Krylov 空间，方法可能停滞。

::: proposition prop:gmr-stagnation (循环移位上的停滞)
设$S$为阶数为$n$的循环移位，其中$S e_j = e_{j + 1}$对应于$j < n$和$S e_n = e_1$，设$b = e_1$、$x_0 = 0$。则GMRES对$k < n$和$r_n = 0$有$r_k = e_1$。GMRES($m$)结合$m < n$时，$x_0$永不改变。
:::

::: proof
$\mathcal{K}_k(S, e_1)$由$e_1, \dots, e_k$张成，所以$S \mathcal{K}_k$由$e_2, \dots, e_{k + 1}$张成。当$k < n$时，该空间与$b = e_1$正交。所以最优的$S x$是 0，从而$x_k = 0$，且$r_k = e_1$。当$k = n$时，$S \mathcal{K}_n = \mathbb{R}^n$，且$r_n = 0$。GMRES($m$) 的一个循环以$x_m = 0$结束，所以下一个循环从同一点开始。
:::

$S$的所有特征值都是$n$次单位根。当$\deg p < n$时，$p$在$n$次单位根上的平均值为$p(0) = 1$，所以每个满足$k < n$的$p \in \mathcal{P}_k^0$都有$\max \lvert p(\lambda_i) \rvert \ge 1$。这里特征值界是精确的，而且$S$还是正规矩阵。

@fig:gmr-restart展示了一个典型情形。该矩阵是$-\Delta u + w (u_x + u_y)$在$30 \times 30$网格上的中心差分矩阵的$h^2$倍，$n = 900$。为使残差减少$10^{-6}$，完整 GMRES 需要 77 次乘积，GMRES(20) 需要 127 次，GMRES(10) 需要 189 次，GMRES(5) 需要 244 次。这些计数不含每个循环中形成新残差的那一次乘积。完整 GMRES 存储 78 个向量，GMRES(5) 存储 6 个。最佳的$m$要在存储和正交化与乘积之间权衡，取决于问题；有时较小的$m$反而更快。

::: figure fig:gmr-restart {fig=c3-gmr-restart width=0.85}
在$w = 5$下，$30 \times 30$网格的对流扩散矩阵上 GMRES($m$)（其中$m = 5, 10, 20$）与完整 GMRES 的对比，以$A$的乘积次数计。计数不含每个循环中形成新残差的那一次乘积。标签位于每条曲线达到$10^{-6}$的位置。
:::

## 完全正交化方法

选择$x_k \in x_0 + \mathcal{K}_k$的第二种方式是伽辽金条件$r_k \perp \mathcal{K}_k$。

::: definition def:gmr-fom (完全正交化方法)
当$H_k$可逆时，**完全正交化方法**（FOM）取$x_k = x_0 + V_k y_k$，其中 y_k 满足$H_k y_k = \beta e_1$。
:::

于是由@eq:gmr-residual得$V_k^{\mathsf T} r_k = \beta e_1 - H_k y_k = 0$。FOM 是共轭梯度法的 Arnoldi 类似方法，对于对称正定矩阵$A$，它就是共轭梯度法。其残差范数为$h_{k + 1, k} \lvert e_k^{\mathsf T} y_k \rvert$，它与 GMRES 通过@prop:gmr-givens-residual的余弦值相联系@saad2003：
$$ \lVert r_k^{\mathrm{F}} \rVert = \frac{\lVert r_k^{\mathrm{G}} \rVert}{\lvert c_k \rvert} , \qquad \lvert c_k \rvert = \Bigl( 1 - \frac{\lVert r_k^{\mathrm{G}} \rVert^2}{\lVert r_{k - 1}^{\mathrm{G}} \rVert^2} \Bigr)^{1/2} . $$ {#eq:gmr-fom}
当 GMRES 停滞时，$c_k = 0$，$H_k$奇异，FOM 没有迭代向量。当 GMRES 进展良好时，两者相近。因此，FOM 可以借助 GMRES 的旋转来运行，并观察$\lvert \gamma_{k + 1} / c_k \rvert$。

::: algorithm alg:gmr-fom (FOM（完全正交化方法）)
1. $r_0 \leftarrow b - A x_0$, $\gamma_1 \leftarrow \lVert r_0 \rVert$, $v_1 \leftarrow r_0 / \gamma_1$
2. 对于$k = 1, 2, \dots$
3. | @alg:gmr-gmres的第3至第5行
4. | 若$c_k \ne 0$且$\lvert \gamma_{k + 1} \rvert \le \mathrm{tol} \cdot \lVert b \rVert \, \lvert c_k \rvert$，跳出循环
5. 解$H_k y = \gamma_1 e_1$，解$x_k \leftarrow x_0 + V_k y$
:::

Go函数`FOM`返回残差范数$h_{k + 1, k} \lvert e_k^{\mathsf T} y_k \rvert$，测试`TestFOM`检查@eq:gmr-fom。

## 短递推

共轭梯度法使用三项递推，只存储少量向量，却是最优的。对每个矩阵都有这样的方法吗？Faber 和 Manteuffel 的回答是否定的@faber1984。设$d(A)$是$A$的最小多项式的次数，$A^{\dagger}$是$A$在$\mathbb{C}^n$上内积$\langle \cdot , \cdot \rangle$下的伴随。

::: theorem thm:gmr-faber-manteuffel (Faber 与 Manteuffel)
设$s \ge 0$。考虑在$x_0 + \mathcal{K}_k(A, r_0)$上最小化$\langle \cdot , \cdot \rangle$范数下误差的迭代序列。它们对每个$r_0$都满足一个含$s + 2$项的递推，当且仅当$d(A) \le s + 2$或$A^{\dagger} = q(A)$，其中$q$是次数不超过$s$的多项式。
:::

当$s = 1$时，第二个条件即$A^{\dagger} = \alpha A + \gamma I$。在欧几里得内积中，这意味着$A$是正规矩阵，且特征值在一条直线上，例如某个厄米矩阵的平移倍数。对于一般的非对称矩阵，必须做出选择：使用长递推的最优方法（如 GMRES），或没有最优性的短递推方法（如@sec:gmr-bicg中的方法）@liesen2013。

::: check chk:gmr-restart
1. 当$m < n$时，为什么 GMRES($m$) 在循环移位上从不移动？
2. 当GMRES停滞时，FOM会发生什么？
3. 对于非正规矩阵，Faber-Manteuffel 定理说明什么？
:::
