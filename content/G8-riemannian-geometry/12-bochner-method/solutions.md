---
title: 答案与解法
---

## 自我检测

::: answer chk:boch-opening
1. 对于$x^2 \, dy$：$\delta\omega = -\partial_y(x^2) = 0$和$\Delta_H\omega = -2 \, dy$。对于$x^2 \, dx$：$\delta\omega = -2x$和$\Delta_H\omega = -2 \, dx$。两者也都由下述规则得出：$\Delta_H$对系数的作用为$-\Delta$。
2. $\sqrt2$，因为$dx \wedge dy$和$dy \wedge dz$是标准正交的。
3. 证明需要$\int_M \operatorname{div} X \, dV_g = 0$。在$\mathbb{R}$上取$\alpha = f$和$\beta = dx$，其中函数$f$从$0$变到$1$。于是$(df, dx) = 1$，但$\delta \, dx = 0$。
:::

::: answer chk:boch-harmonic
1. 在维数$1$中，每个微分形式都是闭的。微分形式$u \, dx$是余闭的，如果它在单位向量场上的值$\frac{u}{a}$为常数。因此$\omega = \frac{a \, dx}{\int_0^1 a(s) \, ds}$，其积分为$1$。
2. 是的，因为$d$、$\nabla$以及标准正交标架分别变为$d$、$\nabla$以及标准正交标架。在第二种情况下，$\varphi$同伦于恒等映射，所以$\varphi^*\omega$和$\omega$属于同一类。由@prop:boch-shortest得$\varphi^*\omega = \omega$。
3. 对于$\sigma^*\tilde{\omega} = \tilde{\omega}$：两个形式都是调和的，且属于同一类。
:::

::: answer chk:boch-weitzenbock
1. $\nabla f = x$和$\operatorname{Hess} f = g$。左边是$\frac12 \Delta |x|^2 = n$。右边$|g|^2 = n$，$\Delta f = n$为常数，且$\operatorname{Ric} = 0$。
2. $\operatorname{Ric} = -g$，所以$\Delta_H\omega = \nabla^*\nabla\omega - \omega$。对于调和形式$\nabla^*\nabla\omega = \omega$，所以它不是平行的，除非$\omega = 0$。
3. 在@eq:boch-formula中，左边是$0$。所以$0 = |\nabla\omega|^2 + \operatorname{Ric}(\omega^\sharp, \omega^\sharp)$，且两项均为$0$。这里$M$不必是紧的。
:::

::: answer chk:boch-bochner
1. 不。由$b_1(T^3) = 3 = n$，根据@thm:boch-bochner的第3部分，度量是平坦的。
2. 不。对于$3$维的紧致连通可定向$M$，若$\operatorname{Ric} \ge 0$，则数$b_1$为$0$、$1$或$3$。
3. $\frac12 \Delta|\omega|^2$的积分不为$0$，而且它不一定存在。例如$x \, dy + y \, dx = d(xy)$是调和的，但不是平行的。
:::

::: answer chk:boch-killing
1. 由@thm:boch-killing，$X$是平行的，所以它的长度$|X| \ne 0$恒定，且没有零点。
2. $\frac12 \Delta|X|^2$的积分，因为$\mathbb{H}^n$不是紧的。在紧致商空间上，函数$|X|^2$会取到最大值。
3. 不。这种作用流的流是一个基灵场$X \ne 0$的流。若$X_p = 0$，则由@prop:boch-killing-number得$(\nabla X)_p \ne 0$。平面上非$0$的斜对称映射可逆，且行列式为正。所以$p$是孤立零点，指数为$1$。指数之和为$\ge 0$，但$\chi(\Sigma_2) = -2$。
:::

