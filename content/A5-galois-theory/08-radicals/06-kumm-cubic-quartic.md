---
title: 再谈三次与四次方程
---

伽罗瓦判别法的证明由子群链构造出公式。三次方程对应的链是$S_3 \supset A_3 \supset 1$，四次方程对应的链是$S_4 \supset A_4 \supset V_4 \supset \mathbb{Z}/2 \supset 1$。本节沿着这两条链进行，再次得到卡尔丹诺和费拉里公式，每个公式步骤都对应群的步骤。

## 三次方

设$f = x^3 + px + q$有互异的根$x_1, x_2, x_3$。它们的初等对称多项式（@def:splf-symmetric）为$e_1 = 0$、$e_2 = p$和$e_3 = -q$。设
$$ \delta = (x_1 - x_2)(x_1 - x_3)(x_2 - x_3) . $$
一个根的置换会按该置换的符号乘$\delta$。所以$\delta$被$A_3$固定，并在换位下变号。

::: theorem thm:kumm-cubic (三次方程的根式解法（通过降次）)
设$K$的特征为0，且$f = x^3 + px + q \in K[x]$在包含$\omega$的域中具有互异的根$x_1, x_2, x_3$。设
$$ r_1 = x_1 + \omega x_2 + \omega^2 x_3, \qquad r_2 = x_1 + \omega^2 x_2 + \omega x_3 . $$
然后：

1. $r_1 r_2 = -3p$，$\ r_1^3 + r_2^3 = -27q$和$r_1^3 - r_2^3 = 3(\omega - \omega^2)\delta$；
2. $\delta^2 = -4p^3 - 27q^2$，它属于$K$；
3. $x_1 = (r_1 + r_2)/3$，$\ x_2 = (\omega^2 r_1 + \omega r_2)/3$和$x_3 = (\omega r_1 + \omega^2 r_2)/3$。
:::

::: proof
1. 展开乘积，利用$\omega + \omega^2 = -1$，
$$ r_1 r_2 = x_1^2 + x_2^2 + x_3^2 - (x_1x_2 + x_1x_3 + x_2x_3) = e_1^2 - 3e_2 = -3p , $$
因为$e_1 = 0$和$e_2 = p$。接下来$r_1 + r_2 = 2x_1 - x_2 - x_3 = 3x_1$，所以
$$ r_1^3 + r_2^3 = (r_1 + r_2)^3 - 3r_1r_2(r_1 + r_2) = 27x_1^3 + 27px_1 = -27q . $$
对于差值，$r_1^3 - r_2^3 = (r_1 - r_2)(r_1 - \omega r_2)(r_1 - \omega^2 r_2)$，和
$$ r_1 - r_2 = (\omega - \omega^2)(x_2 - x_3), \quad r_1 - \omega r_2 = (1 - \omega)(x_1 - x_2), \quad r_1 - \omega^2 r_2 = (1 - \omega^2)(x_1 - x_3) . $$
因为$(1 - \omega)(1 - \omega^2) = 2 - \omega - \omega^2 = 3$，乘积是$3(\omega - \omega^2)\delta$。
2. 由第一部分得 $(r_1^3 - r_2^3)^2 = (r_1^3 + r_2^3)^2 - 4(r_1r_2)^3 = 729q^2 + 108p^3$。也得 $(\omega - \omega^2)^2 = \omega^2 - 2 + \omega = -3$，所以 $(r_1^3 - r_2^3)^2 = -27\delta^2$。除以 $-27$ 得 $\delta^2 = -27q^2 - 4p^3$。
3. 和 $r_1 + r_2$ 等于 $3x_1$。其余两个依照 $1 + \omega + \omega^2 = 0$ 和 $x_1 + x_2 + x_3 = 0$ 的方式得出。
:::

::: lean thm:kumm-cubic
:::

定理给出了卡尔丹公式，包含$u = r_1/3$和$v = r_2/3$：然后得到$uv = -p/3$和$u^3 + v^3 = -q$，如@prop:kumm-cardano所示。它还展示了公式的每一步对应于群的步骤（@fig:kumm-cubic）。假设$f$在$K$上不可约，其群为$S_3$，令$L$为其分裂域。

