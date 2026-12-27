---
title: 答案与解法
---

## 自我检查

::: answer chk:aclo-closed
1. 在$\mathbb{F}_2$上，$x^2 + x + 1$在0和1处的值都是1。在$\mathbb{F}_5$上，$a^4 = 1$对$a \neq 0$成立，所以$x^4 + 1$在0和1处的值分别为1和2，因而没有根。但它仍然可约：在$\mathbb{F}_5[x]$中，$x^4 + 1 = (x^2 + 2)(x^2 + 3)$。
2. $\mathbb{C}$是代数闭域，所以条件(1)成立；由@thm:aclo-closed-equiv可得条件(3)。在$\mathbb{R}[x]$中，多项式$x^2 + 1$是不可约的，因为若它能分解，就会有一个实根。
3. 因为$\alpha^2 - 1 = \sqrt[3]{2}$，所以$(\alpha^2 - 1)^3 = 2$。展开得$x^6 - 3x^4 + 3x^2 - 3$，它的一个根是$\alpha$。
:::

::: answer chk:aclo-closure
1. $\mathbb{C}$不是，因为$\pi \in \mathbb{C}$在$\mathbb{Q}(i)$上不是代数的。$\overline{\mathbb{Q}}$是：它包含$\mathbb{Q}(i)$，它在$\mathbb{Q}$上是代数的，因此在$\mathbb{Q}(i)$上也是代数的，并且由@prop:aclo-qbar-closed可知它是代数闭的。
2. 首一多项式是：1次的$x$和$x + 1$；2次的$x^2$、$x^2 + 1$、$x^2 + x$、$x^2 + x + 1$。每个多项式各对应一个变量。在域$E_1$中，$x_x$的类为0，$x_{x+1}$的类为1，$x_{x^2}$的类为0，$x_{x^2+1}$的类为1，因为$x^2 + 1 = (x + 1)^2$。$x_{x^2+x}$的类为0还是1，取决于$\mathfrak{m}$。$x_{x^2+x+1}$的类不属于$\mathbb{F}_2$，因为$x^2 + x + 1$在该域中没有根。
3. 我们需要$5$、$8$和$9$都整除$n!$。$5! = 120$不能被9整除，而$6! = 720 = 16 \cdot 45$能被这三个数都整除。所以$n = 6$。
:::

::: answer chk:aclo-countable
1. 共有七个数：由$2x^2 + 2x - 1$得$(\sqrt 3 - 1)/2 \approx 0.366$，由$x^2 + 2x - 1$得$\sqrt 2 - 1 \approx 0.414$，由$2x - 1$得$1/2$，由$x^2 + x - 1$得$(\sqrt 5 - 1)/2 \approx 0.618$，由$2x^2 - 1$得$\sqrt 2/2 \approx 0.707$，由$x^2 + 2x - 2$得$\sqrt 3 - 1 \approx 0.732$，由$2x^2 + x - 2$得$(\sqrt{17} - 1)/4 \approx 0.781$。
2. $f = 2x - 1$，且$f' = 2$，所以$M = 2$，且$c = 1/2$，其中$d = 1$。对于$p/q = 1/3$：$|1/2 - 1/3| = 1/6$，且$c/q = 1/6$。该界成立且取等号。
3. 有$L = 0.110001000000000000000001000000\dots$，在第1、2、6位和第24位为1。对于$n = 4$，有$n! = 24$和$(n+1)! = 120$。指数对于$d = 4$是$96 - 120 = -24$，对于$d = 5$是$120 - 120 = 0$。
:::

::: answer chk:aclo-independence
1. 若$f(x^2, y^3) = 0$，则多项式$f(X^2, Y^3)$在$\mathbb{Q}[X, Y]$中为0。$f$中不同的单项式$X^aY^b$被映到$X^{2a}Y^{3b}$中不同的单项式，所以$f = 0$。令$u = x^2$、$v = y^3$和$w = xy$，关系$w^6 = u^3v^2$表明这三者在代数上相关。
2. $\{x, y\}$线性无关，$x + y \in \mathbb{Q}(x, y)$在$\mathbb{Q}(x, y)$上是代数的。由@lem:aclo-adjoin可知，$\{x, y, x + y\}$线性相关。多项式$x_3 - x_1 - x_2$在该元素处取值为0。
3. $S' = \{x\}$。元素$t = xy$属于$\mathbb{Q}(x, y)$，因此它在$K(S)$上是代数的。如果它在$\mathbb{Q}(x)$上是代数的，那么$y = t/x$也是。多项式$xY - t$在$\mathbb{Q}(x, t)$上的根是$y$。
:::

