---
title: 例子
---

实际中遇到的大多数自伴算子，其实都是伪装的乘法算子。设$U : \mathcal{H} \to \mathcal{K}$是酉算子，$A$在$\mathcal{H}$中稠定，并设$B = U A U^{-1}$定义在$D(B) = U D(A)$上。则
$$ B^* = U A^* U^{-1} , $$ {#eq:sadj-unitary-adjoint}
因为$\langle y, B x \rangle = \langle U^{-1} y, A U^{-1} x \rangle$；并且当$x$遍历$D(B)$时，$U^{-1} x$遍历$D(A)$。所以$A$对称、自伴或本质自伴时，$B$也如此；并且$\sigma(B) = \sigma(A)$。

## 乘法算子

由@ex:sadj-multiplication-adjoint，当$g$是实函数时，$M_g$在其最大定义域上是自伴的；由@thm:ubd-multiplication-spectrum，它的谱是$g$的本质值域，即$\mathbb{R}$的一个闭子集。对角算子就是$\mathbb{Z}$上计数测度的情形。

## 动量与整个空间上的拉普拉斯算子

设$\mathcal{F}$是$L^2(\mathbb{R}^n)$上的傅里叶变换；由普朗歇尔定理（@thm:plch-plancherel），它是酉算子。由@def:tdis-sobolev，$\mathcal{F}$把$H^m(\mathbb{R}^n)$映满满足$(1 + |\xi|^2)^{m/2} \varphi \in L^2$的$\varphi \in L^2$。由@prop:tdis-sobolev-integer，$u \in H^m(\mathbb{R}^n)$中阶数$|\beta| \le m$的导数$\partial^\beta u$属于$L^2$；由@prop:fpde-laplacian-multiplier，它们的傅里叶变换是$(2\pi i \xi)^\beta \hat u$。

对$n = 1$，设$P = -i \frac{d}{dx}$在$H^1(\mathbb{R})$上有定义。则$\widehat{P u} = 2\pi \xi \, \hat u$，且$\mathcal{F}$把$H^1(\mathbb{R})$映满$M_{2\pi\xi}$的定义域。所以$P = \mathcal{F}^{-1} M_{2\pi\xi} \mathcal{F}$，再由@eq:sadj-unitary-adjoint知$P$是自伴的，且$\sigma(P) = \mathbb{R}$。在整个实轴上，动量不需要边界条件。

::: proposition prop:sadj-laplacian (拉普拉斯算子)
1. $-\Delta$在$H^2(\mathbb{R}^n)$上是自伴的，且$\sigma(-\Delta) = [0, \infty)$。
2. $-\Delta$在$C_c^\infty(\mathbb{R}^n)$上本质自伴，它的闭包就是第1部分中的算子。
:::

::: proof
由上述事实，对$u \in H^2(\mathbb{R}^n)$有$\widehat{-\Delta u} = 4\pi^2 |\xi|^2 \hat u$；且$\mathcal{F}$把$H^2(\mathbb{R}^n)$映满满足$(1 + |\xi|^2) \varphi \in L^2$的$\varphi \in L^2$，这正好是$M_{4\pi^2 |\xi|^2}$的定义域。所以由@ex:sadj-multiplication-adjoint和@eq:sadj-unitary-adjoint，$-\Delta = \mathcal{F}^{-1} M_{4\pi^2 |\xi|^2} \mathcal{F}$是自伴的；它的谱是$4\pi^2 |\xi|^2$的本质值域$[0, \infty)$（@thm:ubd-multiplication-spectrum）。

由@prop:ubd-laplacian-core，$C_c^\infty(\mathbb{R}^n)$是第1部分中算子的核。因此$-\Delta$在$C_c^\infty(\mathbb{R}^n)$上的闭包就是该算子，它是自伴的。这个限制是对称的，因为它是自伴算子的限制。
:::

## 预解集中的实点

基本判据用的是$\pm i$，但任何一个使值域为全空间的实点都可以。

::: proposition prop:sadj-real-point (一个实点)
设$A$对称，并设对某个实数$\lambda$有$\operatorname{ran}(A - \lambda) = \mathcal{H}$。则$A$是自伴的。
:::

::: proof
设$y \in D(A^*)$。取$x \in D(A)$，使$(A - \lambda) x = (A^* - \lambda) y$。由于$A \subset A^*$，有$(A^* - \lambda)(y - x) = 0$。由@prop:sadj-sum-product和@prop:sadj-kernel-range得$\ker(A^* - \lambda) = \operatorname{ran}(A - \lambda)^\perp = 0$，所以$y = x \in D(A)$。
:::

::: example ex:sadj-dirichlet (狄利克雷条件)
设$A_D = -\frac{d^2}{dx^2}$定义在$u \in H^2(0, 1)$上，并要求$u(0) = u(1) = 0$。两次分部积分表明$A_D$是对称的，因为边界项$\big[ \bar v u' - \bar v' u \big]_0^1$为零。对$f \in L^2(0, 1)$，令$u(x) = (1 - x) \int_0^x t f(t) \, dt + x \int_x^1 (1 - t) f(t) \, dt$。则$u(0) = u(1) = 0$，且$u'(x) = - \int_0^x t f + \int_x^1 (1 - t) f$属于$H^1(0, 1)$，并有$u'' = -x f - (1 - x) f = -f$。所以$\operatorname{ran} A_D = L^2(0, 1)$；再由@prop:sadj-real-point和$\lambda = 0$，$A_D$是自伴的。它的特征值是$(k\pi)^2$（$k \ge 1$），特征函数是$\sin k\pi x$。
:::

## 振子

$C_c^\infty(\mathbb{R})$上的算子$T = -\frac{d^2}{dx^2} + x^2$是对称的。它不是傅里叶乘子，但有完备正交规范的特征函数系，这就足够了。设$e_n$是@thm:plch-hermite-basis的规范埃尔米特函数（$g_n(x) = (2\pi)^{-1/4} e_n(x / \sqrt{2\pi})$）。作代换$y = x / \sqrt{2\pi}$，就把@prop:uncp-oscillator中的算子$-\frac{d^2}{dy^2} + 4\pi^2 y^2$变成$2\pi T$；后者的特征值是$2\pi(2n + 1)$。因此
$$ -g_n'' + x^2 g_n = (2n + 1) \, g_n . $$ {#eq:sadj-oscillator-eigen}
这个伸缩变换在$L^2(\mathbb{R})$上是酉的，所以$g_n$构成完备正交规范系。

::: example ex:sadj-oscillator (振子)
函数$g_n$在$\mathcal{S}(\mathbb{R})$中，但不在$C_c^\infty(\mathbb{R})$中。因此先证它们属于$D(\bar T)$。设$\chi \in C_c^\infty(\mathbb{R})$，在$[-1, 1]$上满足$\chi = 1$，并令$\chi_R(x) = \chi(x / R)$。则$\chi_R g_n \in C_c^\infty(\mathbb{R})$，$\chi_R g_n \to g_n$属于$L^2$；当$R \to \infty$时，由控制收敛定理，$T(\chi_R g_n) = \chi_R \, T g_n - \frac{2}{R} \chi'(x / R) \, g_n' - \frac{1}{R^2} \chi''(x / R) \, g_n \to T g_n$属于$L^2$。所以$g_n \in D(\bar T)$，且$\bar T g_n = (2n + 1) g_n$。

现在设$v \in D(T^*)$，满足$T^* v = \pm i v$。由于$\bar T \subset T^*$且$T^* = (\bar T)^*$，有$\pm i \langle g_n, v \rangle = \langle g_n, T^* v \rangle = \langle \bar T g_n, v \rangle = (2n + 1) \langle g_n, v \rangle$，所以对每个$n$都有$\langle g_n, v \rangle = 0$；由完备性得$v = 0$。由@cor:sadj-essential-criterion，$T$本质自伴。设$U v = (\langle g_n, v \rangle)_{n \ge 0}$，设$M$是$\ell^2$上乘以$2n + 1$的乘法算子。同样的计算给出$U \bar T u = M U u$，所以$\bar T \subset U^{-1} M U$；由@prop:sadj-maximal，这两个自伴算子相等。
:::

对$(0, 1)$上的$A_c$，这一证明不成立：$A_\theta$的特征函数在端点处不为零，所以不属于$D(\bar A_c)$。

::: check chk:sadj-examples
1. 对$g(x) = \lfloor 1/x \rfloor$，$L^2(0, 1)$上$M_g$的特征值和谱是什么？
2. 利用@eq:sadj-unitary-adjoint证明：$H^1(\mathbb{R})$上的$P = -i \frac{d}{dx}$是自伴的，其谱为$\mathbb{R}$，且没有特征值。
:::
