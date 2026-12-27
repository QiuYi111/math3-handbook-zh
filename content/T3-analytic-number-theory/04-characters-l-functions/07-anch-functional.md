---
title: 函数方程
---

对于$\zeta(s)$，规则$\theta(\frac1t) = \sqrt t \, \theta(t)$给出$\xi(s) = \xi(1 - s)$。我们下面定义一个完整的函数$\xi(s, \chi)$。对于模$5$的特征，其中$\chi(2) = i$和$s = 0.3 + 2i$，$\xi(s, \chi)$与$\xi(1 - s, \bar\chi)$的商是$0.85065 + 0.52573 i$。它的绝对值是$1$，且等于第4.5节的高斯和除以$i\sqrt5$。我们现在看到它是如何得到的。

## 特征的 θ 函数

对于奇数特征，所有整数上的和$\sum \chi(n) e^{-\pi n^2 t}$为$0$，因为$n$与$-n$项相互抵消。因子$n$修正了这一情况。在第4.7至4.9节中，字母$a$表示$\chi$的*奇偶性*：当$\chi(-1) = 1$时为$a = 0$，当$\chi(-1) = -1$时为$a = 1$。对于模$q > 1$的原始特征$\chi$和$t > 0$，令
$$ \theta(t, \chi) = \sum_{n \in \mathbb{Z}} n^a \chi(n) \, e^{-\pi n^2 t/q} , \qquad W(\chi) = \frac{g(\chi)}{i^a \sqrt q} . $$ {#eq:anch-theta}
数$W(\chi)$是特征$\chi$的**根数**。

::: lemma lem:anch-theta (特征的 θ 函数)
设$\chi$为模$q > 1$的本原特征，且具有奇偶性$a$。则对所有$t > 0$
$$ \theta(t, \chi) = W(\chi) \, t^{-\frac12 - a} \, \theta\Big( \frac1t, \bar\chi \Big) , $$ {#eq:anch-theta-rule}
和 $|W(\chi)| = 1$，$W(\chi) W(\bar\chi) = 1$。
:::

::: proof
关于$W$的说法是@eq:anch-gauss-size：$W(\chi) W(\bar\chi) = \frac{\chi(-1) q}{i^{2a} q} = 1$。

对于这个规则，写出 $n = q(m + \frac rq)$ 与 $1 \le r \le q$。然后
$$ \theta(t, \chi) = q^a \sum_{r = 1}^q \chi(r) \sum_{m \in \mathbb{Z}} \Big( m + \frac rq \Big)^a e^{-\pi (m + r/q)^2 \, qt} . $$
由@cor:anzf-theta-shift代入$qt$代替$t$及平移$\frac rq$，内层求和变为
$$ (-i)^a (qt)^{-\frac12 - a} \sum_{m \in \mathbb{Z}} m^a e^{-\pi m^2/(qt)} \, e\Big( \frac{mr}{q} \Big) . $$
现在对$r$求和。由@eq:anch-gauss-shift知，对每一个整数$m$，$\sum_r \chi(r) e(\frac{mr}{q}) = \bar\chi(m) g(\chi)$。这要求$\chi$是本原特征。$q$和$i$的幂给出因子$W(\chi) \, t^{-\frac12 - a}$。
:::

## 这个方程

::: theorem thm:anch-functional-equation (函数方程)
设$\chi$为模$q > 1$的原字符，且具有奇偶性$a$。函数
$$ \xi(s, \chi) = \Big( \frac q\pi \Big)^{\frac{s + a}{2}} \Gamma\Big( \frac{s + a}{2} \Big) L(s, \chi) $$ {#eq:anch-xi}
可延拓为整函数，且对所有 $s$
$$ \xi(s, \chi) = W(\chi) \, \xi(1 - s, \bar\chi) . $$ {#eq:anch-functional-equation}
:::

::: proof
*步骤1：求$\sigma > 1$的积分。* 代入$v = \frac{\pi n^2 t}{q}$后，可得$n \ge 1$的表达式。
$$ \int_0^\infty e^{-\pi n^2 t/q} \, t^{\frac{s + a}{2} - 1} \, dt = \Big( \frac q\pi \Big)^{\frac{s + a}{2}} \Gamma\Big( \frac{s + a}{2} \Big) \, n^{-s - a} . $$
乘以$n^a \chi(n)$，并加上$n \ge 1$。使用绝对值进行相同的计算得到有限结果，因此可以交换求和与积分的顺序。在$\theta(t, \chi)$中，$n$和$-n$项相等，而$n = 0$项为$0$。所以$\xi(s, \chi) = \frac12 \int_0^\infty \theta(t, \chi) \, t^{\frac{s + a}{2} - 1} \, dt$。

*第二步：靠近0的部分。* 在$[0, 1]$的积分中代入$t = \frac1u$，并在$\frac1u$处使用@eq:anch-theta-rule，即得$\theta(\frac1u, \chi) = W(\chi) u^{\frac12 + a} \theta(u, \bar\chi)$。$u$的指数变为$\frac12 + a - \frac{s + a}{2} - 1 = \frac{1 - s + a}{2} - 1$。因此
$$ 2 \xi(s, \chi) = \int_1^\infty \Big( \theta(u, \chi) \, u^{\frac{s + a}{2} - 1} + W(\chi) \, \theta(u, \bar\chi) \, u^{\frac{1 - s + a}{2} - 1} \Big) du . $$ {#eq:anch-xi-integral}

*步骤3：所有 $s$.* 对于 $u \ge 1$，我们有 $|\theta(u, \chi)| \le C e^{-\pi u/q}$，其中常数 $C$依赖于 $q$。因此，该积分对每一个 $s$都收敛，且在局部上一致收敛。由 @prop:cif-integral-holomorphic 和 @thm:cif-weierstrass 可知，它是整个函数，并可延拓 $\xi(s, \chi)$。

*第4步：对称性。* 将$s$替换为$1 - s$，将$\chi$替换为$\bar\chi$，代入@eq:anch-xi-integral中。奇偶性保持不变。积分下的两项变为$\theta(u, \bar\chi) u^{\frac{1 - s + a}{2} - 1}$和$W(\bar\chi) \theta(u, \chi) u^{\frac{s + a}{2} - 1}$。乘以$W(\chi)$，并使用$W(\chi) W(\bar\chi) = 1$。
:::

没有极点，因为$\chi(0) = 0$消除了使$\zeta$产生极点的项$n = 0$。

::: corollary cor:anch-real-root-number (实特征)
对于每一个基本判别式 $D$，我们有 $W(\chi_D) = 1$，因此 $\xi(s, \chi_D) = \xi(1 - s, \chi_D)$。
:::

::: proof
由@thm:anch-real-characters可知，奇偶性对$D > 0$为$0$，对$D < 0$为$1$。由@cor:anch-real-gauss得，$g(\chi_D) = i^a \sqrt{|D|}$。
:::

就$L$而言，函数方程是
$$ L(s, \chi) = W(\chi) \Big( \frac q\pi \Big)^{\frac12 - s} \frac{\Gamma\big( \frac{1 - s + a}{2} \big)}{\Gamma\big( \frac{s + a}{2} \big)} \, L(1 - s, \bar\chi) . $$ {#eq:anch-l-asymmetric}
设$a_0 < b_0$。由@cor:anzf-gamma-size可知，$L(1 - s, \bar\chi)$前面因子的绝对值为
$$ \Big( \frac{q |t|}{2\pi} \Big)^{\frac12 - \sigma} \Big( 1 + O\Big( \frac{1}{|t|} \Big) \Big) \qquad (a_0 \le \sigma \le b_0 , \ |t| \ge 2) , $$ {#eq:anch-factor-size}
有一个仅依赖于$a_0$和$b_0$的常数。因此模长相当于一个更大的高度。

::: pitfall pit:anch-conjugate (两个不同的函数)
对于复特征，$L(s, \chi)$和$L(s, \bar\chi)$是两个不同的函数。因此，该方程不给出其中任何一个函数在$s \mapsto 1 - s$下的对称性。但$\overline{L(\bar s, \chi)} = L(s, \bar\chi)$，所以
$$ \xi(s, \chi) = W(\chi) \, \overline{\xi(1 - \bar s, \chi)} . $$ {#eq:anch-xi-reflection}
映射$s \mapsto 1 - \bar s$是关于直线$\sigma = \frac12$的反射。
:::

::: check chk:anch-functional
1. 假设一个实的本原特征满足$W(\chi) = -1$。那么对$\theta(1, \chi)$和$L(\frac12, \chi)$会得出什么？
2. 由$L(1, \chi_{-3}) = \frac{\pi}{3\sqrt3}$及函数方程求$L(0, \chi_{-3})$。
:::
