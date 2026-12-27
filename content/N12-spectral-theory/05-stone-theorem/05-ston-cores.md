---
title: 核心与不变域
---

一个自伴算子通常首先在一小类良好的函数空间上已知。群提供了一个简单的方法来检验该空间是否是核心（@def:ubd-core）。

::: theorem thm:ston-core (不变域是核心。)
设$A$为自伴算子，设$D \subset D(A)$为稠密子空间，且对每个实数$t$都有$e^{itA} D \subset D$。则$D$是$A$的核心。
:::

::: proof
设$U(t) = e^{itA}$和$B = A|_D$，为一个定义在稠密集上的对称算子。设$y \perp \operatorname{ran}(B + i)$、$x \in D$和$g(t) = \langle y, U(t) x \rangle$。由@prop:ston-exp的第3部分可知，$g'(t) = \langle y, i A U(t) x \rangle$、$\langle y, (A + i) U(t) x \rangle = 0$成立，因为$U(t) x \in D$，所以$g' = g$。则$g(t) = e^t g(0)$是有界的，因此$\langle y, x \rangle = g(0) = 0$，且$y = 0$成立，因为$D$是稠密的。对于$\operatorname{ran}(B - i)$，$g' = -g$和$t \to -\infty$给出相同结果。

所以$\operatorname{ran}(B \pm i)$稠密，由@cor:sadj-essential-criterion知$B$本质自伴。其闭包$\overline B$自伴，且$\overline B \subset A$，故$A = A^* \subset \overline B^* = \overline B$。因此$\overline B = A$。
:::

不变性是关键：没有它，$D(A)$的稠密子空间未必是核心。例如$C_c^\infty(0, 1)$作为@ex:spub-periodic的周期算子$P_0$的定义域中的子空间，它在其中的闭包是满足$u(0) = u(1) = 0$的算子。

::: example ex:ston-cores-free (动量与拉普拉斯算子的核心)
@ex:ston-translations的平移$T(s)$把$C_c^\infty(\mathbb{R})$映入自身；$C_c^\infty(\mathbb{R})$在$L^2$中稠密，且包含于$H^1(\mathbb{R})$中。所以$C_c^\infty(\mathbb{R})$是$P = -i \, d/dx$的核心，$\mathcal{S}(\mathbb{R})$也是。对$H^2(\mathbb{R}^n)$上的$H = -\Delta$，@thm:fpde-schrodinger的第2部分说明$e^{-itH}$把$\mathcal{S}(\mathbb{R}^n)$映到自身，且$\mathcal{S}(\mathbb{R}^n) \subset H^2(\mathbb{R}^n)$稠密（@prop:ftr-schwartz-dense）。所以$\mathcal{S}(\mathbb{R}^n)$是$-\Delta$的核心，无需像@prop:ubd-laplacian-core那样截断。
:::

## 缩放

伸缩变换会拉伸函数，并保持其范数。在此变换下，拉普拉斯算子和库仑势分别按伸缩因子的幂次缩放，由此得到第10章的位力定理。

::: proposition prop:ston-dilation (缩放群)
在$L^2(\mathbb{R}^n)$上，对实数$\theta$令$(U(\theta) f)(x) = e^{n\theta/2} f(e^\theta x)$。

1. $U$是强连续的酉群。
2. 其生成元$D$以$\mathcal{S}(\mathbb{R}^n)$为核心，且对$f \in \mathcal{S}(\mathbb{R}^n)$有$D f = -i (x \cdot \nabla f + \frac n2 f)$。
3. $\mathcal{F} U(\theta) = U(-\theta) \mathcal{F}$，且$U(\theta) (-\Delta) U(\theta)^{-1} = e^{-2\theta} (-\Delta)$。若$V$是$\mathbb{R}^n$上的博雷尔函数，且对$r > 0$有$V(rx) = r^{-\beta} V(x)$，则$U(\theta) M_V U(\theta)^{-1} = e^{-\beta\theta} M_V$。
:::

