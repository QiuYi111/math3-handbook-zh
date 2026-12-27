---
title: 在$G/H$上的函数
---

设$H$是紧群$G$的一个闭子群。$G/H$上的函数等同于$G$上的函数$f$，且满足对所有$h \in H$都有$f(gh) = f(g)$。因此，令$L^2(G/H)$为所有满足$f \in L^2(G)$且对所有$h \in H$都有$R_hf = f$的函数所构成的闭子空间。对于李群，这就是关于$G/H$上总质量为$1$的不变测度的$L^2$空间（@eq:lhaa-weil）。映射$L_a$保持这个子空间不变。

球面是一个例子：$S^2 = SO(3)/SO(2)$，其中$SO(2)$是绕$z$轴旋转的群（@prop:lgp-sphere-quotient）。在$L^2(S^2)$中，$SO(3)$的哪些不可约表示出现？答案只需考虑$V_{2l}$限制到子群$SO(2)$即可。

## 诱导表示

::: definition def:pewe-induced (诱导表示) {lean="none: Mathlib has the L2 space of vector-valued functions, but not the induced representation"}
设$E$是$H$在有限维空间上的表示，且该空间具有不变的标量积。**紧群$G$从$E$诱导出的表示**是空间
$$ \operatorname{Ind}_H^G E = \{ F \in L^2(G; E) : F(gh) = h^{-1}F(g) \text{ for each } h \in H \text{ and almost all } g \} $$ {#eq:pewe-induced}
作用为$(L_aF)(g) = F(a^{-1}g)$。当$E = \mathbb{C}$是平凡表示时，它就是$L^2(G/H)$。
:::

这是一个可分希尔伯特空间上的酉表示，因此@thm:pewe-unitary适用于它。

对于李群$G$，$\operatorname{Ind}_H^G E$中的函数是向量丛的截面。在$G \times E$中，对所有$h \in H$，将$(gh, w)$与$(g, hw)$视为同一，并令$[g, w]$为等价类。陪集$gH$上的等价类构成$E$的一份拷贝，因为每个等价类恰有一个第一个分量为$g$的代表元。由@thm:gsub-bundle知$G \to G/H$是主丛，因此这些拷贝在$G/H$上构成一个向量丛。函数$F$给出截面$gH \mapsto [g, F(g)]$。它是良定义的：$[gh, F(gh)] = [gh, h^{-1}F(g)] = [g, F(g)]$。

::: theorem thm:pewe-frobenius (Frobenius 互反律) {lean="none: the statement uses induced representations of compact groups, which this library has not defined yet"}
设$H$是紧群$G$的一个闭子群，$V$是$G$的一个不可约表示，$E$是$H$的一个有限维表示。对于一个$H$-映射$\ell \colon V \to E$，令
$$ (S_\ell v)(g) = \ell(g^{-1}v) . $$ {#eq:pewe-frobenius}
则$\ell \mapsto S_\ell$是从$\operatorname{Hom}_H(V, E)$到$\operatorname{Hom}_G(V, \operatorname{Ind}_H^G E)$的线性双射。因此$V$在$\operatorname{Ind}_H^G E$中具有重数$\dim\operatorname{Hom}_H(V, E)$。特别地，$V$在$L^2(G/H)$中恰好出现$\dim V^H$次，其中$V^H$是$H$固定的向量所构成的空间。
:::

::: proof
*映射$S_\ell$。* 函数$F = S_\ell v$是连续的，且$F(gh) = \ell(h^{-1}g^{-1}v) = h^{-1}F(g)$。此外$(S_\ell(av))(g) = \ell(g^{-1}av) = (S_\ell v)(a^{-1}g)$。因此$S_\ell$是到$\operatorname{Ind}_H^G E$中的$G$-映射。由$\ell(v) = (S_\ell v)(e)$可知，映射$\ell \mapsto S_\ell$是单射。

*每个$G$-映射的值都是连续的。* 设$S \colon V \to \operatorname{Ind}_H^G E$是一个$G$-映射。均值$\int \overline{\chi_V(a)}\,av \, da$等于$v/d_V$，因为由舒尔引理，它是$cv$，并满足$c \, d_V = \int |\chi_V|^2 dg = 1$。应用$S$：由此可得$Sv = d_V\int \overline{\chi_V(a)}\,L_a(Sv) \, da = d_V \, \overline{\chi_V} * Sv$，其中每个分量都是$Sv$在$E$中的分量。由富比尼定理，该积分几乎处处等于卷积。由@prop:pewe-convolution知卷积是连续函数。因此，从现在起，$Sv$就指这个连续函数。关系式$(Sv)(gh) = h^{-1}(Sv)(g)$对几乎所有的$g$成立，再由连续性，对所有$g$成立。

*每个$G$-映射都是某个$S_\ell$。* 令$\ell(v) = (Sv)(e)$。则$\ell(hv) = (L_hSv)(e) = (Sv)(h^{-1}) = h\,\ell(v)$，因此$\ell$是$H$-映射。并且$(Sv)(g) = (L_{g^{-1}}Sv)(e) = (S(g^{-1}v))(e) = \ell(g^{-1}v)$。

*重数。* 由@thm:pewe-unitary可知重数为$\dim\operatorname{Hom}_G(V, \operatorname{Ind}_H^G E)$。当$E = \mathbb{C}$时，空间$\operatorname{Hom}_H(V, \mathbb{C})$由形如$v \mapsto \langle w, v \rangle$的线性形式组成，且$w \in V^H$。
:::

## 球面与射影空间

::: example ex:pewe-sphere (球面$S^2$)
由@eq:pewe-chi，绕$z$轴旋转$\theta$的作用在$V_{2l}$上的特征值为$e^{ij\theta}$，其中$j = -l, \dots, l$，每个各出现一次。因此$V_{2l}^{SO(2)}$的维数为$1$（@fig:pewe-frobenius），并且
$$ L^2(S^2) = \bigoplus_{l=0}^\infty \mathcal{H}_l , \qquad \mathcal{H}_l \cong V_{2l} , \quad \dim\mathcal{H}_l = 2l + 1 . $$ {#eq:pewe-sphere}
每个奇数维恰好出现一次。由@thm:sutw-harmonics可知，这些是次数为$l$的调和多项式。

设$E_s = \mathbb{C}$在$SO(2)$的作用下由$e^{is\theta}$，$s \in \mathbb{Z}$。则$V_{2l}$发生一次当$l \ge |s|$成立，且当$l < |s|$时不发生。对于$E = E_1 \oplus E_{-1}$，其截面是$S^2$的切向量场，具有复系数，因为一个转动作用于$T_{\mathbf{e}_3}S^2$的方式即为此转动。因此，在这些场中，每个$V_{2l}$与$l \ge 1$出现两次，而$V_0$不出现：没有除$0$以外的场在所有旋转下不变。
:::

::: figure fig:pewe-frobenius {fig=g12-pewe-frobenius width=1.0}
$S^2$的弗罗贝尼乌斯互易性。左图：绕$z$轴旋转时$V_4$的权重，其中只有权重$0$属于不变向量$v_0$。右图：$v_0$在球面上给出的函数。它是$P_2(z)$，在阴影部分为正。
:::

::: example ex:pewe-projective (射影空间)
射影平面$\mathbb{RP}^2$是$SO(3)/O(2)$，其中$O(2)$是把$z$轴保持为一条直线的旋转群。$\mathbb{RP}^2$上的函数是$S^2$上的偶函数。$\mathcal{H}_l$中的多项式关于$l$是偶的或奇的。因此$L^2(\mathbb{RP}^2)$分成维数为$1, 5, 9, 13, \dots$的各部分。

对于$\mathbb{CP}^2 = SU(3)/U(2)$，各部分的维数是$1, 8, 27, 64, 125, \dots$，即数$(k + 1)^3$（@fig:pewe-projective）。@exr:pewe-cp2证明了这一点。
:::

::: figure fig:pewe-projective {fig=g12-pewe-projective width=0.85}
$L^2(\mathbb{CP}^2)$在$SU(3)$作用下不可约部分的维数。第$k$部分画成一个由$(k + 1)^3$个小立方体组成的大立方体，其中$k = 0, 1, 2, 3$。
:::

## 计算各部分

对于$f \in L^2(S^2)$，@thm:pewe-plancherel的投影变成球面上的积分。设$v_0 \in V_{2l}$是被$SO(2)$固定的单位向量。由于$f(gh) = f(g)$，在$f * \chi_{2l}$中可以把$\chi_{2l}(x^{-1}g)$换成它在$x \to xh$上的平均。函数$h^{-1}$在$V_{2l}$上的平均是到$\mathbb{C}v_0$上的投影，因此这个平均是$\langle v_0, x^{-1}gv_0 \rangle$。把$x^{-1}g$写成绕$z$轴旋转、绕$y$轴旋转$\beta$、再绕$z$轴旋转的乘积（@sec:sutw-wigner）。两端的旋转固定$v_0$。因此由@prop:sutw-middle，这个平均是$P_l(\cos\beta)$，其中$\beta$是$x\mathbf{e}_3$与$g\mathbf{e}_3$之间的夹角，$P_l$是勒让德多项式。所以$f$的$f_l \in \mathcal{H}_l$部分是
$$ f_l(p) = (2l + 1)\int_{S^2} f(q)\,P_l(\langle p, q \rangle) \, d\sigma(q) , $$ {#eq:pewe-sphere-part}
其中$\sigma$是面积除以$4\pi$。

::: algorithm alg:pewe-fourier ($SO(3)$与$S^2$的傅里叶系数)
**输入：**$SO(3)$上的一个类函数，写成关于角的函数$f$，或$S^2$上的函数$f$；一个次数。**输出：**系数$c_l = \langle \chi_{2l}, f \rangle$，或点$p$处的值$f_l(p)$。

1. 对于类函数，使用$c_l = \frac1\pi\int_0^\pi f(\theta)\,(\cos l\theta - \cos(l + 1)\theta) \, d\theta$，方法如@ex:pewe-angle，用辛普森法则计算。这是该程序包中的函数`ClassCoefficients`。
2. 对于定义在$S^2$上的函数，计算每条高度为$z$的圆周上$64$个点处的$f(q)\,P_l(\langle p, q \rangle)$的平均值。
3. 用辛普森法则将这个平均对$z \in [-1, 1]$积分，再乘以$\frac12(2l + 1)$。由阿基米德，$z$关于$\sigma$是均匀分布的。
:::

```go file=examples/G12/peterweyl/fourier.go region=sphere
func SpherePart(f func([3]float64) float64, l int, x [3]float64) float64 {
    const m = 64
    circle := func(z float64) float64 { // the mean at the height z
        r, s := math.Sqrt(math.Max(0, 1-z*z)), 0.0
        for j := range m {
            phi := 2 * math.Pi * float64(j) / m
            y := [3]float64{r * math.Cos(phi), r * math.Sin(phi), z}
            s += f(y) * Legendre(l, x[0]*y[0]+x[1]*y[1]+x[2]*y[2])
        }
        return s / m
    }
    return float64(2*l+1) / 2 * simpson(circle, -1, 1, 400)
}
```

::: example ex:pewe-lamp (一盏灯下的一颗白球)
在高处的一盏远灯照到白球上，得到亮度$f = \max(0, z)$。程序求出各部分$f_0 = \frac14$、$f_1 = \frac12z$、$f_2 = \frac5{16}P_2(z)$、$f_3 = 0$和$f_4 = -\frac3{32}P_4(z)$。$P_l(z)$的平方的平均是$1/(2l + 1)$。因此$f_0 + f_1 + f_2$的范数平方是$\frac1{16} + \frac1{12} + \frac5{256} = \frac{127}{768}$。对于$f$，范数平方是$\frac16$。因此九个坐标占了范数平方的$\frac{127}{128}$，即$99.2\%$。
:::

::: check chk:pewe-frobenius
1. 当$T$是对角子群时，哪些$V_m$出现在$L^2(SU(2)/T)$中？各出现多少次？
2. 设 $H = \{e\}$。定理对 $L^2(G)$说了什么？
3. $V_{2l}$在$L^2(SO(3)/D)$中出现多少次？其中$D$有四个元素：单位元和绕三个轴的半周旋转。
:::
