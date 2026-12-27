---
title: 答案与解法
---

## 检查自己

::: answer chk:grow-opening
1. 对于$H(\mathbb{Z})$，我们得到$\log_2 \frac{1793}{135} = 3.73$；对于$F_2$，我们得到$\log_2 \frac{13121}{161} = 6.35$。$F_2$的数无界增长，因为$b(2n)/b(n)$约为$3^n$。$H(\mathbb{Z})$的数趋于$4$。
2. 是的。每个元素都有一个长度至多为$n$的约化词。长度为$k \geq 1$的约化词至多有$4 \cdot 3^{k-1}$个，因为一个字母后面不能紧跟它的逆。
:::

::: answer chk:grow-functions
1. $n^2$与$5n^2 + 1$类型相同。$2^n$与$n^2 2^n$也类型相同，因为$n^2 2^n \leq 2^{3n}$。$n^2 \log(n + 1)$的类型与这两种都不同：除以$n^2$后它无界，而且小于$2^n$。
2. 它可以更小，因为速率是数$b(n)^{1/n}$的下确界。因此它不可能更大。
3. 是的，由@prop:grow-invariant可得。由$b_G(n) \leq C \, b_H(Cn)$得到$\omega_G \leq \omega_H^C$，所以$\omega_H > 1$。
:::

::: answer chk:grow-nilpotent
1. 两个字母$x$越过两个字母$y$。所以有$4$次交换，并且$y^2x^2 = x^2y^2z^{-4}$。
2. 这里$r_1 = 3$，$r_2 = 1$，所以$D = 5$。证明时，取两个因子的生成元。半径为$2n$的球包含所有满足$|h| \leq n$和$|k| \leq n$的$(h, k)$，而半径为$n$的球只包含这样的元素。所以$b(n) \leq b_H(n)(2n + 1)$和$b(2n) \geq b_H(n)(2n + 1)$。由@prop:grow-heisenberg，类型为$n^4 \cdot n = n^5$。
3. 权重大于$c$的字母是$1$，我们把它们删掉。在其他群中，交换会生成各种权重的新字母，排序不会以$n$的固定次幂结束。
:::

::: answer chk:grow-solvable
1. 证明用到$y_i = x^i y x^{-i} = yz^i$。由$y_1 = y_0z$和$y_2 = y_0z^2$得$y_2 = y_1 y_0^{-1} y_1$。所以$m = 2$，并且$y_0, y_1$生成所有满足$i \geq 0$的$y_i$。
2. 由@lem:grow-kronecker，它将是单位根$\lambda$。那么$\lambda + \bar\lambda = \frac65$将是两个单位根之和，所以它是某个首项系数为$1$的整系数多项式的根。这样的有理数是整数。
3. 设$\pi$把$t$映到$1$，把$a$映到$0$。由@prop:wmet-bs-normal，核由满足$d \in \mathbb{Z}[\frac12]$的映射$u \mapsto u + d$组成。这些$d$中只有有限多个有公分母$2^i$，所以它们不能生成这个群。由@lem:grow-milnor，增长不是次指数的。
:::

::: answer chk:grow-harmonic
1. $p^2 + q^2$不是调和的：在四个邻点处的平均值大了$1$。$p^3 - 3pq^2$是调和的。$(p \pm 1)^3$的平均值是$p^3 + 3p$，所以第一项增加$\frac12 \cdot 3p$，第二项变化$-3p \cdot \frac12$。
2. 只有常数函数，由@lem:grow-maximum可知，因为取值只有有限多个。
3. 不是。在$H(\mathbb{Z})$上，函数$u = pr$是调和的：$x$方向上的两个邻点均值为$pr$，$y$方向上的两个邻点也是如此。但$u(gy) = p(r + p) = pr + p^2$，而$p^2$不是调和的。对阿贝尔群，答案是肯定的。
:::

::: answer chk:grow-kleiner
1. $m = 0$，左边是$1 + 0 + 1 = 2$。在右边，每一点处$|\nabla f|^2 = 2$，所以右边是$2 \cdot 1 \cdot \frac53 \cdot 10 = \frac{100}{3}$。
2. 取$f(x) = (-1)^x$和$R = 1$。左边是$3 \cdot 8 = 24$，右边是$2 \cdot 7 = 14$。这个$f$不是调和的，因为$x$的邻点的平均值是$-f(x)$。
3. 函数$b$可以先长时间缓慢增长，然后快速增长。假设只限制许多商$b(8r)/b(r)$的乘积。所以它限制的是其中大多数，而不是每一个。
:::

