---
title: 答案与解法
---

## 自我检测

::: answer chk:divl-examples
1. $2 [0] - [1] - \infty$，由@eq:divl-rational-divisor得出。函数$(z - i)^2/z$的除子是$2 [i] - [0] - \infty$。
2. $\operatorname{div}(1/x) = 2 \infty - P_+ - P_-$，以及 $\operatorname{div}(x^2/y) = 2 P_+ + 2 P_- - Q_0 - \dots - Q_4 + \infty$，因为 $x^2/y$在 $\infty$处具有阶数 $-4 + 5 = 1$。
3. $\operatorname{div} x + \operatorname{div}(dx/y) = P_+ + P_- - 2 \infty + 2 \infty = P_+ + P_-$.
:::

::: answer chk:divl-divisors
1. $\deg D = 2 - 3 + 1 = 0$，且$f = (z - 1)^2/z^3$在$\infty$处具有阶$3 - 2 = 1$。
2. 由@prop:divl-torus-classes可知，这恰好当在$\mathbb{C}/\Lambda$中$4a = 0$时成立。解为满足$0 \leq m, n \leq 3$的$a = \frac{1}{4} (m \omega_1 + n \omega_2)$，所以共有$16$个。
3. $\operatorname{div}(x - 1) = 2 Q_0 - 2 \infty$，因为$x - 1$在$Q_0$处有二重零点，而$x$在$\infty$处有极点。若$Q_0 \sim \infty$，则$X$会与$\mathbb{P}^1$双全纯同构，但它的亏格是$2$。
:::

::: answer chk:divl-spaces
1. $1, 1/z, 1/z^2$是$L(2 [0])$的一组基。空间$L(\infty - [1])$中的函数是次数至多为$1$且以$1$为零点的多项式，所以$z - 1$是一组基。
2. $1/(\wp - \wp(a))$。由@eq:divl-wp可知，它的除子是$2 [0] - [a] - [-a]$，因此它属于这个空间。除子$[a] + [-a] - 2 [0]$是主除子，所以维数为$1$。
3. 空间$L(2 \infty)$中的函数是$\alpha + \beta x$。函数在$P_+$处的值是$\alpha$，所以$L(2 \infty - P_+)$的基是$x$。由于$x$也在$P_-$处取零，$L(2 \infty - P_+ - P_-)$是同一个空间。这两个空间的维数都是$1$。
:::

::: answer chk:divl-bundles
1. 在$U_0$上$f_0 = z - 1$，在$U_1$上$f_1 = 1$，所以$g_{10} = 1/(z - 1)$。函数$f = 1/(z - 1)$有$\operatorname{div} f + [1] = \infty$。
2. $\mathbb{C}/\Lambda$的图$z$彼此相差常数，所以所有$dz_j/dz_i$都是$1$。另外，$dz$是没有零点和极点的截面，所以$K = 0$。
3. $t = f s$，其中$f$是亚纯函数，即坐标的商。所以$\operatorname{div} t - \operatorname{div} s = \operatorname{div} f$。
:::

::: answer chk:divl-degree
1. $\lambda_1 = 1/5$这个常数在@eq:divl-isomorphic中使其变为$z^3$，它与$n = -3$是@eq:divl-on。次数是$-3$。
2. $s$的除子是次数为$0$的有效除子，所以它是$0$。由@thm:divl-bundle-divisor的第2部分，$L \cong O(0)$，即平凡线丛。
3. 图$z$的过渡函数是$1$，所以$h = 1$在所有图中都满足@eq:divl-metric，并有$|dz|^2 = 1$。曲率为$\bar{\partial} \partial \log 1 = 0$，与次数$0$一致。
:::

::: answer chk:divl-linear-systems
1. $L(2 \infty)$由$a + b z + c z^2$组成，所以$|2 \infty|$是以$(a : b : c)$为坐标的射影平面。它的元素是$\mathbb{P}^1$中成对的点。多项式$z$给出$\operatorname{div} z + 2 \infty = [0] + \infty$。
2. 次数为$0$的有效除子就是$0$；而$0 \sim [p] - [q]$将根据@prop:divl-torus-classes意味着$p = q$。
3. 这条直线的除子是$3 [a]$，所以$3a = 0$。这样的点有$9$个，其中$a = \frac{1}{3} (m \omega_1 + n \omega_2)$个满足$0 \leq m, n \leq 2$，而$a = 0$是其中之一。反过来，如果$3a = 0$，那么$3 [a] \sim 3 [0]$，所以一条直线的除子是$3 [a]$。
:::