::: answer chk:boch-eigenvalue
1. 在@eq:boch-lichnerowicz中我们除以$n - 1$。对于$n = 1$，该不等式成为$0 \ge 0$。半径为$R$的圆有$\operatorname{Ric} = 0$和$\lambda_1 = 1/R^2$，后者可以是任意正数。
2. 由@lem:boch-spectrum，两个因子的函数之积就足够了。特征值是$\frac{m^2}{R^2} + l(l+1)$，所以$\lambda_1 = \min(\frac{1}{R^2}, 2)$，当$R \to \infty$时趋于$0$。里奇曲率在圆的方向上为$0$，所以不允许$k > 0$。
3. 函数$f(x) = \langle a, x \rangle$满足$a \in \mathbb{R}^{n+1}$。事实上，$f$沿从点$p$出发的每条测地线满足$u'' = -u$。所以它由$f(p)$和$df_p$决定，解空间的维数至多为$n + 1$。
:::

::: answer chk:boch-forms
1. 它是$0$。斜对称映射$\Xi$的迹为$0$，所以对每个$n$-形式$\omega$都有$\Xi\omega = 0$。
2. 对第一因子的单位向量$e_1, e_2$和第二因子的单位向量$e_3, e_4$，$\hat{R}$在$e_1 \wedge e_2$和$e_3 \wedge e_4$上为$1$，在它们的正交补上为$0$。所以$\hat{R} \ge 0$，调和形式是平行的，并满足$(e_1 \wedge e_2)\omega = (e_3 \wedge e_4)\omega = 0$。只有$a \, e^1 \wedge e^2 + b \, e^3 \wedge e^4$具有这一性质。所以调和$2$-形式是$a \, \omega_1 + b \, \omega_2$，其中$\omega_1, \omega_2$是两个因子的面积形式，$a, b$是常数。其维数为$2$，上界为$\binom42 = 6$。
3. 不。圆上的形式$d\theta$是闭的但不恰当，所以$b_1 \ne 0$。
:::

::: answer chk:boch-computing
1. $u' = -\frac{\sinh t}{\cosh^2 t}$和$u'' = \frac{1}{\cosh t} - \frac{2}{\cosh^3 t} = \big( 1 - \frac{2}{\cosh^2 t} \big) u$。对$m = 1$和$\lambda = 2$，这是$(m^2 - \lambda A^2) u$。
2. $u = \tanh t$，高度为$z$。它的二阶导数是$-\frac{2 \tanh t}{\cosh^2 t} = -2A^2u$。
3. 仅当$a = b = 0$时。函数$\omega_0 + df$沿闭水平线的积分为$a$，沿闭竖直线的积分为$b$。
:::

## 练习题

::: solution exr:boch-divergence
由@eq:boch-codifferential和@eq:boch-nabla-form得$\delta\omega = -\sum_i (\nabla_{e_i}\omega)(e_i)$。由于$\nabla g = 0$，有$(\nabla_Y \omega)(Z) = \langle \nabla_Y X, Z \rangle$。所以$\delta\omega = -\sum_i \langle \nabla_{e_i} X, e_i \rangle = -\operatorname{div} X$。在图中$X^i = \sum_j g^{ij}\omega_j$，且由@prop:lcc-divergence
$$ \delta\omega = -\frac{1}{\sqrt{\det g}} \sum_{i,j} \partial_i \big( \sqrt{\det g} \; g^{ij} \omega_j \big) . $$
:::

::: solution exr:boch-circle-sphere
里奇曲率在圆方向上为$0$，在球面上为$1$，混合项为$0$。所以$\operatorname{Ric} \ge 0$。由@thm:boch-bochner的证明，调和$1$-形式$\omega$是平行的，且$\operatorname{Ric}(\omega^\sharp, \omega^\sharp) = 0$。所以$\omega^\sharp$在每一点与圆相切，且$\omega = c \, d\theta$。其长度恒定，所以$c$为常数。反之，$d\theta$是平行的，因而是调和的。调和$1$-形式是形式$c \, d\theta$，其中$c \in \mathbb{R}$。
:::