::: answer chk:grow-unitary
1. 由$90°$得$\sin \frac{\gamma}{4} = \frac12$，所以$\gamma = 120°$。由$180°$得$\sin \frac{\gamma}{4} = 1$，所以$\gamma = 360°$和$[g, h] = 1$。关于互相垂直的两轴的两次半转可交换。
2. $H(\mathbb{Z})$具有多项式增长，因此根据@thm:grow-unitary，这样的子群将是虚阿贝尔群。但$H(\mathbb{Z})$不是。有限指数的子群包含$x^m$和$y^m$，对于某个$m \geq 1$，以及$[x^m, y^m] = z^{m^2} \neq 1$。
3. $q = 2^2 - 1 = 3$，且每个$\epsilon$都满足$0 < \epsilon \leq \frac{1}{48}$。另一个条件是$\epsilon < 2 \sin \frac{\pi}{2} = 2$。
:::

::: answer chk:grow-gromov
1. 由@ex:grow-harmonic可知，$V$的维数是$2$，以$p$和$q$的类为基。平移使它们只差常数，因此$\Phi$是平凡的，且$G' = G$。若$F = \alpha p + \beta q$，则$c(g) = F(g)$。
2. $F$的存在性：由@thm:grow-harmonic-exists可知，这需要亚指数增长。群$F_2$有调和利普希茨函数，例如它到$\mathbb{R}$的同态。但@thm:grow-kleiner不适用于这些函数，因为球的增长速度比$n$的任意次幂都快。
3. $G$中没有有限指数的子群能满射到$\mathbb{Z}$，因为该引理需要$d \geq 1$。事实上$G$是有限的，因为无限群有$b(n) \geq n + 1$。
:::

::: answer chk:grow-intermediate
1. $b(110) = 1\,c(10) = 11\,d(0) = 110$。接着，$b(010) = 0\,a(10) = 000$，所以$a(b(010)) = 100$。最后，$abab = (c, a)(a, c) = (ca, ac)$。
2. 单词$adadadad$中字母$a$的个数是偶数。由于$ada \cdot d = (b, 1)(1, b)$，它的两部分是$bb$和$bb$。两者都化为空词，所以答案是肯定的。
3. 对于$b = (a, c)$，和是$2$；对于$d = (1, b)$，是$1$；对于$abab = (ca, ac)$，是$4$。长度分别是$1$、$1$和$4$。只含字母$a$和$b$的词不会一步变短，因为每个$b$会变成两个字母。只有字母$d$有帮助，而且它可能很晚才出现：$b$得到$c$，然后$c$得到$d$，$d$得到$1$和$b$。
:::

## 练习

::: solution exr:grow-line-dihedral
在$\mathbb{Z}$中，球由从$-n$到$n$的所有整数组成，因此$b(n) = 2n + 1$。在$\mathbb{Z}/2 * \mathbb{Z}/2$中，每个元素恰好对应一个两个生成元交替出现的词。对每个长度$k \geq 1$，这样的词有两个，因为首字母决定选择。所以再次有$b(n) = 1 + 2n$。
:::

::: solution exr:grow-free-times-z
元素$(g, z^j)$的长度是$|g| + |j|$。用$b_{F_2}(m) = 2 \cdot 3^m - 1$我们得到
$$ b(n) = \sum_{|j| \leq n} \big( 2 \cdot 3^{n - |j|} - 1 \big) = 2 \Big( 3^n + 2 \cdot \frac{3^n - 1}{2} \Big) - (2n + 1) = 4 \cdot 3^n - 2n - 3 . $$
对于$n = 1$，这是$7$，符合要求。第$n$次根式趋于$3$，所以速率是$3$。
:::

::: solution exr:grow-short-ball
如果存在一个长度为$k \geq 1$的元素，则去掉其最后一个字母后的最短词给出一个长度为$k - 1$的元素。假设每个半径为$0, 1, \dots, n$的球体内都包含一个元素，则$b(n) \geq n + 1$，与假设矛盾。因此，某个半径为$k \leq n$的球体是空的。那么所有更大的球体也都为空，且$G = B(k)$是有限的。
:::

