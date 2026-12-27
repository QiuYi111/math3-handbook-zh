---
title: 抛物面
---

## 方程作为扩展

设$u$是$\partial_t u = i \Delta u$在$\mathbb{R}^n \times \mathbb{R}$上满足$u(\cdot, 0) = f \in \mathcal{S}(\mathbb{R}^n)$（@thm:fpde-schrodinger）的解。它在$x$中的变换为$e^{-4\pi^2 i t |\xi|^2} \hat f(\xi)$，所以
$$ u(x, t) = \int_{\mathbb{R}^n} e^{2\pi i (x \cdot \xi - 2\pi t |\xi|^2)} \, \hat f(\xi) \, d\xi . $$ {#eq:hrs-schrodinger}
这是一个延拓算子。曲面是$\mathbb{R}^{n+1}$中的抛物面$\tau = -2\pi|\xi|^2$，带测度$d\xi$，其上的函数为$\hat f$。抛物面具有非零高斯曲率。它不紧致，但有一种对称性可以替代紧致性：若$u$是一个解，则$u(\lambda x, \lambda^2 t)$也是解。

在$n + 1$维中，斯坦-托马斯定理的对偶指数为$\frac{2(n+2)}{n}$。我们期望用这个$q$和右边的范数$\lVert \hat f \rVert_2 = \lVert f \rVert_2$，得到$u$在$L^q(\mathbb{R}^{n+1})$中的界。

::: theorem thm:hrs-strichartz (Strichartz不等式) {lean="none: Mathlib has no Schrödinger equation and no space-time bounds for it"}
设$n \ge 1$，$q = \frac{2(n+2)}{n}$。存在常数$C$，使得对$f \in L^2(\mathbb{R}^n)$，满足$\partial_t u = i\Delta u$和$u(\cdot, 0) = f$的解$u$满足
$$ \Big( \int_{\mathbb{R}} \int_{\mathbb{R}^n} |u(x, t)|^q \, dx \, dt \Big)^{1/q} \le C \, \lVert f \rVert_2 . $$ {#eq:hrs-strichartz}
:::

对每个固定的$t$，都有$\lVert u(\cdot, t) \rVert_2 = \lVert f \rVert_2$，所以$u$在$L^2$中不会变小。定理说明，在$L^q$中，解在大多数时间都是小的。解会扩散（@fig:hrs-schrodinger）。

::: figure fig:hrs-schrodinger {fig=n13-hrs-schrodinger width=0.95}
$|u(x, t)|$关于$n = 1$的模，颜色越深处越大。左：$f(x) = e^{-x^2/2}$。右：两个波包$e^{-(x \pm 6)^2/2} \, e^{\pm 3ix/2}$，以速度$3$相向运动。它们在$t = 2$处相遇，并形成条纹状干涉。中间：$|u(0, 2)| = 2 \cdot 17^{-1/4} = 0.985$。
:::

证明采用$TT^*$方法。时间是沿其切割的变量，而@prop:fpde-dispersion替代了$\check\mu$的衰减。

::: proof thm:hrs-strichartz
记$U(t)f = u(\cdot, t)$。由@eq:hrs-schrodinger，$U(t)$是$L^2(\mathbb{R}^n)$上的酉算子，满足$U(t)U(s) = U(t+s)$和$U(t)^* = U(-t)$。

*一个时刻。* 设$g \in \mathcal{S}(\mathbb{R}^n)$，$t \ne 0$。我们有$\lVert U(t)g \rVert_2 = \lVert g \rVert_2$和$\lVert U(t)g \rVert_\infty \le (4\pi|t|)^{-n/2} \lVert g \rVert_1$。令$a = \frac{2}{n+2}$。则$\frac1q = \frac{1-a}{2}$和$\frac{na}{2} = 1 - a$。由Riesz-Thorin定理，
$$ \lVert U(t)g \rVert_q \le (4\pi|t|)^{-(1-a)} \, \lVert g \rVert_{q'} . $$ {#eq:hrs-one-time}

*对偶形式。* 设$F \in C_c^\infty(\mathbb{R}^n \times \mathbb{R})$，$F_t = F(\cdot, t)$，$W(x) = \int_{\mathbb{R}} (U(-t)F_t)(x) \, dt$。函数$U(-t)F_t(x)$在$t$的有界区间之外为$0$，且它比$|x|$的任意次幂衰减得更快，且关于$t$一致。因此，我们可以交换下面所有积分的次序。对$f \in \mathcal{S}(\mathbb{R}^n)$
$$ \int_{\mathbb{R}} \int_{\mathbb{R}^n} u \, \overline{F} \, dx \, dt = \int_{\mathbb{R}} \langle U(t)f, F_t \rangle \, dt = \langle f, W \rangle , $$ {#eq:hrs-dual-form}
$$ \lVert W \rVert_2^2 = \int_{\mathbb{R}} \int_{\mathbb{R}} \langle U(-t)F_t, U(-s)F_s \rangle \, ds \, dt = \int_{\mathbb{R}} \int_{\mathbb{R}} \langle F_t, U(t - s)F_s \rangle \, ds \, dt . $$ {#eq:hrs-square}

*对时间求和。* 设 $\varphi(t) = \lVert F_t \rVert_{q'}$。由霍尔德不等式及 @eq:hrs-one-time，最后一个积分至多为
$$ C \int_{\mathbb{R}} \int_{\mathbb{R}} \varphi(t) \, |t - s|^{-(1-a)} \, \varphi(s) \, ds \, dt \le C \, \lVert \varphi \rVert_{q'} \, \lVert T_a \varphi \rVert_q \le C \, \lVert \varphi \rVert_{q'}^2 = C \, \lVert F \rVert_{q'}^2 . $$
这里$T_a$是维度为$1$的分数阶积分。指数符合@thm:hip-hls：$\frac{1}{q'} - \frac1q = 1 - \frac2q = a$，和$q' < \frac1a$，因为$\frac{2(n+2)}{n+4} < \frac{n+2}{2}$对$n \ge 1$成立。

*结论。* 由@eq:hrs-dual-form，对任意$F \in C_c^\infty$都有$\big| \int \int u \, \overline F \, dx \, dt \big| \le C \, \lVert f \rVert_2 \lVert F \rVert_{q'}$。设$H$是$\mathbb{R}^{n+1}$上的简单函数，在测度有限的集合之外为$0$。存在$F_k \in C_c^\infty$，使$F_k \to H$在$L^1$中且在$L^{q'}$中。函数$u$被$\lVert \hat f \rVert_1$控制，因此不等式对$H$也成立。再由@lem:hip-converse得到对$f \in \mathcal{S}(\mathbb{R}^n)$的@eq:hrs-strichartz。对于$f \in L^2$，取$f_k \in \mathcal{S}(\mathbb{R}^n)$，使$f_k \to f$在$L^2$中。对每个$T$，解$u_k$在$L^2(\mathbb{R}^n \times [-T, T])$中趋于$u$。于是某个子列几乎处处趋于$u$，Fatou引理给出对$u$的界。
:::

指数是唯一的，因为界必须满足缩放关系（@exr:hrs-scaling）。微分方程教材中也有在$x$中和在$t$中取不同指数的界。我们只需要这一个。

## 高斯函数

::: example ex:hrs-gaussian (高斯函数的比值)
设 $f(x) = e^{-|x|^2/2}$，则 $\lVert f \rVert_2^2 = \pi^{n/2}$。方程 $\partial_t u = i\Delta u$的解及其模为
$$ u(x, t) = (1 + 2it)^{-n/2} \, e^{-\frac{|x|^2}{2(1 + 2it)}} , \qquad |u(x, t)| = (1 + 4t^2)^{-n/4} \, e^{-\frac{|x|^2}{2(1 + 4t^2)}} . $$ {#eq:hrs-gaussian}
对于$n = 2$，指数是$4$，且
$$ \int_{\mathbb{R}} \int_{\mathbb{R}^2} |u|^4 \, dx \, dt = \int_{\mathbb{R}} \frac{1}{(1 + 4t^2)^2} \cdot \frac{\pi (1 + 4t^2)}{2} \, dt = \frac{\pi}{2} \int_{\mathbb{R}} \frac{dt}{1 + 4t^2} = \frac{\pi^2}{4} . $$
所以，@eq:hrs-strichartz中两边之比的四次方是$\frac14$，比值为$2^{-1/2} = 0.7071$。当$n = 1$时，指数是$6$，而@exr:hrs-gaussian给出比值$12^{-1/12} = 0.8130$。
:::

因此，$C \ge 2^{-1/2}$对应$n = 2$，$C \ge 12^{-1/12}$对应$n = 1$。这些数是方程$\partial_t u = i\Delta u$中@thm:fpde-schrodinger的常数。在$\Delta$前面乘上因子$\frac12$后，它们会改变。在两种维数下，它们都是最佳常数，这一点在@exr:hrs-foschi中证明。极值函数恰好是形如$e^{-a|x|^2 + b \cdot x + c}$的函数，其中$\operatorname{Re} a > 0$、$b \in \mathbb{C}^n$且$c \in \mathbb{C}$[@foschi2007]。

::: check chk:hrs-paraboloid
1. 对于$n = 2$，$a$、$q$和$q'$分别是什么？
2. 为何该证明对整个$\partial_t u = \Delta u$上的热方程$\mathbb{R}$不成立？有界性@eq:hrs-strichartz在$t > 0$下是否仍然成立？
3. 对哪些$f \in L^2(\mathbb{R}^n)$，$\lVert u(\cdot, t) \rVert_q$对所有$t$都相同？
:::