::: answer chk:aclo-bases
1. 这个域是$\mathbb{Q}(x, y, z)$，因为$xy/z$属于它。一组基是$\{x, y, z\}$，超越次数是3。
2. 行向量是$(2x, -2y)$和$(1, -1)$，行列式为$2y - 2x \neq 0$。秩为2，所以二者线性无关。事实上，$x + y = (x^2 - y^2)/(x - y)$，所以它们生成$\mathbb{Q}(x, y)$。
3. 由@exr:aclo-countable-closure可知，$\mathbb{Q}(t)$的代数闭包是可数的，而$\mathbb{C}$不是。就超越次数而言，它对$\mathbb{Q}$的超越次数为1，而$\mathbb{C}$的超越次数是不可数的。
:::

::: answer chk:aclo-luroth
1. $t^3$和$t + 1$互素，因此次数为$\max(3, 1) = 3$。对于$(2t + 1)/(t - 3)$，$ad - bc = -6 - 1 = -7 \neq 0$，因此次数为1，且$\mathbb{Q}(u) = \mathbb{Q}(t)$。
2. 令$s = t^2$。则$M = \mathbb{Q}(s^3, s^2 + s) \subseteq \mathbb{Q}(s)$。次数$[\mathbb{Q}(s) : M]$整除$[\mathbb{Q}(s) : \mathbb{Q}(s^3)] = 3$和$[\mathbb{Q}(s) : \mathbb{Q}(s^2 + s)] = 2$，因此它为1。所以$u = t^2$。
3. $x = (1 - 1/9)/(1 + 1/9) = 4/5$，$y = (2/3)/(10/9) = 3/5$。当$t = q/p = 1/3$时，该公式得到$(8, 6, 10)$，即$(4, 3, 5)$的两倍。
:::

## 练习题

::: solution exr:aclo-real-algebraic
$x^2 + 1$在$A \subseteq \mathbb{R}$中没有根。设$\alpha \in \overline{\mathbb{Q}}$。它的共轭$\bar\alpha$是同一个有理多项式的根，所以$\bar\alpha \in \overline{\mathbb{Q}}$。由于$i \in \overline{\mathbb{Q}}$，实数$a = (\alpha + \bar\alpha)/2$和$b = (\alpha - \bar\alpha)/2i$属于$\overline{\mathbb{Q}}$，因此也属于$A$。于是$\alpha = a + bi \in A(i)$。反之，$A(i) \subseteq \overline{\mathbb{Q}}$。所以$\overline{\mathbb{Q}} = A(i)$，且$[\overline{\mathbb{Q}} : A] = 2$。
:::

::: solution exr:aclo-qpi
不是：$\pi$由@prop:aclo-hermite-lindemann可知是超越元。因此$\{\pi\}$是超越基，超越次数为1。映射$t \mapsto \pi$是同构$\mathbb{Q}(t) \to \mathbb{Q}(\pi)$，所以由@lem:aclo-rational-degree得$[\mathbb{Q}(\pi) : \mathbb{Q}(\pi^2)] = [\mathbb{Q}(t) : \mathbb{Q}(t^2)] = 2$。是：$\pi^2$也是超越元，所以两个域都同构于$\mathbb{Q}(t)$。
:::

::: solution exr:aclo-basis-examples
1. 该域在$\mathbb{Q}(x, y, z)$上是代数的，因为$\sqrt{xy}$是$X^2 - xy$的根，且$(x + y)/z$属于$\mathbb{Q}(x, y, z)$。一组基是$\{x, y, z\}$，次数为3。
2. 该域在$\mathbb{Q}(x)$上是代数的，所以次数为1，基为$\{x\}$。它等于$\mathbb{Q}(x^{1/6})$，因为$x^{1/6} = x^{1/2}/x^{1/3}$，所以$\{x^{1/6}\}$是另一组基。
3. 这个域包含$x = ((x + y) + (x - y))/2$和$y$，所以它是$\mathbb{Q}(x, y)$，次数为2。$\{x, y\}$和$\{x + y, x - y\}$都是基。
:::

