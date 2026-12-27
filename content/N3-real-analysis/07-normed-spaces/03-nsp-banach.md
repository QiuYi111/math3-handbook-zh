---
title: 巴拿赫空间
---

第三章的完备性结果是关于度量空间的。这些空间中的大多数都带有范数，对于这类空间，完备性有其专门的名称。

::: definition def:nsp-banach-space (巴拿赫空间)
**巴拿赫空间**是完备的范数空间，对度量 $d(x, y) = \lVert x - y \rVert$而言。
:::

::: lean def:nsp-banach-space
:::

每个巴拿赫空间的闭子空间本身也是巴拿赫空间，由@thm:cmpl-closed-subspace可知。同一空间上的两个等价范数产生相同的柯西序列，因此该空间对这两个范数而言要么都是巴拿赫空间，要么都不是。下一个定理汇总了前几章中的巴拿赫空间，并增加了一个新的空间：度量空间上有界连续函数的空间。

::: theorem thm:nsp-ck-banach (函数空间与序列空间是完备的。)
这些赋范空间是巴拿赫空间：

1. 集合$X$上有界函数组成的空间$B(X)$，用上确界范数；
2. 度量空间 $X$ 上有界连续函数的空间 $C_b(X)$，配备上确界范数；
3. 紧度量空间$K$上连续函数组成的空间$C(K)$，用最大值范数；
4. 这些空间$\ell^\infty$、$\ell^2$和$\ell^1$。
:::

::: proof
第一部分是@thm:cmpl-bounded-functions。对于第二部分，有界连续函数的和与数乘仍然是有界连续函数，因此$C_b(X)$是$B(X)$的子空间。设$f_n \in C_b(X)$在$B(X)$中收敛于$f$。这意味着$f_n \to f$在$X$上一致成立，所以由@thm:nsp-uniform-limit可知$f$是连续的。因此$C_b(X)$在$B(X)$中是闭集，并且由@thm:cmpl-closed-subspace可知它是完备的。第三部分是第二部分取$X = K$的情形，因为$K$上的每个连续函数都是有界的。空间$\ell^\infty$是$B(X)$在$X = \{ 1, 2, 3, \dots \}$时的情形，且由@prop:cmpl-l2-complete可知$\ell^2$是完备的。

对于$\ell^1$，设$(x^{(n)})$为柯西序列，并设$\varepsilon > 0$。取$N$，使得对$m, n \ge N$有$\lVert x^{(n)} - x^{(m)} \rVert_1 < \varepsilon$。对每个$k$，各项满足$|x^{(n)}_k - x^{(m)}_k| \le \lVert x^{(n)} - x^{(m)} \rVert_1$，因此它们构成一个实数柯西序列，并有某个极限$x_k$。固定$n \ge N$和一个整数$K$。对于$m \ge N$，
$$ \sum_{k = 1}^{K} \big| x^{(n)}_k - x^{(m)}_k \big| < \varepsilon . $$
在这个有限和中设$m \to \infty$，然后设$K \to \infty$。由此得到$\sum_k |x^{(n)}_k - x_k| \le \varepsilon$。因此$x^{(n)} - x$位于$\ell^1$中，$x = x^{(n)} - (x^{(n)} - x)$也是如此。此外，对所有$n \ge N$有$\lVert x^{(n)} - x \rVert_1 \le \varepsilon$，并且在$\ell^1$中有$x^{(n)} \to x$。
:::

::: lean thm:nsp-ck-banach
:::

同样的证明表明，当$1 \le p < \infty$时，$\ell^p$是 Banach 空间，其范数为@exr:ms-lp-spaces的范数。由@exr:nsp-c0-closed可知，$c_0$是$\ell^\infty$的闭子空间，因此它也是 Banach 空间。

有些赋范空间不完备。空间$C[0, 1]$在$\lVert \cdot \rVert_1$下不完备，这由@prop:cmpl-l1-incomplete可知。由@chk:nsp-normed可知，空间$c_{00}$在$\ell^\infty$中不闭，因此不完备。$[0, 1]$上带 sup 范数的多项式构成$C[0, 1]$的子空间，而泰勒多项式$\sum_{k \le n} x^k/k!$在该空间上一致收敛到$e^x$。函数$e^x$不是多项式，因为它的任何阶导数都不恒等于$0$。因此，多项式子空间不闭，也不完备。N1（@thm:weierstrass-approximation）中的魏尔斯特拉斯逼近定理给出了更多信息：这个子空间的闭包就是整个$C[0, 1]$。

## 赋范空间中的级数

在赋范空间中，我们可以做有限个向量的加法，也可以取极限。所以级数是有意义的。设$(x_k)$是赋范空间$V$中的序列，部分和为$s_n = x_1 + \dots + x_n$。当$(s_n)$在$V$中收敛时，级数$\sum x_k$[收敛]{.idx}，它的和就是这个极限。当实数级数$\sum \lVert x_k \rVert$收敛时，级数[绝对收敛]{.idx}。在$\mathbb{R}$中，绝对收敛的级数都收敛。赋范空间的这个性质与它的完备性等价。

