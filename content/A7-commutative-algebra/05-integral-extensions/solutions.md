---
title: 答案与解法
---

## 自我检测

::: answer chk:intx-opening
1. 由@eq:intx-omega，得$\omega^3 = \omega^2 - \omega = -1$。然后$\omega^5 = \omega^3 \omega^2 = -(\omega - 1) = 1 - \omega$。
2. $x^2 - x - 1$，因为 $\bigl((1 + \sqrt 5)/2\bigr)^2 = (3 + \sqrt 5)/2 = (1 + \sqrt 5)/2 + 1$。
3. $N(2 + \omega) = 4 + 2 + 1 = 7$，其共轭为$2 + \bar\omega = 3 - \omega$。确实$(2 + \omega)(3 - \omega) = 6 + \omega - \omega^2 = 7$。
:::

::: answer chk:intx-integral
1. 这里$i \cdot 1 = i$和$i \cdot i = -1$，所以$P = \begin{pmatrix} 0 & 1 \\ -1 & 0 \end{pmatrix}$和$\det(xI_2 - P) = x^2 + 1$。这个技巧给出$i^2 + 1 = 0$。
2. 它作为环由$\tfrac12$生成。$\mathbb{Z}[\tfrac12]$中有限多个元素有公分母$2^N$，所以它们的$\mathbb{Z}$-线性张成不包含$2^{-N-1}$。
3. 将@eq:intx-integral-equation乘以$a^n$得$(ab)^n + a a_1 (ab)^{n-1} + \dots + a^n a_n = 0$。对于$a + b$，多项式$f(x - a)$是$A$上的首一多项式，次数为$n$，根为$a + b$。
:::

::: answer chk:intx-closure
1. $(3 + \sqrt{-7})/2$满足$t = 3$和$n = (9 + 7)/4 = 4$，所以它是整的，是$x^2 - 3x + 4$的根。$(1 + \sqrt{-7})/4$满足$t = \tfrac12$，所以它不是。
2. $3 \equiv 3$和$-6 \equiv 2 \pmod 4$，所以$\mathbb{Z}[\sqrt 3]$和$\mathbb{Z}[\sqrt{-6}]$是整闭的。$13 \equiv 1 \pmod 4$，所以$(1 + \sqrt{13})/2$不在$\mathbb{Z}[\sqrt{13}]$中。
3. 设$S = \mathbb{Z} \setminus p\mathbb{Z}$。由@prop:intx-quadratic可知，$\mathbb{Z}[\sqrt{-3}]$在$\mathbb{Q}(\sqrt{-3})$中的整闭包是$\mathbb{Z}[\omega]$。由@prop:intx-normal-local的第1部分可知，$S^{-1}\mathbb{Z}[\sqrt{-3}]$在$\mathbb{Q}(\sqrt{-3})$中的整闭包是$S^{-1}\mathbb{Z}[\omega]$。对于$p = 3$，$2 \in S$成立，且$\omega = (1 + \sqrt{-3})/2$属于$S^{-1}\mathbb{Z}[\sqrt{-3}]$，因此这两个环相同。对于$p = 2$，$S^{-1}\mathbb{Z}[\sqrt{-3}]$中的每个元素都是$(a + b\sqrt{-3})/s$，其中$s$为奇数，而$\omega$不具有这种形式。
:::

::: answer chk:intx-going-up
1. $\mathbb{Z}[\sqrt{-5}]/(2) \cong \mathbb{F}_2[x]/(x^2 + 1) = \mathbb{F}_2[x]/((x + 1)^2)$只有一个素理想。所以，位于$2$之上的唯一素理想是$(2, 1 + \sqrt{-5})$，不可比性无需验证。
2. $(x - 1, y - 1)$和$(x - 1, y + 1)$是抛物线$x = y^2$上$x = 1$的两个点。
3. $\mathbb{Q}$在$\mathbb{Z}$上不是整的，因为$\tfrac12$不是整元素。而且$\dim \mathbb{Q} = 0 \ne 1 = \dim \mathbb{Z}$。
:::