::: solution exr:boch-sphere-radius
$K = \frac{1}{r^2}$，所以$\operatorname{Ric} = \frac{n-1}{r^2} g$和$k = \frac{1}{r^2}$。上界为$\frac{n}{r^2}$。若度量乘以$r^2$，则$\Delta$乘以$r^{-2}$。所以由@ex:boch-sphere-spectrum得$\lambda_1 = \frac{n}{r^2}$，且达到上界。
:::

::: solution exr:boch-flat-killing
这里$\operatorname{Ric} = 0$。由@thm:boch-killing，每个基灵场都是平行的，所以它提升到$\mathbb{R}^n$上是常向量场。反之，每个常向量场下降到环面上，并且是平行的，因而是基灵场。所以该空间的维数为$n$。它仅在$n = 1$时等于$\frac12 n(n+1)$。
:::

::: solution exr:boch-star
在$k$-形式上，$\star\star = (-1)^{k(n-k)}$。将$\star$用于@eq:boch-star。形式$d\star\omega$的次数为$n - k + 1$，所以
$$ \star\delta\omega = (-1)^{n(k+1)+1+(n-k+1)(k-1)} \, d\star\omega = (-1)^k \, d\star\omega . $$
事实上$(n-k+1)(k-1) = n(k-1) - (k-1)^2$，指数为$2nk + 1 - (k-1)^2$，它与$k$同奇偶。把$\star\omega$放在@eq:boch-star中$\omega$的位置。次数为$n - k$，且
$$ \delta\star\omega = (-1)^{n(n-k+1)+1+k(n-k)} \star d\omega = (-1)^{k+1} \star d\omega . $$
这里的指数是$n(n+1) + 1 - k^2$。用两条规则得$\star \, d\delta\omega = (-1)^{k} \, \delta\star\delta\omega = \delta d\star\omega$，因为$\delta\omega$的次数为$k - 1$。同样有$\star \, \delta d\omega = (-1)^{k+1} \, d \star d\omega = d\delta\star\omega$。和为$\star\Delta_H = \Delta_H\star$。

所以$\star$是从$\mathcal{H}^k(M)$到$\mathcal{H}^{n-k}(M)$的同构。对紧致$M$，两个维数相等，且由@thm:boch-hodge得$b_k = b_{n-k}$。
:::

::: solution exr:boch-product-tori
设$x^i$是$S$的平坦坐标，$y^j$是$T$的平坦坐标。乘积$S \times T$是平坦环面，坐标为$(x, y)$。由@ex:boch-torus，调和$k$-形式是形式$dx^I \wedge dy^J$的常系数和，其中$|I| + |J| = k$。形式$dx^I$在$S$上是调和的，而$dy^J$在$T$上是调和的。数这些形式，得到
$$ b_k(S \times T) = \sum_{i=0}^{k} b_i(S) \, b_{k-i}(T) . $$
:::

