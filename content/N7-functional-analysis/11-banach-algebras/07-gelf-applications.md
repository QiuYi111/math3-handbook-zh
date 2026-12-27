---
title: 用途
---

本节将理论应用于乘法算子及代数 $L^1(\mathbb{R})$。最后一部分将维纳引理与N5的素数定理联系起来。

## 乘法算子

设$K$为紧豪斯多夫空间，并设$g \in C(K)$。在 Banach 空间$C(K)$上，算子$T_g f = g f$的谱为$g(K)$。若$z \notin g(K)$，则$1/(z - g)$连续，且$T_{1/(z - g)}$是$z - T_g$的逆。若$z = g(s)$，则每个$(z - T_g) f$在$s$处为零，所以常数$1$不在$z - T_g$的值域中。

在$L^2[0, 1]$上同样成立，函数演算可以说明这一点。设$M$是$L^2[0, 1]$上乘以$x$的乘法算子（@def:bop-multiplication）。它是自伴的，且由@prop:sptr-multiplication可得$\sigma(M) = [0, 1]$。

::: corollary cor:gelf-multiplication (乘以一个连续函数)
设$g \in C[0, 1]$，并在$L^2[0, 1]$上设$M_g f = g f$。则$M_g = g(M)$，且$\sigma(M_g) = g([0, 1])$。
:::

::: proof
从$C[0, 1]$到$B(L^2[0, 1])$的映射$h \mapsto M_h$是线性的且满足乘法性质，具有$M_1 = I$和$M_u = M$对于$u(x) = x$。由于$\langle M_h f, k \rangle = \int_0^1 \overline{h f} \, k \, dx = \langle f, M_{\overline{h}} k \rangle$，它满足$M_h^* = M_{\overline{h}}$。由@prop:bop-mult-norm可知，$\lVert M_h \rVert$是$|h|$的本质上确界。对于连续的$h$，其值为$\max |h|$，因为在正长度区间上满足$|h| > \max |h| - \varepsilon$。由@thm:gelf-functional-calculus中的唯一性可知，对每个$h \in C[0, 1]$有$M_h = h(M)$。然后@prop:gelf-spectral-mapping给出$\sigma(M_g) = g(\sigma(M)) = g([0, 1])$。
:::

::: lean cor:gelf-multiplication
:::

这是@exr:sptr-multiplication-continuous的第一部分，现在可由一般理论推出。$M$的函数演算就是乘法运算：$\sqrt{M} = M_{\sqrt{x}}$。当$t$为实数时，$e^{i t M} = M_{e^{i t x}}$是酉算子，因为$|e^{i t x}| = 1$。

## 直线上的代数

巴拿赫空间$L^1(\mathbb{R})$在乘积运算下构成一个代数
$$ (f * g)(x) = \int_{\mathbb{R}} f(x - y) \, g(y) \, dy . $$
Fubini 定理表明，积分对几乎所有的$x$收敛，且$f * g = g * f$成立，并且$\lVert f * g \rVert_1 \le \lVert f \rVert_1 \lVert g \rVert_1$成立。因此，$L^1(\mathbb{R})$在@def:gelf-banach-algebra的意义下是一个交换的 Banach 代数，只是它没有单位元。它扮演着$\ell^1(\mathbb{Z})$的角色，其中用$\mathbb{R}$代替了$\mathbb{Z}$。

对每个$\xi \in \mathbb{R}$，在$\xi$处的傅里叶变换
$$ \varphi_\xi(f) = \int_{\mathbb{R}} f(x) \, e^{-i \xi x} \, dx , $$
是一个非零线性映射，满足$|\varphi_\xi(f)| \le \lVert f \rVert_1$。Fubini 定理和$e^{-i \xi x} = e^{-i \xi (x - y)} e^{-i \xi y}$给出$\varphi_\xi(f * g) = \varphi_\xi(f) \, \varphi_\xi(g)$。可以证明，$L^1(\mathbb{R})$上的每个非零乘法线性映射都是某个$\varphi_\xi$。因此，特征构成$\mathbb{R}$的一个副本，它是局部紧的但不紧；这反映了单位元的缺失。Gelfand 变换就是傅里叶变换。