::: proof
*第1部分。* 每个$U(\theta)$都是酉算子，且由@exr:ston-dilation-unitary知$U(\theta + \varphi) = U(\theta) U(\varphi)$。对支集在$|x| \le r$中的$f \in C_c(\mathbb{R}^n)$，当$|\theta| \le 1$时，$U(\theta) f$的支集在$|x| \le e r$中，且一致趋于$f$，因此在$L^2$中收敛。用$3\varepsilon$论证可将其推广到每个$f$。

*第2部分。* 伸展变换把$\mathcal{S}(\mathbb{R}^n)$映到自身。对$f \in \mathcal{S}(\mathbb{R}^n)$，链式法则给出
$$ \frac{\partial}{\partial\theta} (U(\theta) f)(x) = e^{n\theta/2} ( \frac n2 f(e^\theta x) + e^\theta x \cdot \nabla f(e^\theta x) ) = (U(\theta) g)(x) , \qquad g = x \cdot \nabla f + \frac n2 f \in \mathcal{S} . $$
所以$U(\theta) f - f = \int_0^\theta U(\varphi) g \, d\varphi$逐点成立，在$L^2$中也成立，因为两者与每个$y \in C_c(\mathbb{R}^n)$的配对都给出$\int_0^\theta \langle y, U(\varphi) g \rangle \, d\varphi$（前者由@thm:fub-fubini）。因此$(U(\theta) f - f)/\theta = \frac1\theta \int_0^\theta U(\varphi) g \, d\varphi \to g$在$L^2$中成立，故$f \in D(D)$，且$i D f = g$。空间$\mathcal{S}(\mathbb{R}^n)$稠密且不变，所以由@thm:ston-core知它是核心。

*第3部分。* 在变换中作代换$x \mapsto e^{-\theta} x$，得到$\widehat{U(\theta) f}(\xi) = e^{-n\theta/2} \hat f(e^{-\theta} \xi) = (U(-\theta) \hat f)(\xi)$。接着得到$\mathcal{F} U(\theta) (-\Delta) U(-\theta) \mathcal{F}^{-1} = U(-\theta) M_{4\pi^2 |\xi|^2} U(\theta)$，它乘以$4\pi^2 |e^{-\theta} \xi|^2 = e^{-2\theta} 4\pi^2 |\xi|^2$，定义在$\{ \hat f : |\xi|^2 \hat f \in L^2 \}$上，而伸展变换保持该定义域。最后$(U(\theta) M_V U(-\theta) f)(x) = e^{n\theta/2} V(e^\theta x) e^{-n\theta/2} f(x) = e^{-\beta\theta} V(x) f(x)$。
:::

所以$U(\theta)$把$H = -\Delta + V$变成$e^{-2\theta}(-\Delta) + e^{-\beta\theta} V$，其中$V$是次数为$-\beta$的齐次函数（对库仑势，$\beta = 1$）。对特征向量$\psi$，$\langle U(\theta) \psi, H U(\theta) \psi \rangle$在$0$处关于$\theta$的导数应为零，于是得到$2 \langle \psi, -\Delta \psi \rangle = \beta \langle \psi, -V \psi \rangle$；第10章证明这个位力定理。@fig:ston-dilation展示了一个凸包的伸展变换。

::: figure fig:ston-dilation {fig=n12-ston-dilation width=0.95}
(a) 凸包$f(x) = (1 - x^2)^2$，以及$\theta = \pm 0.5$时的$U(\theta) f$。(b) 密度$|U(\theta) f|^2$，面积都为$\frac{256}{315}$。
:::

::: check chk:ston-cores
1. 设$f \in \mathcal{S}(\mathbb{R})$为实值函数。证明$\langle f, D f \rangle = 0$，其中$D$如@prop:ston-dilation所述。
2. 证明：$C_c^\infty(0, \infty)$作为$L^2(\mathbb{R})$的子空间，在伸展变换下不变，但在平移变换下不变。
:::