::: solution exr:boch-normal
记$f_i = \partial_i f$等，并在$p$处计算。由于在$p$处有$\partial_l g^{ij} = 0$，每个函数$h$在该处满足$\Delta h = \sum_l \partial_l^2 h$。所以
$$ \tfrac12 \Delta |\nabla f|^2 = \tfrac12 \sum_l \partial_l^2 \Big( \sum_{i,m} g^{im} f_i f_m \Big) = \sum_{i,l} f_{il}^2 + \sum_{i,l} f_i f_{ill} + \tfrac12 \sum_{i,m,l} (\partial_l^2 g^{im}) f_i f_m . $$
第一个和是$|\operatorname{Hess} f|^2$。由$\Delta f = \sum g^{lm} \big( f_{lm} - \sum_k \Gamma^k_{lm} f_k \big)$得$\partial_i \Delta f = \sum_l f_{lli} - \sum_{l,m} (\partial_i \Gamma^m_{ll}) f_m$。所以
$$ \tfrac12 \Delta |\nabla f|^2 = |\operatorname{Hess} f|^2 + \langle \nabla f, \nabla \Delta f \rangle + \sum_{i,m} f_i f_m \sum_l \Big( \tfrac12 \partial_l^2 g^{im} + \partial_i \Gamma^m_{ll} \Big) . $$
在$p$处有$\partial_l^2 g^{im} = -\partial_l^2 g_{im}$和$\partial_i \Gamma^m_{ll} = \partial_i\partial_l g_{lm} - \frac12 \partial_i\partial_m g_{ll}$。取最后一个括号与交换$i$和$m$后所得括号的平均值。它是
$$ -\tfrac12 \sum_l \big( \partial_l^2 g_{im} + \partial_i\partial_m g_{ll} - \partial_i\partial_l g_{lm} - \partial_m\partial_l g_{li} \big) = \operatorname{Ric}_{im} , $$
因为$\operatorname{Ric}_{im} = \sum_l (\partial_l \Gamma^l_{im} - \partial_i \Gamma^l_{lm})$在$p$处成立，其中两个$\Gamma$的乘积为$0$。
:::

::: solution exr:boch-bi-invariant
设$\omega$是双不变的$k$-形式。由于$\nu(ax) = \nu(x) a^{-1}$，映射$\nu$交换左平移和右平移。所以$\nu^*\omega$也是双不变的。$\nu$在$1$处的导数为$-1$，所以在$1$处有$\nu^*\omega = (-1)^k\omega$，并且由不变性处处成立。

形式$d\omega$是次数为$k + 1$的双不变形式。所以$(-1)^{k+1} d\omega = \nu^* d\omega = d\nu^*\omega = (-1)^k d\omega$，且$d\omega = 0$。

平移是等距。因此$\nu$也是等距，因为$\nu(ax) = \nu(x)a^{-1}$把该结论移到点$1$，那里导数为$-1$。等距与$\delta$可交换。所以$\delta\omega$是次数为$k - 1$的双不变形式，同样的计算得$\delta\omega = 0$。因此$\omega$是调和的。
:::

::: solution exr:boch-parallel
若$\nabla\omega = 0$，则$d\omega = 0$由@lem:boch-d和$\delta\omega = 0$定义得出。所以$\Delta_H\omega = 0$。

在$\mathbb{R}^2$上取$x \, dy + y \, dx = d(xy)$。它是闭的且余闭的，且其系数不是常数。

在$\Sigma_2$上取任意度量，$b_1 = 4$。所以由@thm:boch-hodge，存在非零的调和$1$-形式$\omega \ne 0$。由12.1节，它有一个零点。有零点的平行形式为$0$，所以$\omega$不平行。
:::

::: solution exr:boch-low-dimension
1. 有$n - 1$个独立的调和$1$-形式，它们彼此平行。因此有$n - 1$个平行的场$Z_i$，在每个点处都是标准正交的。设$e$是在某点处与它们正交的单位向量。则$R(x, y)Z_i = 0$，从而$\langle R(x, y)e, Z_i \rangle = 0$，且$\langle R(x, y)e, e \rangle = 0$。所以$R = 0$。若$M$可定向，则$n - 1$个形式的乘积的星算子将是另一个与它们正交的平行$1$-形式。这将给出$b_1 = n$。所以$M$不可定向。当$n = 2$时，由@prop:scc-flat-surfaces知它是克莱因瓶，且由@exr:drc-klein知$b_1 = 1$正确。当$n = 3$时，取$K \times S^1$，赋予乘积度量。克莱因瓶的$dx$和$d\theta$是平行的，所以$b_1 \ge 2$。该流形不可定向，因此它不是平坦环面，且$b_1 = 2$。

2. 由@thm:rcur-gauss-bonnet可知，对于$M$或其定向覆盖空间，$\chi(M) \ge 0$。由@thm:cw-classification知$M$是$S^2$、$\mathbb{R}P^2$、环面或者克莱因瓶。它们的贝蒂数$b_1$为$0, 0, 2, 1$。所以$S^2$和$\mathbb{R}P^2$都会出现，而且它们可以由圆度量得到。