::: solution exr:grow-harmonic-line
对于$S = \{ \pm 1 \}$，方程是$f(x + 1) - f(x) = f(x) - f(x - 1)$。所以差是常数$\beta$，且$f(x) = \alpha + \beta x$。这些函数都是利普希茨的。

对于$S = \{ \pm 1, \pm 2 \}$方程是$f(x + 2) + f(x + 1) - 4f(x) + f(x - 1) + f(x - 2) = 0$。四个相邻的值决定$f$，因此解具有维度$4$。函数$\mu^x$是解当且仅当
$$ \mu^4 + \mu^3 - 4\mu^2 + \mu + 1 = (\mu - 1)^2 (\mu^2 + 3\mu + 1) = 0 . $$
所以调和函数是$\alpha + \beta x + \gamma \mu^x + \delta \mu^{-x}$，其中$\mu = \frac{-3 + \sqrt5}{2}$。这四个函数都是解，且线性无关。由于$|\mu| < 1$，后两项在$\gamma \neq 0$或$\delta \neq 0$处不是利普希茨的：其中一个在某方向上按$|\mu|^{-|x|}$增长。所以利普希茨解仍是$\alpha + \beta x$。
:::

::: solution exr:grow-z3-spheres
对于满足$|p| + |q| + |r| = n$的点$(p, q, r)$，固定$r$。若$|r| = n$，则$p = q = 0$。若$|r| = n - j$且$1 \leq j \leq n$，则共有$4j$对$(p, q)$。值$r = 0$出现一次，其余值各出现两次。所以这个数是
$$ 2 + 4n + 2 \sum_{j=1}^{n-1} 4j = 2 + 4n + 4n(n - 1) = 4n^2 + 2 . $$
对球面求和得到
$$ b(n) = 1 + 2n + 4 \cdot \frac{n(n + 1)(2n + 1)}{6} = \frac{(2n + 1)(3 + 2n^2 + 2n)}{3} . $$
:::

::: solution exr:grow-free-subgroup
设$L \geq 1$至少为$|x|$且$|y|$。在$x$和$y$中，长度为$m$的词有$2^m$个。它们表示长度至多为$Lm$的不同元素，所以$b(Lm) \geq 2^m$。阶为$Lm$的根给出$\omega \geq 2^{1/L} > 1$。若$x$和$y$是某个自由子群的自由生成元，则两个不含逆的不同词就是两个不同的约化词。所以它们表示不同的元素，第一部分适用。
:::

::: solution exr:grow-bs
对于$\epsilon_0, \dots, \epsilon_n \in \{ 0, 1 \}$，取元素$a^{\epsilon_0} t \, a^{\epsilon_1} t \cdots a^{\epsilon_n} t$。它的长度至多为$2n + 2$。最后一个字母先作用于$u$。所以它的映像是
$$ u \mapsto \epsilon_0 + 2(\epsilon_1 + 2(\epsilon_2 + \dots + 2(\epsilon_n + 2u) \cdots )) = 2^{n+1}u + \sum_{i=0}^{n} \epsilon_i 2^i . $$
一个数只有一个二进制表示，所以$2^{n+1}$的映射是不同的。由@prop:wmet-bs-normal可知元素不同。因此$b(2n + 2) \geq 2^{n+1}$。
:::

::: solution exr:grow-bounded-harmonic
设$s \in S$。函数$u(x) = f(x + s) - f(x)$是调和的，因为$\mathbb{Z}^2$是阿贝尔群，而且它有界。设$M$是它的上确界，并选取点$x_k$使得$u(x_k) \to M$。函数$f_k(x) = f(x_k + x)$是调和的，且与$f$有相同的界。如同在@thm:grow-harmonic-exists证明的第3步中一样，一个子列在每一点收敛到调和函数$F$，它也由同一个界约束。对所有$x$有$F(x + s) - F(x) \leq M$，而在$x = 0$处取等号。由@lem:grow-maximum可知调和函数$F(x + s) - F(x)$是常数，所以它是$M$。于是对所有$j \geq 1$有$F(js) = F(0) + jM$。由于$F$有界，所以$M = 0$。

所以对所有$x$和所有$s \in S$有$f(x + s) \leq f(x)$。用$x + s$和$-s$代替$x$和$s$得到$f(x) \leq f(x + s)$。所以$f$是常数。
:::