::: theorem thm:nsp-absolute-series (绝对收敛级数)
赋范空间$V$是 Banach 空间，当且仅当$V$中的每个绝对收敛级数都在$V$中收敛。Banach 空间中绝对收敛级数的和满足
$$ \Big\lVert \sum_{k = 1}^\infty x_k \Big\rVert \le \sum_{k = 1}^\infty \lVert x_k \rVert . $$
:::

::: proof
设$V$完备，且$\sum \lVert x_k \rVert$收敛。对于$m > n$，三角不等式给出
$$ \lVert s_m - s_n \rVert = \Big\lVert \sum_{k = n+1}^{m} x_k \Big\rVert \le \sum_{k = n+1}^{m} \lVert x_k \rVert \le \sum_{k = n+1}^{\infty} \lVert x_k \rVert . $$
右边是实数收敛级数的余项，所以当$n \to \infty$时它趋于$0$。于是$(s_n)$是柯西序列，并且由于$V$完备，它收敛。不等式$\lVert s_n \rVert \le \sum_{k \le n} \lVert x_k \rVert$对每个$n$成立，而范数是连续的，所以当$n \to \infty$时得到级数和的界。逆命题是@exr:nsp-absolute-series。
:::

::: lean thm:nsp-absolute-series
:::

N1 的 M 判别法（@thm:weierstrass-m-test）就是在 Banach 空间$B(X)$中的这个定理。现在空间$X$可以是任意集合，函数可以取值于$\mathbb{R}^m$，也可以取值于另一个 Banach 空间。

::: proposition prop:nsp-m-test (小魏尔斯特拉斯判别法)
设$X$是一个集合，设$u_k \in B(X)$，并设$M_k$是满足$\lVert u_k \rVert_\infty \le M_k$的数，且$\sum M_k$收敛。则$\sum u_k$在$X$上一致收敛到有界函数$f$，并且
$$ \Big\lVert f - \sum_{k = 1}^{n} u_k \Big\rVert_\infty \le \sum_{k = n+1}^{\infty} M_k \quad \text{for each } n . $$
若$X$是度量空间，且每个$u_k$连续，则$f$连续。
:::

::: proof
级数$\sum u_k$在$B(X)$中绝对收敛，因为$\sum \lVert u_k \rVert_\infty \le \sum M_k$。空间$B(X)$完备，所以由@thm:nsp-absolute-series可知级数在$B(X)$中收敛，而$B(X)$中的收敛就是一致收敛。差$f - s_n$是级数$\sum_{k > n} u_k$的和，由@thm:nsp-absolute-series的界得到余项的界。如果每个$u_k$都连续，则部分和位于闭子空间$C_b(X)$中，它们的极限$f$也在该子空间中。
:::

::: lean prop:nsp-m-test
:::

::: example ex:nsp-cosine-series (余弦级数)
设$u_k(x) = \cos(kx)/k^2$在$[0, 2\pi]$上。则$\lVert u_k \rVert_\infty = 1/k^2 = M_k$，且$\sum 1/k^2$收敛。因此级数一致收敛，其和$f$连续。部分和$s_n$位于以$f$为中心、半宽为$t_n = \sum_{k > n} 1/k^2$的带内。N8 的傅里叶级数理论给出了和的闭式：
$$ f(x) = \sum_{k = 1}^{\infty} \frac{\cos kx}{k^2} = \frac{\pi^2}{6} - \frac{\pi x}{2} + \frac{x^2}{4} \qquad (0 \le x \le 2\pi) . $$
在$x = 0$处，所有项都等于$M_k$，所以$s_n$到$f$的距离等于$t_n$，而 M 判别法的界正是这个精确距离。@fig:nsp-m-test显示了$n = 2$时的带，其中$t_2 = \pi^2/6 - \tfrac54 \approx 0.395$。
:::

::: figure fig:nsp-m-test {fig=n3-nsp-m-test width=0.85}
抛物线$f$，即$\sum \cos(kx)/k^2$在$[0, 2\pi]$上的和，位于半宽为$t_2 \approx 0.395$的带内。部分和$s_2$留在带内，并在$0$和$2\pi$处触及带的下边缘。虚线部分和$s_8$取$t_8 \approx 0.118$，因而更接近$f$。
:::

M 判别法要求范数级数绝对收敛。有些函数级数没有这一性质也一致收敛，例如$\sum (-1)^k x^k/k$在$[0, 1]$上，其各项的范数为$1/k$。在这些情况下，交错级数判别法（@thm:alternating-series-test）在每一点给出余项界$x^{n+1}/(n+1) \le 1/(n+1)$。

::: check chk:nsp-banach
1. $\{ f \in C[0, 1] : f(0) = 0 \}$ 在上确界范数下是 Banach 空间吗？$\{ f \in C[0, 1] : f(0) > 0 \}$ 是子空间吗？
2. 用 M 判别法证明$\sum_{k \ge 1} x^k/k^2$在$[-1, 1]$上一致收敛。给出$f$到部分和$s_{10}$的距离的界。
3. 设序列$x_k \in \ell^1$在第$k$项为$2^{-k}$，其余项为$0$。$\sum x_k$在$\ell^1$中收敛吗？它的和是多少？
:::