- 第一步添加$\delta = \sqrt{-4p^3 - 27q^2}$。固定它的元素恰好是$A_3$中的元素，所以$K(\delta) = L^{A_3}$。
- 第二步添加$\omega$，第三步添加$(-27q + 3(\omega - \omega^2)\delta)/2$的立方根$r_1$。旋转$(1\,2\,3)$把$r_1$映到$\omega^2 r_1$，这是群为$A_3 \cong \mathbb{Z}/3$的库默步骤。
- 然后当$r_2 = -3p/r_1$时$p \neq 0$，第三部分给出所有三个根。

::: figure fig:kumm-cubic {fig=a5-kumm-cubic width=0.95}
左边：链 $S_3 \supset A_3 \supset 1$。右边：立方方程的塔 $K \subset K(\delta) \subset L$，其群为 $S_3$。每一步旁标出卡丹公式中对应的部分：先取 $-4p^3 - 27q^2$的平方根 $\delta$，然后在扩张 $\omega$后，取 $(-27q + 3(\omega - \omega^2)\delta)/2$的立方根 $r_1$，最终达到 $L(\omega)$。
:::

第二部分解决了@sec:kumm-radicals的符号问题。在$\mathbb{C}$与$\omega = (-1 + i\sqrt 3)/2$中，卡尔丹公式中的平方根$d$为$(r_1^3 - r_2^3)/54 = i\delta/(6\sqrt 3)$。若$p, q$为实数，且三个根均为实数且互异，则$\delta$为实数且不等于0。因此$q^2/4 + p^3/27 = d^2 = -\delta^2/108 < 0$，公式会经过复数。对于$x^3 - 15x - 4$、$\delta^2 = 13500 - 432 = 13068$和$q^2/4 + p^3/27 = -121$。

## 四次方程

设$f = x^4 + px^2 + qx + r$有互异的根$x_1, x_2, x_3, x_4$，使得$e_1 = 0$，$e_2 = p$，$e_3 = -q$和$e_4 = r$。各对的和为
$$ s_1 = x_1 + x_2, \qquad s_2 = x_1 + x_3, \qquad s_3 = x_1 + x_4 $$
起着预解式的作用。由于$x_1 + x_2 + x_3 + x_4 = 0$，每一对中的另一个和是$-s_i$。

::: theorem thm:kumm-quartic (用三次方程解四次方程)
设$K$的特征为0，且设$f = x^4 + px^2 + qx + r \in K[x]$有互异的根$x_1, \dots, x_4$。令$\theta_i = -s_i^2$，使得$\theta_1 = (x_1 + x_2)(x_3 + x_4)$、$\theta_2 = (x_1 + x_3)(x_2 + x_4)$和$\theta_3 = (x_1 + x_4)(x_2 + x_3)$。则：

1. $\theta_1, \theta_2, \theta_3$互不相同，且它们是三次方程
$$ R(z) = z^3 - 2pz^2 + (p^2 - 4r)z + q^2 ; $$
2. $s_1s_2s_3 = -q$;
3. $x_1 = (s_1 + s_2 + s_3)/2$，$x_2 = (s_1 - s_2 - s_3)/2$，$x_3 = (-s_1 + s_2 - s_3)/2$和$x_4 = (-s_1 - s_2 + s_3)/2$；
4. $V_4 = \{e, (1\,2)(3\,4), (1\,3)(2\,4), (1\,4)(2\,3)\}$中的每个置换都固定每个$\theta_i$，且$S_4$诱导出一个满同态$S_4 \to S_3$，把各$\theta_i$置换，其核为$V_4$。
:::

