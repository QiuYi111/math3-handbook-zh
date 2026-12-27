---
title: 高斯周期与正十七边形
---

$\mathbb{Q}(\zeta_7)$的子域是由根在某个子群上的和生成的。高斯对每个素数$p$都用了这样的和，并称之为周期。它们给出$\mathbb{Q}(\zeta_p)$的每个子域的一个生成元，以及该子域的最小多项式。

## 周期

设$p$为奇素数，$\zeta = \zeta_p$。由@thm:cycl-galois-group，将$a \in (\mathbb{Z}/p\mathbb{Z})^\times$与$\sigma_a$等同。该群是阶为$p - 1$的循环群，因此对$p - 1$的每个因数$f$，恰有一个阶为$f$的子群$H$。

::: definition def:cycl-gauss-period (高斯周期)
设$f \mid p - 1$，设$H$是$(\mathbb{Z}/p\mathbb{Z})^\times$中阶为$f$的子群。当$a$与$p$互素时，过$a$的长度为$f$的**高斯周期**是
$$ \eta_a = \sum_{h \in H} \zeta^{ah} . $$
:::

::: lean def:cycl-gauss-period
:::

周期$\eta_a$只取决于陪集$aH$。取模$p$的生成元$g$，并令$e = (p - 1)/f$，则子群为$H = \langle g^e\rangle$，陪集为$g^iH$（$0 \leq i < e$）。因此共有$e$个长度为$f$的周期，它们的和为$\zeta + \zeta^2 + \dots + \zeta^{p-1} = -1$。当$p = 7$和$f = 3$时，两个周期是@sec:cycl-galois中的$\eta$和$\eta'$；当$f = 2$时，它们是三个数$2\cos(2\pi k/7)$。

::: proposition prop:cycl-periods-fixed (周期生成子域) {lean="none: the statement needs the action of the Galois group on the Gauss periods, which is long and left to a later pass"}
设$f \mid p - 1$和$e = (p - 1)/f$，设$H$为阶为$f$的子群。

1. $e$个长度为$f$的周期互不相同，且$\sigma_b(\eta_a) = \eta_{ab}$。
2. $H$的不动域是$\mathbb{Q}(\eta_1)$，它相对于$\mathbb{Q}$的次数为$e$。
3. $\eta_1$的最小多项式是$x - \eta_a$在$e$个陪集$aH$上的乘积，其系数为整数。
:::

::: proof
$\zeta, \zeta^2, \dots, \zeta^{p-1}$这些数构成$\mathbb{Q}(\zeta)$关于$\mathbb{Q}$的基。共有$p - 1 = [\mathbb{Q}(\zeta) : \mathbb{Q}]$个，且它们张成空间，因为$1 = -(\zeta + \dots + \zeta^{p-1})$。

1. 不同陪集的周期是基向量在不相交集合上的和，所以它们互不相同。另外，$\sigma_b(\eta_a) = \sum_h \zeta^{bah} = \eta_{ab}$。
2. 由第1部分，$\sigma_b(\eta_1) = \eta_b$，且它等于$\eta_1$当且仅当$bH = H$，即当且仅当$b \in H$。因此，$H$是固定$\mathbb{Q}(\eta_1)$的所有$\sigma$构成的群。由@thm:ftgt-fundamental知，$\mathbb{Q}(\eta_1)$是$H$的不动域，次数为$[G : H] = e$。
3. $\eta_1$在$G$作用下的轨道是这$e$个周期的集合，因此@prop:ftgt-orbit-minpoly给出最小多项式。它的系数是有理数，且属于$\mathbb{Z}[\zeta]$。$\mathbb{Z}[\zeta]$中的元素在上述基下有整数坐标。有理数$r$的坐标是$-r, \dots, -r$，因此$r \in \mathbb{Z}$。
:::

这个命题给出一个算法。选一个生成元$g$，对每个陪集把$\zeta$的幂数值相加，再把$\prod (x - \eta_a)$的系数取整。

