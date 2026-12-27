---
title: 模7的一个数
---

我们要找的数来自8维流形$W_{h,j}$的切丛。我们需要G11构造的向量丛的两个类。我们在这里陈述它们的性质，别的什么都不用。

## 我们用到的结论

::: theorem thm:exot-pontryagin-facts (庞特里亚金类的陈述) {lean="none: Mathlib has no characteristic classes of vector bundles"}
CW复形$B$上的每个实向量丛$\xi$都有*庞特里亚金类*$p_1(\xi) \in H^4(B; \mathbb{Z})$和$p_2(\xi) \in H^8(B; \mathbb{Z})$，并具有以下性质。

1. 同构的丛有相同的类。对映射$g$，有$p_i(g^*\xi) = g^* p_i(\xi)$。如果$\varepsilon$是平凡丛，则$p_i(\xi \oplus \varepsilon) = p_i(\xi)$。
2. 如果$H^4(B; \mathbb{Z})$中没有阶为$2$的元素，则$p_1(\xi \oplus \eta) = p_1(\xi) + p_1(\eta)$。
3. $S^4$上的典范丛$E_{1,0}$的$p_1$是$H^4(S^4; \mathbb{Z})$的生成元的$2$倍。
4. 设$N$为闭的定向8维流形。设$p_1^2[N]$和$p_2[N]$分别是$p_1(TN)^2$和$p_2(TN)$在类$[N]$上的取值。则
$$ 45 \, \sigma(N) = 7 \, p_2[N] - p_1^2[N] . $$ {#eq:exot-signature-theorem}
:::

这些类在Milnor与Stasheff的书 [@milnorstasheff1974] 第15节中，由$\xi \otimes \mathbb{C}$的陈类定义。第1部分是该书的引理15.2，第2部分由定理15.3推出。第3部分是引理20.9。第4部分是Hirzebruch在$8$维的符号差定理，即该书的定理19.4，我们已作为@eq:cobd-l-genus见过。G11证明了这些全部结论。

在第4部分中，重要的词是*整数*。数$p_2[N]$是整数。所以对每个闭光滑流形$N$，$45\sigma(N) + p_1^2[N]$都能被$7$整除。在这个形式中，我们不需要知道$p_2$。

## 丛的类

这些事实不含$E_{h,j}$的类。但它们能确定它。

::: proposition prop:exot-p1-bundle ($E_{h,j}$的首个庞特里亚金类) {lean="none: Mathlib has no Pontryagin classes"}
存在$H^4(S^4; \mathbb{Z})$的生成元$\iota$，使得对所有整数$h$和$j$，都有$p_1(E_{h,j}) = 2(h - j) \, \iota$。
:::

::: proof
连续映射$c \colon S^3 \to GL_m(\mathbb{R})$给出$S^4$上的丛$E_c$。我们沿$S^3 \times \mathbb{R}^m$按$(u, v) \sim (u, c(u)v)$把$D^4 \times \mathbb{R}^m$和$D^4 \times \mathbb{R}^m$粘合起来。当$c_{h,j}(u)v = u^hvu^j$时，我们得到$E_{h,j}$。

*同伦的映射给出同构的丛。* 设$c_t$为同伦。则$c_tc_0^{-1}$是从常值映射$1$到$d = c_1c_0^{-1}$的同伦。所以$D(su) = c_s(u)c_0(u)^{-1}$对$0 \leq s \leq 1$成立，并把$d$延拓为连续映射$D \colon D^4 \to GL_m(\mathbb{R})$。在前一半取恒等映射，在后一半取$(u', v') \mapsto (u', D(u')v')$。在边界上$D(u)c_0(u) = c_1(u)$。所以两个映射拼在一起，给出一个从$E_{c_0}$到$E_{c_1}$的同构。

*乘积变成和。* 设$f, g \colon S^3 \to GL_4(\mathbb{R})$。设$R_t$为把$\mathbb{R}^4 \oplus \mathbb{R}^4$的第一个直和项转到第二个直和项的旋转，转角为$t$。同伦
$$ \begin{pmatrix} f & 0 \\ 0 & 1 \end{pmatrix} R_t \begin{pmatrix} 1 & 0 \\ 0 & g \end{pmatrix} R_t^{-1} , \qquad 0 \leq t \leq \tfrac{\pi}{2} , $$ {#eq:exot-rotation}
从分块为$f, g$的矩阵走到分块为$fg, 1$的矩阵。所以$E_f \oplus E_g \cong E_{fg} \oplus \varepsilon$成立，其中$\varepsilon$是秩为$4$的平凡丛。由结论$p_1(E_{fg}) = p_1(E_f) + p_1(E_g)$的第1部分和第2部分可得。

*公式。* 我们有$c_{h,j}c_{h',j'} = c_{h+h',\,j+j'}$。所以$p_1(E_{h,j})$对$(h, j)$是可加的。对固定的生成元$\iota$，它具有形式$(rh + sj)\iota$，其中$r$和$s$是整数。对$|u| = 1$，$u^hvu^j$的共轭是$u^{-j}\bar{v}u^{-h}$。所以，在两半上$v \mapsto \bar{v}$都是同构$E_{h,j} \cong E_{-j,-h}$。因此，对所有$h$和$j$，有$rh + sj = -rj - sh$，这意味着$s = -r$。由结论的第3部分，$r = \pm 2$。我们选取满足$r = 2$的生成元。
:::

## 带边流形的数

设$W$为紧定向8维流形，其边界为空或与$S^7$有相同的同调。则$H^3(\partial W) = H^4(\partial W) = 0$。所以对的序列给出同构
$$ J \colon H^4(W, \partial W) \to H^4(W) . $$ {#eq:exot-lift}
@eq:hndl-form的相交形式$Q_W$定义在左边，类$p_1(TW)$位于右边。

::: definition def:exot-pontryagin-number (这个数 $p_1^2[W]$) {lean="none: Mathlib has no Pontryagin classes"}
设$W$如上，并设$\hat{p} = J^{-1}(p_1(TW))$。则$p_1^2[W] = Q_W(\hat{p}, \hat{p})$。这是一个整数。
:::

当$\partial W = \emptyset$时，这就是@thm:exot-pontryagin-facts中的数。$H^4(W)$中有限阶的元素不成问题：$Q_W$在整个群上有定义，取值于$\mathbb{Z}$。对$-W$，该形式和两个数$\sigma$、$p_1^2$都变号。

如果两个这样的流形具有相同的边界，那么我们可以像@fig:exot-closed所示那样将它们粘合。闭流形的数目是差值。

::: lemma lem:exot-signature-gluing (粘合流形的数) {lean="none: Mathlib has no signature of a manifold"}
设$W$和$W'$为紧定向8维流形，且作为定向流形有$\partial W = \partial W' = M$；设$M$与$S^7$有相同的同调。设$N = W \cup_M (-W')$。则$N$是闭定向光滑8维流形，且
$$ H^4(N) \cong H^4(W) \oplus H^4(W') , \qquad \sigma(N) = \sigma(W) - \sigma(W') , \qquad p_1^2[N] = p_1^2[W] - p_1^2[W'] . $$ {#eq:exot-gluing-numbers}
:::

::: proof
光滑结构和定向来自领口，由@prop:tubn-gluing可得。在领口中，我们可以把$W$和$W'$稍微加厚，而不改变同伦型。所以我们可以用切除和Mayer-Vietoris序列来处理它们。

*群。* 限制给出映射$(r, r') \colon H^4(N) \to H^4(W) \oplus H^4(W')$。在Mayer-Vietoris序列中，它位于$H^3(M) = 0$和$H^4(M) = 0$之间。所以它是同构。

*零延拓。* 由切除，$H^4(W, M) \cong H^4(N, W')$。设$e \colon H^4(W, M) \to H^4(N)$为与映射$H^4(N, W') \to H^4(N)$的复合，并用同样的方式在$H^4(W', M)$上定义$e'$。则
$$ r \circ e = J_W , \qquad r' \circ e = 0 , \qquad r' \circ e' = J_{W'} , \qquad r \circ e' = 0 . $$ {#eq:exot-extension}
第一个等式成立，因为两边都来自包含映射$W \to N \to (N, W')$。第二个等式成立，因为对$(N, W')$的序列正合。所以$(r, r') \circ (e + e')$是同构$J_W \oplus J_{W'}$。因此$e + e' \colon H^4(W, M) \oplus H^4(W', M) \to H^4(N)$是同构。

*形式。* 设$a, b \in H^4(W, M)$。两个$(N, W')$的类的乘积属于$H^8(N, W')$。$[N]$在$H_8(N, W') \cong H_8(W, M)$中的像是$[W]$。所以$Q_N(ea, eb) = Q_W(a, b)$。另一方面，$[N]$的像是$-[W']$，且$Q_N(e'a, e'b) = -Q_{W'}(a, b)$。混合积$ea \cup e'b$来自$H^8(N, W \cup W') = 0$。所以$Q_N$是$Q_W$与$-Q_{W'}$的正交和。由此得到符号差的公式。

*类。* $TN$到$W$的限制是$TW$。所以$r(p_1(TN)) = p_1(TW) = J_W(\hat{p})$，对$W'$同理。由@eq:exot-extension，类$e(\hat{p}) + e'(\hat{p}')$有相同的限制，所以它就是$p_1(TN)$。$Q_N$的公式给出最后一个等式。
:::

该证明不需要$W$或$W'$是连通的。

::: figure fig:exot-closed {fig=g9-exot-closed width=1.0}
封闭带边流形。(a) 两个紧8维流形$W$和$W'$若有相同的边界$M$，就给出闭光滑流形$N$。(b) 情形$M \cong S^7$，其中$W' = D^8$。对$W = W_{2,-1}$，这个流形将有$45\sigma + p_1^2 = 81$，它不是$7$的倍数。所以它的边界不微分同胚于$S^7$。
:::

## 米尔诺不变量

::: theorem thm:exot-milnor-invariant (米尔诺不变量) {lean="none: it uses the signature theorem, which Mathlib does not have"}
设$M$为闭定向7维流形，其同调与$S^7$相同；设$M = \partial W$，其中$W$为紧定向8维流形。则
$$ \ell(M) = 2 p_1^2[W] - \sigma(W) \bmod 7 $$ {#eq:exot-invariant}
与$W$无关。它具有这些性质。

1. 如果$M$和$M'$在保持定向的映射下是微分同胚的，则$\ell(M) = \ell(M')$。
2. $\ell(-M) = -\ell(M)$ 和 $\ell(S^7) = 0$。
3. $\ell(M \# M') = \ell(M) + \ell(M')$.
:::

这个数$\ell(M) \in \mathbb{Z}/7$称为**米尔诺不变量**。

::: proof
设$M = \partial W$和$M' = \partial W'$，并设$g \colon M \to M'$是保持定向的微分同胚。我们用$g$把两个边界等同起来。由@lem:exot-signature-gluing得到的流形$N$是闭光滑流形。所以由@eq:exot-signature-theorem，数$45\sigma(N) + p_1^2[N]$能被$7$整除。把它乘以$2$。由于$90 \equiv -1$模$7$，我们得到
$$ 0 \equiv 2p_1^2[N] - \sigma(N) = \bigl( 2p_1^2[W] - \sigma(W) \bigr) - \bigl( 2p_1^2[W'] - \sigma(W') \bigr) \pmod 7 . $$ {#eq:exot-well-defined}
当$M = M'$且$g = \mathrm{id}$时，这说明了$\ell(M)$与$W$无关。对于一般的$g$，这就是第1部分。

*第二部分.* $-W$的边界是$-M$，且两个数都改变符号。球面$S^7$是$D^8$的边界，且$H^4(D^8) = 0$。

*第3部分。* 无边界分支$W$是闭流形，会对$\ell(M)$贡献$0$，所以可以把它去掉。设$W$和$W'$连通。@sec:hndl-order的边界连通和$V = W \natural W'$是$W \sqcup W'$加一个1-柄，并且$\partial V = M \# M'$。1-柄不改变$H^4$。因此，限制给出$H^4(V) \cong H^4(W) \oplus H^4(W')$，$p_1(TV)$变成$(p_1(TW), p_1(TW'))$。由@exr:hndl-boundary-sum可知，$V$的形式是$W$与$W'$的形式的正交和。因此两个数相加。
:::

为什么模$7$？方程@eq:exot-signature-theorem中有未知数$p_2$，它的系数为$7$。方程中其他所有数都能由$W$算出。

*每个$M$都围成某个东西吗？* 是的：有向7维流形的配边类群$\Omega_7$为$0$[@milnorstasheff1974]。因此，对于每个与$S^7$同调的闭有向7维流形，$\ell$都有定义。本节不需要这一点，因为我们的流形带有$W$。我们只在@sec:exot-group中用它一次。

## 不是球面的7维球面

::: theorem thm:exot-seven-spheres (米尔诺的奇异球面) {lean="none: Mathlib has no example of an exotic sphere"}
设$k$为奇数，$h = (1 + k)/2$和$j = (1 - k)/2$。将$M_{h,j}$定向为$W_{h,j}$的边界，其方向使得$\sigma(W_{h,j}) = 1$成立。则
$$ \ell(M_{h,j}) = k^2 - 1 \bmod 7 . $$ {#eq:exot-value}
若$k^2 \not\equiv 1$模$7$不成立，则$M_{h,j}$是一个奇异球面：它与$S^7$同胚，但与$S^7$不微分同胚。
:::

::: proof
设$W = W_{h,j}$，令$s \colon S^4 \to W$为零截面。它是一个同伦等价。因此$H^4(W) = \mathbb{Z}x$，其中$s^*x$是@prop:exot-p1-bundle的生成元$\iota$。

*符号差。* 设$\hat{x} = J^{-1}(x)$。由@prop:hndl-radical，形式$Q_W$在$H^4(W, M) = \mathbb{Z}\hat{x}$上是单模的。所以$Q_W(\hat{x}, \hat{x}) = \pm 1$。我们选择$W$的定向，使这个数为$1$。那么$\sigma(W) = 1$。

*类。* 沿零截面，$TW$是$TS^4$与法丛的和，而法丛是$E_{h,j}$。由@exr:vbd-tsn-sum，丛$TS^4 \oplus \varepsilon^1$是平凡的，所以$p_1(TS^4) = 0$。因此
$$ s^* p_1(TW) = p_1(TS^4) + p_1(E_{h,j}) = 2k \, \iota , \qquad p_1(TW) = 2k\,x , \qquad p_1^2[W] = 4k^2 . $$ {#eq:exot-p1-w}
现在有$\ell(M_{h,j}) = 8k^2 - 1 \equiv k^2 - 1$模$7$。

*结论。* 由@thm:exot-topological-sphere$M_{h,j}$同胚于$S^7$。存在从$M_{h,j}$到$S^7$的微分同胚。它保持或反转定向。在第一种情况下$\ell(M_{h,j}) = \ell(S^7) = 0$。在第二种情况下$-\ell(M_{h,j}) = 0$。两者均与$k^2 \not\equiv 1$矛盾。
:::

::: example ex:exot-first-sphere (这个数$81/7$)
设$h = 2$和$j = -1$。那么$k = 3$和$\ell(M_{2,-1}) = 8 \equiv 1$。我们不用一般定理，像在@fig:exot-closed的(b)部分那样单独看这种情形。我们有$\sigma(W) = 1$和$p_1^2[W] = 4 \cdot 9 = 36$。设$M_{2,-1}$与$S^7$微分同胚。那么我们用圆盘$D^8$把$W$封成一个光滑流形$N$。它的定向与$W$的定向相同。圆盘对$H^4$没有贡献。所以$\sigma(N) = 1$，$p_1^2[N] = 36$，以及
$$ p_2[N] = \frac{45 \cdot 1 + 36}{7} = \frac{81}{7} . $$ {#eq:exot-eighty-one}
这不是整数。所以圆盘装不进去。

对于$h = 1$，同样的计算给出$p_2 = (45 + 4)/7 = 7$，而这里圆盘能装入：$N$是四元数射影平面，有$\sigma = 1$，$p_1^2 = 4$，$p_2 = 7$，如@eq:cobd-hp2所示。
:::

如果用一个同胚将盘粘合在一起，那么$N$仍是一个闭的拓扑流形。计算表明$N$没有与$W$上的结构相一致的光滑结构。

*哪些值会出现？* 当$k \equiv 0, \pm 1, \pm 2, \pm 3$时，$k$的平方模$7$为$0$，$1$，$4$或$2$。所以
$$ k^2 - 1 \bmod 7 \in \{ 6, 0, 3, 1 \} \quad \text{for} \quad k \equiv 0, \ \pm 1, \ \pm 2, \ \pm 3 . $$ {#eq:exot-values}
当$k$为奇数时，四个值都会出现，因为$k$和$k + 7$奇偶性不同。所以$M_{h,j}$中至少有三个作为有向流形互不相同的奇异球面。值$1$和$6 = -1$可以属于同一个流形的两个相反的定向。所以不计定向时，数$\ell$只能区分出两个。若$\ell(M) = 0$，我们就什么也不知道：这个数不足以识别标准球面。更精细的数在@sec:exot-table中。

::: check chk:exot-invariant
1. $M_{3,-2}$是否是奇异的？$M_{4,-3}$是否是奇异的？
2. 在@thm:exot-milnor-invariant的证明中，我们何时使用了光滑微分同胚$g$的光滑性？
3. 取相反定向的流形$W_{h,j}$有$\sigma = -1$。根据定义计算$\ell(-M_{2,-1})$。
4. 为什么$p_1^2[W]$需要对$W$的边界加条件？
:::
