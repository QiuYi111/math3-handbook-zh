---
title: 埃尔米特函数
---

第六节2发现$e^{-\pi x^2}$和$x e^{-\pi x^2}$是变换的特征向量，对应的特征值分别为$1$和$-i$。本节寻找一组完整的正交归一化特征向量。然后$\mathcal{F}$作用于$L^2(\mathbb{R})$时，表现为一个以$1, -i, -1, i$为元素的对角矩阵，该元素重复出现。

## 埃尔米特多项式

埃尔米特多项式由罗德里格公式给出
$$ H_n(y) = (-1)^n e^{y^2} \frac{d^n}{dy^n} e^{-y^2} , \qquad n \ge 0 . $$ {#eq:plch-rodrigues}
再对$(-1)^n \frac{d^n}{dy^n} e^{-y^2} = H_n(y) e^{-y^2}$求一次导，并乘以$-e^{y^2}$。这得到
$$ H_{n+1}(y) = 2y H_n(y) - H_n'(y) . $$ {#eq:plch-hermite-step}
由归纳法可知，$H_n$是一个实系数多项式，次数为$n$，首项系数为$2^n$，且满足$H_n(-y) = (-1)^n H_n(y)$。前五项为
$$ H_0 = 1 , \quad H_1 = 2y , \quad H_2 = 4y^2 - 2 , \quad H_3 = 8y^3 - 12y , \quad H_4 = 16y^4 - 48y^2 + 12 . $$

我们还需要$H_n' = 2n H_{n-1}$用于$n \ge 1$。它对$n = 1$成立。假设它对某个$n \ge 1$成立。对@eq:plch-hermite-step求导，并在$n - 1$处使用@eq:plch-hermite-step，
$$ H_{n+1}' = 2H_n + 2y H_n' - H_n'' = 2H_n + 2n \big( 2y H_{n-1} - H_{n-1}' \big) = 2(n+1) H_n . $$
因此对所有 $n \ge 1$都成立，且 @eq:plch-hermite-step变为三项递推关系。
$$ H_{n+1}(y) = 2y H_n(y) - 2n H_{n-1}(y) . $$ {#eq:plch-hermite-recurrence}

::: definition def:plch-hermite (埃尔米特函数)
对于$n \ge 0$，第$n$个**埃尔米特函数**是
$$ h_n(x) = H_n(\sqrt{2\pi} \, x) \, e^{-\pi x^2} . $$
:::

::: lean def:plch-hermite
:::

每个$h_n$都是一个多项式乘以高斯函数，因此属于$\mathcal{S}(\mathbb{R})$。由$y = \sqrt{2\pi} \, x$可得$\pi x^2 = \frac{y^2}{2}$，所以$h_n(x) = H_n(y) e^{-y^2/2}$，进而得到$h_0(x) = e^{-\pi x^2}$。

## 正交性与变换

设 $m \le n$。代入 $y = \sqrt{2\pi} \, x$，将 @eq:plch-rodrigues代入 $H_n$，并分部积分 $n$次。边界项是多项式乘以 $e^{-y^2}$，在 $\pm\infty$处为零。所以
$$ \langle h_m, h_n \rangle = \frac{1}{\sqrt{2\pi}} \int H_m(y) H_n(y) e^{-y^2} \, dy = \frac{1}{\sqrt{2\pi}} \int \Big( \frac{d^n}{dy^n} H_m(y) \Big) e^{-y^2} \, dy . $$
对于$m < n$，$n$阶导数为$H_m$，即$0$。对于$m = n$，它是常数$2^n n!$，且$\int e^{-y^2} dy = \sqrt{\pi}$。因此，$h_n$是正交的，与
$$ \lVert h_n \rVert_2^2 = 2^{n - 1/2} \, n! , \qquad e_n = \frac{h_n}{\lVert h_n \rVert_2} . $$ {#eq:plch-hermite-norm}
@fig:plch-hermite展示了$e_0$到$e_4$。

特征向量性质来自一个提升索引的算子。对于$g \in \mathcal{S}(\mathbb{R})$令$C g(x) = x g(x) - \frac{1}{2\pi} g'(x)$。根据@prop:ftr-derivative中的导数与矩的规则，$g'$的变换是$2\pi i \xi \hat g$，$x g$的变换是$\frac{i}{2\pi} \hat g'$。因此
$$ \widehat{C g}(\xi) = \frac{i}{2\pi} \hat g'(\xi) - i \xi \hat g(\xi) = -i \, C \hat g(\xi) . $$ {#eq:plch-ladder}

::: proposition prop:plch-hermite-transform (埃尔米特函数的变换) {lean="none: Mathlib has no Hermite functions"}
对每一个$n \ge 0$，都有$\hat h_n = (-i)^n h_n$。
:::

::: proof
由$y = \sqrt{2\pi} \, x$得$\frac{1}{2\pi} \frac{d}{dx} = \frac{1}{\sqrt{2\pi}} \frac{d}{dy}$，因此$C = \frac{1}{\sqrt{2\pi}} (y - \frac{d}{dy})$。由@eq:plch-hermite-step，
$$ C h_n = \frac{1}{\sqrt{2\pi}} \big( 2y H_n(y) - H_n'(y) \big) e^{-y^2/2} = \frac{1}{\sqrt{2\pi}} \, h_{n+1} . $$
我们对 $n$进行归纳。对于 $n = 0$，$\hat h_0 = h_0$是高斯变换。若 $\hat h_n = (-i)^n h_n$，则由 @eq:plch-ladder
$$ \hat h_{n+1} = \sqrt{2\pi} \, \widehat{C h_n} = -i \sqrt{2\pi} \, C \hat h_n = (-i)^{n+1} \sqrt{2\pi} \, C h_n = (-i)^{n+1} h_{n+1} . $$
:::

::: figure fig:plch-hermite {fig=n8-plch-hermite width=0.95}
标准化的埃尔米特函数 $e_0, \dots, e_4$ 在 $[-3, 3]$ 上。函数 $e_n$ 有 $n$ 个零点，且具有 $n$ 的奇偶性。在 $0$ 处，偶数项取值为 $1.1892$、$-0.8409$ 和 $0.7282$。
:::

::: theorem thm:plch-hermite-basis (埃尔米特基) {lean="none: Mathlib has no Hermite functions and no Hermite basis of L2 of the line"}
函数$e_0, e_1, e_2, \dots$构成$L^2(\mathbb{R})$的完备正交系。
:::

::: proof
它们由@eq:plch-hermite-norm可知是正交归一的。设$f \in L^2(\mathbb{R})$，对所有$n$有$\langle h_n, f \rangle = 0$。由于$H_n$的次数为$n$，最高次项系数为$2^n$，因此每个幂$x^k$都是$H_0(\sqrt{2\pi} x), \dots, H_k(\sqrt{2\pi} x)$的线性组合。所以$\int x^k \varphi(x) \, dx = 0$对所有$k \ge 0$成立，其中$\varphi(x) = f(x) e^{-\pi x^2}$。

固定$\xi$。$e^{-2\pi i x \xi} = \sum_k \frac{(-2\pi i x \xi)^k}{k!}$的部分和被$e^{2\pi |x \xi|}$所界。由柯西–施瓦茨不等式，
$$ \int |f(x)| e^{-\pi x^2 + 2\pi |x \xi|} \, dx \le \lVert f \rVert_2 \Big( \int e^{-2\pi x^2 + 4\pi |x \xi|} \, dx \Big)^{1/2} < \infty . $$
所以由控制收敛定理，可逐项积分该级数，得$\hat \varphi(\xi) = \sum_k \frac{(-2\pi i \xi)^k}{k!} \int x^k \varphi(x) \, dx = 0$。函数$\varphi$可积，由@cor:ftr-injective得$\varphi = 0$几乎处处成立。故由@def:hilb-complete-system得$f = 0$几乎处处成立，从而该系是完备的。
:::

::: corollary cor:plch-eigenvalues (该变换是对角的) {lean="none: Mathlib has no Hermite basis and no spectral decomposition of the transform"}
对于$f \in L^2(\mathbb{R})$，
$$ \mathcal{F} f = \sum_{n=0}^{\infty} (-i)^n \langle e_n, f \rangle \, e_n . $$
$\mathcal{F}$的特征值为$1, -i, -1, i$（@fig:plch-eigenvalues）。$(-i)^k$的特征子空间是由$e_n$（其中$n \equiv k \pmod 4$）张成的闭线性子空间，而$L^2(\mathbb{R})$是这四个特征子空间的正交和。此外，$\mathcal{F}^4 = I$，且$\mathcal{F}^2 f(x) = f(-x)$。
:::

::: proof
由@thm:hilb-parseval，得$f = \sum \langle e_n, f \rangle e_n$。施加连续线性映射$\mathcal{F}$，并利用@prop:plch-hermite-transform，得$\langle e_n, \mathcal{F} f \rangle = (-i)^n \langle e_n, f \rangle$。若$\mathcal{F} f = \lambda f$且$f \ne 0$，选取$n$使得$\langle e_n, f \rangle \ne 0$；比较系数得$\lambda = (-i)^n$。由$e_0, e_1, e_2, e_3$，这四个值都能取到。并且，$\mathcal{F} f = (-i)^k f$当且仅当对所有$n \not\equiv k \pmod 4$都有$\langle e_n, f \rangle = 0$。由于$(-i)^{4n} = 1$，故$\mathcal{F}^4 f = f$。最后，由$(-i)^{2n} = (-1)^n$和$e_n(-x) = (-1)^n e_n(x)$，得$\mathcal{F}^2 f = \sum \langle e_n, f \rangle e_n(-x) = f(-x)$。
:::

::: figure fig:plch-eigenvalues {fig=n8-plch-eigenvalues width=0.6}
$1, -i, -1, i$是$\mathcal{F}$在单位圆上的四个特征值，每个特征值对应的特征子空间中都含有厄米函数。该变换将每个$e_n$旋转角度$-\frac{n\pi}{2}$。
:::

由@exr:plch-oscillator可知，$h_n$也是谐振子$-\frac{d^2}{dx^2} + 4\pi^2 x^2$的本征函数，而该谐振子与$\mathcal{F}$对易。

## 计算赫尔米特函数

当$n$和$|y|$较大时，多项式$H_n(y)$会在浮点运算中溢出，而$e^{-y^2/2}$会下溢，因此即使$e_n$大小适中，也无法算出它们的乘积。改为用@eq:plch-hermite-recurrence除以$(2^{n+1} (n+1)!)^{1/2}$。令$u_n = H_n(y) e^{-y^2/2} / (2^n n!)^{1/2}$，则变为
$$ u_{n+1} = \sqrt{\tfrac{2}{n+1}} \, y \, u_n - \sqrt{\tfrac{n}{n+1}} \, u_{n-1} , \qquad e_n(x) = 2^{1/4} \, u_n(\sqrt{2\pi} \, x) , $$
由@eq:plch-hermite-norm可知。数字$u_n$保持中等大小。

::: algorithm alg:plch-hermite (通过归一化递推关系计算赫尔米特函数)
1. 输入：函数个数$n \ge 1$和点$x$
2. 令$y = \sqrt{2\pi} \, x$，$u_{-1} = 0$，$u_0 = e^{-y^2/2}$
3. 对于$k = 0, \dots, n-2$，设$u_{k+1} = \sqrt{2/(k+1)} \, y \, u_k - \sqrt{k/(k+1)} \, u_{k-1}$
4. 对$k = 0, \dots, n-1$，返回$e_k(x) = 2^{1/4} u_k$
:::

```go file=examples/N8/plancherel/plancherel.go region=hermite
y := math.Sqrt(2*math.Pi) * x
prev, cur := 0.0, math.Exp(-y*y/2)
for k := 0; k < n; k++ {
    e[k] = math.Pow(2, 0.25) * cur
    next := math.Sqrt(2/float64(k+1))*y*cur - math.Sqrt(float64(k)/float64(k+1))*prev
    prev, cur = cur, next
}
```

计算练习用该算法检验前$20$个函数的正交归一性，并验证@prop:plch-hermite-transform。

::: check chk:plch-hermite
1. 由$H_1$经@eq:plch-hermite-step计算$H_2$，由@eq:plch-hermite-recurrence计算$H_3$。
2. $\lVert h_2 \rVert_2^2$是什么？
3. 设 $f = e_1 + e_3$。计算 $\mathcal{F} f$，并判断 $f$是否为特征向量。
:::