::: solution exr:aclo-sin-one
假设$\sin 1$是代数数。则$\cos 1$是$X^2 - (1 - \sin^2 1)$的根，其系数都是代数数，所以由@prop:aclo-qbar-closed得$\cos 1 \in \overline{\mathbb{Q}}$。于是$e^i = \cos 1 + i \sin 1$是代数数。但$i$是代数数且非零，所以由@prop:aclo-hermite-lindemann可知$e^i$是超越数。同样的论证适用于$\cos 1$。如果$\ln 3$是代数数，它将是非零的，而$e^{\ln 3} = 3$会是超越数。
:::

::: solution exr:aclo-fp-count
在$\mathbb{F}_2$上次数小于4的元素属于$\mathbb{F}_{16}$的真子域，即$\mathbb{F}_4$或$\mathbb{F}_2$。所以次数恰好为4的元素有$16 - 4 = 12$个。次数为12的真因数的元素属于$\mathbb{F}_{2^6}$或$\mathbb{F}_{2^4}$，而它们的交集是$\mathbb{F}_{2^2}$。所以次数恰好为12的元素有$4096 - (64 + 16 - 4) = 4020$个。每个次数为12的首一不可约多项式都以其中12个元素为根，所以这样的多项式有$4020/12 = 335$个。
:::

::: solution exr:aclo-two-factorial
设$b \geq 2$、$q_n = b^{n!}$和$p_n/q_n = \sum_{k=1}^{n} b^{-k!}$。该数列的其余项为正且至多
$$ \sum_{j \geq (n+1)!} b^{-j} = \frac{b}{b - 1}\,b^{-(n+1)!} \leq \frac{2}{q_n^{\,n+1}} . $$
第一个不等式是严格的，因为级数跳过了许多幂次。给定$m$，取$n \geq m$。由于$q_n \geq 2$，$2/q_n^{n+1} \leq 1/q_n^n \leq 1/q_n^m$。所以$0 < |x - p_n/q_n| < 1/q_n^m$，其中$q_n \geq 2$。对于$b = 2$，这就是第一个断言。
:::

::: solution exr:aclo-symmetric-independent
设$E = \mathbb{Q}(x + y, xy)$。元素$x$和$y$是$T^2 - (x + y)T + xy \in E[T]$的根，所以$\mathbb{Q}(x, y)$在$E$上是代数的。由@thm:aclo-degree-invariant的第1部分可知，集合$\{x + y, xy\}$包含$E$的一个超越基$B$，于是$\mathbb{Q}(x, y)$在$\mathbb{Q}(B)$上是代数的。所以$B$是$\mathbb{Q}(x, y)$的一个超越基，且$|B| = 2$。因此$B = \{x + y, xy\}$，它是线性无关的。对于三个变量，$x_1, x_2, x_3$是$T^3 - e_1T^2 + e_2T - e_3$的根，同样的论证给出$|B| = 3$。
:::

::: solution exr:aclo-cone
记$R = \mathbb{Q}[x, y]$。商$R[z]/(z^2 - x^2 - y^2)$是以$1, z$为基的自由$R$-模，所以$R$单射地映入其中，且$x$和$y$在$F$中线性无关。域$F$是$\mathbb{Q}(x, y)(z)$添加$z^2 = x^2 + y^2$得到的，它在$\mathbb{Q}(x, y)$上是代数的。所以$\operatorname{trdeg}_{\mathbb{Q}} F = 2$。

