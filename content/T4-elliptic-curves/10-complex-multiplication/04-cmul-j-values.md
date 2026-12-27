---
title: 格、形式与j函数
---

第 10.3 节中的形$f$给出格$\Lambda_{\tau_f}$，因而给出$\mathbb{C}$上的一条具有复乘的曲线。

::: lemma lem:cmul-form-order (形式的阶数)
设$f = [a, b, c]$是判别式为$D$的本原正定型。则$R(\Lambda_{\tau_f}) = \mathbb{Z} + \mathbb{Z}a\tau_f = \mathcal{O}_D$。
:::

::: proof
记$\tau = \tau_f$。因为$a\tau = (-b + \sqrt{D})/2 = \beta_D - (b + D)/2$且$b \equiv D \pmod 2$，所以$\mathbb{Z} + \mathbb{Z}a\tau = \mathcal{O}_D$。由@lem:cmul-quadratic-tau可知它属于$R(\Lambda_\tau)$。反之，设$\alpha \in R(\Lambda_\tau)$，则$\alpha = m + n\tau$且$\alpha\tau = k + l\tau$，其中$k, l, m, n$为整数。于是$n\tau^2 + (m - l)\tau - k = 0$。因此$(n, m - l, -k)$是极小方程系数$(p/q)(a, b, c)$的有理倍数，其中$\gcd(p, q) = 1$。于是$q$整除$pa$、$pb$和$pc$，所以也整除$\gcd(a, b, c) = 1$。故$a \mid n$，且$\alpha = m + (n/a)a\tau \in \mathbb{Z} + \mathbb{Z}a\tau$。
:::

所以$\Lambda_{\tau_f}$的阶数只取决于$f$的判别式。

::: proposition prop:cmul-forms-curves (形式与复乘曲线)
设$D < 0$，且$D \equiv 0, 1 \pmod 4$。把$f$对应到曲线$E_f = \mathbb{C}/\Lambda_{\tau_f}$，是从判别式为$D$的约化形到$\mathbb{C}$上满足$\operatorname{End}(E) \cong \mathcal{O}_D$的椭圆曲线$E$的同构类的双射。所以这样的类恰好有$h(D)$个，它们的 j-不变量就是$h(D)$个不同的数$j(\tau_f)$。
:::

::: proof
由@lem:cmul-form-order和@eq:cmul-end-lattice得$\operatorname{End}(E_f) \cong \mathcal{O}_D$。若$E_f \cong E_{f'}$，则由@prop:ctor-homothetic-iso可知两个格位似。于是由@prop:ell-similar-lattices得对某个$g \in \mathrm{SL}_2(\mathbb{Z})$有$\tau_{f'} = g\tau_f$。因此由@eq:cmul-tau-action知$f$与$f'$等价，由@thm:cmul-reduced-unique知二者相等。

设$E$满足$\operatorname{End}(E) \cong \mathcal{O}_D$，且其格与$\Lambda_\tau$位似。则$R(\Lambda_\tau)$是$\mathbb{C}$的一个序，同构于$\mathcal{O}_D$。环同构保持生成元的极小多项式，所以判别式为$D$，由@thm:cmul-orders的第3部分得$R(\Lambda_\tau) = \mathcal{O}_D$。由@lem:cmul-quadratic-tau知数$\tau$是虚二次数，所以对某个本原型$g$有$\tau = \tau_g$。由@lem:cmul-form-order知其判别式为$D$。若$f$是与$g$等价的约化型，则$\Lambda_\tau$与$\Lambda_{\tau_f}$位似，且$E \cong E_f$。由@thm:ctor-j-agree知j不变量为$j(E_f) = j(\tau_f)$。由@thm:ell-uniformization知它们互不相同，因为$\tau_f$不等价。
:::