::: answer chk:intx-going-down
1. 位于$(5)$之上的素理想是$(2 + i)$和$(2 - i)$。位于$(5)$之上的一个素理想包含$5 = (2 + i)(2 - i)$，因此它包含$2 + i$或$2 - i$。$(2 + i)$和$(2 - i)$都位于$(5)$之上，所以由@prop:intx-incomparability可知，该素理想就是其中之一。在模$(x - 2, 2 - i)$下，有$i \equiv 2$，所以在$\mathbb{F}_5$中$2 + i \equiv 4 \not\equiv 0$。只有$(2 - i)$位于其中。
2. 若在整环$B$中$as = 0$，则$a = 0$或$s = 0$。但$0 \in \mathfrak{p}'$且$0 \in \mathfrak{q}$。
3. 是的。基$\mathbb{Z}$是整闭的，且$\mathbb{Z}[\sqrt{-3}]$是整环。它本身不必是整闭的。直接地：任意$\mathfrak{q}$在$(p)$上的$(0)$包含$(0)$.
:::

::: answer chk:intx-gaussian
1. $x^2 + 1$模$13$的根是$5$和$8$。于是$(13, i - 5) = (3 + 2i)$，因为$3 + 2 \cdot 5 = 13$且$N(3 + 2i) = 13$。同样地，$(13, i - 8) = (13, i + 5) = (3 - 2i)$。
2. 假设$(3) = IJ$。理想$(3)$是素理想，并且包含$IJ$，所以它包含$I$。又由$(3) = IJ \subseteq I$得$I = (3)$。于是$3 \in 3J$，所以$1 \in J$。
3. 模$7$时，$x^2 + 5 \equiv x^2 - 2 = (x - 3)(x + 3)$，所以$g = 2$和$f = 1$。模$11$时，$x^2 + 5 \equiv x^2 - 6$，而$6$不是模$11$的平方。所以$g = 1$和$f = 2$。
:::

::: answer chk:intx-finite
1. $\operatorname{Tr}(1) = 2$、$\operatorname{Tr}(2i) = 0$和$\operatorname{Tr}(-4) = -8$，所以$\operatorname{disc}\mathbb{Z}[2i] = -16 = 2^2 \cdot (-4)$。指数是$2$。
2. $1/2$和$\sqrt 2/4$。例如，$\operatorname{Tr}(\sqrt 2 \cdot \sqrt 2/4) = \operatorname{Tr}(\tfrac12) = 1$。
3. 这里$L = K$，而从$L$到$K$的迹是恒等映射。所以$\operatorname{Tr}(\omega) = \omega \notin A$，尽管$\omega$在$A$上是整的。最小多项式$x - \omega$不在$A[x]$中，因此@lem:intx-minpoly不成立。
:::

## 练习题

::: solution exr:intx-sqrt2-sqrt3
设$\alpha = \sqrt 2 + \sqrt 3$。则$\alpha^2 = 5 + 2\sqrt 6$，所以$(\alpha^2 - 5)^2 = 24$和$\alpha^4 - 10\alpha^2 + 1 = 0$。接下来，$\alpha^3 = 11\sqrt 2 + 9\sqrt 3$，所以$\sqrt 2 = (\alpha^3 - 9\alpha)/2$和$\sqrt 3 = \alpha - \sqrt 2$都在$\mathbb{Q}(\alpha)$中。因此$\mathbb{Q}(\alpha) = \mathbb{Q}(\sqrt 2, \sqrt 3)$。若$\sqrt 3 = a + b\sqrt 2$，其中$a, b \in \mathbb{Q}$，则$2ab = 0$，且$a^2 = 3$或$2b^2 = 3$，这是不可能的。所以$\sqrt 3 \notin \mathbb{Q}(\sqrt 2)$，次数为$4$，而次数为$4$的多项式是不可约的。它是$\mathbb{Z}$上的首一多项式，所以$\alpha$是整的。
:::

::: solution exr:intx-half
假设$2^{-n} + a_1 2^{-n+1} + \dots + a_n = 0$，其中$a_i \in \mathbb{Z}$。两边乘以$2^n$得$1 + 2a_1 + 4a_2 + \dots + 2^n a_n = 0$。模$2$时，这表示$1 \equiv 0$。
:::