圆群的情形也一样。在$L^1(\mathbb{T})$上，乘积为$(f * g)(t) = \frac{1}{2 \pi} \int_0^{2 \pi} f(t - s) g(s) \, ds$，特征是傅里叶系数$f \mapsto c_n(f)$，其中$n \in \mathbb{Z}$。因此，群$\mathbb{Z}$的特征构成$\mathbb{T}$，群$\mathbb{T}$的特征构成$\mathbb{Z}$，群$\mathbb{R}$的特征构成$\mathbb{R}$。这就是 N8 中所有局部紧交换群的庞特里亚金对偶性的开端。

## 链接：维纳的塔伯定理 {#sec:gelf-tauberian link=N5}

本部分使用N5，其余部分不依赖它。

Tauber 型定理把一个函数某种平均的极限转化为其他平均的极限。维纳对$L^1(\mathbb{R})$的版本如下[@wiener1932]。设$k \in L^1(\mathbb{R})$，且对每个$\xi \in \mathbb{R}$，$\varphi_\xi(k) \ne 0$。

1. 平移$x \mapsto k(x - y)$（其中$y \in \mathbb{R}$）在$L^1(\mathbb{R})$中张成一个稠密子空间。
2. 设$h$在$\mathbb{R}$上有界且可测，并假设当$x \to \infty$时$(k * h)(x) \to c \, \varphi_0(k)$。则对每个$g \in L^1(\mathbb{R})$，$(g * h)(x) \to c \, \varphi_0(g)$。

$L^1(\mathbb{R})$的一个闭子空间，如果包含其每个元素的平移，就是闭理想，反之亦然。因此第 1 部分说明：$k$不属于任何真闭理想。假设是说没有特征在$k$处取零，这与@thm:gelf-wiener中的情况相同。由于$L^1(\mathbb{R})$没有单位元，证明还需要维纳引理的局部形式，我们在此不给出。

第 2 部分由第 1 部分推出。设$E$为所有满足$(g * h)(x) \to c \, \varphi_0(g)$的$g \in L^1(\mathbb{R})$构成的集合。它是一个子空间，并且包含其每个元素的平移。它是闭的，因为$|(g * h)(x)| \le \lVert g \rVert_1 \lVert h \rVert_\infty$且$|\varphi_0(g)| \le \lVert g \rVert_1$。它包含$k$，所以由第 1 部分得$E = L^1(\mathbb{R})$。

维纳用这个定理证明了@thm:gz-prime-number。设$\psi(x) = \sum_{p^m \le x} \ln p$，即对所有素数幂求和。素数定理可由$\psi(x) / x \to 1$推出。对$\operatorname{Re} s > 1$，欧拉乘积和分部求和给出
$$ - \frac{\zeta'(s)}{\zeta(s)} = \sum_{p, m} \frac{\ln p}{p^{m s}} = s \int_1^\infty \psi(x) \, x^{-s - 1} \, dx . $$
维纳把第 2 部分应用于$h(u) = e^{-u} \psi(e^u)$，其核$k$由$\zeta$构造。条件$\varphi_\xi(k) \ne 0$于是变成：对实数$t \ne 0$，$\zeta(1 + i t) \ne 0$，而这正是@thm:gz-no-zeros-line。@fig:gelf-tauberian比较了直线$\operatorname{Re} s = 1$上的$|\zeta|$与临界线上的$|\zeta|$。

::: figure fig:gelf-tauberian {fig=n7-gelf-tauberian width=0.95}
$|\zeta(1 + i t)|$的模，其中$2 \le t \le 30$；同一区间上的$|\zeta(\frac12 + i t)|$用灰色表示，由欧拉–麦克劳林求和算出。
:::

在直线$\operatorname{Re} s = 1$上，模长在此区间内始终高于$0.3$，而在临界线上，它在$t \approx 14.1347$、$21.0220$和$25.0109$处达到$0$。@thm:gelf-wiener的条件，即函数在某条线上无零点，是维纳为研究素数所必需的条件。

::: check chk:gelf-applications
1. 求$T_g$在$C[0, 1]$上关于$g(s) = s (1 - s)$的谱。
2. 设$g(x) = e^{i \pi x}$作用在$[0, 1]$上。证明$M_g$是酉算子，并求$\sigma(M_g)$。
3. 设$f$为$[0, 1]$的指示函数。求$f * f$，并验证$\varphi_\xi(f * f) = \varphi_\xi(f)^2$对$\xi \ne 0$成立。
:::