3. 设$\omega$是长度为$1$的调和形式，且$X = \omega^\sharp$。$\omega$在闭路上的积分构成群$\mathbb{R}$的子群$P$。群$\pi_1(M)$有限生成，且$b_1(M) = 1$。因此所有同态$\pi_1(M) \to \mathbb{R}$都是某个像为$\mathbb{Z}$的同态的整数倍。故$P = c\mathbb{Z}$，且$c > 0$，因为$\omega$不是恰当形式：紧流形上的函数必有临界点。所以$h(x) = \int_p^x \omega$是映射$h \colon M \to \mathbb{R}/c\mathbb{Z}$，且$dh = \omega$。

    场$X$是平行的，因此它的流$\varphi_t$由等距变换组成，且$h(\varphi_t(x)) = h(x) + t$。设$F = h^{-1}(0)$。这是紧致曲面，与$X$正交。映射$\Phi \colon \mathbb{R} \times F \to M$$\Phi(t, x) = \varphi_t(x)$是满射。对于乘积度量，它是局部等距，因为$X$是与所有$\varphi_t(F)$正交的单位场。我们得到$\Phi(t, x) = \Phi(t', x')$，当且仅当存在整数$m$使$t' = t + mc$且$x' = \varphi_{-mc}(x)$。所以$M$是模$(t, x) \mapsto (t + c, \varphi(x))$的商空间，且$\varphi = \varphi_{-c}|_F$。若$F$有$m > 1$个连通分支，则$\varphi$会在这些分支上构成一个循环，因为$M$连通。于是每个闭路在$mc\mathbb{Z}$中的积分都非零，与$P = c\mathbb{Z}$矛盾。所以$F$连通。

    乘积的里奇曲率等于$F$的度量乘以$K$，作用在$TF$上，所以$K \ge 0$。因此由第2部分和@thm:rcur-gauss-bonnet知，$F$只能是$S^2$、$\mathbb{R}P^2$、平坦环面或平坦克莱因瓶。这四种情形都能出现。当$S^2$或$\mathbb{R}P^2$时，取$S^1 \times F$。$M$上的调和$1$-形式是$a \, dt$加上$F$上的一个平行形式，且该形式被$\varphi$保持不变。所以要得到平坦的$F$，我们需要一个$\varphi$，它在$F$上除了$0$之外不保持任何平行$1$-形式。当$\mathbb{R}^2/\mathbb{Z}^2$时，取$\varphi(x) = -x$。对于克莱因瓶$K_{a,b}$，取$\varphi(x, y) = (-x, y)$。它满足$\varphi\alpha\varphi^{-1} = \alpha^{-1}$和$\varphi\beta\varphi^{-1} = \beta$，并把平行形式$dx$映为$-dx$。

    若两个等距映射$\varphi$能通过一族光滑的等距映射$\varphi_s$相互连接，则商空间微分同胚。要看出这一点，让$\varphi$沿$t$轴从一个变到另一个。圆$S^2$的等距群$O(3)$有两个连通分支。它们分别给出$S^1 \times S^2$和一个不可定向的流形，且该流形满足$\varphi(x) = -x$。圆$\mathbb{R}P^2$的等距群是$O(3)/\{1, -1\} \cong SO(3)$，它是连通的。因此在这里$M$与$S^1 \times \mathbb{R}P^2$微分同胚。
:::