::: solution exr:intx-sqrt5
由$\varphi = (1 + \sqrt 5)/2$可知，$\varphi^2 = (3 + \sqrt 5)/2 = \varphi + 1$。$\mathbb{Z}[\sqrt 5]$的元素形如$a + b\sqrt 5$，其中$a, b$为整数，而$\varphi$有$a = b = \tfrac12$。它属于分式域$\mathbb{Q}(\sqrt 5)$，并且是整的，所以$\mathbb{Z}[\sqrt 5]$不是整闭的。
:::

::: solution exr:intx-tower
1. 将$z \in A''$写成$\sum_j a'_j y_j$，其中$a'_j \in A'$；并把每个$a'_j = \sum_i a_{ij} x_i$写成$a_{ij} \in A$。于是$z = \sum_{i, j} a_{ij} x_i y_j$。
2. 方程@eq:intx-integral-equation，其中$a_i \in A$，其系数属于每个环$A' \supseteq A$。
3. 对于命题的第2部分，由第2步可知，$b_l$在$A_{l-1}$上是整的。所以由@thm:intx-integral-criteria可知，$A_l$是有限$A_{l-1}$-模，再由第1步和归纳法可得结论。第4部分是对$B' \subseteq B'[c]$的相同论证。对于$\mathbb{Z}[\sqrt 2, \sqrt 3]$，$\mathbb{Z}[\sqrt 2]$的生成元是$1, \sqrt 2$，而$\mathbb{Z}[\sqrt 2][\sqrt 3]$在其上的生成元是$1, \sqrt 3$。所以$1, \sqrt 2, \sqrt 3, \sqrt 6$是生成元。
:::

::: solution exr:intx-ufd-normal
1. 将$a$和$b$写成单位与素元乘积的乘积。对两者中都出现的每个素元，按两者中较小的重数将它从两边约去。由于$b$只有有限多个素因子，这个过程会停止。
2. 证明与@prop:intx-ufd-normal的证明相同。由A4和@cor:pring-z-ufd可知，环$k[x, y]$是唯一分解整环，所以它是整闭的。
3. $\omega$属于$\mathbb{Q}(\sqrt{-3})$，是整的，且不在$\mathbb{Z}[\sqrt{-3}]$中。所以$\mathbb{Z}[\sqrt{-3}]$不是整闭的，由命题可知它不是唯一分解整环。在@eq:intx-four中，元素$2$和$1 \pm \sqrt{-3}$的范数为$4$，而没有元素的范数为$2$，因为$a^2 + 3b^2 = 2$无解。所以这三个元素都是不可约的。$\mathbb{Z}[\sqrt{-3}]$的单位是$\pm 1$，因为$a^2 + 3b^2 = 1$迫使$b = 0$。所以$2$不是$1 \pm \sqrt{-3}$的单位倍。
:::

::: solution exr:intx-quadratic
1. 令$t = 2r$，$w = 2s$。则$4n = t^2 + 3w^2$，所以$3w^2 \in \mathbb{Z}$，且$w \in \mathbb{Z}$，因为$w$的分母的平方整除$3$。现在$t^2 + 3w^2 \equiv t^2 - w^2 \equiv 0 \pmod 4$，而平方数模$4$要么是$0$，要么是$1$，所以$t \equiv w \pmod 2$。于是$x = (t - w)/2 + w\omega \in \mathbb{Z}[\omega]$。
2. 如同第1步，$w \in \mathbb{Z}$和$t^2 + 5w^2 \equiv t^2 + w^2 \equiv 0 \pmod 4$。由此推得$t$和$w$都是偶数，所以$r, s \in \mathbb{Z}$。反过来，这两个环在$\mathbb{Z}$上都是整的，因为$\omega$和$\sqrt{-5}$都是首一整数多项式的根。所以每个环都是整个整闭包。
3. $N(a + b\omega) = a^2 + ab + b^2$. 因为$4N = (2a + b)^2 + 3b^2$，条件$1$要求$|b| \le 1$，条件$3$要求$|b| \le 2$。逐一考察$b$的取值，就得到下面的列表。由$1$得$\pm 1$、$\pm\omega$、$\pm(1 - \omega)$这六个单位。由$3$得$\pm(1 + \omega)$、$\pm(2 - \omega)$、$\pm(1 - 2\omega)$，它们都是$\sqrt{-3} = 2\omega - 1$的相伴元。
:::