在$F$中，$z \neq 0$。设$u = x/z$和$v = y/z$，则$u^2 + v^2 = 1$且$F = \mathbb{Q}(z, u, v)$。域$F$在$\mathbb{Q}(z, u)$上是代数的，因为$v^2 = 1 - u^2$，所以$\{z, u\}$是超越基，且$u$在$K = \mathbb{Q}(z)$上是超越的。所以$K(u, v)$是$K$上的圆函数域。由@prop:aclo-circle，$K(u, v) = K(t)$，其中
$$ t = \frac{v}{1 + u} = \frac{y/z}{1 + x/z} = \frac{y}{z + x} . $$
所以$F = \mathbb{Q}(z, t)$。它有超越次数2和两个生成元，所以$z$和$t$线性无关，而$F$是纯超越的。
:::

::: solution exr:aclo-t-squared
对于$u = t^2$，@lem:aclo-rational-degree，其中$f = t^2$，由$g = 1$得次数为2，最小多项式为$X^2 - t^2$。对于$u = t^3/(t + 1)$，多项式$t^3$和$t + 1$互素，因为$-1$不是$t^3$的根。次数为$\max(3, 1) = 3$，最小多项式为$X^3 - u(X + 1) = X^3 - uX - u$。对于$u = (at + b)/(ct + d)$，其中$ad - bc \neq 0$，分子和分母互素且$u \notin \mathbb{Q}$，所以次数为1，且$\mathbb{Q}(u) = \mathbb{Q}(t)$。若$ad - bc = 0$，则$u$是常数或无定义。
:::

::: solution exr:aclo-countable-closure
设$E/K$是代数扩张，且$K$可数。环$K[x]$是可数的，因为多项式是$K$（@prop:card-finite-sequences）中有限个元素的列表。每个$\alpha \in E$都是$K[x]$中某个非零多项式的根，而每个这样的多项式在$E$中只有有限多个根。所以$E$是可数个有限集的并，由@prop:card-countable-union可知它是可数的。这适用于$\overline{\mathbb{F}}_p$和$\overline{\mathbb{Q}}$，也适用于$\mathbb{Q}(t)$的代数闭包，因为$\mathbb{Q}(t)$作为两个多项式的商构成的集合是可数的。域$\mathbb{C}$是不可数的，所以它与它们都不同构。
:::

::: solution exr:aclo-compute
1. `Digits(30)`是`110001000000000000000001000000`。部分和为$p_1/q_1 = 1/10$、$p_2/q_2 = 11/100$、$p_3/q_3 = 110001/10^6$和$p_4/q_4 = 110001000000000000000001/10^{24}$。
2. 指数$d \cdot n! - (n+1)!$对$d = 2, 3, 4$分别为：当$n = 1$时是$0, 1, 2$；当$n = 2$时是$-2, 0, 2$；当$n = 3$时是$-12, -6, 0$；当$n = 4$时是$-72, -48, -24$。这个量在$10^e$和$2 \cdot 10^e$之间，其中指数为$e$。所以它小于$10^{-20}$，当且仅当$n = 4$且$d = 2, 3, 4$。
3. `SqrtTwoMin(1000)`是$0.3431\dots = 6 - 4\sqrt 2$，在$q = 2$处取得。该上界为$1/(2\sqrt 2 + 1) = 0.2612\dots$，因此成立且有余量。
4. 由`Elementary(3, k)`和`PowerSum(3, 2)`可知，秩为3，所以次数为3。单个多项式$x^2 + y^2 + z^2$给出秩1和次数1。
:::

::: solution exr:aclo-lean
该引理给出了$m = 10$的一个刘维尔数，附加条件$2 \leq 10$由`norm_num`证明。然后由`Liouville.transcendental`得到它对$\mathbb{Z}$的超越性。

```lean
example : Transcendental ℤ (liouvilleNumber 10) := by
  exact (liouville_liouvilleNumber (by norm_num)).transcendental
```
:::

::: solution exr:aclo-countable-construction
每个$E_n$在$E_{n-1}$上都是有限扩张，所以由@thm:fext-algebraic-tower可知，并集$E$在$K$上是代数的。它是一列域的并，所以本身是一个域。设$f \in E[x]$的次数至少为1，且设$\beta$是$f$在$E$的某个扩张中的根（@cor:rquo-root-exists）。则$\beta$在$E$上是代数的，由@thm:fext-algebraic-tower可知在$K$上也是代数元。它在$K$上的最小多项式是首一的，次数至少为1，所以它是形如$f_N$的某个多项式，其中$N$。多项式$f_N$在$E_N$上分解为$\prod_i (x - \gamma_i)$，而$\beta$是它的一个根，所以对某个$i$有$\beta = \gamma_i$。所以$\beta \in E_N \subseteq E$，且$E$是代数闭的。
:::

