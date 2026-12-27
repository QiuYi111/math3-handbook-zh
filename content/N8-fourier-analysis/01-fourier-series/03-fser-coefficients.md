---
title: 傅里叶系数
---

A1定义了向量关于标准正交系的傅里叶系数。对$L^2(\mathbb{T})$中的标准正交系$e_n(\theta) = e^{i n \theta}$，$f$的系数是$\langle e_n, f \rangle$。定义它的积分对每个$f \in L^1(\mathbb{T})$都有意义。

## 系数与级数

::: definition def:fser-fourier-coefficient (傅里叶系数)
设 $f \in L^1(\mathbb{T})$ 和 $n \in \mathbb{Z}$。函数 $f$ 的第 $n$ 个傅里叶系数是
$$ \hat f(n) = \frac{1}{2\pi} \int_{-\pi}^{\pi} f(\theta) e^{-i n \theta} \, d\theta . $$ {#eq:fser-coefficient}
:::

::: lean def:fser-fourier-coefficient
:::

由于$|e^{-i n \theta}| = 1$，每个系数都被范数所界住：
$$ |\hat f(n)| \le \lVert f \rVert_1 \qquad (n \in \mathbb{Z}) . $$ {#eq:fser-coefficient-bound}
映射$f \mapsto \hat f(n)$是线性的，且由@eq:fser-shift可知，积分可以覆盖任何长度为$2\pi$的区间。

::: definition def:fser-fourier-series (傅里叶级数)
$f \in L^1(\mathbb{T})$的**傅里叶级数**是形式级数$\sum_{n \in \mathbb{Z}} \hat f(n) e^{i n \theta}$。我们记作
$$ f \sim \sum_{n \in \mathbb{Z}} \hat f(n) e^{i n \theta} . $$
:::

::: lean def:fser-fourier-series
:::

谈到收敛时，我们对求和进行对称处理。

::: definition def:fser-partial-sum (部分和)
设$f \in L^1(\mathbb{T})$，$N \ge 0$。$f$的傅里叶级数的$N$阶**部分和**是三角多项式
$$ S_N f(\theta) = \sum_{n = -N}^{N} \hat f(n) e^{i n \theta} . $$ {#eq:fser-partial-sum}
当$N \to \infty$时，若$S_N f(\theta)$收敛，就说级数在$\theta$处收敛。
:::

::: lean def:fser-partial-sum
:::

由@thm:hilb-parseval和@thm:hilb-trig-complete，对每个$f \in L^2(\mathbb{T})$，在$L^2(\mathbb{T})$中都有$S_N f \to f$，且有$\lVert f \rVert_2^2 = \sum |\hat f(n)|^2$。

实数形式的级数将$n$与$-n$的项合并。令
$$ a_n = \hat f(n) + \hat f(-n) = \frac{1}{\pi} \int_{-\pi}^{\pi} f(\theta) \cos n \theta \, d\theta , \qquad b_n = i \big( \hat f(n) - \hat f(-n) \big) = \frac{1}{\pi} \int_{-\pi}^{\pi} f(\theta) \sin n \theta \, d\theta . $$ {#eq:fser-real-form}
于是对$n \ge 1$，有$\hat f(\pm n) = (a_n \mp i b_n)/2$，且$\hat f(n) e^{i n \theta} + \hat f(-n) e^{-i n \theta} = a_n \cos n\theta + b_n \sin n\theta$。所以
$$ S_N f(\theta) = \frac{a_0}{2} + \sum_{n = 1}^{N} \big( a_n \cos n \theta + b_n \sin n \theta \big) . $$
对于实值函数$f$，数$a_n$和$b_n$都是实数，且$\hat f(-n) = \overline{\hat f(n)}$。

::: example ex:fser-three-waves (三个波的系数)
对于方波，$\hat f(0) = 0$，而对$n \ne 0$，
$$ \hat f(n) = \frac{1}{2\pi} \Big( \int_0^{\pi} e^{-i n \theta} \, d\theta - \int_{-\pi}^{0} e^{-i n \theta} \, d\theta \Big) = \frac{1}{2\pi} \cdot \frac{2 \big( 1 - (-1)^n \big)}{i n} . $$
于是对奇数$n$，$\hat f(n) = 2/(\pi i n)$；对偶数$n$，$0$；对奇数$n$，$b_n = 4/(\pi n)$。特别地，$|\hat f(\pm 1)| = 2/\pi \approx 0.63662$。

三角波$|\theta|$是偶函数，所以$\hat f(n) = \frac{1}{\pi} \int_0^{\pi} \theta \cos n \theta \, d\theta$。由此得到$\hat f(0) = \pi/2$。用分部积分法（@thm:integration-by-parts），可得对$n \ne 0$，
$$ \hat f(n) = \frac{1}{\pi} \Big[ \frac{\theta \sin n\theta}{n} + \frac{\cos n\theta}{n^2} \Big]_0^{\pi} = \frac{(-1)^n - 1}{\pi n^2} . $$
于是对奇数$n$，$\hat f(n) = -2/(\pi n^2)$；对偶数$n \ne 0$，$0$；对奇数$n$，$a_n = -4/(\pi n^2)$。

对于锯齿波，N7 得到$\hat f(0) = 0$和$\hat f(n) = (-1)^n i / n$（@sec:hilb-fourier）。于是$b_n = i \cdot 2 (-1)^n i / n = 2 (-1)^{n+1} / n$。这三个结果就是级数@eq:fser-three-waves。
:::

## 计算系数

取$M$个点$\theta_j = 2\pi j / M$，$j = 0, \dots, M - 1$，用梯形法则代替在$[0, 2\pi]$上的积分。对于周期函数，梯形法则两端的值相等，因而法则化为样本的平均：
$$ c_n = \frac{1}{M} \sum_{j = 0}^{M - 1} f(\theta_j) e^{-i n \theta_j} . $$ {#eq:fser-trapezoid}
这是 A2 的离散傅里叶变换。按它的归一化，$X_k = \frac{1}{\sqrt M} \sum_j x_j e^{-2\pi i j k / M}$（@alg:cip-dft），样本向量$x_j = f(\theta_j)$给出$c_n = X_n / \sqrt M$和$c_{-n} = X_{M - n} / \sqrt M$，其中$0 < n < M$。

::: algorithm alg:fser-coefficients (从样本中求傅里叶系数)
1. 输入：函数$f$，定义在$\mathbb{T}$上；样本个数$M$；阶数$N < M/2$
2. 对于$j = 0, \dots, M - 1$：
3. | $x_j \leftarrow f(2\pi j / M)$
4. 对于$n = -N, \dots, N$：
5. | $c_n \leftarrow \frac{1}{M} \sum_{j} x_j e^{-2\pi i m / M}$，其中 $m = n j \bmod M$
6. 返回 $c_{-N}, \dots, c_N$
:::

```go file=examples/N8/fseries/fseries.go region=coefficients
x := make([]float64, M)
for j := range x {
    x[j] = f(2 * math.Pi * float64(j) / float64(M))
}
c := make([]complex128, 2*N+1)
for n := -N; n <= N; n++ {
    var sum complex128
    for j := 0; j < M; j++ {
        // exp(-i n theta_j), with n j reduced modulo M
        m := ((n*j)%M + M) % M
        sum += complex(x[j], 0) * cmplx.Rect(1, -2*math.Pi*float64(m)/float64(M))
    }
    c[n+N] = sum / complex(float64(M), 0)
}
```

该规则对三角多项式$P = \sum_{|m| < M/2} p_m e_m$是精确的。事实上，当$M$整除$m - n$时，$\frac{1}{M} \sum_j e^{i (m - n) \theta_j}$等于$1$，否则等于$0$，这可由有限几何级数看出。当$|m|, |n| < M/2$时，符合此条件的$m$只有$n$。对其他函数，该规则有误差。@exr:fser-dft-square求出了$n \le 50$的误差。

## 泊松核

N5 介绍了泊松核（@def:harm-poisson-kernel）。当$0 \le r < 1$时，它为
$$ P_r(\theta) = \sum_{n \in \mathbb{Z}} r^{|n|} e^{i n \theta} = \frac{1 - r^2}{1 - 2 r \cos \theta + r^2} , $$
由@eq:harm-kernel。

::: proposition prop:fser-poisson-coefficients (泊松核的系数) {lean="none: Mathlib has no Poisson kernel on the circle"}
对$0 \le r < 1$和$n \in \mathbb{Z}$，有$\hat P_r(n) = r^{|n|}$。特别地，$P_r > 0$，且$\frac{1}{2\pi} \int_{-\pi}^{\pi} P_r = 1$。
:::

::: proof
级数的各项满足$|r^{|m|} e^{i m \theta}| \le r^{|m|}$，且$\sum_m r^{|m|} = (1 + r)/(1 - r)$为有限值。对实部与虚部应用M判别法（@thm:weierstrass-m-test），可得该级数在$\theta$内一致收敛。级数$P_r(\theta) e^{-i n \theta}$也一致收敛，因此可以逐项积分（@thm:uniform-limit-integral）。由@eq:fser-orthogonality，
$$ \hat P_r(n) = \sum_{m \in \mathbb{Z}} r^{|m|} \frac{1}{2\pi} \int_{-\pi}^{\pi} e^{i (m - n) \theta} \, d\theta = r^{|n|} . $$
$n = 0$的情形是平均值。闭式解的分子是$1 - r^2 > 0$，分母是$|1 - r e^{i\theta}|^2 > 0$。
:::

@fig:fser-poisson展示了$P_r$在三个$r$值下的情况，峰值为$P_r(0) = (1 + r)/(1 - r)$。

::: figure fig:fser-poisson {fig=n8-fser-poisson width=0.95}
左图：泊松核$P_r$在$[-\pi, \pi]$上的图像，对应$r = 0.5$、$0.8$和$0.95$。在$\theta = 0$处，峰值分别为$3$、$9$和$39$。每个核的平均值为$1$。右图：对$|n| \le 10$，其系数$r^{|n|}$。随着$r$增大，核集中在$0$，系数则趋于平缓，接近$1$。
:::

## 对称性

::: proposition prop:fser-symmetries (平移、调制、共轭、反射)
设$f \in L^1(\mathbb{T})$，$a \in \mathbb{R}$，$k \in \mathbb{Z}$。对所有$n \in \mathbb{Z}$：

1. 平移$g(\theta) = f(\theta - a)$的系数为$\hat g(n) = e^{-i n a} \hat f(n)$；
2. 调制$g(\theta) = e^{i k \theta} f(\theta)$的系数为$\hat g(n) = \hat f(n - k)$；
3. 共轭$g = \overline{f}$的系数为$\hat g(n) = \overline{\hat f(-n)}$；
4. 反射$g(\theta) = f(-\theta)$的系数为$\hat g(n) = \hat f(-n)$。
:::

::: proof
对于 1，代入$\theta = \varphi + a$，并用@eq:fser-shift：$\hat g(n) = \frac{1}{2\pi} \int_{-\pi}^{\pi} f(\varphi) e^{-i n (\varphi + a)} \, d\varphi = e^{-i n a} \hat f(n)$。对于 2，$e^{i k \theta} e^{-i n \theta} = e^{-i (n - k) \theta}$。对于 3，对$\hat f(-n)$的积分取共轭。对于 4，代入$\theta = -\varphi$，它把$[-\pi, \pi]$映到自身。
:::

::: lean prop:fser-symmetries
:::

所以平移保持大小$|\hat f(n)|$不变，只改变相位；调制则沿$\mathbb{Z}$移动系数。@fig:fser-modulation展示了泊松核的这两种情形。偶函数$f$满足$\hat f(-n) = \hat f(n)$，所以$b_n = 0$，其级数是余弦级数。奇函数$f$满足$\hat f(-n) = -\hat f(n)$，所以$a_n = 0$，其级数是正弦级数。三角波是实值偶函数，其系数是实数。方波和锯齿波是实值奇函数，其系数是虚数。

::: figure fig:fser-modulation {fig=n8-fser-modulation width=0.95}
左：$f = P_{0.6}$及其平移$f(\theta - \pi/2)$。右：$|n| \le 8$时系数的大小。函数及其平移的系数大小相同，为$0.6^{|n|}$（实心点）。调制$e^{4 i \theta} f$的系数大小为$0.6^{|n - 4|}$（空心点），即同样的值向右移动了$4$位。
:::

::: check chk:fser-coefficients
1. 设$f \in L^1(\mathbb{T})$。用$f$的系数表示$g(\theta) = f(\theta) \cos \theta$的系数。
2. 求函数在 $(0, 2\pi)$ 上等于 $\theta$ 的系数，该函数以周期 $2\pi$ 延拓。与 A2（@ex:cip-sawtooth）中的锯齿波 $(\pi - \theta)/2$ 比较。
3. 不计算，判断$\theta^2$在$[-\pi, \pi]$上的系数是实数还是虚数，并判断是否$\hat f(-n) = \hat f(n)$。
:::