## 练习题

::: solution exr:divl-rational
1. $f = (z - 1)(z + 1)/z$，所以$\operatorname{div} f = [1] + [-1] - [0] - \infty$，其次数为$0$。
2. $df = (1 + z^{-2}) \, dz = \frac{z^2 + 1}{z^2} \, dz$。它在$\pm i$处有单零点，在$0$处有二阶极点。在$\infty$处，函数$f$有单极点，所以由@eq:sdf-order-df可知$df$有二阶极点。因此$\operatorname{div}(df) = [i] + [-i] - 2 [0] - 2 \infty$，其次数为$-2$。
:::

::: solution exr:divl-equivalence
1. 由@eq:divl-div-product和$\operatorname{div} 1 = 0$可知，主除子构成$\operatorname{Div}(X)$的一个子群。关系$\sim$是关于这个子群的同余关系。具体来说：$D - D = \operatorname{div} 1$。如果$D - E = \operatorname{div} f$，那么$E - D = \operatorname{div}(1/f)$。如果还有$E - F = \operatorname{div} g$，那么$D - F = \operatorname{div}(fg)$。如果$D - D' = \operatorname{div} f$且$E - E' = \operatorname{div} g$，那么$(D + E) - (D' + E') = \operatorname{div}(fg)$。
2. 所有系数至少为$0$，它们的和是$0$，因此每个系数都是$0$。
:::

::: solution exr:divl-sphere-space
1. $1, z, z^2$，并且$l(D) = 3 = 2 + 1$。
2. 在$0$和$1$处至多为单极点、在$\infty$处无极点的一个函数，用部分分式表示为$a + b/z + c/(z - 1)$。基是$1, 1/z, 1/(z - 1)$，并且$l(D) = 3 = 2 + 1$。
3. 这些是次数至多为$3$且能被$(z - 1)^2$整除的多项式。基是$(z - 1)^2, z (z - 1)^2$，并且$l(D) = 2 = 1 + 1$。
:::

::: solution exr:divl-base-points
点$\infty$是$|n \infty|$的基点，恰好当$l((n - 1) \infty) = l(n \infty)$。对于$n = 0$，有$l(- \infty) = 0$和$l(0) = 1$，所以它不是基点。由@eq:divl-genus-two-dimensions可知，$n = 0, \dots, 6$时的值是$1, 1, 2, 2, 3, 4, 5$。当$n = 1$和$n = 3$时，这个值不变。所以，$\infty$是$n = 1$和$n = 3$的基点，但不是$n = 0, 2, 4, 5, 6$的基点。常数$1 \in L(n \infty)$给出的除子是$n \infty \in |n \infty|$，它不含点$p \neq \infty$。所以这样的$p$都不是基点。
:::

::: solution exr:divl-sphere-bundle
1. 在$U_0$上，函数$z (z - 1)$在$0$和$1$处有单零点，没有其他零点。在$U_1$上，函数$1 - w = (z - 1)/z$是全纯的，在$w = 1$处有单零点，即在$z = 1$处有单零点，没有其他零点。所以两者都是$[0] + [1]$的局部方程。过渡函数是$g_{10} = f_1/f_0 = \frac{z - 1}{z} \cdot \frac{1}{z (z - 1)} = z^{-2}$，即@eq:divl-on，其中$n = 2$。
2. 这里$s_1 = w^2 s_0(1/w)$。对于$s_0 = z^2 + 1$，它是$1 + w^2$，在$\infty$处取值为$1$，所以除子为$[i] + [-i]$。对于$s_0 = z$，它是$w$，所以除子为$[0] + \infty$。对于$s_0 = 1$，它是$w^2$，所以除子为$2 \infty$。它们的次数都是$2$。
:::