::: solution exr:aclo-cbrt2
若$|\alpha - p/q| \geq 1$，则该界成立。否则$|p/q| < \alpha + 1$。整数$p^3 - 2q^3$不为0，因为$\alpha$是无理数，所以
$$ \Big|\alpha - \frac pq\Big| = \frac{|p^3 - 2q^3|}{q^3\,|p^2/q^2 + \alpha p/q + \alpha^2|} \geq \frac{1}{q^3\big((\alpha + 1)^2 + \alpha(\alpha + 1) + \alpha^2\big)} . $$
分母是$(3\alpha^2 + 3\alpha + 1)q^3 \approx 9.54\,q^3$，由此得到$0.105/q^3$。@thm:aclo-liouville的证明使用了$f = x^3 - 2$和$M = 3(\alpha + 1)^2 \approx 15.32$，所以只能得到$c \approx 0.065$。在$q \leq 2000$下，$q^3|\alpha - p/q|$的真正最小值是$0.2599$，在$p = q = 1$处取得。
:::

::: solution exr:aclo-tower-additive
这些集合不相交，因为$B$中的每个元素都属于$L$，并且在$L$上是代数的，而$C$在$L$上线性无关。

独立性。设 $f$ 是一个关于 $K$ 的多项式，且 $f(b_1, \dots, b_r, c_1, \dots, c_s) = 0$ 对于不同的 $b_i \in B$ 和 $c_j \in C$ 成立。将 $f = \sum_\gamma g_\gamma(X)\,Y^\gamma$ 表示为 $c$ 变量的单项式 $Y^\gamma$ 的和。由于 $C$ 对 $L$ 和 $g_\gamma(b) \in L$ 独立，因此所有 $g_\gamma(b) = 0$。由于 $B$ 对 $K$ 独立，因此所有 $g_\gamma = 0$。所以 $f = 0$。

代数的。$M$关于$K(B \cup C)$的代数元素构成一个域。它包含$C$，并且它包含$L$，因为$L$关于$K(B)$是代数的。所以它包含$L(C)$。域$M$关于$L(C)$是代数的，因此由@thm:fext-algebraic-tower可知它关于$K(B \cup C)$也是代数的。所以$B \cup C$是一个超越基，且$|B \cup C| = |B| + |C|$，因为并集是不相交的。
:::

