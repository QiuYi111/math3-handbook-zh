---
title: 周期分布与狄拉克梳
---

在每个整数处放一个单位质量。这样就得到$\mathbb{R}$上的一个测度，其总质量无穷大，并且它的变换就是这个测度本身。这是第7章泊松求和公式在$\mathcal{S}'(\mathbb{R})$上的表述。

## 梳状函数

::: definition def:tdis-comb (狄拉克梳)
设$L$是$\mathbb{R}^n$中的一个格。称为tempered分布的$L$的**狄拉克梳**是
$$ \delta_L = \sum_{v \in L} \delta_v , \qquad \delta_L(\varphi) = \sum_{v \in L} \varphi(v) . $$ {#eq:tdis-comb}
当$L = \mathbb{Z}$时，它是整数构成的梳。
:::

::: lean def:tdis-comb
:::

这个梳是tempered分布。由@eq:tdis-weight得$|\varphi(v)| \le C_n (1 + |v|^2)^{-n} q_{2n}(\varphi)$。关于$L$的求和$(1 + |v|^2)^{-n}$是有限的，因为$L = B\mathbb{Z}^n$中$B$可逆，且对某个$c > 0$有$|Bk| \ge c|k|$。关于满足$|v| \le R$的$v$的部分和，在$\mathcal{S}'(\mathbb{R}^n)$中趋于$\delta_L$。

::: theorem thm:tdis-comb (梳的傅里叶变换) {lean="none: this library has only the comb of the integers, not that of a lattice in `ℝⁿ`"}
设$L$是$\mathbb{R}^n$中的格，其对偶格为$L^*$（@def:psum-lattice-dual）。则
$$ \hat \delta_L = \frac{1}{\operatorname{vol}(L)} \, \delta_{L^*} . $$ {#eq:tdis-comb-transform}
特别地，$\mathbb{Z}$的梳是其自身的傅里叶变换，且在$\mathcal{S}'(\mathbb{R})$中
$$ \sum_{k \in \mathbb{Z}} e^{2\pi i k x} = \sum_{k \in \mathbb{Z}} \delta_k . $$ {#eq:tdis-comb-series}
:::

::: proof
令 $\varphi \in \mathcal{S}(\mathbb{R}^n)$。将 @thm:psum-lattice 应用于 $x = 0$ 至 $f = \hat \varphi$，该式位于 $\mathcal{S}(\mathbb{R}^n)$ 且具有 $\hat f(w) = \varphi(-w)$。这得到
$$ \hat \delta_L(\varphi) = \sum_{v \in L} \hat \varphi(v) = \frac{1}{\operatorname{vol}(L)} \sum_{w \in L^*} \varphi(-w) = \frac{1}{\operatorname{vol}(L)} \, \delta_{L^*}(\varphi) , $$
因为$-L^* = L^*$。格$\mathbb{Z}$的体积为$1$，且它是自对偶的。由@prop:tdis-delta-transform的第1部分，$\sum_{|k| \le N} \delta_k$的傅里叶变换是$\sum_{|k| \le N} e^{2\pi i k \xi}$。由@thm:tdis-isomorphism的第2部分，这些傅里叶变换趋于$\hat \delta_{\mathbb{Z}} = \delta_{\mathbb{Z}}$。
:::

@fig:tdis-comb给出了$\operatorname{vol}(L) = 2$的一个例子。

::: figure fig:tdis-comb {fig=n8-tdis-comb width=0.95}
左图：格$2\mathbb{Z}$的梳，每个偶数处有一个单位质量。右图：它的傅里叶变换，即$\frac12 \mathbb{Z}$的梳，每个点处的质量为$\frac12$。
:::

N7 曾不加证明地陈述了周期$2\pi$的级数@eq:tdis-comb-series。代入$x \mapsto \frac{x}{2\pi}$（@prop:tdis-operations的第4部分），可将$\delta_k$变为$2\pi \delta_{2\pi k}$。因此@eq:tdis-comb-series变为
$$ \frac{1}{2\pi} \sum_{k \in \mathbb{Z}} e^{ikx} = \sum_{k \in \mathbb{Z}} \delta_{2\pi k} , $$ {#eq:tdis-comb-angle}
这就是那个命题（@eq:lcvx-comb），并且在$\mathcal{S}'(\mathbb{R})$中也收敛。该级数在任何点$x$处都不收敛，因为其各项的绝对值为$1$。@fig:tdis-delta展示了两个部分和。

::: figure fig:tdis-delta {fig=n8-tdis-delta width=0.95}
梳的部分和$\sum_{|k| \le N} e^{2\pi i k x}$，$N = 2$用虚线表示，$N = 8$用实线表示，画在$[-1.5, 1.5]$上。整数点处波峰的高度分别为$2N + 1 = 5$和$17$。波峰之间，这些部分和振荡，不趋于$0$，但检验函数上的积分趋于0。
:::

对于$L = a\mathbb{Z}$，@eq:tdis-comb-transform说明$\sum_k \hat \varphi(ak) = \frac1a \sum_k \varphi(\frac ka)$。

::: algorithm alg:tdis-comb (梳公式的两边)
1. 输入：$\varphi$和$\hat \varphi$，间距$a > 0$和个数$n$
2. 令$\ell = 0$，$r = 0$
3. 对$k = -n, \dots, n$，将$\hat \varphi(ak)$加到$\ell$，并将$\frac1a \varphi(\frac ka)$加到$r$
4. 返回$\ell$和$r$
:::

```go file=examples/N8/tempered/tempered.go region=comb
for k := -n; k <= n; k++ {
    left += phihat(a * float64(k))
    right += phi(float64(k)/a) / a
}
return left, right
```

对$\varphi(x) = e^{-\pi x^2}$和$a = 1$，两边都是$\vartheta(1) = 1.0864348$，即第7.4节中θ函数的值。对$a = \frac12$，两边都是$2.0000139$。

## 周期分布

::: definition def:tdis-periodic (周期分布) {lean="none: Mathlib has no translations of tempered distributions"}
$\mathbb{R}$上的**周期分布**是一个分布$T \in \mathcal{D}'(\mathbb{R})$，满足对每个$\varphi \in C_c^\infty(\mathbb{R})$都有$T(\varphi(\cdot + 1)) = T(\varphi)$。
:::

周期为$1$且在$[0, 1]$上可积的每个函数都是例子，$\delta_{\mathbb{Z}}$也是。函数的傅里叶系数是在$[0, 1]$上积分。指示函数$[0, 1]$不是检验函数，所以我们作光滑截断。取$\psi \in C_c^\infty(\mathbb{R})$满足$\psi \ge 0$，且$\psi > 0$在$[0, 1]$上。那么$\Psi(x) = \sum_k \psi(x + k)$光滑、为正，周期为$1$。因此
$$ \eta = \psi / \Psi \in C_c^\infty(\mathbb{R}) , \qquad \sum_{k \in \mathbb{Z}} \eta(x + k) = 1 \quad \text{for every } x . $$ {#eq:tdis-eta}
我们用下式定义$T$的系数：
$$ c_n(T) = T\big( \eta(x) \, e^{-2\pi i n x} \big) , \qquad n \in \mathbb{Z} . $$ {#eq:tdis-coefficients}
对函数$F$，这就是$\int_{\mathbb{R}} F \eta e^{-2\pi i n x} \, dx = \int_0^1 F(x) \, e^{-2\pi i n x} \sum_k \eta(x + k) \, dx$，即通常的系数。

::: proposition prop:tdis-periodic (周期分布的傅里叶级数) {lean="none: Mathlib has no periodic distributions and no Fourier series of distributions"}
1. 设$T$是周期分布。则$T$是tempered的，数$c_n(T)$不依赖于$\eta$的选取，且存在$C$和$m$，使$|c_n(T)| \le C (1 + |n|)^m$对所有$n$成立。在$\mathcal{S}'(\mathbb{R})$中，
$$ T = \sum_{n \in \mathbb{Z}} c_n(T) \, e^{2\pi i n x} , \qquad \hat T = \sum_{n \in \mathbb{Z}} c_n(T) \, \delta_n . $$ {#eq:tdis-periodic-series}
2. 设$(c_n)$是一列数，对某些$C$和$m$有$|c_n| \le C (1 + |n|)^m$。则$\sum_n c_n e^{2\pi i n x}$在$\mathcal{S}'(\mathbb{R})$中收敛到一个周期分布，其系数为$c_n$。
:::

::: proof
第1部分。对$\varphi \in \mathcal{S}(\mathbb{R})$，令$P\varphi(x) = \sum_k \varphi(x + k)$。由@eq:tdis-weight，该级数及其所有导数在有界集上一致收敛，且$\sup |(P\varphi)^{(j)}| \le C_j \, q_{M}(\varphi)$，其中$M = \max(2, j)$。对$\varphi \in C_c^\infty(\mathbb{R})$，@eq:tdis-eta和周期性给出
$$ T(\varphi) = \sum_k T\big( \eta(\cdot + k) \, \varphi \big) = \sum_k T\big( \eta \, \varphi(\cdot - k) \big) = T(\eta \, P\varphi) , $$ {#eq:tdis-unfold}
其中只有有限项不为$0$。设$K$是$\eta$的支集。由于$T$是分布，存在$C$和$m$，使对某个集合$K$有$|T(\eta P \varphi)| \le C p_m(\eta P \varphi) \le C' q_{m + 2}(\varphi)$。所以$\varphi \mapsto T(\eta P\varphi)$是一个tempered分布，它在$C_c^\infty(\mathbb{R})$上与$T$一致。我们把它记作$T$。

若$\eta_1$具有与$\eta$相同的性质，令$\varphi = \eta_1 e^{-2\pi i n x}$属于@eq:tdis-unfold。则$P\varphi = e^{-2\pi i n x}$，所以$T(\eta_1 e^{-2\pi i n x}) = T(\eta e^{-2\pi i n x})$。$\eta e^{-2\pi i n x}$的$m$阶导数至多为$C''(1 + |n|)^m$，这给出了$c_n(T)$的界。由泊松求和公式（@thm:psum-poisson），$P\varphi(x) = \sum_n \hat \varphi(n) e^{2\pi i n x}$。由于$\hat \varphi \in \mathcal{S}(\mathbb{R})$，该级数连同其所有导数一致收敛。所以
$$ T(\varphi) = T(\eta P\varphi) = \sum_n \hat \varphi(n) \, c_{-n}(T) = \sum_n c_n(T) \, \hat \varphi(-n) = \sum_n c_n(T) \int e^{2\pi i n x} \varphi(x) \, dx . $$
这是@eq:tdis-periodic-series中的第一个级数。由@thm:tdis-isomorphism和@prop:tdis-delta-transform，第二个级数是它的傅里叶变换。

第2部分。由$\varphi$的衰减性，$U(\varphi) = \sum_n c_n \varphi(n)$是tempered分布，是其部分和的极限。由@thm:tdis-isomorphism，$\sum_n c_n e^{2\pi i n x}$的部分和收敛到$T = \check U$，且每个部分和都是周期的。所以$T$是周期的。与$\eta e^{-2\pi i n x}$配对得到$c_n(T) = \sum_k c_k \int_0^1 e^{2\pi i (k - n) x} \, dx = c_n$。
:::

在第2章和第3章中，系数必须很小。这里，任何多项式增长的序列都有和，且总可以逐项求导，且$c_n(T') = 2\pi i n \, c_n(T)$。

::: example ex:tdis-sawtooth (锯齿波的导数)
设$F$的周期为$1$，且在$0 < x < 1$上$F(x) = \frac12 - x$。它在每个整数处跃变$1$，所以$F' = \delta_{\mathbb{Z}} - 1$。由@eq:tdis-comb-series，$F'$的系数满足：当$n \ne 0$时$c_n = 1$，且$c_0 = 0$。所以当$n \ne 0$时$c_n(F) = \frac{1}{2\pi i n}$。$F$在$[0, 1]$上的积分是$0$，因此$c_0(F) = 0$，于是我们无需分部积分就得到了$F$的傅里叶级数。
:::

::: check chk:tdis-comb
1. $\mathbb{Z}$的梳平移$\frac12$后，它的傅里叶变换是什么？
2. 计算$T = \delta_{\mathbb{Z}}'$的$c_n(T)$。
3. $\sum_{n \ge 0} 2^n \, e^{2\pi i n x}$是否是周期分布的傅里叶级数？
:::