::: solution exr:boch-torus-group
设$G$为$\operatorname{Iso}(M)$的恒等分支。由@thm:hori-myers-steenrod和第6.8节可知，$\operatorname{Iso}(M)$是李群；由@prop:hori-isometry-compact可知它紧致。它的单参数群是基灵场的流。由@thm:boch-killing知这些场是平行的。对平行场有$[X, Y] = \nabla_X Y - \nabla_Y X = 0$，所以它们的流可交换。连通群$G$由其单参数群生成，因此可交换。紧致连通可交换李群是带晶格$L$的$\mathbb{R}^d/L$：指数映射$\mathbb{R}^d \to G$是同态、满射，且核是离散的。所以$G$是环面。其维数$d$不超过平行场空间的维数，而后者不超过$n$。
:::

::: solution exr:boch-gradient-sum
1. 这些函数满足$f(x) = \langle a, x \rangle$和$\operatorname{Hess} f = -fg$。函数$C$沿方向$Y$的导数为$2\operatorname{Hess} f(\nabla f, Y) + 2f \, Yf = 0$。事实上$C = |a|^2$，因为$\nabla f$是$a$中与$x$正交的部分。

2. 若$C$是常数，则$\operatorname{Hess} f(\nabla f, Y) = -f \, Yf$对所有$Y$成立。所以在$\nabla f \ne 0$处，向量$\nabla f$是$\operatorname{Hess} f$的特征向量，特征值为$-f$。迹为$-\lambda f$，因此另一个特征值是$(1 - \lambda)f$。所以$|\operatorname{Hess} f|^2 = f^2 + (1 - \lambda)^2 f^2$。式@eq:boch-functions的左边等于$\frac12 \Delta (C - f^2) = -|\nabla f|^2 + \lambda f^2$。因此
$$ (K - \lambda + 1) \, |\nabla f|^2 = (\lambda - 1)(2 - \lambda) \, f^2 . $$
    使$\nabla f \ne 0$的点是稠密的：在$f$取常值的开集上，$\lambda f = -\Delta f = 0$，所以在那里$f = 0$且$C = 0$，但$C \ge \max f^2 > 0$。现在，$|\nabla f|$在$f^2$取最大值处为$0$。让满足$\nabla f \ne 0$的点趋于它。因为$K$有界，左边趋于$0$，而$f^2$趋于$\max f^2 > 0$。因此$\lambda = 1$或$\lambda = 2$。于是右边处处为$0$，并且在一个稠密集上$K = \lambda - 1$，从而在$M$上也如此。

3. 由@ex:rcur-spheroid，在两极$K = c^2$，在赤道$K = \frac{1}{c^2}$。当$c \ne 1$时二者不同，所以$K$不是常数。由第2部分，对任何特征函数$C$都不是常数。
:::

::: solution exr:boch-dual-lattice
对$\xi \in \Lambda^*$，函数$\cos 2\pi\langle \xi, x \rangle$和$\sin 2\pi\langle \xi, x \rangle$是$T$上的函数，且二者都满足$-\Delta f = 4\pi^2|\xi|^2 f$。由加法公式，它们的有限和构成一个代数，且包含$1$。它分离$T$中的点：若在$\Lambda^*$的一个基中，对所有$\xi$都有$\langle \xi, x - y \rangle \in \mathbb{Z}$，则$x - y \in \Lambda$。由@thm:sw-stone-weierstrass，该代数在$C(T)$中稠密。由@lem:boch-spectrum，特征值列表是完整的，且$\lambda_1 = 4\pi^2 \min_{\xi \ne 0}|\xi|^2$。

对$a \ge 1$，设$\Lambda$是以$a e_1, \frac{1}{a} e_2, e_3, \dots, e_n$为基的晶格。其环面是平坦的，体积为$1$。向量$\frac{1}{a} e_1$属于$\Lambda^*$。所以$\lambda_1 \le \frac{4\pi^2}{a^2}$，且当$a \to \infty$时它趋于$0$。
:::