::: solution exr:grow-one-sequence
称$G$具有性质$P(d)$，是指存在$C$，使得对无穷多个$n$有$b(n) \leq Cn^d$。如前所述，我们可以取$d$为整数。

*该性质可继承。* 设对所有$n \geq 1$有$b_H(n) \leq c \, b_G(cn)$，并设群$G$具有$P(d)$。若$b_G(n) \leq Cn^d$且$n \geq c$，令$k = \lfloor n/c \rfloor$。则$n \leq 2ck$且$b_H(k) \leq c \, b_G(n) \leq cC(2ck)^d$。这些$k$有无穷多个。所以由@prop:grow-invariant可知，$P(d)$与生成元的选取无关，并且对有限生成子群和商群成立。具有$P(d)$的群有亚指数增长，因为$b(n)^{1/n}$的极限存在，且沿一个子列该极限为$1$。因此，不需改动，@thm:grow-harmonic-exists、@lem:grow-milnor和@thm:grow-milnor-wolf对它也成立。

*克莱纳定理。* 它的证明只有第3步用到幂次。设$b(n) \leq Cn^d$和$2^J \leq n < 2^{J+1}$。则$u_J \leq d(J + 1) + \log_2 C$成立，而且用$R = 2^J$对$Q_R$的矩阵元素作估计，得到$v_J \leq (d + 2)J + c'$。这对无穷多个$J$成立。设$w_j$单调不减，并对这些$J$满足$w_J \leq eJ + c''$。$w_{j+p} - w_j$对$j_0 \leq j \leq J - p$求和至多为$p(w_J - w_{j_0})$，所以至多为$peJ$加一个常数。当$J$足够大时，这些$j$中满足$w_{j+p} - w_j > 4p(e + 1)$的部分又小于$\frac14$。所以存在一个尺度$j$，使三个界同时成立，且常数相同。其余部分不变。

*酉定理。* 设$\Gamma$具有$P(d)$，其中整数$d \geq 1$。由第一点说明，$\Gamma_\epsilon$及其第2步中的商都具有这个性质。在第5步中有无穷多个$k$满足$b(k) \leq C'k^d$，其中生成元是$S'$。对这种类型的大$k$，选取$m$满足$3q \cdot 2^m \leq k < 6q \cdot 2^m$。则$2^{(d+1)m} \leq b(k) \leq C'(6q \cdot 2^m)^d$，所以$2^m \leq C'(6q)^d$。当$m$很大时，这不成立。

*核。* 在@lem:grow-kernel中，设$b_G(k) \leq Ck^d$，其中$k \geq 2$，并设$n = \lfloor k/2 \rfloor$。则$(n + 1) \, b_K(n) \leq b_G(2n) \leq b_G(k) \leq C(2n + 1)^d \leq 3^d Cn^d$。所以对无穷多个$n$有$b_K(n) \leq 3^d C n^{d-1}$，且$K$具有$P(d - 1)$。

*格罗莫夫定理。* 归纳的结论是：具有$P(d)$的有限生成群是虚幂零群。对于$d = 0$，函数$b$在无穷多个位置至多为$C$。它单调不减，所以$G$有限。对于$d \geq 1$，三个步骤相同，使用上面的四个部分。
:::

::: solution exr:grow-square-root
*各部分。* 我们有$aca = (d, a)$、$d = (1, b)$、$b = (a, c)$和$c = (a, d)$。这些是$a, b, c, d$的像。所以$\sigma$在两部分中都保持乘积。$\sigma(w)$的第二部分是$w$，第一部分是把$a, b, c, d$替换为$d, 1, a, a$后得到的词。它属于$\langle a, d \rangle$。这个群至多有$8$个元素，因为$a^2 = d^2 = (ad)^4 = 1$；它实际上有$8$个元素，因为$ad$的阶是$4$，而$a$不是$ad$的幂。

*长度。* 设$w$是长度至多为$n$的约化词。它至多有$\frac12(n + 1)$个字母$a$，每个这样的字母变成三个字母。所以$\sigma(w)$至多有$n + (n + 1) = 2n + 1$个字母。

