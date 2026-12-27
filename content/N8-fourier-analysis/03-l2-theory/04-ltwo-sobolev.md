---
title: 圆上的索伯列夫空间
---

由@prop:fser-derivative，求导把$\hat f(n)$乘以$i n$。若$f'$在$L^2(\mathbb{T})$中，则由帕塞瓦尔恒等式得$\sum n^2 |\hat f(n)|^2 < \infty$。按系数所能承受的权重增长来数导数阶数，就得到一族以实数为指标的空间。

::: definition def:ltwo-sobolev (圆上的索伯列夫空间)
设$s \ge 0$。**圆上的索伯列夫空间**$H^s(\mathbb{T})$是由满足以下条件的$f \in L^2(\mathbb{T})$构成的空间：
$$ \lVert f \rVert_{H^s}^2 = \sum_{n \in \mathbb{Z}} (1 + n^2)^s \, |\hat f(n)|^2 < \infty . $$
:::

::: lean def:ltwo-sobolev
:::

所以$H^0(\mathbb{T}) = L^2(\mathbb{T})$，且当$t < s$时有$H^s(\mathbb{T}) \subseteq H^t(\mathbb{T})$。由@thm:ltwo-riesz-fischer，$H^s(\mathbb{T})$是使$((1 + n^2)^{s/2} \hat f(n))$属于$\ell^2(\mathbb{Z})$的$f$的集合，并且它是希尔伯特空间。当$s$为整数时，它是$s$阶导数属于$L^2$的函数的空间。