::: algorithm alg:cycl-periods (高斯周期及其多项式)
1. $g \gets$模$p$的一个生成元，且$e \gets (p - 1)/f$
2. 对于$j = 0, \dots, e - 1$：$\theta_j \gets \sum_{k=0}^{f-1} \exp(2\pi i\, g^{j + ek}/p)$
3. 展开$\prod_j (x - \theta_j)$，将每个系数四舍五入到最接近的整数
:::

```go file=examples/A5/cyclotomic/cyclotomic.go region=periods
// Periods returns the Gauss periods of length f for the prime p, where f
// divides p - 1. With g a generator mod p and e = (p-1)/f, the i-th period
// is the sum of zeta^(g^(i + e k)) for k = 0, ..., f-1, with zeta the root
// exp(2 pi i/p). The e periods are the sums over the cosets of the
// subgroup of order f.
func Periods(p, f int) []complex128 {
    e := (p - 1) / f
    g := PrimitiveRootMod(p)
    pow := make([]int, p-1) // pow[k] = g^k mod p
    pow[0] = 1
    for k := 1; k < p-1; k++ {
        pow[k] = pow[k-1] * g % p
    }
    eta := make([]complex128, e)
    for i := 0; i < e; i++ {
        for k := 0; k < f; k++ {
            a := float64(pow[i+e*k])
            eta[i] += cmplx.Exp(complex(0, 2*math.Pi*a/float64(p)))
        }
    }
    return eta
}

// PeriodPolynomial returns the coefficients, constant term first, of the
// product of x - eta over the periods eta of length f for p. The Galois
// group permutes the periods, so the coefficients are integers; the
// function rounds the floating values to the nearest integer.
func PeriodPolynomial(p, f int) []int64 {
    c := []complex128{1}
    for _, eta := range Periods(p, f) {
        d := make([]complex128, len(c)+1)
        for i, a := range c {
            d[i+1] += a     // x times a x^i
            d[i] -= eta * a // -eta times a x^i
        }
        c = d
    }
    out := make([]int64, len(c))
    for i, a := range c {
        out[i] = int64(math.Round(real(a)))
    }
    return out
}
```

检验`TestPeriods`当$p = 5$时求出$x^2 + x - 1$，当$p = 7$时求出多项式$x^2 + x + 2$和$x^3 + x^2 - 2x - 1$，当$p = 13$时求出$x^2 + x - 3$。这个三次多项式是@prop:rcc-heptagon的。

## 素数 17

对于$p = 17$，该群是阶为16的循环群，由3生成。它的子群构成一条链，阶分别为16、8、4、2和1，每个子群在前一个子群中的指数为2。它们的不动域构成从$\mathbb{Q}$到$\mathbb{Q}(\zeta_{17})$的一条由二次扩张组成的链（@fig:cycl-zeta17-chain）。

::: figure fig:cycl-zeta17-chain {fig=a5-cycl-zeta17-chain width=0.95}
$(\mathbb{Z}/17\mathbb{Z})^\times$的子群（左）和$\mathbb{Q}(\zeta_{17})$的子域（右）。每个子群列出其元素，每个子域则给出一个生成元：长度为8、4、2的周期$\eta_0$、$\xi_0$和$\lambda_0 = 2\cos(2\pi/17)$。每一步的指数为2，次数也为2。
:::

按长度给周期命名，并用生成元$g = 3$的陪集$g^jH$来编号。所以在本节中，$\eta_0$是过1的周期，在@def:cycl-gauss-period中记为$\eta_1$；$\eta_1$是过3的周期。阶为8的子群是平方元集合$\{1, 2, 4, 8, 9, 13, 15, 16\}$。它的周期是$\eta_0$和$\eta_1$：前者是平方元之和，后者是其余八个元之和。阶为4的子群是$\{1, 4, 13, 16\}$，它有四个周期。
$$ \xi_0 = \zeta + \zeta^4 + \zeta^{13} + \zeta^{16}, \quad \xi_1 = \zeta^3 + \zeta^5 + \zeta^{12} + \zeta^{14}, \quad \xi_2 = \zeta^2 + \zeta^8 + \zeta^9 + \zeta^{15}, \quad \xi_3 = \zeta^6 + \zeta^7 + \zeta^{10} + \zeta^{11} . $$
阶为2的子群是$\{1, 16\}$，其周期为$\zeta^a + \zeta^{-a} = 2\cos(2\pi a/17)$。记$\lambda_0 = \zeta + \zeta^{16}$和$\lambda_4 = \zeta^4 + \zeta^{13}$。@fig:cycl-periods-17按这些分组给根着色。