::: proof
1. 将根分为$\{x_1, x_2\}$和$\{x_3, x_4\}$，并令$s = s_1$、$a = x_1x_2$和$b = x_3x_4$。然后
$$ f = (x^2 - sx + a)(x^2 + sx + b) = x^4 + (a + b - s^2)x^2 + s(a - b)x + ab , $$
所以$p = a + b - s^2$、$q = s(a - b)$和$r = ab$。因此$s^2(a + b)^2 - s^2(a - b)^2 = 4abs^2$表示为
$$ s^2(p + s^2)^2 - q^2 = 4rs^2 . $$
令$t = s^2 = -\theta_1$，则此式成为$t^3 + 2pt^2 + (p^2 - 4r)t - q^2 = 0$，即$R(\theta_1) = 0$。其他分组给出$R(\theta_2) = R(\theta_3) = 0$。接下来，展开得
$$ \theta_1 - \theta_2 = -(x_1 - x_4)(x_2 - x_3) , $$
同样地，其他的差都是根的差的乘积。所以$\theta_i$互不相同，并且是首一三次多项式$R$的三个根。
2. 因为$x_2 + x_3 + x_4 = -x_1$，展开得$s_1s_2s_3 = x_1(x_2x_3 + x_2x_4 + x_3x_4) + x_2x_3x_4 = e_3 = -q$。
3. 例如 $s_1 - s_2 - s_3 = x_2 - x_1 - x_3 - x_4 = 2x_2$。其他的都相同。
4. 每个$\theta_i$只依赖于把$\{1, 2, 3, 4\}$分成两对的一种方式，这样的分法有三种。四个下标的置换会置换这三种分法，这给出同态$S_4 \to S_3$。$V_4$中的每个元素都把每种分法映到自身。换位$(1\,2)$交换第二和第三种分法，换位$(2\,3)$交换第一和第二种分法。所以像是整个$S_3$，核有$24/6 = 4$个元素，所以核是$V_4$。
:::

::: lean thm:kumm-quartic
:::

$x_1x_2 + x_3x_4 = p - \theta_1$和与它类似的两个数是某个三次方程的根，第10章称它为预解三次方程。它与$R$相差平移$z \mapsto p - z$，@exr:kumm-lagrange-quartic求出了它。

该定理给出一个符合链$S_4 \supset A_4 \supset V_4 \supset \mathbb{Z}/2 \supset 1$（@fig:kumm-quartic）的根塔。假设$f$的群为$S_4$，其分裂域为$L$。

- 用@thm:kumm-cubic解三次方程$R$。它的平方根步骤会添加差的乘积$\theta_i - \theta_j$；根据第一部分的证明，这是六个差$x_i - x_j$的乘积。它被$A_4$固定。添加$\omega$之后，它的立方根步骤到达一个包含$K(\theta_1, \theta_2, \theta_3) = L^{V_4}$的域。
- 添加$s_1 = \sqrt{-\theta_1}$。它被$(1\,2)(3\,4)$固定，该元素生成$V_4$的子群$\mathbb{Z}/2$。
- 添加$s_2 = \sqrt{-\theta_2}$。然后当$q \neq 0$时，$s_3 = -q/(s_1s_2)$，第三部分给出根。

::: figure fig:kumm-quartic {fig=a5-kumm-quartic width=0.95}
左边：下标为 2, 3, 2, 2 的链$S_4 \supset A_4 \supset V_4 \supset \mathbb{Z}/2 \supset 1$。右边：群为$S_4$的四次方程对应的域塔。每一步旁标出该步所用的方法：用平方根和立方根解三次方程$R$，然后取平方根$s_1$和$s_2$。
:::

费拉里于1540年以另一种形式找到了该方法。完成平方：
$$ \Big(x^2 + \frac p2 + m\Big)^2 = 2mx^2 - qx + \Big(\frac p2 + m\Big)^2 - r . $$
当判别式为零，即$q^2 = 8m((p/2 + m)^2 - r)$时，右边是$x$中的平方。除以 8 得
$$ m^3 + pm^2 + \frac{p^2 - 4r}{4}m - \frac{q^2}{8} = 0 , $$
经代换$m = -\theta/2$后，这是关于新变量的三次方程（原式为$R$）。取它的一个根$m \neq 0$，令$s = \sqrt{2m}$，$t = q/(2s)$，则右边是$(sx - t)^2$，四次方程分解成两个二次式，
$$ x^2 - sx + \frac p2 + m + t = 0, \qquad x^2 + sx + \frac p2 + m - t = 0 . $$
这里$s^2 = 2m = -\theta$，所以$s$是其中一对和。如果$q = 0$，四次方程就是关于$x^2$的二次方程，不需要三次方程。

