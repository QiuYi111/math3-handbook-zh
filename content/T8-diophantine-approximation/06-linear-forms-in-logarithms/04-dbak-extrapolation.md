---
title: 外推
---

目前，$\varphi_m(l) = 0$对于$N$个点$l$以及所有$\lvert m\rvert \leq N^2$都成立，因为$\Phi$正是为此构造的。我们能用一些导数来支付，并得到更多点数吗？可以：我们损失一半的导数，点数按$N$的幂次增长。

对满足$J \geq 0$的整数，令
$$ S_J = N^{1 + J/(8n)}, \qquad T_J = \frac{N^2}{2^J} . $$ {#eq:dbak-steps}

::: proposition prop:dbak-extrapolation (外推) {lean="none: a step of the proof on paper"}
设$J_1 \geq 0$为整数，设$N$足够大，且现在还依赖于$J_1$，并取@prop:dbak-auxiliary中的函数。则对$0 \leq J \leq J_1$
$$ \varphi_m(l) = 0 \qquad\text{for } \lvert m\rvert \leq T_J \text{ and all integers } l \text{ with } 1 \leq l \leq S_J . $$ {#eq:dbak-extrapolation}
:::

每经过一步，阶数$T_J$下降，点的数目$S_J$增加，如@fig:dbak-extrapolation所示。

::: figure fig:dbak-extrapolation {fig=t8-dbak-extrapolation width=0.85}
$n = 2$中的步骤。横轴是指数$\log S_J/\log N$，纵轴为$T_J/N^2$。每一步都把阶数减半，并把点的数目乘以$N^{1/16}$。虚线是目标$S_J = N^6$。
:::

证明对$J$用归纳法。当$J = 0$时，命题即@prop:dbak-auxiliary。因此设$J < J_1$，假设@eq:dbak-extrapolation对$J$成立，并设$\lvert m\rvert \leq T_{J+1}$、$S_J < l \leq S_{J+1}$和$f = \varphi_m$。我们需要证明$f(l) = 0$。记$S = \lfloor S_J\rfloor$和$T = \lfloor T_{J+1}\rfloor + 1$。

*高阶零点。* 由@eq:dbak-phi-prime使用$j$次可知，导数$f^{(j)}$是函数$\varphi_{m + m'}$的线性组合，其中$\lvert m'\rvert = j$。当$j \leq T_{J+1}$时，有$\lvert m + m'\rvert \leq 2T_{J+1} = T_J$。因此由假设，对$0 \leq j \leq T - 1$及$k = 1, \dots, S$有$f^{(j)}(k) = 0$。所以$f$在这些$k$处的零点阶数至少为$T$，并且$g = f/E$（其中$E(z) = \prod_{k=1}^S(z - k)^T$）是整函数。

*圆。* 令$\rho = N^{1 + (J+2)/(8n)}$。则$\rho = N^{1/(8n)}S_{J+1}$，且当$N$足够大时，这个量至少为$2S_{J+1}$。点和圆见@fig:dbak-circles。对于$\lvert z\rvert = \rho$，有$\lvert z - k\rvert \geq \rho - S_J \geq \frac\rho2$以及$\lvert l - k\rvert < l \leq S_{J+1}$。所以
$$ \Bigl\lvert\frac{E(l)}{E(z)}\Bigr\rvert \leq \Bigl(\frac{2S_{J+1}}{\rho}\Bigr)^{ST} = \bigl(2N^{-1/(8n)}\bigr)^{ST} . $$ {#eq:dbak-ratio}
点$l$在圆内部。由$g$的最大值原理（@thm:cif-maximum-modulus），$\lvert g(l)\rvert$至多为$\lvert g\rvert$在圆上的最大值。因此
$$ \lvert f(l)\rvert \leq \bigl(2N^{-1/(8n)}\bigr)^{ST}\max_{\lvert z\rvert = \rho}\lvert f(z)\rvert . $$ {#eq:dbak-max-principle}

::: figure fig:dbak-circles {fig=t8-dbak-circles width=0.7}
一步。实心点是高阶零点$1, \dots, S$。空心点是不超过$S_{J+1}$的新整数。圆的半径是$\rho$，是$N^{1/(8n)}$倍大。
:::

*上下两个界。* 令$X = N^{3 + J/(8n)}$。由于$S \geq \frac12S_J$和$T \geq T_{J+1}$，
$$ ST \geq \frac12N^{1 + J/(8n)} \cdot \frac{N^2}{2^{J+1}} = \frac{X}{2^{J+2}} . $$ {#eq:dbak-gain}
现在$L \leq N^{2 - 2/(8n)}$给出$L\rho \leq N^{3 + J/(8n)} = X$。因此@lem:dbak-values的第1部分用$\exp(c(N^3 + X)) \leq \exp(2cX)$来界定圆上的$\lvert f\rvert$。结合@eq:dbak-max-principle
$$ \log\lvert f(l)\rvert \leq X\Bigl(2c - \frac{1}{2^{J+2}}\log\frac{N^{1/(8n)}}{2}\Bigr) . $$ {#eq:dbak-upper}
另一方面，$Ll \leq LS_{J+1} \leq N^{3 + (J-1)/(8n)} \leq X$。若$f(l) \neq 0$，则@lem:dbak-values的第3部分给出
$$ \log\lvert f(l)\rvert \geq -c(N^3 + Ll) \geq -2cX . $$ {#eq:dbak-lower}
数$J$小于固定数$J_1$。因此当$N$足够大时，对于两个不等式中的常数$c$，@eq:dbak-upper中的对数大于$2^{J_1 + 2} \cdot 4c$。于是@eq:dbak-upper与@eq:dbak-lower矛盾。因此$f(l) = 0$。这就证明了@prop:dbak-extrapolation。

平衡很接近。两个界限具有相同的幂次 $X$，且增益仅为一个因子 $\log N$。由于步骤数在选择 $N$之前就已经确定，因此优于常数。

::: example ex:dbak-parameters (两个对数和三个对数时的指数)
表中给出的是$N$的指数。“gain”列是$ST$的指数。

| $n$ | $J$ | $L$ | $S_J$ | $\rho$ | 获得 | $L\rho$ | $LS_{J+1}$ |
| --- | --- | --- | --- | --- | --- | --- | --- |
| $2$ | $0$ | $15/8$ | $1$ | $9/8$ | $3$ | $3$ | $47/16$ |
| $2$ | $79$ | $15/8$ | $95/16$ | $97/16$ | $127/16$ | $127/16$ | $63/8$ |
| $3$ | $0$ | $23/12$ | $1$ | $13/12$ | $3$ | $3$ | $71/24$ |
| $3$ | $167$ | $23/12$ | $191/24$ | $193/24$ | $239/24$ | $239/24$ | $119/12$ |

在每一行中，gain 等于$L\rho$，而$LS_{J+1}$更小。下一节用$J_1 = 16n^2 + 8n$步。对$n = 2$来说这是$80$，对$n = 3$来说这是$168$，之后$S_{J_1} = N^{2n+2}$。对$n = 2$来说，最后的阶数$T_{80} = N^2/2^{80}$只在$N \geq 2^{640}$时才至少为$N^{15/8}$。这没有妨碍，因为$N$不在结果中。
:::

::: pitfall pit:dbak-order (先看步数，再看大小)
用一个$N$无法走无限多步。经过$J > 2\log N/\log2$步后，阶数$N^2/2^J$小于$1$。选取的顺序是：先$n$和数$\alpha_i$、$\beta_r$；再$J_1$；再$N$；最后是系数$p(\lambda)$。
:::

::: check chk:dbak-extrapolation
1. 对$n = 2$和$J = 16$，$S_J$的指数和因子$T_J/N^2$分别是多少？
2. 为什么这个点$l$必须是整数？
3. 假设$L$等于$N^{2 - 1/(8n)}$。比较$L\rho$和$ST$的指数。这一步仍然成立吗？
:::