::: solution exr:divl-torsion
1. 我们有$(y - i)(y + i) = y^2 + 1 = x^5$。在$P_+$处，因子$y + i$的值为$2i$，而$x$是一个坐标图，所以$y - i$的阶为$5$。若$y - i$有零点，则$x = 0$且$y = i$，所以没有其他零点。$\infty$处的极点就是$y$的极点，阶为$5$。
2. 由第1部分可知，五倍的类是$0$。所以它的阶是$1$或$5$。如果它是$1$，那么$P_+ \sim \infty$，且$X$与$\mathbb{P}^1$双全纯等价。但$X$的亏格是$2$。
3. $x - 1$在$Q_0$处有二重零点，所以$\operatorname{div}(x - 1) = 2 Q_0 - 2 \infty$。由$2y \, dy = 5x^4 \, dx$可得：在$y \neq 0$处，$x$是一个坐标图，且$dy = \frac{5 x^4}{2y} \, dx$在$P_+$和$P_-$处有阶为$4$的零点。在$Q_k$处，函数$y$是一个坐标图，所以$dy$的阶为$0$。在$\infty$处，阶为$-5 - 1 = -6$。所以$\operatorname{div}(dy) = 4 P_+ + 4 P_- - 6 \infty$，次数为$2 = 2g - 2$。
:::

::: solution exr:divl-degree-zero
1. 如果$f \in L(D)$不是$0$，那么$\operatorname{div} f + D$是次数为$0$的有效除子，所以由@exr:divl-equivalence得它就是$0$，且$D = \operatorname{div}(1/f)$是主除子。所以如果$D$不是主除子，则$l(D) = 0$。如果$D$是主除子，那么$D \sim 0$和$l(D) = l(0) = 1$。
2. $K$的次数是$2g - 2 = 0$。由@prop:divl-canonical-bundle得$\dim \Omega(X) = l(K)$。由第1部分可知，若$K$是主除子，则它为$1$，否则为$0$。若$\omega \in \Omega(X)$不是$0$，则$\operatorname{div} \omega$是次数为$0$的有效除子，所以是$0$，且$\omega$没有零点。
:::

::: solution exr:divl-tensor
1. 取一组覆盖，在相同的集合$U_i$上，$f_i$是$D$的局部方程，$e_i$是$E$的局部方程。那么$f_i e_i$是$D + E$的局部方程。$O(D + E)$的过渡函数是$f_i e_i/(f_j e_j)$，即$f_i/f_j$与$e_i/e_j$的乘积，这也是$O(D) \otimes O(E)$的过渡函数。
2. $f f_i$与$g e_i$的乘积是$f g \, f_i e_i$。所以该映射是$(f, g) \mapsto fg$。对于$\mathbb{P}^1$上的$D = - \infty$和$E = \infty$，有$L(D) = 0$，所以所有乘积都是$0$，但$L(D + E) = L(0) = \mathbb{C}$。
:::

::: solution exr:divl-torus-functions
1. 由@thm:divl-dimension-bound的第3部分可知，$l(n [0])$等于$l((n - 1) [0])$或多1，并且恰好多1当且仅当存在一个函数，在$[0]$处有阶为$n$的极点，且没有其他极点。我们有$l(0) = 1$。对于$n = 1$，不存在这样的函数（@cor:ell-no-order-one）。对于$n = 2, 3, 4$，函数$\wp$、$\wp'$和$\wp^2$都是例子。所以$n = 0, \dots, 4$的取值是$1, 1, 2, 3, 4$。
2. 对$\wp'^2 = 4 \wp^3 - g_2 \wp - g_3$求导，并除以$2 \wp'$。得到$\wp'' = 6 \wp^2 - \frac{g_2}{2}$。因此$\wp^2 = \frac{1}{6} \wp'' + \frac{g_2}{12}$。
3. 取
$$ f(z) = \det \begin{pmatrix} 1 & \wp(z) & \wp'(z) \\ 1 & \wp(a) & \wp'(a) \\ 1 & \wp(b) & \wp'(b) \end{pmatrix} . $$
它属于$L(3 [0])$，并在$a$和$b$处为零，此时两行相等。$\wp'$的系数是$\wp(b) - \wp(a)$，它不是$0$，因为$b \neq \pm a$。所以$f$有阶为$3$的极点，且由@prop:divl-torus-classes得$\operatorname{div} f = [a] + [b] + [c] - 3 [0]$，其中$a + b + c = 0$。若$c$是$a$或$b$，则该零点是二重的。
:::