数$j(\tau_f)$称为**奇异模数**，其中$f$是本原正定形式。对于$D = -3$和$-4$，约化形式$[1, 1, 1]$和$[1, 0, 1]$的根分别是$\omega$和$i$。因此，曲线$\operatorname{End}(E) \cong \mathbb{Z}[\omega]$或$\mathbb{Z}[i]$在同构意义下分别是$y^2 = x^3 + 1$和$y^2 = x^3 - x$，其中$j(\omega) = 0$和$j(i) = 1728$（@def:ell-j-invariant）。

## 计算 j

N5的格点和收敛很慢，而$q = e^{2\pi i\tau}$给出一个更快的公式：
$$ j(\tau) = \frac{1}{q} + 744 + \sum_{n \ge 1} c_n q^n = \frac{1}{q} + 744 + 196884q + 21493760q^2 + 864299970q^3 + \cdots . $$ {#eq:cmul-q-expansion}
它来自 $j = E_4^3/\Delta$，其中包含 $E_4 = 1 + 240\sum_{n \ge 1} \sigma_3(n)q^n$ 和 $\Delta = q\prod_{n \ge 1}(1 - q^n)^{24}$[@serre1973, 第七章]。这里 $\sigma_3(n)$ 是 $n$ 的所有正因数立方和。我们接受这些公式。$E_4^3$ 和 $\prod(1 - q^n)^{-24} = \prod(1 + q^n + q^{2n} + \cdots)^{24}$ 的系数均为正，因此每一个 $c_n$ 都是正整数。

对约化型，有$\operatorname{Im}\tau_f = \sqrt{|D|}/(2a) \ge \sqrt3/2$，所以
$$ q = e^{2\pi i\tau_f} = e^{-\pi\sqrt{|D|}/a} \, e^{-\pi i b/a} , \qquad |q| \le e^{-\pi\sqrt3} \approx 0.00433 . $$ {#eq:cmul-q-tau}

::: algorithm alg:cmul-j (通过q展开式)
输入：一个判别式为$D$的约化型$[a, b, c]$；项数$N$；以比特计的精度。
1. $q \gets e^{-\pi\sqrt{|D|}/a} \, e^{-\pi i b/a}$
2. 由$E_4^3$和$\Delta$的级数计算$c_1, \dots, c_N$
3. $j \gets 1/q + 744$
4. 对于$n = 1, \dots, N$：$j \gets j + c_nq^n$
5. 返回 $j$
:::

函数`J`使用`math/big`浮点数。它使用90项，这足以达到256位精度，因为对$n \ge 80$有$c_n|q|^n < 2^{-400}$。

```go file=examples/T4/cm/j.go region=j
// J returns j(tau_f) for a reduced form f by the q-expansion, with prec bits.
func J(f Form, prec uint) (Complex, error) {
    if f.A <= 0 || Reduce(f) != f {
        return Complex{}, ErrNotReduced
    }
    w := prec + 64 // guard bits
    p := pi(w)
    r := newF(w).Sqrt(newF(w).SetInt64(-f.Disc()))
    r.Quo(r.Mul(r, p), newF(w).SetInt64(f.A))
    r.Quo(newF(w).SetInt64(1), expPos(r, w)) // |q|
    theta := newF(w).Quo(newF(w).Mul(p, newF(w).SetInt64(-f.B)), newF(w).SetInt64(f.A))
    c, s := cosSin(theta, w)
    q := Complex{newF(w).Mul(r, c), newF(w).Mul(r, s)}
    coef := JCoefficients(nTerms)
    sum := cInv(q, w) // the term 1/q
    sum.Re.Add(sum.Re, newF(w).SetInt(coef[1]))
    qn := q
    for n := 2; n < nTerms; n++ {
        sum = cAdd(sum, cScale(qn, newF(w).SetInt(coef[n]), w), w)
        qn = cMul(qn, q, w)
    }
    return Complex{newF(prec).Set(sum.Re), newF(prec).Set(sum.Im)}, nil
}

```

在 256 位时，`J`得到$j(\sqrt{-2}) \approx 8000$和$j((-1 + \sqrt{-7})/2) \approx -3375$。下一个结果证明了这些值。

::: proposition prop:cmul-j-values (两个奇异模数)
$j(\sqrt{-2}) = 8000$ 和 $j((1 + \sqrt{-7})/2) = -3375$。
:::

::: proof
我们找到两个具有2次自同态的曲线。对$y^2 = x^3 + ax^2 + bx$，第2章给出$c_4 = 16(a^2 - 3b)$和$\Delta = 16b^2(a^2 - 4b)$，所以由@eq:glaw-j得$j = 256(a^2 - 3b)^3/(b^2(a^2 - 4b))$。

设$E_1$为$y^2 = x^3 + 4x^2 + 2x$，且$j(E_1) = 256 \cdot 1000/(4 \cdot 8) = 8000$。由@prop:isog-two-isogeny，它有一个到$y^2 = x^3 - 8x^2 + 8x$的2-同源。代换$x = -2X$, $y = \sqrt{-8}\,Y$将它化为$-8Y^2 = -8(X^3 + 4X^2 + 2X)$，后者又是$E_1$。因此$E_1$有一个$\alpha$次的自同态。它不在$\mathbb{Z}$中，因为$\deg[n] = n^2$.

设 $E_2$为 $y^2 = x^3 - 35x - 98 = (x - 7)(x^2 + 7x + 14)$。这里 $c_4 = 1680$和 $\Delta = -1404928$，因此 $j(E_2) = 1680^3/(-1404928) = -3375$。点 $(x_0, 0)$具有坐标 $x_0 = (-7 + \sqrt{-7})/2$，其阶为 2。平移 $x \mapsto x + x_0$得到 $y^2 = x^3 + Ax^2 + Bx$，其具有 $A = 3x_0$和 $B = 3x_0^2 - 35$。它的 2-同态映射到一条具有 $j = -3375$（@exr:cmul-seven-isogeny）的曲线。该曲线在 $\mathbb{C}$上同构于 $E_2$，依据 @thm:glaw-j-classifies。所以 $E_2$也具有一个次数为 2 的内射 $\alpha$，且不在 $\mathbb{Z}$中。

两种情况下，@thm:isog-endomorphism-classification的第1部分给出$\alpha^2 - t\alpha + 2 = 0$，其中$t^2 < 8$。于是$\mathbb{Z}[\alpha] = \mathcal{O}_{t^2 - 8}$的判别式为$-8$，即$-7$或$-4$。这三个序的导子都为1，所以由@thm:cmul-orders的第2部分得$\operatorname{End}(E_k) = \mathbb{Z}[\alpha]$。由于$h(-4) = 1$，由@prop:cmul-forms-curves知唯一具有自同态环$\mathbb{Z}[i]$的曲线满足$j = 1728$。因此每个$E_k$的自同态环为$\mathcal{O}_{-8}$或$\mathcal{O}_{-7}$。

由$h(-8) = h(-7) = 1$，具有这些环的两条曲线的j不变量为$j(\sqrt{-2})$和$j((-1 + \sqrt{-7})/2)$，它们是$[1, 0, 2]$与$[1, 1, 2]$的根。曲线$E_1$和$E_2$不同构，所以$\{8000, -3375\} = \{j(\sqrt{-2}), j((-1 + \sqrt{-7})/2)\}$。对$\tau = \sqrt{-2}$，$q = e^{-2\pi\sqrt2}$为正，且@eq:cmul-q-expansion的每一项都为正。所以$j(\sqrt{-2}) > 0$，由此得$j(\sqrt{-2}) = 8000$。最后，由$j(\tau + 1) = j(\tau)$知$j((1 + \sqrt{-7})/2) = j((-1 + \sqrt{-7})/2)$。
:::

## 类数为一

高斯的型表提示@eq:cmul-class-one-list的列表是完整的。

::: theorem thm:cmul-class-one (类数为一)
设$D < 0$且$D \equiv 0, 1 \pmod 4$。则$h(D) = 1$当且仅当$D$是以下13个判别式之一：$-3$、$-4$、$-7$、$-8$、$-11$、$-12$、$-16$、$-19$、$-27$、$-28$、$-43$、$-67$和$-163$。
:::

我们不证明这个定理。其中一个方向在第10.3节中进行了有限检验。Heegner@heegner1952、Baker@baker1966和Stark@stark1967证明了另一个方向，详情见附注。

| $D$ | $\tau_f$ | $j(\tau_f)$ |
| --- | --- | --- |
| $-3$ | $(-1 + \sqrt{-3})/2$ | $0$ |
| $-4$ | $i$ | $1728 = 12^3$ |
| $-7$ | $(-1 + \sqrt{-7})/2$ | $-3375 = -15^3$ |
| $-8$ | $\sqrt{-2}$ | $8000 = 20^3$ |
| $-11$ | $(-1 + \sqrt{-11})/2$ | $-32768 = -32^3$ |
| $-12$ | $\sqrt{-3}$ | $54000 = 2 \cdot 30^3$ |
| $-16$ | $2i$ | $287496 = 66^3$ |
| $-19$ | $(-1 + \sqrt{-19})/2$ | $-884736 = -96^3$ |
| $-27$ | $(-1 + \sqrt{-27})/2$ | $-12288000 = -3 \cdot 160^3$ |
| $-28$ | $\sqrt{-7}$ | $16581375 = 255^3$ |
| $-43$ | $(-1 + \sqrt{-43})/2$ | $-884736000 = -960^3$ |
| $-67$ | $(-1 + \sqrt{-67})/2$ | $-147197952000 = -5280^3$ |
| $-163$ | $(-1 + \sqrt{-163})/2$ | $-262537412640768000 = -640320^3$ |

表格列出了满足$h(D) = 1$的13个奇异模数，由`J`在256位精度下计算。每个值都与所示整数相差不到$10^{-30}$。@fig:cmul-class-one把它们的根放在$F$中，@fig:cmul-j-values把它们与$e^{\pi\sqrt{|D|}}$比较。

::: figure fig:cmul-class-one {fig=t4-cmul-class-one width=0.6}
13 个既约型的根$\tau_f$满足$h(D) = 1$，它们位于基本域$F$（阴影部分）中。其中$D$为奇数的 8 个根位于左边界$\operatorname{Re}\tau = -1/2$上，从对应$D = -3$的$\omega$一直到高度为$\sqrt{163}/2 \approx 6.38$的$(-1 + \sqrt{-163})/2$。其中$D$为偶数的 5 个根位于虚轴上，从$i$一直到$\sqrt{-7}$。
:::

::: figure fig:cmul-j-values {fig=t4-cmul-j-values width=0.85}
满足$h(-d) = 1$的七个奇数$d = 7, 11, 19, 27, 43, 67, 163$对应的$|j((1 + \sqrt{-d})/2)|$值（用点表示），以$\sqrt d$为横轴在对数尺度上作图，曲线$e^{\pi\sqrt d}$用实线表示注记。这些j值都是负数。比值$|j|/e^{\pi\sqrt d}$在$d = 7$处约为$0.83$，在$d = 163$处与1相差不到$10^{-14}$。情形$d = 3$（其中$j = 0$）未画出。
:::

::: check chk:cmul-j-values
1. 哪个约化型给出具有自同态环$\mathbb{Z}[\sqrt{-3}]$的曲线？它的j不变量是什么？
2. 为什么当$b = 0$或$b = a$时，$j(\tau_f)$是实数？
3. 定义在$\mathbb{C}$上且自同态环为$\mathbb{Z}[\sqrt{-5}]$的曲线有多少个同构类？
:::