::: solution exr:boch-einstein-three
1. 在标准正交标架中，设$a_{ij} = \langle \nabla_{e_i} X, e_j \rangle$。则$\mathcal{L}_X g$的元素为$a_{ij} + a_{ji}$，$d\omega$的元素为$a_{ij} - a_{ji}$。所以
$$ |\mathcal{L}_X g|^2 = 2\sum_{i,j} a_{ij}^2 + 2\sum_{i,j} a_{ij}a_{ji} , \qquad |d\omega|^2 = \sum_{i<j} (a_{ij} - a_{ji})^2 = \sum_{i,j} a_{ij}^2 - \sum_{i,j} a_{ij}a_{ji} . $$
    因此$\frac12 |\mathcal{L}_X g|^2 = 2|\nabla X|^2 - |d\omega|^2$。由@thm:boch-weitzenbock和@prop:boch-rough得$\int_M |\nabla X|^2 \, dV_g = (\Delta_H\omega, \omega) - \int_M \operatorname{Ric}(X, X) \, dV_g$。由于$\delta\omega = 0$，@eq:boch-energy给出$\|d\omega\|^2 = (\Delta_H\omega, \omega)$。两者结合就得到该公式。

2. 若$\Delta_H\omega = 4\omega$，则右边为$4\|\omega\|^2 - 4\|\omega\|^2 = 0$。所以$\mathcal{L}_X g = 0$，且$X$是基灵场。反之，对基灵场，@lem:boch-killing给出$\nabla^*\nabla\omega = \operatorname{Ric}(\omega) = 2\omega$。所以$\Delta_H\omega = 2\omega + 2\omega = 4\omega$。

3. $S^3$的基灵场构成一个维数为$6$的空间。由@prop:boch-killing-number知它不会更大，而$4$阶反对称矩阵给出同样多的基灵场。@ex:boch-groups中的形式是其中$3$个。
:::

::: solution exr:boch-maximum
1. 设$\omega = X^\flat$，即满足$\omega^\sharp = X$的$1$-形式。因为$\nabla X$对称，它是闭的；因为$\operatorname{div} X = 0$，它是余闭的。所以由@eq:boch-formula得$\frac12 \Delta|X|^2 = |\nabla X|^2 + \operatorname{Ric}(X, X)$。在$|X|^2$的最大值点处，左边为$\le 0$。因此那里$\operatorname{Ric}(X, X) \le 0$，且在该点$X = 0$。$|X|^2$的最大值为$0$。

2. 若$\nabla X$是反对称的，则场是基灵场。由@eq:boch-killing得$\frac12 \Delta|X|^2 = |\nabla X|^2 - \operatorname{Ric}(X, X)$。在$|X|^2$的最大值点处，此式为$\le 0$，所以$\operatorname{Ric}(X, X) \ge 0$，并且在该处又有$X = 0$。

3. 若只有$\operatorname{Ric} \ge 0$，则在最大值点处只得到$\nabla X = 0$和$\operatorname{Ric}(X, X) = 0$在这一个点成立，而非处处成立。所以该论证既不能推出$X$平行，也不能推出$b_1 \le n$。它也不能处理只在一点上取严格符号的情形，因为最大值点可能在别处。对$\operatorname{Ric} \le 0$也一样。积分同时看到所有的点。与论文的对照留给你来做。
:::

::: solution exr:boch-lowest
1. 将$\Xi$推广到复$k$-形式。它是反对称的，因此对于复内积，$i\Xi$是关于对称的，我们需要它的特征值。由$|\Xi| = 1$可得$\sum_j \mu_j^2 = 1$。在$1$-形式上，$\Xi$的特征向量为$e^{2j-1} \pm i e^{2j}$，其特征值为$\pm i\mu_j$（按某种顺序），且在奇数$n$情形下，$0$作用于$e^n$。$k$个$1$-形式的乘积构成复$k$-形式的一个基，且它们是特征向量。若一个乘积包含同一$j$的两个向量，则其两个特征值相互抵消。因此，$i\Xi$在$k$-形式上的每一个特征值都是$\sum_{j \in S} \pm \mu_j$，对应一组$S$，该组最多包含$k$个元素。由柯西-施瓦茨不等式可知，其平方不超过$k \sum_j \mu_j^2 = k$。