::: solution exr:divl-degree-two
1. 次数为$2$的有效除子是$[p] + [q]$。由@prop:divl-torus-classes可知，它等价于$D$当且仅当$p + q = S(D)$。
2. 由@prop:divl-torus-spaces得$l(D) = 2$，且对每个$p$有$l(D - p) = 1$，因为$D - p$的次数为$1$。所以由@eq:divl-base-point-free可知$|D|$无基点。设$f_0, f_1$是$L(D)$的一组基。除子$E_0 = \operatorname{div} f_0 + D$和$E_1 = \operatorname{div} f_1 + D$没有公共点，否则公共点就是基点：任意组合$a_0 f_0 + a_1 f_1$对所有$a_0, a_1$都属于$L(D - p)$。函数$f_0/f_1$的除子是$E_0 - E_1$，所以它有两个零点。它的次数是$2$，并且它是$\varphi_D$。
3. 由@thm:divl-linear-system-map可知，$\mathbb{P}^1$上每点的纤维都是$|D|$中的除子$[p] + [q]$。点$p$是分歧点，当且仅当$q = p$，即$2p = S(D)$。这个方程在$\mathbb{C}/\Lambda$中有四个解，它们相差半周期。
:::

::: solution exr:divl-dimension-equality
选取一点$p$，令$E = D - (d - 1) p$为次数为$1$的除子。由@thm:divl-dimension-bound的第3部分可知，每一步至多把维数降低$1$，所以$l(E) \geq d + 1 - (d - 1) = 2$。设$f_0, f_1 \in L(E)$线性无关。除子$\operatorname{div} f_j + E$是次数为$1$的有效除子，所以它们是点$q_0$和$q_1$。它们不同，因为$f_0$和$f_1$不成比例（@thm:divl-principal-degree）。函数$f_0/f_1$的除子是$q_0 - q_1$。所以它恰好有一个极点，阶为$1$，并且由@cor:brc-simple-pole可知$X$与$\mathbb{P}^1$双全纯等价。
:::

::: solution exr:divl-trivial-bundle
1. 从平凡丛到$L$的同构把截面$1$映为无零点的全纯截面。反之，设$s$是这样的截面，坐标为$s_i$。那么$g_{ij} = s_i s_j^{-1}$，即@eq:divl-isomorphic，其中$\lambda_i = s_i$，过渡函数为平凡的$1$。所以$L$是平凡的。
2. 若$L$是平凡的，则$L^{-1}$也是平凡的，且二者都有截面$1$。反之，设$s$和$t$是$L$和$L^{-1}$的非零全纯截面。那么$s_i t_i = (g_{ij} s_j)(g_{ij}^{-1} t_j) = s_j t_j$，所以这些乘积构成$X$上的一个全纯函数。由@thm:rsurf-compact-constant可知它是常数。它不是$0$，因为$s$和$t$只有有限个零点。所以$s$没有零点，第1部分适用。
3. 从$L$到自身的同构由无零点的全纯函数$\lambda_i$给出，且满足$g_{ij} = \lambda_i g_{ij} \lambda_j^{-1}$。所以在重叠处有$\lambda_i = \lambda_j$。它们构成$X$上的一个全纯函数，该函数是常数。
:::

::: solution exr:divl-canonical-metric
1. 由$dw = - dz/z^2$得$|dw|^2 = |z|^{-4} (1 + |z|^2)^2 = (1 + |z|^{-2})^2 = (1 + |w|^2)^2$。这个表达式在$w = 0$处光滑且为正。
2. 在标架$dz$中，度量为$h = (1 + |z|^2)^2$，所以$\log h = -2 \log h_0$，其中$h_0$是@prop:divl-fubini-study的。$h_0$的曲率是它的$-2$倍，所以积分是$-2 = 2 \cdot 0 - 2$。
3. 形式$\alpha = \partial \log h_0 = - \bar{z} \, dz/(1 + |z|^2)$在圆盘上是光滑的，且$d \alpha = \Theta$。在$|z| = R$上，有$\bar{z} \, dz = R^2 \, dz/z$。所以
$$ \int_{|z| < R} \Theta = \oint_{|z| = R} \alpha = - \frac{R^2}{1 + R^2} \, 2 \pi i , \qquad \frac{i}{2 \pi} \int_{|z| < R} \Theta = \frac{R^2}{1 + R^2} . $$
:::