::: solution exr:intx-field
1. 若$a_n = 0$，则$b(b^{n-1} + \dots + a_{n-1}) = 0$。当$b \ne 0$时，第二个因子为零，得到一个次数更低的方程。
2. 证明与@prop:intx-field的相同。在$k[x]/(x^2)$中，$x$的类是$T^2$的根，因此该环在域$k$上整，但$x$是幂零元，不是单位。
3. 证明是第二部分的$\mathbb{Z}[i]/(1 + i) \cong \mathbb{F}_2$，所以$(1 + i)$是最大的。它包含$2 = -i(1 + i)^2$而不包含$1$，因此$(1 + i) \cap \mathbb{Z} = (2)$，正如命题所说，是最大的。
:::

::: solution exr:intx-cusp
1. $A \subseteq k[x] \subseteq k(x)$，且$x = x^3/x^2$在$A$的分式域中。因此这两个域都是$k(x)$。
2. $x$是$T^2 - x^2 \in A[T]$的根，因此由@prop:intx-tower知$k[x] = A[x]$是整的。它是唯一分解整环，所以是整闭的。
3. $k(x)$中在$A$上整的元素也在$k[x]$上整，因此属于$k[x]$。反之，$k[x]$在$A$上整。所以闭包是$k[x]$，它包含$x \notin A$。
:::

::: solution exr:intx-discriminant
1. $\operatorname{Tr}(1) = 2$、$\operatorname{Tr}(\sqrt{-5}) = 0$和$\operatorname{Tr}(-5) = -10$。对偶基是$1/2$和$-\sqrt{-5}/10$。格$\mathbb{Z}\tfrac12 + \mathbb{Z}\tfrac{\sqrt{-5}}{10}$包含$\mathbb{Z} + \mathbb{Z}\sqrt{-5}$，指数为$2 \cdot 10 = 20 = \lvert -20 \rvert$。
2. 乘以$\sqrt 2$在$\mathbb{Q}(\sqrt 2, \sqrt 3)$上的特征多项式为$(x^2 - 2)^2$，所以$\operatorname{Tr}(\sqrt 2) = 0$；对$\sqrt 3$和$\sqrt 6$同理。两个不同基向量的乘积是$\sqrt 2$、$\sqrt 3$或$\sqrt 6$的有理数倍，迹为$0$。各平方$1, 2, 3, 6$的迹分别为$4, 8, 12, 24$。因此判别式是$4 \cdot 8 \cdot 12 \cdot 24 = 9216$。
3. $y = (\sqrt 2 + \sqrt 6)/2$满足$y^2 = (8 + 4\sqrt 3)/4 = 2 + \sqrt 3$，所以$(y^2 - 2)^2 = 3$且$y^4 - 4y^2 + 1 = 0$。在基$1, \sqrt 2, \sqrt 3, \sqrt 6$下，$y$的坐标为$0, \tfrac12, 0, \tfrac12$，所以$y \notin \mathbb{Z}[\sqrt 2, \sqrt 3]$。
:::

::: solution exr:intx-integral-criteria
1. 设$\theta(m_i) = p_{i1} m_1 + p_{i2} m_2$，且$Q = xI_2 - P$。它的伴随矩阵是$\begin{pmatrix} x - p_{22} & p_{12} \\ p_{21} & x - p_{11} \end{pmatrix}$，将$Q (m_1, m_2)^{\mathsf T} = 0$乘以它得$\det(Q) m_i = 0$。这里$\det Q = x^2 - (p_{11} + p_{22})x + (p_{11}p_{22} - p_{12}p_{21})$，其中$I$中的两个下方系数都满足条件。
2. $C = \mathbb{Z}[\sqrt[3]{2}, \sqrt 2]$由六个乘积$\sqrt[3]{2}^a \sqrt 2^b$张成，其中$a < 3$和$b < 2$。它包含$\sqrt[3]{2} + \sqrt 2$。
3. 取$A = \mathbb{Z}$、$b = \tfrac12 \in \mathbb{Q}$和$M = \mathbb{Z}/3$，其中$\tfrac12$的作用是乘以$2$，即$2$模$3$的逆。则$M$是非零的$\mathbb{Z}[\tfrac12]$-模，且在$\mathbb{Z}$上有限，但$3M = 0$，所以它不是忠实的。
:::