::: solution exr:aclo-c-subfield
设$B$为$\mathbb{C}/\mathbb{Q}$的一个超越基。它是无限的，因为$\mathbb{C}$是不可数的。取$b \in B$和$B' = B \setminus \{b\}$，所以$|B'| = |B|$。设$L'$为关于$\mathbb{Q}(B')$代数的复数集合。它由@prop:aclo-qbar-closed可知是代数闭的，且$B'$是$L'/\mathbb{Q}$的一个超越基。因此$\operatorname{trdeg}_{\mathbb{Q}} L' = |B'| = |B|$，且$L' \cong \mathbb{C}$由@prop:aclo-closed-isomorphic得出。但$b \notin L'$，因为$b$关于$\mathbb{Q}(B')$是超越的。所以$L'$是真子域。
:::

::: solution exr:aclo-galois-qbar
设 $F_n = \mathbb{Q}(\sqrt{p_1}, \dots, \sqrt{p_n})$。由假设可知，$x^2 - p_{n+1}$是$\sqrt{p_{n+1}}$关于$F_n$的最小多项式。通过归纳法构造$\sigma_n \colon F_n \to F_n$。令$\sigma_0$为$\mathbb{Q}$的恒等映射。给定$\sigma_n$，它固定$p_{n+1}$，则@thm:splf-extension将其延拓至$F_{n+1}$，且满足$\sqrt{p_{n+1}} \mapsto \varepsilon_{n+1}\sqrt{p_{n+1}}$。每个$\sigma_n$都是$F_n$的一个自同构，且$\sigma_{n+1}$延拓了$\sigma_n$。它们的并集构成$F$上的一个自同构$\sigma$。不同的符号序列对应不同的$\sigma$，且存在不可数多个序列。

由@thm:aclo-uniqueness及$L = C = \overline{\mathbb{Q}}$与$K = F$，每一个$\sigma$均可延拓为一个同态$\tau \colon \overline{\mathbb{Q}} \to \overline{\mathbb{Q}}$。第二部分适用，因为$\overline{\mathbb{Q}}$是$\sigma(F) = F$上的代数元，所以$\tau$是自同构。不同的$\sigma$对应不同的$\tau$。
:::

::: solution exr:aclo-luroth-subfield
由$w = t + 1/t$得$a = t^2 + t^{-2} = w^2 - 2$和$b = t^3 + t^{-3} = w^3 - 3w = w(a - 1)$。所以$M \subseteq \mathbb{Q}(w)$，且$w = b/(a - 1) \in M$，因为$a \neq 1$。所以$M = \mathbb{Q}(w)$与$u = t + 1/t = (t^2 + 1)/t$，且$[\mathbb{Q}(t) : M] = 2$由@lem:aclo-rational-degree得出。一般地，@thm:aclo-luroth给出$M = \mathbb{Q}(u)$与$u \notin \mathbb{Q}$。然后$u$由@lem:aclo-rational-degree是超越的，且$\mathbb{Q}(u) \cong \mathbb{Q}(t)$由@prop:fext-transcendental。
:::

::: solution exr:aclo-liouville-1844
设 $x = \sum_k a_k 10^{-k!}$，设 $p_n/q_n$为前 $n$ 项的部分和，且满足 $q_n = 10^{n!}$。其余部分为正且至多为 $2\sum_{k > n} 10^{-k!} < 4 \cdot 10^{-(n+1)!} = 4/q_n^{n+1}$。由于 $q_n \geq 10$，它小于 $1/q_n^n$，且对 @ex:aclo-liouville-constant 的论证适用。数 $x$ 的十进制展开中，第 $k!$ 位是数字 $a_k$，其余位均为 0，且不含 9，因此不同的序列对应不同的数。集合 $\{1, 2\}$ 中的序列构成一个不可数集，所以存在不可数多个刘维尔数。

对于密度，设$x$为一个刘维尔数，$r = a/b$为有理数且满足$b \geq 1$。给定$m$，取$p/q$，其中$0 < |x - p/q| < 1/q^n$，且$n$足够大，使得$2^{n - m} \geq b^m$成立。则$x + r - (pb + aq)/(qb) = x - p/q$，且$1/q^n \leq 1/(qb)^m$，因为$q^{n-m} \geq 2^{n-m} \geq b^m$。所以$x + r$是一个刘维尔数。数$x + r$、$r \in \mathbb{Q}$在$\mathbb{R}$中是稠密的。
:::

::: solution exr:aclo-cantor-1874
高度为$N$的多项式具有$n \leq N$和$|a_i| \leq N$，因此这样的多项式是有限个。高度不超过$N$的多项式的根构成一个有限集合，对$N = 1, 2, \dots$个这样的集合进行列举，即可列出所有实代数数。

高度1：$x$，根为0。高度2：$x - 1$ 和 $x + 1$，根为 $\pm 1$；多项式 $x^2$ 可约。高度3：$x \pm 2$ 和 $2x \pm 1$，根为 $\pm 2$ 和 $\pm 1/2$，$x^2 + 1$ 无实根。多项式 $x^2 - 1$、$x^2 \pm x$ 和 $x^3$ 可约，$2x^2$ 不是本原多项式。高度4有12个实数：$\pm 3$ 和 $\pm 1/3$ 来自 $x \pm 3$ 和 $3x \pm 1$，$\pm\sqrt 2$ 来自 $x^2 - 2$，$\pm \sqrt 2/2$ 来自 $2x^2 - 1$，$(\pm 1 \pm \sqrt 5)/2$ 来自 $x^2 \pm x - 1$。
:::