::: figure fig:cycl-periods-17 {fig=a5-cycl-periods-17 width=0.95}
十六个根$\zeta^a$、$\zeta = e^{2\pi i/17}$，按所含的周期着色。左图：两个长度为8的周期，即平方元和其他元。中图：四个长度为4的周期。右图：八个长度为2的周期，即成对的$\zeta^a, \zeta^{-a}$。每一层划分都比上一层更细。
:::

::: proposition prop:cycl-periods-17 (17 的周期：逐级二次扩张) {lean="none: the statement is a computation with the Gauss periods of 17, which is left to a later pass"}
用上面的记号：

1. $\eta_0$和$\eta_1$是$x^2 + x - 4$的根；
2. $\xi_0$和$\xi_2$是$x^2 - \eta_0x - 1$的根，$\xi_1$和$\xi_3$是$x^2 - \eta_1x - 1$的根；
3. $\lambda_0$和$\lambda_4$是$x^2 - \xi_0x + \xi_1$的根；
4. $\zeta$是$x^2 - \lambda_0x + 1$的一个根。
:::

::: proof
每一部分我们计算两个根的和与积。

1. $\eta_0 + \eta_1 = -1$。乘积$\eta_0\eta_1$是64个$\zeta^{a + b}$之和，其中$a$是平方数，$b$不是。由于$-1 = 4^2$是平方数，$a + b \neq 0$。把$(a, b)$乘以平方数$s$可知，$\zeta^c$的项数在$c$和$sc$中相同。对于$c = 1$，配对为$(4, 14)$、$(8, 10)$、$(13, 5)$和$(15, 3)$，所以每个$c$出现4次。其余32项均匀分布在八个非平方数上。因此$\eta_0\eta_1 = 4\eta_0 + 4\eta_1 = -4$。
2. $\xi_0 + \xi_2 = \eta_0$，因为两个陪集合起来就是平方元。$\xi_0$的指数与$\xi_2$的指数的16个和，模17恰为$1, 2, \dots, 16$，每个出现一次。所以$\xi_0\xi_2 = -1$。应用$\sigma_3$，它把$\xi_0, \xi_2, \eta_0$映到$\xi_1, \xi_3, \eta_1$，得到第二个二次式。
3. $\lambda_0 + \lambda_4 = \xi_0$，和 $\lambda_0\lambda_4 = (\zeta + \zeta^{-1})(\zeta^4 + \zeta^{-4}) = \zeta^5 + \zeta^{-3} + \zeta^3 + \zeta^{-5} = \xi_1$。
4. $\zeta + \zeta^{-1} = \lambda_0$ 和 $\zeta\zeta^{-1} = 1$。
:::

数值$\eta_0 \approx 1.562$、$\xi_0 \approx 2.050$、$\xi_1 \approx 0.344$和$\lambda_0 \approx 1.865$决定每个二次式的两个根分别对应哪个。