::: solution exr:intx-lying-over
1. 对$b \in B$，其方程为@eq:intx-integral-equation且$s \in S$，除以$s^n$，如@prop:intx-normal-local的证明中所做。
2. 由Zorn引理，非零环有极大理想（A4，@prop:rquo-maximal-exists）。环$A_{\mathfrak{p}}$非零，因为$0 \notin A \setminus \mathfrak{p}$。由A6（@prop:injf-localization-exact），它嵌入$B_{\mathfrak{p}}$中，所以$B_{\mathfrak{p}} \ne 0$。
3. 证明与@thm:intx-lying-over的相同。模$x - 4$，环变为$k[y]/((y - 2)(y + 2))$，素理想为$(x - 4, y - 2)$和$(x - 4, y + 2)$。模$x$，它变为$k[y]/(y^2)$，素理想为$(x, y)$。
:::

::: solution exr:intx-normal-local
1. 用$s^n$除@eq:intx-integral-equation。
2. 这是@prop:intx-normal-local证明的后半部分。$(tb)^{n-i}$的系数是$\alpha_i = a_i s^i t^i / s_i$，它属于$A$，因为$s_i$整除$t$。设$E$为左边，于是$uE = 0$在$B$中成立。则得$u^n E = (utb)^n + \sum_i u^i \alpha_i (utb)^{n - i} = 0$，这是$utb$在$A$上的首一方程。需要元素$u$，因为$E = 0$只在$S^{-1}B$中成立。
3. $A_{x^2}$包含$x = x^3/x^2$和$1/x = x/x^2$，且每个$f/x^{2j}$都在$k[x, 1/x]$中。这个环是整闭环$k[x]$的局部化，因此由@prop:intx-normal-local的第1部分知它是整闭的。若$\mathfrak{m}$包含$x^2$，则$(x^3)^2 = (x^2)^3 \in \mathfrak{m}$，所以$x^3 \in \mathfrak{m}$且$\mathfrak{m} = (x^2, x^3)$。否则$A_{\mathfrak{m}}$是$A_{x^2}$的局部化，因而整闭。
:::

::: solution exr:intx-going-down
1. $(as)(a's') = (aa')(ss')$与$aa' \notin \mathfrak{p}'$和$ss' \notin \mathfrak{q}$，因为两者都是素数，且$1 = 1 \cdot 1 \in U$。关于$0$，见@chk:intx-going-down的答案。
2. 令$h(x) = a^{-r} m_y(ax)$。它是首一的，且$h(s) = a^{-r} m_y(as) = a^{-r} m_y(y) = 0$。在$K$上的分解$h = h_1 h_2$给出$m_y(x) = a^r h_1(x/a) h_2(x/a)$，这是$m_y$的分解，次数不变。所以$h$不可约，且它是$s$的极小多项式。
3. 取$a = 1$可知该素理想不包含$B \setminus \mathfrak{q}$，取$s = 1$可知它不包含$A \setminus \mathfrak{p}'$。在例中，$(2 + i)$包含$5$，位于$(x, 2 + i)$内，并收缩到$(5)$。若$as \in (2 + i)$且$a \in \mathbb{Z}[x]$，则$a \in (2 + i) \cap \mathbb{Z}[x] = (5)$或$s \in (2 + i) \subseteq \mathfrak{q}$。所以它不包含$U$。
:::

::: solution exr:intx-cusp-curve
1. 模$y^2 - x^3$，每个$f$都是$f_0(x) + y f_1(x)$的形式。于是$\varphi(f) = f_0(t^2) + t^3 f_1(t^2)$，其中第一部分只含偶次项，第二部分只含奇次项。所以由$\varphi(f) = 0$得$f_0 = f_1 = 0$。
2. $R$同构于$k[t^2, t^3]$，它是$k[t]$的子环。它的分式域包含$t = t^3/t^2$，即$y/x$的像，因此它等于$k(t)$。
3. 这是@exr:intx-cusp中取$t$为$x$的情形。
:::

