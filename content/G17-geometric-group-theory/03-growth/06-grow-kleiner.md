---
title: Kleiner定理
---

在$\mathbb{Z}^2$上，调和Lipschitz函数的维数是$3$。本节说明：在多项式增长的群中，这个维数都是有限的。思路是一个由两个不等式组成的博弈。第一个不等式说：梯度小的函数接近它的平均值。第二个不等式说：调和函数的梯度不能大，除非函数本身也大。对有限集$E \subseteq G$上的和，我们记$\sum_E f = \sum_{x \in E} f(x)$。

::: lemma lem:grow-poincare (庞加莱不等式)
设$R \geq 1$为整数，$f \colon G \to \mathbb{R}$，并设$m$为$f$在$B(R)$上的平均值。则
$$ \sum_{B(R)} |f - m|^2 \leq 2R^2 \, \frac{b(2R)}{b(R)} \sum_{B(2R)} |\nabla f|^2 . $$ {#eq:grow-poincare}
:::

::: proof
展开平方项，便得
$$ \sum_{x \in B(R)} |f(x) - m|^2 = \frac{1}{2b(R)} \sum_{x, y \in B(R)} |f(y) - f(x)|^2 . $$
写出$y = xg$。然后写出$g \in B(2R)$。对每一个这样的$g$，固定一个长度为$k = |g| \leq 2R$的词$s_1 \cdots s_k$，并令$g_i = s_1 \cdots s_i$。由柯西-施瓦茨不等式
$$ |f(xg) - f(x)|^2 \leq k \sum_{i=1}^{k} |f(xg_{i-1}s_i) - f(xg_{i-1})|^2 \leq k \sum_{i=1}^{k} |\nabla f|^2(xg_{i-1}) . $$
设$x$和$xg$都在$B(R)$中。点$xg_{i-1}$到$x$的距离为$i - 1$，到$xg$的距离至多为$k - i + 1$。这两个数中较小的一个至多为$\frac{k}{2} \leq R$，所以$xg_{i-1} \in B(2R)$。对固定的$g$和$i$，映射$x \mapsto xg_{i-1}$是单射。所以对所有这些$x$求和，结果至多为$k^2 \sum_{B(2R)} |\nabla f|^2 \leq 4R^2 \sum_{B(2R)} |\nabla f|^2$。共有$b(2R)$个元素$g$。再乘以$\frac{1}{2b(R)}$。
:::

因子$b(2R)/b(R)$在增长为多项式且半径良好时是有界的。在秩为$2$的自由群中，它约为$3^R$，不等式在此情况下作用有限。

::: lemma lem:grow-reverse-poincare (调和函数的逆不等式)
设$R \geq 1$为整数，设$f \colon G \to \mathbb{R}$为调和的。则
$$ \sum_{B(R)} |\nabla f|^2 \leq \frac{|S|}{R^2} \sum_{B(2R + 1)} f^2 . $$ {#eq:grow-reverse}
:::

::: proof
设$\chi(x) = 1$对应$|x| \leq R + 1$，$\chi(x) = 0$对应$|x| \geq 2R + 1$，且$\chi(x) = (2R + 1 - |x|)/R$位于它们之间。沿一条边，$\chi$的变化最多为$\frac1R$。对于$x \in G$和$s \in S$，写出$a = f(x)$、$a' = f(xs)$、$c = \chi(x)$和$c' = \chi(xs)$。展开相乘以验证。
$$ (c'a' - ca)^2 = (a' - a)(c'^2a' - c^2a) + aa'(c' - c)^2 . $$ {#eq:grow-product-rule}
我们对所有数对$(x, s)$求和。所有和都是有限的。令$h = \chi^2 f$。右边第一项给出
$$ \sum_{x, s} (f(xs) - f(x))(h(xs) - h(x)) = -2 \sum_x h(x) \sum_s (f(xs) - f(x)) = 0 . $$
这里，如果把$(x, s)$换成$(xs, s^{-1})$，含$h(xs)$的部分就变成含$-h(x)$的部分；又因为$f$是调和的，最后一项为$0$。在第二项中，只有当$x$和$xs$都在$B(2R + 1)$中时，才有$c' \neq c$。由$aa' \leq \frac12(a^2 + a'^2)$，这一项至多为
$$ \frac{1}{R^2} \sum_{\substack{x, s \\ x, xs \in B(2R + 1)}} \frac12 \big( f(x)^2 + f(xs)^2 \big) \leq \frac{|S|}{R^2} \sum_{B(2R + 1)} f^2 . $$
在@eq:grow-product-rule的左边，我们只保留$x \in B(R)$。那里$c = c' = 1$，所以得到$\sum_{B(R)} |\nabla f|^2$。
:::

我们在$H(\mathbb{Z})$的$B(9)$上用了八个调和函数来检验这两个引理，其中五个的函数值是在球面上随机选取的。对这些函数，@eq:grow-reverse的左边从未超过右边的$0.028$。

## 这个空间是有限维的。

::: theorem thm:grow-kleiner (Kleiner定理)
设$b(n) \leq Cn^d$对所有$n \geq 1$成立。那么$G$上的调和Lipschitz函数构成一个有限维的向量空间。维数不超过一个只依赖于$d$和$|S|$的数。
:::

*思路。*设$W$是这样的函数构成的空间，维数为有限的$D$。对$f \in W$，令$Q_R(f) = \sum_{B(R)} f^2$。用$N$个小球覆盖$B(R)$（@fig:grow-covering）。如果$f$在每个小球上的平均值都是$0$，那么两个引理使$Q_R(f)$比$Q_{8R}(f)$小得多。这只有$N$个条件。因此，如果$D$比$N$大得多，那么在$W$的多数方向上，$Q_{8R}$都比$Q_R$大得多。但多项式增长说明，$Q_{8R}$不可能在所有尺度$R$上都这么大。所以$D$至多为$2N$。

::: figure fig:grow-covering {fig=g17-grow-covering width=1.0}
$\mathbb{Z}^2$的证明中的覆盖，$R = 16$，$r = 2$。(a) 中心在$B(R)$中、互不相交的球$B(x_i, r)$。它们之间放不下另一个这样的球。(b) 球$B(x_i, 2r)$覆盖$B(R)$。一个点可能落在几个球里，但这样的球的个数有界。
:::

::: proof
*第1步：覆盖。*设$r \geq 1$，$R = lr$，其中$r$和$l \geq 4$是整数。在$B(R)$中选取尽可能多的点$x_1, \dots, x_N$，使球$B(x_i, r)$互不相交。它们都在$B(R + r)$中，所以$N \leq b(2R)/b(r)$。对$x \in B(R)$，球$B(x, r)$与某个$B(x_i, r)$相交，所以$x \in B(x_i, 2r)$。因此球$B(x_i, 2r)$覆盖$B(R)$。如果$x$属于$q$个不同的$B(x_i, 4r)$$i$，那么有$q$个互不相交的球$B(x_i, r)$，它们都在$B(x, 5r)$中。所以$q \leq b(5r)/b(r)$。

设$f$在每个$B(x_i, 2r)$上的平均值都是$0$，并且是调和的，又设$K_1 \geq b(8r)/b(r)$。该群以等距作用，所以@lem:grow-poincare对以$x_i$为中心的球也成立。取半径$2r$，得
$$ Q_R(f) \leq \sum_{i=1}^{N} \sum_{B(x_i, 2r)} f^2 \leq \sum_{i=1}^{N} 8r^2 K_1 \sum_{B(x_i, 4r)} |\nabla f|^2 \leq 8r^2 K_1^2 \sum_{B(2R)} |\nabla f|^2 , $$
这是因为$B(x_i, 4r) \subseteq B(R + 4r) \subseteq B(2R)$，并且每个点至多被算$K_1$次。由半径取$2R$时的@lem:grow-reverse-poincare，又因为$4R + 1 \leq 8R$，
$$ Q_R(f) \leq 8r^2 K_1^2 \cdot \frac{|S|}{4R^2} \, Q_{8R}(f) = \frac{2 K_1^2 |S|}{l^2} \, Q_{8R}(f) . $$ {#eq:grow-small-form}

*第二步：常数。* 我们可以扩展$C$并假设$C \geq 1$。设
$$ K_1 = 2^{12(d+1)} , \qquad K_3 = 2^{12(d+3)} , \qquad l = 2^a , \qquad K_2 = 2^{4(a+1)(d+1)} , $$
其中$a \geq 2$是满足$2K_1^2|S| \, l^{-2} \leq K_3^{-2}$的最小整数。所有这些数都只依赖于$d$和$|S|$。我们对每个维数为有限的$D$的调和Lipschitz函数空间$W$证明$D \leq 2K_2$。这样，整个空间的维数至多为$2K_2$。

*第3步：好的尺度。*二次型$Q_R$在$W$上随$R$增大而增大。空间$\{ f \in W : Q_R(f) = 0 \}$随$R$增大而变小，而只有$f = 0$属于所有这些空间。所以存在$j_0$，使得当$R \geq 2^{j_0}$时，$Q_R$在$W$上正定。取$W$的一组基，令$h(R) > 0$为$Q_R$在$R \geq 2^{j_0}$时的矩阵的行列式。对$j \geq j_0$，令
$$ u_j = \log_2 b(2^j) , \qquad v_j = \frac1D \log_2 h(2^j) . $$
两个序列都是不减的。对$u_j$，我们有$u_j \leq dj + \log_2 C$。基中的函数满足$|f(x)| \leq c(1 + |x|)$，其中$c$是某个常数。所以$Q_R$的矩阵的元素至多为$c^2(1 + R)^2 b(R)$，并且$h(R) \leq D! \, \big( c^2 (1 + R)^2 b(R) \big)^D$。因此$v_j \leq (d + 2)j + c'$，其中$c'$是某个与$j$无关的常数。

设$w_j$为不减序列，且$w_j \leq ej + c''$。对整数$p \geq 1$和$n$，差值$w_{j+p} - w_j$在$j_0 \leq j < j_0 + n$上的和至多为$p(w_{j_0+n+p} - w_{j_0})$，因为它分成$p$个望远镜求和。这个和至多为$pen$加一个常数。所以当$n$很大时，这些$j$中满足$w_{j+p} - w_j > 4p(e + 1)$的部分小于$\frac14$。我们把这个结论用三次。

- $u_{j+3} - u_j \leq 12(d + 1)$，所以当$r = 2^j$时$b(8r) \leq K_1 b(r)$。
- $u_{j+a+1} - u_j \leq 4(a + 1)(d + 1)$，所以当$R = 2^a r$时$N \leq b(2R)/b(r) \leq K_2$。
- $v_{j+a+3} - v_{j+a} \leq 12(d + 3)$，所以 $h(8R) \leq K_3^D \, h(R)$。

这三个结论中，每个不成立的$j$都不到四分之一（对最后一个，把$j_0$平移$a$）。所以存在$j \geq j_0$，使三个结论都成立。固定这个$j$。

*第4步：比较行列式。*取$W$的一组基$e_1, \dots, e_D$，使它对$Q_{8R}$是标准正交的，对$Q_R$是正交的，并令$\lambda_i = Q_R(e_i)$。那么$0 < \lambda_i \leq 1$，且
$$ \lambda_1 \lambda_2 \cdots \lambda_D = \frac{h(R)}{h(8R)} \geq K_3^{-D} . $$
设$E$为$e_i$中满足$\lambda_i > K_3^{-2}$的那些向量张成的空间。对$E$中的非零$f \neq 0$，有$Q_R(f) > K_3^{-2} Q_{8R}(f)$。设$W_0$为$f \in W$中在每个球$B(x_i, 2r)$（共$N$个）上平均值都是$0$的那些函数构成的空间。由@eq:grow-small-form和$a$的选取，在$W_0$上有$Q_R(f) \leq K_3^{-2} Q_{8R}(f)$。所以$E \cap W_0 = 0$。$W_0$的余维数至多为$N$，所以$\dim E \leq N$。如果$D > N$，那么$\lambda_i$中至少有$D - N$个不大于$K_3^{-2}$。于是$K_3^{-D} \leq K_3^{-2(D - N)}$，所以$D \geq 2(D - N)$，即$D \leq 2N$。两种情况都得出$D \leq 2N \leq 2K_2$。
:::

看群的增长进入的位置。它给出了球的良尺度，并且界定了行列式。调和函数仅通过@eq:grow-reverse和界$|f(x)| \leq c(1 + |x|)$进入。当用$c(1 + |x|)^k$代替时，相同的证明依然成立。因此，具有给定多项式增长的调和函数也具有有限维。

这个界离真值差得很远。对$\mathbb{Z}^2$，当$d = 2$且$|S| = 4$时，它是$2^{1189}$，而维数是$3$。我们只需要维数是有限的。

::: check chk:grow-kleiner
1. 为$G = \mathbb{Z}$、$S = \{ \pm 1 \}$、$f(x) = x$和$R = 1$计算@eq:grow-poincare的左右两边。
2. 找出一个在$\mathbb{Z}$上定义的函数，使得@eq:grow-reverse不成立。为什么这不构成矛盾？
3. 我们有 $b(n) \leq Cn^d$ 对所有 $n$ 成立。为什么这不能为每个 $r$ 提供 $b(8r)/b(r)$ 的界？
:::