::: algorithm alg:kumm-ferrari (费拉里法)
1. 解三次方程 $m^3 + pm^2 + \frac{p^2 - 4r}{4}m - \frac{q^2}{8}$，并取模最大的根 $m$。
2. 置$s \gets \sqrt{2m}$
3. 如果$s \neq 0$，则置$t \gets q/(2s)$，否则$t \gets \sqrt{p^2/4 - r}$。
4. 返回$x^2 - sx + (p/2 + m + t)$和$x^2 + sx + (p/2 + m - t)$的根
:::

```go file=examples/A5/radicals/radicals.go region=ferrari
// the resolvent cubic 8m^3 + 8pm^2 + (2p^2 - 8r)m - q^2 = 0
ms := Cubic(p, (p*p-4*r)/4, -q*q/8)
m := ms[0]
for _, x := range ms[1:] {
    if cmplx.Abs(x) > cmplx.Abs(m) {
        m = x // a root m != 0, the largest one for accuracy
    }
}
s := cmplx.Sqrt(2 * m)
var t complex128 // then y^4 + py^2 + qy + r = (y^2 + p/2 + m)^2 - (sy - t)^2
if s != 0 {
    t = q / (2 * s)
} else {
    t = cmplx.Sqrt(p*p/4 - r) // q = 0, a quadratic in y^2
}
y := [4]complex128{}
// y^2 - sy + (p/2 + m + t) = 0 and y^2 + sy + (p/2 + m - t) = 0
y[0], y[1] = quadratic(-s, p/2+m+t)
y[2], y[3] = quadratic(s, p/2+m-t)
```

除非$p = q = r = 0$，否则模最大的根不为 0。取这个根可以避免除以很小的$s$。

::: example ex:kumm-ferrari (四次方程的费拉里解法)
取$x^4 - 2x^2 - 8x - 3$，则$p = -2$，$q = -8$，$r = -3$。@thm:kumm-quartic中对应的三次方程是
$$ R(z) = z^3 + 4z^2 + 16z + 64 = (z + 4)(z^2 + 16) , $$
根为$-4$和$\pm 4i$。取$\theta_1 = -4$，所以$s_1 = 2$，且$\theta_2 = -4i$，所以$s_2 = \sqrt 2(1 + i)$。则$s_3 = -q/(s_1s_2) = 8/(2\sqrt 2(1 + i)) = \sqrt 2(1 - i)$。第三部分给出
$$ x_1 = 1 + \sqrt 2, \quad x_2 = 1 - \sqrt 2, \quad x_3 = -1 + i\sqrt 2, \quad x_4 = -1 - i\sqrt 2 . $$
在费拉里形式中，$m = -\theta_1/2 = 2$，$s = 2$，$t = -2$。两个二次式是$x^2 - 2x - 1$和$x^2 + 2x + 3$，它们的乘积就是四次多项式。
:::

该包的测试文件检查了@ex:kumm-bombelli和@ex:kumm-ferrari。它还把求得的根与牛顿法在若干三次和四次方程上的计算结果进行对比，这是@exr:kumm-compute-formulas。

::: check chk:kumm-cubic-quartic
1. 计算$\delta^2$对$x^3 - 3x + 1$的值，并检验它在$\mathbb{Q}$中是否为平方。这说明这个群有什么性质？
2. 求@thm:kumm-quartic对$x^4 + 4x^2 + 2$的三次方程$R$及其根。
3. $S_4$中哪些元素固定$s_1 = x_1 + x_2$？
:::