::: solution exr:intx-going-down-fails
1. $y \in A$且$x^2 - x \in A$，并且$x$是$T^2 - T - (x^2 - x)$的根。所以$B = A[x]$是整元。若一个$f \in \mathfrak{p}'$在直线$x + y = 1$上为零，则$f(1, 0) = 0$。因为$f \in A$，也有$f(0, 0) = f(1, 0) = 0$，所以$f \in \mathfrak{p}$。元素$x^2 - x$属于$\mathfrak{p}$，但代入$y = 1 - x$后它变成$x^2 - x \neq 0$，所以它不在$(x + y - 1)B$中。
2. $g = (x + y - 1)(y - x)$满足$g(0, y) = y(y - 1) = g(1, y)$，所以$g \in \mathfrak{p}' \subseteq \mathfrak{q}'$。又有$x + y - 1 \notin \mathfrak{q}$，因为它在原点的值为$-1$。所以$x + y - 1 \notin \mathfrak{q}'$，且$y - x \in \mathfrak{q}'$。
3. $f(0, y) = 0 = f(1, y)$，所以$f \in A$。它属于$(y - x)B \subseteq \mathfrak{q}'$，所以$f \in \mathfrak{q}' \cap A = \mathfrak{p}' \subseteq (x + y - 1)B$。但$f(x, 1 - x) = x(x - 1)(1 - 2x) \ne 0$。所以这样的$\mathfrak{q}'$不存在。
:::

::: solution exr:intx-cohen-seidenberg
1. 给定$\mathfrak{q}_0$在$\mathfrak{p}_0$上，@thm:intx-going-up给出$\mathfrak{q}_1 \supseteq \mathfrak{q}_0$在$\mathfrak{p}_1$上，归纳继续进行。对于向下方向，设$A \subseteq B$是整扩张，其中$A$是整闭环。设$\mathfrak{p}_0 \subseteq \dots \subseteq \mathfrak{p}_n$是$A$中的素理想链，$\mathfrak{q}_n$是$\mathfrak{p}_n$上的素理想。则存在素理想$\mathfrak{q}_0 \subseteq \dots \subseteq \mathfrak{q}_n$，使$\mathfrak{q}_i$在$\mathfrak{p}_i$上成立。从$\mathfrak{q}_n$出发，应用@thm:intx-going-down共$n$次。
2. $\mathfrak{p} \subseteq \mathfrak{p}B \cap A$。若$a \in \mathfrak{p}B \cap A$，则@lem:intx-ideal-integral给出$a^n = -(a_1 a^{n-1} + \dots + a_n)$，其中$a_i \in \mathfrak{p}$，所以$a^n \in \mathfrak{p}$且$a \in \mathfrak{p}$。
3. 令$S = A \setminus \mathfrak{p}$。由第2部分，$\mathfrak{p}B$不包含$S$，由Zorn引理得$\mathfrak{q}$。若$b, b' \notin \mathfrak{q}$，则$\mathfrak{q} + bB$与$\mathfrak{q} + b'B$都包含$S$中的元素，比如$s$和$s'$。于是$ss' \in \mathfrak{q} + bb'B$，所以$bb' \notin \mathfrak{q}$。因此$\mathfrak{q}$是素理想。它包含$\mathfrak{p}$，不包含$S$，所以$\mathfrak{q} \cap A = \mathfrak{p}$。
:::

::: solution exr:intx-compute
素数$2$分歧，根为$1$。分裂的素数是$5$、$13$、$17$和$29$，根依次为$2, 3$、$5, 8$、$4, 13$和$12, 17$。这些是不超过$30$且$\equiv 1 \pmod 4$的素数。惰性的素数是$3$、$7$、$11$、$19$和$23$。较小的根分别为$(5, i - 2) = (2 - i)$、$(13, i - 5) = (3 + 2i)$、$(17, i - 4) = (4 - i)$和$(29, i - 12) = (5 + 2i)$。每种情形都有$a + br \equiv 0 \pmod p$和$a^2 + b^2 = p$。
:::

::: solution exr:intx-lean
库中证明了该命题，它是`UniqueFactorizationMonoid.instIsIntegrallyClosed`的实例。

```lean
import Mathlib

example (R : Type*) [CommRing R] [IsDomain R] [UniqueFactorizationMonoid R] :
    IsIntegrallyClosed R := by
  exact UniqueFactorizationMonoid.instIsIntegrallyClosed
```
:::
