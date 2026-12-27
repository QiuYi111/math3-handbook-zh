---
title: 由旧系统生成新系统
---

两个系统$(X, \mathcal{B}, \mu, T)$和$(Y, \mathcal{C}, \nu, S)$有乘积：即$X \times Y$上的映射$(x, y) \mapsto (Tx, Sy)$，配上乘积测度$\mu \times \nu$，N6 把它记作$\mu \otimes \nu$。它保持每个矩形$A \times B$的测度，而矩形构成一个 π-系。现在设$Y$上的映射依赖于$x$。

::: definition def:mps-skew (斜积)
设$(X, \mathcal{B}, \mu, T)$为一个系统，$(Y, \mathcal{C}, \nu)$为一个概率空间。对每个$x \in X$，设$S_x : Y \to Y$为一个保持$\nu$的映射，使得$(x, y) \mapsto S_x y$是可测的。$T$与映射$S_x$的**斜积**是$F(x, y) = (Tx, S_x y)$，它是$X \times Y$上的一个映射。
:::

::: proposition prop:mps-skew (斜积保持乘积测度)
斜积映射$F$保持$\mu \times \nu$。
:::

::: proof
设$f \ge 0$在$X \times Y$上可测。由@thm:fub-tonelli，我们先对$y$积分。映射$S_x$保持$\nu$，所以
$$ \int_X \int_Y f(Tx, S_x y) \, d\nu(y) \, d\mu(x) = \int_X \int_Y f(Tx, y) \, d\nu(y) \, d\mu(x) = \int_X \int_Y f(x, y) \, d\nu(y) \, d\mu(x) . $$
最后一步利用了$T$保持$\mu$。现在应用@prop:mps-integral。
:::

::: example ex:mps-skew (轨道中的正方形)
$F(x, y) = (x + \alpha, y + x)$是$\mathbb{T}^2$上的斜积：一个旋转与一族旋转的斜积，因此保持$m$。$F^n(x, y)$的第二个坐标是$y + n x + \frac{n(n-1)}{2} \alpha$（@fig:mps-skew）。第五章利用这类映射来研究模$1$的$n^2 \alpha$。
:::

::: figure fig:mps-skew {fig=n16-mps-skew width=0.95}
斜积$(x, y) \mapsto (x + \alpha, y + x)$，其中$\alpha = \sqrt 2 - 1$。左图：$(0, 0)$轨道的前$12$个点，按顺序排列。右图：前$1200$个点。
:::

