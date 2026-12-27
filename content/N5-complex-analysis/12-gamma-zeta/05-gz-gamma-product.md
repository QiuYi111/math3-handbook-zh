---
title: 乘积与反射公式
---

欧拉积分是$\Gamma$的一种描述。本节给出另一种描述，即有理函数的极限形式，该形式在整个定义域内成立。由此可得$\Gamma$的主要恒等式。

## 高斯极限与魏尔斯特拉斯乘积

::: theorem thm:gz-gamma-product (高斯极限与魏尔斯特拉斯乘积) {lean="none: this library has the limit of Gauss, but not the Weierstrass product"}
对于每一个 $z \in \mathbb{C} \setminus \{0, -1, -2, \dots\}$，
$$ \Gamma(z) = \lim_{n \to \infty} \frac{n! \, n^z}{z (z + 1) \cdots (z + n)} . $$ {#eq:gz-gauss}
函数$\frac{1}{\Gamma}$可延拓为整函数，并且借助欧拉常数$\gamma$，
$$ \frac{1}{\Gamma(z)} = z e^{\gamma z} \prod_{k = 1}^{\infty} \Big( 1 + \frac{z}{k} \Big) e^{-z/k} , $$ {#eq:gz-weierstrass}
其中部分积在$\mathbb{C}$上局部一致收敛。
:::

::: proof
设$G_n(z)$为@eq:gz-gauss中的分数。首先令$\operatorname{Re} z = x > 0$。代入$t = nu$，并进行分部积分$n$。
$$ \int_0^n t^{z - 1} \Big( 1 - \frac{t}{n} \Big)^n \, dt = n^z \int_0^1 u^{z - 1} (1 - u)^n \, du = G_n(z) . $$
对于$0 \le t \le n$，$0 \le e^{-t} - (1 - \frac{t}{n})^n \le \frac{t^2}{n} e^{-t}$。所以$|\Gamma(z) - G_n(z)|$至多为$\frac{\Gamma(x + 2)}{n} + \int_n^\infty t^{x - 1} e^{-t} \, dt$，它趋近于$0$。这证明了@eq:gz-gauss在$\operatorname{Re} z > 0$处成立。

现在写出$n^{-z} = e^{-z \ln n}$和$H_n = \sum_{k \le n} \frac1k$。然后
$$ \frac{1}{G_n(z)} = z \, e^{z (H_n - \ln n)} \prod_{k = 1}^{n} \Big( 1 + \frac{z}{k} \Big) e^{-z/k} . $$
固定$R > 0$。对于$k \ge 2R$和$|z| \le R$，因子$(1 + \frac{z}{k}) e^{-z/k}$是$e^{h_k(z)}$，其中取主对数$h_k(z) = \operatorname{Log}(1 + \frac zk) - \frac zk$，且$|h_k(z)| \le \frac{|z|^2}{k^2}$成立。由 M-判别法（@prop:nsp-m-test），$h_k$的和在$|z| \le R$上一致收敛，因此当$k \ge 2R$时，这些因子的乘积也一致收敛。其余有限个因子是多项式与指数函数的乘积。由$H_n - \ln n \to \gamma$（@cor:euler-constant），$\frac{1}{G_n}$在$\mathbb{C}$上局部一致收敛到@eq:gz-weierstrass的右边$E(z)$。由@thm:cif-weierstrass，$E$是整函数。在$\operatorname{Re} z > 0$上有$E \Gamma = 1$，故由恒等定理，$E \Gamma = 1$在$\Gamma$的整个定义域上成立。这给出@eq:gz-weierstrass，并且@eq:gz-gauss对所有$z$成立。
:::

::: corollary cor:gz-gamma-no-zeros (伽马函数没有零点)
对每个$z \in \mathbb{C} \setminus \{0, -1, -2, \dots\}$，都有$\Gamma(z) \ne 0$。所以$\frac{1}{\Gamma}$是整函数，其零点正是单零点$0, -1, -2, \dots$。
:::

::: proof
在$\Gamma$的定义域上有$E \Gamma = 1$，所以$\Gamma$在该定义域内没有零点。$E$的零点是因子$-k$的零点，而且每个都是单零点。
:::

::: lean cor:gz-gamma-no-zeros
:::

## 反射公式

::: theorem thm:gz-reflection (反射公式)
对于每一个 $z \in \mathbb{C} \setminus \mathbb{Z}$，
$$ \Gamma(z) \, \Gamma(1 - z) = \frac{\pi}{\sin \pi z} . $$ {#eq:gz-reflection}
:::

::: proof
两边在区域$\mathbb{C} \setminus \mathbb{Z}$上全纯，因此由恒等定理，只需证明@eq:gz-reflection在$0 < z = a < 1$上成立。由菲比尼定理，并在内层积分中作变量代换$s = tx$，
$$ \Gamma(a) \Gamma(1 - a) = \int_0^\infty \int_0^\infty t^{-a} s^{a - 1} e^{-s - t} \, ds \, dt = \int_0^\infty x^{a - 1} \int_0^\infty e^{-t(1 + x)} \, dt \, dx = \int_0^\infty \frac{x^{a - 1}}{1 + x} \, dx . $$
由@prop:res-keyhole，通过钥匙孔围道可得，最后一个积分是$\frac{\pi}{\sin \pi a}$。
:::

::: lean thm:gz-reflection
:::

@fig:gz-reflection在实数轴上比较了两边的值。对$z = \frac12$，公式再次给出$\Gamma(\frac12)^2 = \pi$。利用反射公式，$\Gamma$在$\operatorname{Re} z < \frac12$上的值由其在$\operatorname{Re} z > \frac12$上的值确定。下面的程序用到了这一点。

::: figure fig:gz-reflection {fig=n5-gz-reflection width=0.5}
函数$\frac{\pi}{\sin \pi x}$在$-1.5 < x < 2.5$（重音）上，截断于$|y| = 8$；乘积$\Gamma(x) \Gamma(1 - x)$在非整数点$x = \frac{k}{10}$（点）处。这些点位于曲线上。在$x = \frac12$处，两者都为$\pi$。
:::

在 Mathlib 中，@eq:gz-reflection是`Complex.Gamma_mul_Gamma_one_sub`，而@exr:gz-lean用到了它。

## 倍元公式

::: theorem thm:gz-duplication (勒让德倍元公式)
对每个满足$2z \notin \{0, -1, -2, \dots\}$的$z$，
$$ \Gamma(z) \, \Gamma\big( z + \tfrac12 \big) = 2^{1 - 2z} \sqrt\pi \, \Gamma(2z) . $$
:::

::: proof
将 @eq:gz-gauss 应用于 $z$ 和 $z + \frac12$ 时使用索引 $n$，应用于 $2z$ 时使用索引 $2n + 1$。分母之间存在关系：
$$ \prod_{k = 0}^{n} (z + k) \prod_{k = 0}^{n} \big( z + \tfrac12 + k \big) = 2^{-2n - 2} \prod_{k = 0}^{2n + 1} (2z + k) . $$
所以商中的分母相互抵消，且
$$ \frac{\Gamma(z) \Gamma(z + \frac12)}{\Gamma(2z)} = \lim_{n \to \infty} \frac{(n!)^2 \, 2^{2n + 2} \, n^{1/2}}{(2n + 1)!} \Big( \frac{n}{2n + 1} \Big)^{2z} = 2^{-2z} C , $$
其中$C$是第一个分式的极限，它与$z$无关。在$z = \frac12$处，左边等于$\Gamma(\frac12) = \sqrt\pi$，因此$C = 2\sqrt\pi$。
:::

::: lean thm:gz-duplication
:::

## 贝塔函数

::: definition def:gz-beta (贝塔函数)
对$\operatorname{Re} a > 0$和$\operatorname{Re} b > 0$，**贝塔函数**是
$$ B(a, b) = \int_0^1 t^{a - 1} (1 - t)^{b - 1} \, dt . $$
:::

::: lean def:gz-beta
:::

::: proposition prop:gz-beta-gamma (贝塔与伽马)
对于$\operatorname{Re} a > 0$和$\operatorname{Re} b > 0$，
$$ B(a, b) = \frac{\Gamma(a) \, \Gamma(b)}{\Gamma(a + b)} . $$
:::

::: proof
将$\Gamma(a) \Gamma(b)$表示为在$(0, \infty)^2$上的二重积分，并代入$s = uv$、$t = u(1 - v)$，以及$u > 0$、$0 < v < 1$，并考虑雅可比行列式$u$。该积分分解为$\int_0^\infty u^{a + b - 1} e^{-u} \, du = \Gamma(a + b)$乘以$B(a, b)$。@exr:gz-beta要求详细步骤。
:::

::: lean prop:gz-beta-gamma
:::

对于$a = b = \frac12$，该命题给出$\int_0^1 \frac{dt}{\sqrt{t(1 - t)}} = \Gamma(\frac12)^2 = \pi$。

## 斯特林公式与伽马函数的计算

N1（@thm:stirling）中的斯特林公式可以推广到复变量。对每个$\delta > 0$，在$|\arg z| \le \pi - \delta$上一致地，
$$ \operatorname{Log} \Gamma(z) = \Big( z - \frac12 \Big) \operatorname{Log} z - z + \frac12 \ln(2\pi) + O\Big( \frac{1}{|z|} \Big) , $$
其中$\operatorname{Log} \Gamma$是$\Gamma$以$\mathbb{C} \setminus (-\infty, 0]$为底的对数，且在正轴上为实数。我们不加证明地陈述这一点。它表明$|\Gamma(x + iy)|$随着$|y| \to \infty$的变化而趋近于$\sqrt{2\pi} \, |y|^{x - 1/2} e^{-\pi |y|/2}$。

兰兰发现了一个级数，可计算$\Gamma$在整个半平面$\operatorname{Re} z \ge \frac12$内的浮点全精度@lanczos1964。借助$g = 7$和九个数值$p_0, \dots, p_8$，它就
$$ \Gamma(z + 1) \approx \sqrt{2\pi} \, (z + g + \tfrac12)^{z + 1/2} e^{-(z + g + 1/2)} \Big( p_0 + \sum_{k = 1}^{8} \frac{p_k}{z + k} \Big) . $$

::: algorithm alg:gz-lanczos (伽马函数——兰兰与本及反射)
1. 给定$z$，$n \le 0$不是整数
2. 如果 $\operatorname{Re} z < \frac12$
3. | 返回$\pi / (\sin(\pi z) \, \Gamma(1 - z))$，对$\Gamma(1 - z)$执行第 5 步
4. 设定$w = z - 1$、$x = p_0 + \sum_{k = 1}^{8} p_k / (w + k)$和$t = w + g + \frac12$
5. 返回 $\sqrt{2\pi} \, t^{w + 1/2} e^{-t} x$
:::

第 4 步和第 5 步是级数。

```go file=examples/N5/zeta/zeta.go region=lanczos
z -= 1
x := complex(lanczos[0], 0)
for i := 1; i < len(lanczos); i++ {
    x += complex(lanczos[i], 0) / (z + complex(float64(i), 0))
}
t := z + complex(lanczosG+0.5, 0)
return complex(math.Sqrt(2*math.Pi), 0) * cmplx.Pow(t, z+0.5) * cmplx.Exp(-t) * x
```

该软件包的测试检查了：$\Gamma(n) = (n - 1)!$对$n \le 15$和$\Gamma(\frac12) = \sqrt\pi$是否成立到相对误差$10^{-13}$；若干点处的反射公式；实轴外的$\Gamma(z + 1) = z \Gamma(z)$；以及@exr:gz-gamma-critical的恒等式$|\Gamma(\frac12 + it)|^2 = \frac{\pi}{\cosh \pi t}$。

::: check chk:gz-gamma-product
1. 在$z = 1$处使用@eq:gz-gauss来验证极限为$\Gamma(1) = 1$。
2. 使用反射公式计算 $\Gamma(\frac14) \Gamma(\frac34)$。
3. 使用@prop:gz-beta-gamma计算$\int_0^1 t^2 (1 - t)^3 \, dt$。
:::