2. 设$\omega \ne 0$在该点，且$a_\alpha = |\Xi_\alpha\omega|^2/|\omega|^2$采用@prop:boch-forms的记号，其中$\rho_\alpha$为$\Xi_\alpha$的特征值。则由第1部分得$0 \le a_\alpha \le k$，且由@eq:boch-sphere-term得$\sum_\alpha a_\alpha = k(n-k)$。设$m = n - k$。对于$\alpha > m$，有$\rho_\alpha \ge \rho_m$，且$\sum_{\alpha > m} a_\alpha = \sum_{\alpha \le m} (k - a_\alpha)$。所以
$$ \sum_\alpha \rho_\alpha a_\alpha \ge \sum_{\alpha \le m} \rho_\alpha a_\alpha + \rho_m \sum_{\alpha \le m} (k - a_\alpha) \ge \sum_{\alpha \le m} \rho_\alpha a_\alpha + \sum_{\alpha \le m} \rho_\alpha (k - a_\alpha) = k \sum_{\alpha \le m} \rho_\alpha . $$
    现在设最低$n - k$个特征值之和在每一点都为正，且$\omega$是调和$k$-形式。由@prop:boch-forms和@prop:boch-rough得$\int_M |\nabla\omega|^2 \, dV_g + \int_M \langle \mathcal{R}(\omega), \omega \rangle \, dV_g = 0$。两个被积函数都是$\ge 0$，因此第二个是$0$，且$\omega = 0$。由@thm:boch-hodge得$b_k(M) = 0$。此步骤使用了该定理中所述的部分内容。

3. 由@ex:boch-cpn可知，特征值为$0, 0, 2, 2, 2, 6$。对于$k = 1$，最低三个特征值之和为$2 > 0$，因此$b_1 = 0$，这成立。对于$k = 2$，最低两个特征值之和为$0$，而定理对此无说明。事实上$b_2 \ge 1$。
:::

::: solution exr:boch-spheroids
`TestSpheroids`在`examples/G8/bochner`中同时计算两部分。

1. $c = 0.5$、$1$和$2$的数值见第12.8节的表格。对于$c = 0.9$，$m = 0$的第二个特征值是$2.2589$，$m = 1$的第一个特征值是$2.0856$。因此$\lambda_1 = 2.0856$和$nk = 1.62$。对于$c = 1.1$，它们分别是$1.7771$和$1.9250$，所以$\lambda_1 = 1.7771$和$nk = 1.6529$。对于$c < 1$，其频率是$m = 1$，对于$c > 1$，其频率是$m = 0$。长方向对应最小的特征值。对于$c = 1$，两者一致。

2. 我们需要更小的步长，因为赤道附近$s$在一个步长内变化约$\frac{h}{c}$。取$h = 0.004$用于$c = 0.2$，$h = 0.002$用于另外两个，得到$\lambda_1 = 3.1215$、$3.2962$和$3.3602$。频率为$1$。这些数值似乎趋向于$3.38996$。差值为$0.268$、$0.094$和$0.030$。在具有两面的平盘上，若一个特征函数在两面相同，则满足边界条件。
:::

::: solution exr:boch-lean
根据勾股定理 $\|h + e\|^2 = \|h\|^2 + \|e\|^2$。然后比较两个数的平方 $\ge 0$。

```lean
example {V : Type*} [NormedAddCommGroup V] [InnerProductSpace ℝ V] (h e : V)
    (he : inner ℝ h e = 0) : ‖h‖ ≤ ‖h + e‖ := by
  have key : ‖h + e‖ ^ 2 = ‖h‖ ^ 2 + ‖e‖ ^ 2 := by
    rw [norm_add_sq_real, he]
    ring
  nlinarith [norm_nonneg h, norm_nonneg (h + e), sq_nonneg ‖e‖]
```
:::