::: solution exr:divl-quartic
1. 这些函数在$[0]$处有阶为$0, 2, 3, 4$的极点，没有其他极点。所以它们属于$L(4 [0])$，并且线性无关，由@prop:divl-torus-spaces得$l(4 [0]) = 4$。
2. 在$0$附近除以$\wp^2$。映射是$(1/\wp^2 : 1/\wp : \wp'/\wp^2 : 1)$，所以$\varphi(0) = (0 : 0 : 0 : 1)$。坐标$\wp'/\wp^2 = -2z + \cdots$在$0$处的导数非零。在$[0]$之外，第一个坐标是$1$，所以只在$0$处取到$\varphi(0)$。在那里，坐标$\wp$和$\wp'$按@prop:ell-torus-curve区分点，并且$\wp'$、$\wp''$中有一个不是$0$，正如@prop:divl-torus-cubic的证明中那样。所以$\varphi$是嵌入。
3. 由@thm:ell-differential-equation可知，像满足这两个方程。反之，设$(X_0 : X_1 : X_2 : X_3)$满足它们。若$X_0 = 0$，则$X_1 = 0$，进而$X_2 = 0$，该点就是$\varphi(0)$。若$X_0 = 1$，则$X_3 = X_1^2$且$X_2^2 = 4 X_1^3 - g_2 X_1 - g_3$。由@prop:ell-torus-curve可知，存在$z \notin \Lambda$，使得$\wp(z) = X_1$且$\wp'(z) = X_2$。
:::

::: solution exr:divl-dedekind-weber
我们用两个事实。若$v(a) < v(b)$，则$v(a + b) = v(a)$，否则$v(a) \geq \min(v(a + b), v(-b)) > v(a)$。又由@prop:divl-hyperelliptic-basis可知，$\mathbb{C}[x, y]$是$M$中在$\infty$之外无极点的函数环。每个$f \in M$都是这类函数的商$q_1/q_2$，且$q_2 \neq 0$，因为$x$中关于$q_2$的多项式在$f$的有限极点处有高阶零点，可以消去这些极点。

1. 由$2 v(y) = v(h(x)) \geq 0$得$v(y) \geq 0$。所以$v \geq 0$在$\mathbb{C}[x, y]$的非零元素上成立。假设对所有$a \in \mathbb{C}$都有$v(x - a) = 0$。那么$v = 0$在$x$中的非零多项式上成立，因而在$\mathbb{C}(x)$上成立，并且$v(y) = 0$。每个$f \in M$都是$a + b y$，其中$a, b \in \mathbb{C}(x)$，所以对所有$f \neq 0$有$v(f) \geq 0$。对$1/f$也有$v(f) \leq 0$。这与$v$是满射矛盾。所以存在$a$，满足$v(x - a) > 0$。令$b^2 = h(a)$。那么$(y - b)(y + b) = h(x) - h(a)$是$x - a$的倍数，所以$v(y - b) > 0$或$v(y + b) > 0$。选择$b$的符号，使$v(y - b) > 0$，并令$P = (a, b)$。每个$q \in \mathbb{C}[x, y]$都是$q(P) + (x - a) q' + (y - b) q''$，其中$q', q'' \in \mathbb{C}[x, y]$。所以若$q(P) \neq 0$，则$v(q) = 0$；若$q(P) = 0$，则$q \in I$。
2. 设$f = q_1/q_2$如上所述。由于$\operatorname{ord}_P f = 0$、$q_1$和$q_2$在$P$处具有相同阶数$m \geq 0$。设$r = (y + b)/(x - a)$。若$b \neq 0$，则$r$在$P$处的阶数为$-1$，且在$(a, -b)$处无极点，其中$y + b$消失，而$x - a$有一个一阶零点。若$b = 0$，则$r$在$P$处的阶数为$1 - 2 = -1$。在两种情况下，$r$在$\infty$之外无其他极点。因此，$q_1 r^m$与$q_2 r^m$属于$\mathbb{C}[x, y]$，在$P$处无零点，且其商为$f$。由第1部分可知，$v(f) = 0$。现在设$t = x - a$当$b \neq 0$时，且设$t = y$当$b = 0$时。则有$\operatorname{ord}_P t = 1$和$v(t) > 0$。对于$f \in M$，其中$k = \operatorname{ord}_P f$，函数$f t^{-k}$在$P$处的阶数为$0$，所以$v(f) = k \, v(t)$。由于$v$是满射，故$v(t) = 1$，且$v = \operatorname{ord}_P$。
3. 设 $v(x) = -m < 0$。由第一个事实 $v(h(x)) = -(2g + 1) m$，且这即是 $2 v(y)$。所以 $m = 2e$为整数 $e \geq 1$，且 $v(x^i y^j) = - e (2i + (2g + 1) j) = e \operatorname{ord}_\infty(x^i y^j)$。对于 $j \leq 1$，这些数值对不同的 $(i, j)$而言各不相同。因此由第一个事实 $v(q) = e \operatorname{ord}_\infty q$，对每个非零的 $q \in \mathbb{C}[x, y]$成立，然后对每个 $f \in M$也成立。由于 $v$是满射，故有 $e = 1$。不同点对应不同的赋值：$\operatorname{ord}_\infty$在 $x$上为负，而 $P = (a, b)$是$x - a$和$y - b$均具有正阶的唯一点。
:::

::: solution exr:divl-brill-noether
1. 微分$f \omega_i$至多有单极点，且只在点$p_k$处。在那里$f \omega_i = (c_k/z_k + \cdots)(w_i(p_k) + \cdots) \, dz_k$，所以其留数为$c_k B_{ik}$。由@thm:sdf-residue-theorem，留数之和为$0$。
2. 映射 $L(D) \to \mathbb{C}^d$、$f \mapsto (c_1, \dots, c_d)$是线性的。它的核由全纯函数、常数函数组成，维数为 $1$。由第1部分可知，其像位于$c$空间中，且满足$B c = 0$，维数为 $d - \operatorname{rank} B$。因此 $l(D) \leq 1 + d - \operatorname{rank} B$。
3. 由@prop:divl-canonical-bundle与$K = 2 \infty$，$dx/y$和$x \, dx/y$构成$\Omega(X)$的一个基。若$x(p) = x(q)$，则$q = \sigma(p)$，且$x - x(p)$有因式$p + q - 2 \infty$。因此$D \sim 2 \infty$和$l(D) = 2$。设$x(p) \neq x(q)$。微分$dx/y$在$\infty$之外无零点，故其在$p$处的系数$e_1$和在$q$处的系数$e_2$均不为$0$。矩阵为
$$ B = \begin{pmatrix} e_1 & e_2 \\ x(p) \, e_1 & x(q) \, e_2 \end{pmatrix} , \qquad \det B = e_1 e_2 (x(q) - x(p)) \neq 0 . $$
所以 $\operatorname{rank} B = 2$ 和 $l(D) \leq 1$。常数位于 $L(D)$，因此 $l(D) = 1$。
:::

::: solution exr:divl-compute
1. $n = 0, 1, \dots, 10$的维度是$1, 1, 2, 2, 3, 4, 5, 6, 7, 8, 9$，$n + 1 - g = n - 1$取值为$-1, 0, 1, \dots, 9$。$n = 0, 1, 2$的情况不同，其中$l(n \infty)$比$2$大$1$，$1$。对于$3 \leq n \leq 10$，两者一致。对于$n = 10$，基础是$1, x, x^2, y, x^3, xy, x^4, x^2 y, x^5$，按极点顺序排列。
2. 程序打印$P_+ + P_- - 2 \infty$对应$x$，五个点$Q_k$和$-5 \infty$对应$y$，以及对应$x - 1 + y$的点$Q_0$，四个点$(r, 1 - r)$带有$r^4 + r^3 + r^2 + 2 = (r^2 - r + 1)(r^2 + 2r + 2) = 0$，和$-5 \infty$。所有角度均为$0$。该包的测试会验证这一点。
:::

::: solution exr:divl-lean
这两个定理是两个命题。第二个定理需要$c \neq 0$，因为对于$c = 0$，乘积是零函数，Mathlib 给出的因式是$0$。

```lean
import Mathlib.Analysis.Complex.Basic
import Mathlib.Analysis.Meromorphic.Divisor

open MeromorphicOn

example (c : ℂ) (U : Set ℂ) : divisor (fun _ : ℂ => c) U = 0 := by
  exact divisor_const c

example (c : ℂ) (hc : c ≠ 0) (f : ℂ → ℂ) (U : Set ℂ) :
    divisor (c • f) U = divisor f U := by
  exact divisor_const_smul hc
```
:::