::: proposition prop:ltwo-sobolev-derivatives (整数阶索伯列夫空间) {lean="none: Mathlib has no Sobolev spaces on the circle and no characterization by absolutely continuous derivatives"}
设$k \ge 1$为整数且$f \in L^2(\mathbb{T})$。则$f \in H^k(\mathbb{T})$当且仅当$f$几乎处处等于一个函数$g \in C^{k-1}(\mathbb{T})$，使得$g^{(k-1)}$在$[-\pi, \pi]$上绝对连续且$g^{(k)} \in L^2(\mathbb{T})$。则
$$ \lVert f \rVert_{H^k}^2 = \sum_{j=0}^{k} \binom{k}{j} \lVert g^{(j)} \rVert_2^2 . $$ {#eq:ltwo-sobolev-norm}
:::

::: proof
首先，设$G$在$[-\pi, \pi]$上绝对连续且$G(-\pi) = G(\pi)$。则$G' \in L^1$和$G(\theta) = G(-\pi) + \int_{-\pi}^{\theta} G'$（对实部和虚部分别应用@thm:ldiff-ftc），以及$\widehat{G'}(0) = 0$。当$n \ne 0$时，由富比尼定理（@thm:fub-fubini）得
$$ \hat G(n) = \frac{1}{2\pi} \int_{-\pi}^{\pi} G'(t) \int_{t}^{\pi} e^{-i n \theta} \, d\theta \, dt = \frac{1}{2\pi} \int_{-\pi}^{\pi} G'(t) \, \frac{e^{-i n t} - (-1)^n}{i n} \, dt = \frac{\widehat{G'}(n)}{i n} . $$
所以对每个$n$有$\widehat{G'}(n) = i n \hat G(n)$，如同@prop:fser-derivative。

若$g$如定理所述，对它应用$g^{(k-1)}, \dots, g$。这给出对$j \le k$的$\widehat{g^{(j)}}(n) = (i n)^j \hat f(n)$。展开$(1 + n^2)^k = \sum_j \binom{k}{j} n^{2j}$，并对每个$g^{(j)}$应用@eq:ltwo-parseval。这给出@eq:ltwo-sobolev-norm，从而$f \in H^k(\mathbb{T})$。

反过来，设$f \in H^1(\mathbb{T})$。则$\sum n^2 |\hat f(n)|^2 < \infty$，所以由@thm:ltwo-riesz-fischer存在$h \in L^2(\mathbb{T})$满足$\hat h(n) = i n \hat f(n)$，且$\hat h(0) = 0$。设$G(\theta) = \int_{-\pi}^{\theta} h$。由@thm:ldiff-ftc，对实部和虚部分别应用，可知它绝对连续，几乎处处$G' = h$，且$G(\pi) = 2\pi \hat h(0) = 0 = G(-\pi)$。由第一步，对$n \ne 0$有$\hat G(n) = \hat f(n)$。所以$g = G + \hat f(0) - \hat G(0)$具有$f$的系数，且由@thm:ltwo-parseval-fejer的第3部分，几乎处处$g = f$。对$k \ge 2$，$h$属于$H^{k-1}(\mathbb{T})$，所以对$k$归纳，它几乎处处等于一个函数$\tilde h \in C^{k-2}(\mathbb{T})$，其中$\tilde h^{(k-2)}$绝对连续且$\tilde h^{(k-1)} \in L^2(\mathbb{T})$。把$h$换成$\tilde h$不改变$G$，现在由@thm:ftc-first得$G' = \tilde h$处处成立，因为$\tilde h$连续。所以$g \in C^{k-1}(\mathbb{T})$，取$g' = \tilde h$，则$g$具有定理所述的光滑性。
:::

阶数高于$\frac12$时，$H^s(\mathbb{T})$中的函数连续。

::: theorem thm:ltwo-sobolev-embedding (圆上的索伯列夫嵌入) {lean="none: Mathlib has no Sobolev spaces on the circle"}
设$s > \frac12$且$f \in H^s(\mathbb{T})$。则
$$ \sum_{n \in \mathbb{Z}} |\hat f(n)| \le C_s \lVert f \rVert_{H^s} , \qquad C_s^2 = \sum_{n \in \mathbb{Z}} \frac{1}{(1 + n^2)^s} < \infty . $$
所以$S_N f$绝对且一致收敛于连续函数$g$，几乎处处有$g = f$，且对每个$\theta$有$|g(\theta)| \le C_s \lVert f \rVert_{H^s}$。
:::

::: proof
写出$|\hat f(n)| = (1 + n^2)^{s/2} |\hat f(n)| \cdot (1 + n^2)^{-s/2}$，并对序列应用柯西-施瓦茨不等式。由于$(1 + n^2)^{-s} \le |n|^{-2s}$在$n \ne 0$和$2s > 1$下成立，常数是有限的。其余部分为@thm:fser-absolute-convergence，且$|g(\theta)| \le \sum |\hat f(n)|$。
:::

对于$s = 1$，常数是$C_1^2 = \sum_n \frac{1}{1 + n^2}$。第七章计算了这个和。

每个阈值都可以从系数的衰减中看出。方波在奇数$n$处有$|\hat f(n)| = \frac{2}{\pi |n|}$，因此项$(1 + n^2)^s |\hat f(n)|^2$的量级为$n^{2s - 2}$。级数收敛当且仅当$2s - 2 < -1$，所以方波恰好属于$H^s(\mathbb{T})$当且仅当$s < \frac12$。在$s = \frac12$处，各项的行为类似于$\frac{4}{\pi^2 n}$，这是一个发散级数。由于方波有跳跃，由@thm:ltwo-sobolev-embedding可知，方波不可能属于任何满足$s > \frac12$的$H^s$。

三角波在奇数$n$处有$|\hat f(n)| = \frac{2}{\pi n^2}$，其项的阶为$n^{2s - 4}$。它恰好属于$H^s(\mathbb{T})$当且仅当$s < \frac32$。其导数方波属于$L^2$，因此它属于$H^1(\mathbb{T})$；但该导数有跳跃，因此它不属于$H^2(\mathbb{T})$。泊松核$P_{1/2}$有$\hat P_{1/2}(n) = 2^{-|n|}$（@prop:fejr-poisson-good的第1部分），所以它属于每一个$H^s(\mathbb{T})$。@fig:ltwo-sobolev展示了这三个函数。

::: figure fig:ltwo-sobolev {fig=n8-ltwo-sobolev width=0.95}
(a) 方波、三角波和泊松核$P_{1/2}$在$[-\pi, \pi]$上的图像。 (b) 它们的系数$|\hat f(n)|$在$n = 1, \dots, 41$上的图像，采用对数尺度。斜率$-1$和$-2$给出阈值$s < \frac12$和$s < \frac32$。系数$2^{-n}$按$P_{1/2}$衰减，比任何幂函数都快，且$P_{1/2}$属于每一个$H^s(\mathbb{T})$。
:::

范数可以从系数中计算得出，截断至$|n| \le N$。

::: algorithm alg:ltwo-sobolev (由系数计算索伯列夫范数)
1. 输入：系数$c_n$（$|n| \le N$），阶数$s \ge 0$
2. 返回 $\big( \sum_{|n| \le N} (1 + n^2)^s |c_n|^2 \big)^{1/2}$
:::

```go file=examples/N8/parseval/parseval.go region=sobolev
sum := 0.0
for n := -N; n <= N; n++ {
    a := cmplx.Abs(c(n))
    sum += math.Pow(1+float64(n*n), s) * a * a
}
return math.Sqrt(sum)
```

对于方波和$s = 0.4$，截断范数从$N = 10^4$到$N = 10^5$增长了$0.037$。它收敛，但很慢，因为各项按$n^{-1.2}$衰减。

::: check chk:ltwo-sobolev
1. 计算 $\lVert e_n \rVert_{H^s}$。为什么没有上界 $\lVert f \rVert_{H^1} \le C \lVert f \rVert_2$？
2. 对三角波@thm:ltwo-sobolev-embedding可以取哪个$s$？
3. 使用@eq:ltwo-sobolev-norm计算$\lVert \cos \theta \rVert_{H^2}$，并用@def:ltwo-sobolev验证之。
:::
