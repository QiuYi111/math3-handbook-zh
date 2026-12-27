---
title: 正弦积
---

正弦的简单零点为$0, \pm 1, \pm 2, \dots$（@prop:cps-trig-zeros）。欧拉的配对把$n$和$-n$对应的因子配对相乘，因为$(1 - z/n)(1 + z/n) = 1 - z^2/n^2$。该证明比较对数导数，因此需要把余切写成部分分式之和。

## 余切

::: proposition prop:ent-cotangent (余切函数的部分分式)
对于$z \in \mathbb{C} \setminus \mathbb{Z}$，
$$ \pi \cot \pi z = \frac{1}{z} + \sum_{n=1}^{\infty} \frac{2z}{z^2 - n^2} = \lim_{N \to \infty} \sum_{n = -N}^{N} \frac{1}{z - n} , $$ {#eq:ent-cotangent}
且该级数在$\mathbb{C} \setminus \mathbb{Z}$上局部一致收敛。
:::

::: proof
设$|z| \le r$且$n \ge 2r$。则$|z^2 - n^2| \ge n^2 - r^2 \ge \frac{3}{4} n^2$，所以指标为$n$的项的模至多为$\frac{8r}{3n^2}$。由 M-判别法（@prop:cps-m-test），该级数在$\mathbb{C} \setminus \mathbb{Z}$的每个紧子集上一致收敛。记其和为$h(z)$。由于$\frac{2z}{z^2 - n^2} = \frac{1}{z - n} + \frac{1}{z + n}$，@eq:ent-cotangent中的第二种形式表示同一个和。

由@cor:cif-series可知，我们可以逐项求导：
$$ h'(z) = -\sum_{n \in \mathbb{Z}} \frac{1}{(z - n)^2} . $$
第六章已证明$\sum_{n \in \mathbb{Z}} (n + a)^{-2} = \pi^2/\sin^2 \pi a$对实数$a$成立（@eq:res-shifted-squares）。该证明只用到$a$不是整数，因此该公式对每个$a \in \mathbb{C} \setminus \mathbb{Z}$成立。取$a = -z$，得$h'(z) = -\pi^2/\sin^2 \pi z$，它是$\pi \cot \pi z$的导数。故$\pi \cot \pi z - h(z)$在区域$\mathbb{C} \setminus \mathbb{Z}$上是常数（@thm:hol-zero-derivative）。两个函数都是奇函数，所以常数$c$满足$c = -c$，从而$c = 0$。
:::

::: lean prop:ent-cotangent
:::

@fig:ent-cotangent展示了部分和。它们收敛缓慢：尾项$\sum_{n > N} \frac{2x}{x^2 - n^2}$接近$-\frac{2x}{N}$。

::: figure fig:ent-cotangent {fig=n5-ent-cotangent width=0.56}
函数$\pi \cot \pi x$（粗线）与部分和$\frac{1}{x} + \sum_{n=1}^{N} \frac{2x}{x^2 - n^2}$在$N = 1$及$4$时的图像（细线），其中$0 < x < 2$。它们在$0$和$1$处都有极点。在$x = 1/2$处，余切为$0$，而$N = 1$、$4$、$20$时的部分和分别为$0.667$、$0.222$、$0.049$。
:::

## 欧拉乘积

::: theorem thm:ent-sine-product (正弦积)
对所有 $z \in \mathbb{C}$，
$$ \sin \pi z = \pi z \prod_{n=1}^{\infty} \Big( 1 - \frac{z^2}{n^2} \Big) , $$ {#eq:ent-sine-product}
且部分积在$\mathbb{C}$上局部一致收敛。
:::

::: proof
设$S(z)$为右边。在$|z| \le r$上，各项$g_n = -z^2/n^2$满足$\sup |g_n| = r^2/n^2$，且$\sum r^2/n^2 < \infty$。由@thm:ent-product-holomorphic，乘积局部一致收敛，$S$是整函数，其零点恰好是整数，且都是单零点。在$\mathbb{C} \setminus \mathbb{Z}$上，由@eq:ent-log-derivative和@eq:ent-cotangent得
$$ \frac{S'(z)}{S(z)} = \frac{1}{z} + \sum_{n=1}^{\infty} \frac{-2z/n^2}{1 - z^2/n^2} = \frac{1}{z} + \sum_{n=1}^{\infty} \frac{2z}{z^2 - n^2} = \pi \cot \pi z . $$
设$q = S/\sin \pi z$在$\mathbb{C} \setminus \mathbb{Z}$上。则
$$ q' = q \Big( \frac{S'}{S} - \frac{\pi \cos \pi z}{\sin \pi z} \Big) = 0 , $$
所以$q$在此区域上是常数$c$。当$z \to 0$时，$S(z)/(\pi z)$和$\sin(\pi z)/(\pi z)$都趋于$1$，故$c = 1$。于是$S = \sin \pi z$在整数之外成立，而在整数处两边都是$0$。
:::

::: lean thm:ent-sine-product
:::

## 瓦利斯与欧拉

把$z = \frac{1}{2}$代入@eq:ent-sine-product。由于$1 - \frac{1}{4n^2} = \frac{(2n - 1)(2n + 1)}{(2n)^2}$，
$$ 1 = \frac{\pi}{2} \prod_{n=1}^{\infty} \frac{(2n - 1)(2n + 1)}{2n \cdot 2n} , \qquad \frac{\pi}{2} = \frac{2}{1} \cdot \frac{2}{3} \cdot \frac{4}{3} \cdot \frac{4}{5} \cdot \frac{6}{5} \cdot \frac{6}{7} \cdots . $$
这就是沃利斯乘积，N1 曾由$\sin^n x$的积分得到它（@thm:wallis-product）。

欧拉也读出了$1/n^2$的和。部分积$P_N(z) = \pi z \prod_{n \le N} (1 - z^2/n^2)$是一个多项式，其$z^3$项的系数是$-\pi \sum_{n \le N} 1/n^2$。$P_N$的系数是沿圆周$|z| = 1$（@eq:cif-coefficients）上的积分，且$P_N \to \sin \pi z$在该圆周上一致收敛。因此，这些系数收敛于$\sin \pi z = \pi z - \frac{\pi^3 z^3}{6} + \cdots$的泰勒系数。于是
$$ \sum_{n=1}^{\infty} \frac{1}{n^2} = \frac{\pi^2}{6} , $$
这就是@prop:res-basel用留数求得的值。$z^5$的系数以同样的方式给出$\sum 1/n^4 = \pi^4/90$。

## 计算乘积

乘积收敛，但速度很慢。对于不是整数的实数$x$，$N$之后的因子给出
$$ \frac{\sin \pi x}{P_N(x)} = \prod_{n > N} \Big( 1 - \frac{x^2}{n^2} \Big) \approx 1 - x^2 \sum_{n > N} \frac{1}{n^2} \approx 1 - \frac{x^2}{N} . $$
所以$P_N$的相对误差接近$x^2/N$。

::: algorithm alg:ent-sine-product (正弦的部分积)
输入：一个点$z$和因子的个数$N$。

1. 令$p = \pi z$。
2. 对$n = 1, \dots, N$，把$p$乘以$1 - z^2/n^2$。
3. 返回$p$，以及误差$|p - \sin \pi z|$。
:::

下面的 Go 函数执行第 1 步和第 2 步。

```go file=examples/N5/products/products.go region=sine
p := complex(math.Pi, 0) * z
for k := 1; k <= n; k++ {
    kk := complex(float64(k)*float64(k), 0)
    p *= 1 - z*z/kk
}
return p
```

在$z = \frac{1}{2}$处，$N = 1$、$10$、$100$和$1000$的误差分别为$0.178$、$0.0241$、$0.00249$和$0.000250$。在$N$中，每多取一个因子$10$，就多得到一位数字。在$z = 2.5$和$z = 0.5 + i$处，$N$乘以相对误差，在$N = 1000$时分别为$6.27$和$1.249$，接近$|z|^2 = 6.25$和$1.25$。乘积是用于证明的工具，而不是用来计算正弦值的。

::: check chk:ent-sine
1. 把$z = i$代入@eq:ent-sine-product。$\prod_{n \ge 1} (1 + \frac{1}{n^2})$等于多少？
2. 把$\sin z$写成一个乘积。乘积中哪个因式在$z = 3\pi$处为零？
3. 要使$z = 3.5$处的相对误差为$10^{-3}$，@alg:ent-sine-product需要多少个因子？
:::