::: definition def:mps-factor (因子)
设$(X, \mathcal{B}, \mu, T)$和$(Y, \mathcal{C}, \nu, S)$为系统。从第一个到第二个的因子映射是定义在集合$X' \in \mathcal{B}$上的可测映射$\varphi : X' \to Y$，满足$\mu(X') = 1$和$TX' \subseteq X'$，且$\varphi_* \mu = \nu$，并且
$$ \varphi(Tx) = S \varphi(x) \qquad \text{for } x \in X' . $$ {#eq:mps-factor}
因子映射的目标是一个系统的**因子**：我们说$Y$是$X$的因子，且$X$是$Y$的扩展。
:::

若$Y$是标准空间，$\varphi$在$X$上可测且$\varphi_*\mu = \nu$，则只需@eq:mps-factor几乎处处成立。此时集合$D = \{ x : \varphi(Tx) = S\varphi(x) \}$可测，我们取$X' = \bigcap_{n \ge 0} T^{-n} D$。第一个坐标投影是每个乘积系统和每个斜积系统的因子映射。@prop:mps-digits的数码映射是从硬币移位到倍增映射的因子映射。

## 使一个系统可逆

经过一步二倍映射后，$x$的第一个数字会丢失。如果我们把点$x$替换为整个点列历史，就能保留过去的信息。

::: theorem thm:mps-natural-extension (自然扩展)
设$(X, \mathcal{B}, \mu, T)$为标准系统。设$\widehat{X}$是由满足对每个$i \ge 0$都有$T x_{i+1} = x_i$的历史$\widehat{x} = (x_0, x_1, x_2, \dots) \in X^{\mathbb{N}}$组成的集合。设$\widehat{T}(x_0, x_1, \dots) = (T x_0, x_0, x_1, \dots)$，并设$\varphi(\widehat{x}) = x_0$。

1. 在$\widehat{X}$的博雷尔集合上，对每个$n \ge 0$和每个$B \in \mathcal{B}$，恰有一个概率测度$\widehat{\mu}$满足$\widehat{\mu} \{ \widehat{x} : x_n \in B \} = \mu(B)$。
2. 系统$(\widehat{X}, \widehat{\mu}, \widehat{T})$是标准的、可逆的，$\varphi$是到$X$的因子映射。
3. 满足$n \ge 0$和$B \in \mathcal{B}$的集合$\widehat{T}^n \varphi^{-1}(B)$构成一个 π 系，它生成$\widehat{X}$的博雷尔集合。
4. 设$\psi$是从可逆系统$(Z, \lambda, S)$到$X$的因子映射。那么存在从$Z$到$\widehat{X}$的因子映射$\Psi$，使得$\varphi \circ \Psi = \psi$几乎处处成立。
:::

系统$\widehat{X}$是$X$的**自然扩张**。由第4部分，它是$X$上方的、最小的可逆系统。

::: proof
设$X$是紧度量空间$K$的博雷尔集。乘积$K^{\mathbb{N}}$是紧的、可度量的。

*唯一性与第3部分。* 对$n \le l$，在$\widehat{X}$上有$x_n = T^{l-n} x_l$。所以$\{ x_n \in B \} \cap \{ x_l \in C \} = \{ x_l \in T^{-(l-n)}B \cap C \}$，并且集合$\{ x_n \in B \}$构成一个 π 系。它生成$\widehat{X}$的博雷尔集合，因为这些集合来自坐标函数。由@thm:salg-uniqueness，至多有一个$\widehat{\mu}$。$\widehat{T}$的逆删去第一个坐标，所以$\widehat{T}^n \varphi^{-1}(B) = \{ x_n \in B \}$。

*存在性。* 设$F$是$K^{\mathbb{N}}$上的连续函数，它只依赖于坐标$x_0, \dots, x_n$。令
$$ \Lambda F = \int_X F(T^n x, T^{n-1} x, \dots, Tx, x) \, d\mu(x) . $$ {#eq:mps-lambda}
若将$F$视为$x_0, \dots, x_{n+1}$的函数，则被积函数与$T$复合，积分值不变，因为$T$保持$\mu$。因此$\Lambda F$是良定义的。这类函数$F$对所有$n$构成一个包含常数且能分离点的代数。由@thm:sw-stone-weierstrass知，它在$C(K^{\mathbb{N}})$中稠密。泛函$\Lambda$是线性的且为正，满足$\Lambda 1 = 1$和$\lvert \Lambda F \rvert \le \lVert F \rVert_\infty$，因此可延拓为$C(K^{\mathbb{N}})$上的正泛函。由@thm:rmk-riesz知，它是$K^{\mathbb{N}}$上一个概率测度$\widehat{\mu}$的积分。

对每个$n$，坐标$(x_0, \dots, x_n)$在$\widehat{\mu}$下的分布律与$(T^n x, \dots, Tx, x)$在$\mu$下的分布律相同，因为两者在$K^{n+1}$上给出连续函数的相同积分。因此几乎必然地，$x_i \in X$对所有$i$成立。集合$\{ (u, v) \in X \times X : u = Tv \}$是 Borel 集，因为$u$与$Tv$之间的距离是 Borel 函数。因此几乎必然地，$x_i = T x_{i+1}$对所有$i$成立。这意味着$\widehat{X}$是测度为$1$的 Borel 集。$x_n$的分布律为$\mu$，第一部分得证。

*第二部分.* 映射$\widehat{T}$及其逆都是可测的。当$n \ge 1$时，$\{ x_n \in B \}$在$\widehat{T}$下的原像是$\{ x_{n-1} \in B \}$；当$n = 0$时，原像是$\{ x_0 \in T^{-1}B \}$。两者测度均为$\mu(B)$。由@prop:mps-pi-system知$\widehat{T}$保持$\widehat{\mu}$。关系$\varphi \circ \widehat{T} = T \circ \varphi$和$\varphi_*\widehat{\mu} = \mu$由定义成立。

*第四部分.* 设$\psi$定义在$Z'$上，且$S$是测度为$1$的集合$Z_1$的双射。集合$Z'' = \bigcap_{n \in \mathbb{Z}} S^n(Z' \cap Z_1)$的测度为$1$，且$SZ'' = Z''$。对$z \in Z''$，令$\Psi(z) = (\psi(z), \psi(S^{-1}z), \psi(S^{-2}z), \dots)$。由$T \psi(S^{-i-1}z) = \psi(S^{-i}z)$可知$\Psi(z) \in \widehat{X}$和$\Psi(Sz) = \widehat{T}\Psi(z)$。测度$\Psi_*\lambda$给出$\{ x_n \in B \}$的值为$\lambda \{ \psi(S^{-n}z) \in B \} = \mu(B)$。由第一部分可知，它是$\widehat{\mu}$。
:::

自然扩展的倍增映射中，一个点$\widehat{x}$就是点$x_0$。它每一步向过去都对应一位二进制数字，因为$x_{i+1}$是$\frac{x_i}{2}$或$\frac{x_i + 1}{2}$。将这些数字放入第二个坐标$y$。这给出了$[0, 1)^2$上的*面包师映射*$B$（此处$B$是一个映射，而不是一个集合），
$$ B(x, y) = \left( 2x \bmod 1 , \ \frac{y + \lfloor 2x \rfloor}{2} \right) . $$ {#eq:mps-baker}
它把正方形拉伸到宽的两倍、高的一半，剪开，再把右半部分放到左半部分上（@fig:mps-baker）。

::: figure fig:mps-baker {fig=n16-mps-baker width=0.95}
baker's map 的两步过程。正方形的左半部分被涂色。其面积保持 $\frac12$。
:::

::: proposition prop:mps-baker (面包师映射)
面包师映射是$[0, 1)^2$上的双射，且保持$m$。对$z \in [0, 1)^2$，设$\Phi(z)_n$为$B^{-n}z$的第一个坐标。则$\Phi$是从$[0, 1)^2$到倍增映射自然扩展的一一映射，它是一个因子映射，其像集具有满测度。因此，除零测集外，面包师映射就是这个自然扩展。
:::

@exr:mps-baker要求证明。

::: check chk:mps-constructions
1. 一个系统的因子的因子是该系统的因子。
2. 描述一个已经可逆系统的自然扩展。
3. 哪个系统是$p$的单边伯努利移位的自然扩展？
:::