::: example ex:cycl-gauss-formula (高斯公式是怎么来的)
依次解这些二次方程。第1部分给出$\eta_0 = (-1 + \sqrt{17})/2$和$\eta_1 = (-1 - \sqrt{17})/2$。然后$\eta_0^2 + 4 = (34 - 2\sqrt{17})/4$，第2部分给出
$$ \xi_0 = \frac{-1 + \sqrt{17} + s}{4}, \qquad \xi_1 = \frac{-1 - \sqrt{17} + t}{4}, \qquad s = \sqrt{34 - 2\sqrt{17}}, \quad t = \sqrt{34 + 2\sqrt{17}} . $$
第3部分给出$16\cos(2\pi/17) = 8\lambda_0 = 4\xi_0 + 2\sqrt{4\xi_0^2 - 16\xi_1}$。展开得
$$ 4\xi_0^2 - 16\xi_1 = 17 + 3\sqrt{17} + \frac{(\sqrt{17} - 1)s}{2} - 4t . $$
由于$st = \sqrt{34^2 - 4 \cdot 17} = 8\sqrt{17}$，可验证$(\sqrt{17} + 1)s = 4t$。这把后两项化为$-s - 2t$，并且
$$ 16\cos\frac{2\pi}{17} = -1 + \sqrt{17} + \sqrt{34 - 2\sqrt{17}} + 2\sqrt{17 + 3\sqrt{17} - \sqrt{34 - 2\sqrt{17}} - 2\sqrt{34 + 2\sqrt{17}}} . $$
这就是@ex:rcc-gauss-17的公式。检验`TestPeriods`用数值验证$\lambda_0$以及$\xi_0$的值，而@fig:cycl-17-gon把四个二次式转化为一种作图。
:::

::: figure fig:cycl-17-gon {fig=a5-cycl-17-gon width=0.95}
十七边形来自二次方程。左图：以$(0, 1)$和$(s, c)$为直径端点的圆与水平轴的交点是$x^2 - sx + c$的根。四个这样的圆依次得到$\eta_0, \eta_1$，然后得到$\xi_0$，再得到$\xi_1$，最后得到$\lambda_0 = 2\cos(2\pi/17)$。右图：在$\lambda_0/2$处作垂线，与单位圆相交于顶点$\zeta$，长度相同的弧给出其余顶点。
:::

## 哪些多边形可以用尺规作出

十七边形是可构造的，因为$\mathbb{Q}(\zeta_{17})$的群的阶为16，是2的幂。同样的结论也适用于任何$n$。

::: theorem thm:cycl-gauss-wantzel (高斯-旺策尔定理) {lean="none: the proof rests on the link between the steps of ruler and compass and quadratic extensions, which is long and left to a later pass"}
设$n \geq 3$。正$n$边形可以用直尺和圆规作出，当且仅当$\varphi(n)$是2的幂。这当且仅当$n = 2^kp_1 \cdots p_r$，其中$k \geq 0$，且$p_1, \dots, p_r$是互不相同的费马素数。
:::

::: proof
由@sec:rcc-polygons可知，$n$边形可构造，当且仅当$\zeta_n$是可构造数。$\zeta_n$的最小多项式为$\Phi_n$（@thm:cycl-irreducible），其分裂域为$\mathbb{Q}(\zeta_n)$，次数为$\varphi(n)$。由@thm:ftgt-constructible-2group可知，$\zeta_n$可构造，当且仅当$\varphi(n)$是2的幂。条件的第二种形式见@exr:rcc-phi-power-two。
:::

第三章通过计算次数证明了其中一个方向（@thm:rcc-polygon-necessary）。另一个方向需要用到群论。当$\varphi(n) = 2^k$时，群$(\mathbb{Z}/n\mathbb{Z})^\times$有一列子群，每个子群在前一个子群中的指数为2，正如@prop:jh-p-group-series所给出。它们的不变域构成了一列二次扩张。对于$n = 17$，这些步骤与@prop:cycl-periods-17中的步骤相同。

::: check chk:cycl-periods
1. 列出$p = 13$中长度为3的周期。共有多少个？每一个在$\mathbb{Q}$上的次数是多少？
2. 正五十一边形可构造吗？正六十三边形呢？正一千零二十边形呢？
3. 验证$\xi_0\xi_1\xi_2\xi_3 = 1$，用@prop:cycl-periods-17的第1部分和第2部分。
:::