*不等式。* 对每个$u \in B(n)$，选取一个长度至多为$n$的约化词，并令$\sigma(u) = (x_u, u)$是其像中的元素。对$u, v \in B(n)$，令
$$ g = \sigma(u) \cdot a \, \sigma(v) \, a = (x_u, u)(v, x_v) = (x_u v, \, u x_v) . $$
它的长度至多为$2(2n + 1) + 2 = 4n + 4$。若已知$g$、$x_u$和$x_v$，就知道$u$和$v$。共有$64$个对$(x_u, x_v)$。所以至多有$64$个对$(u, v)$给出同一个$g$，因此$b(n)^2 \leq 64 \, b(4n + 4)$。

*界值。* 设 $\beta(n) = b(n)/64$。则 $\beta(4n + 4) \geq \beta(n)^2$。由 @sec:grow-opening $b(7) = 176$ 表中可知，故 $\beta(7) \geq 2$。设 $n_0 = 7$ 和 $n_{i+1} = 4n_i + 4$。则 $\beta(n_i) \geq 2^{2^i}$，且 $n_i + \frac43 = 4^i \cdot \frac{25}{3}$。对 $n \geq 7$，取 $i$ 满足 $n_i \leq n < n_{i+1}$。则 $n < 4^{i+1} \cdot \frac{25}{3}$，所以 $2^i > \frac{\sqrt{3n}}{10}$ 且
$$ b(n) \geq b(n_i) \geq 2^{2^i} \geq 2^{0.17 \sqrt n} . $$
:::

::: solution exr:grow-abac
由@eq:grow-parts和@ex:grow-orders
$$ \begin{aligned} abac &= (c, a)(a, d) = (ca, ad) , \\ abad &= (c, a)(1, b) = (c, ab) , \\ acad &= (d, a)(1, b) = (d, ab) . \end{aligned} $$
一对元素的阶是两个阶的最小公倍数。$ca$是$ac$的逆元，因此它的阶是$8$，而$ad$的阶是$4$。所以$abac$的阶是$8$。$c$和$d$的阶都是$2$，$ab$的阶是$16$。因此$abad$和$acad$的阶是$16$。
:::

::: solution exr:grow-linear
设$s(j)$为长度为$j$的元素个数。

一个短球。至少有 $\frac{n}{2}$ 个整数 $k$ 满足 $\frac{n}{2} < k \leq n$，且它们的 $s(k)$ 之和至多为 $b(n) \leq Cn$。因此，其中有一个 $k$ 满足 $s(k) \leq 2C$。另外 $k > \frac{n}{2} \geq 4C^2 \geq 2C$，所以 $s(k) \leq k$。

*一个无限词。* 将集合$S$排好次序。对每个$g \in G$，令$w(g)$为$g$的最短词中按字典序排在最先的一个。如果$w(g)$的某一部分可以换成同一元素的一个等长但更靠前的词，那么$w(g)$就不会是第一个。所以$w(g)$的每个部分仍是$w(h)$词。有无限多个$w(g)$词，而$S$是有限的。所以某个首字母$s_1$出现无限多次；在这些词中，某个第二字母$s_2$出现无限多次；如此继续。这给出一个无限词$\xi = s_1s_2s_3 \cdots$，使它的每个有限部分都是$w(h)$词。

*这个词变得是周期性的。* 设$p(j)$为长度为$j$的不同部分在$\xi$中的个数。不同的部分是长度为$j$的词$w(h)$，由元素$h$的不同组合构成，因此$p(k) \leq s(k) \leq k$。每个部分都可以向右延伸，所以$p$是非递减的。若$p(1) = 1$，则$\xi$只有一个字母，它是周期为长度$1$的周期词。若$p(1) \geq 2$，则$p(j) = p(j + 1)$对某个$j < k$成立，否则$p(k) \geq k + 1$。对于这个$j$，长度为$j$的每个部分仅有一个字母可以接续。前$p(j) + 1$个位置中$\xi$的两个位置以相同的长度为$j$的部分开头，从那里起$\xi$按照相同的方式继续。因此$\xi$以一个长度为$l \leq p(j) \leq p(k) \leq 2C$的词$v$结束于$vvv \cdots$。

*子群。*$\xi$的每个部分都是最短词，所以$|v^i| = il$，其中$i \geq 1$。所以$v$有无穷阶。设$Z = \langle v \rangle$，并设$m$为$Zg$的陪集个数，或为$m = \infty$。以这些陪集为顶点、边从$Zg$指向$Zgs$的图是连通的。所以对从$Z$起的每个距离直到最大距离，都有一个陪集，并且至少有$\min(m, \lfloor \frac{n}{2} \rfloor + 1)$个陪集的距离不超过$\frac{n}{2}$。在其中每个陪集里取一个元素$g$，满足$|g| \leq \frac{n}{2}$。这些元素$v^ig$满足$|i| \, l \leq \frac{n}{2}$，它们对不同的$i$和不同的陪集各不相同，并且都在$B(n)$中。这些$i$的个数是$2 \lfloor \frac{n}{2l} \rfloor + 1 \geq \frac{n}{2l} \geq \frac{n}{4C}$。所以
$$ \frac{n}{4C} \cdot \min \Big( m, \Big\lfloor \frac{n}{2} \Big\rfloor + 1 \Big) \leq b(n) \leq Cn , $$
最小值至多为 $4C^2$。由于 $\lfloor \frac{n}{2} \rfloor + 1 > \frac{n}{2} \geq 4C^2$，最小值是 $m$。因此 $m \leq 4C^2$。

*备注.* 来源@wilkievandendries1984对一个球有条件，且对索引给出了另一个界限。
:::

::: solution exr:grow-harmonic-dimension
数$E_n(f)$是一个来自$\mathcal{H}_n$上标量积的范数的平方，因为满足$E_n(f) = 0$的函数是常值函数。对$|y| \leq 2$，从$f \mapsto f(y) - f(1)$到$\mathcal{H}_n$的线性映射是与元素$u_y \in \mathcal{H}_n$的乘积。设$M$为对称矩阵，其元素为$u_y(x) - u_y(1)$，即$u_x$与$u_y$的乘积。从$\mathcal{H}_n$到$\mathbb{R}^{B(2)}$、坐标为$f(y) - f(1)$的映射，其与自身的伴随的乘积为$M$。所以$M$的特征值是$\sum_{|x| \leq 2}(f(x) - f(1))^2$在满足$E_n(f) = 1$的正交方向上的取值，而最大特征值就是最大值。在$B(n)$上、在球面上取值为$0$的函数与$\mathcal{H}_n$关于$E_n$正交。所以$u_y$是两个线性方程解之差：一个在整个球上，一个在球面上取值为$0$。程序用共轭梯度法求出这两个解。

| | $n = 3$ | $n = 5$ | $n = 9$ |
| --- | --- | --- | --- |
| $\mathbb{Z}^2$，第一和第二 | $20.34$ | $18.30$ | $16.99$ |
| $\mathbb{Z}^2$，第三 | $8.10$ | $2.86$ | $0.86$ |
| $H(\mathbb{Z})$，第一和第二 | $232.4$ | $137.9$ | $115.4$ |
| $H(\mathbb{Z})$，第三 | $232.4$ | $50.9$ | $15.1$ |

在两个组中，有两个特征值保持较大，第三个变得很小。一个调和函数$f$满足$\operatorname{Lip}(f) \leq 1$，对所有$n$有$E_n(f) \leq |S|$。如果这三个函数对$B(2)$有至多常数的独立限制，那么三个特征值将始终大于某个正数。因此，这些数值表明，在两个组中，调和利普希茨函数的维数为$2$，至多相差常数。关于$\mathbb{Z}^2$，我们在@ex:grow-harmonic中证明了这一点。它们是$p$与$q$的组合。
:::

::: solution exr:grow-lean-submultiplicative
我们对 $n$ 进行归纳。步骤利用了 $n$ 和 $1$ 的不等式。

```lean
example (b : ℕ → ℕ) (k : ℕ) (h0 : b 0 = 1) (h1 : b 1 = 2 * k + 1)
    (hb : ∀ m n, b (m + n) ≤ b m * b n) (n : ℕ) :
    b n ≤ (2 * k + 1) ^ n := by
  induction n with
  | zero => simp [h0]
  | succ n ih =>
    calc b (n + 1) ≤ b n * b 1 := hb n 1
      _ ≤ (2 * k + 1) ^ n * (2 * k + 1) := by
        rw [h1]
        exact Nat.mul_le_mul_right _ ih
      _ = (2 * k + 1) ^ (n + 1) := (pow_succ _ n).symm
```
:::
