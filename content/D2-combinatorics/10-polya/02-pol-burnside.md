---
title: 伯恩赛德引理
---

D1通过数（转动，不变的词）这样的对数来计算项链数，第七章对环结构也做了同样的事。这种计数对任何群都成立。本节证明这一点，并计算任意颜色数的项链和手镯。

## 引理

对$g \in G$，设$\operatorname{fix}(g)$是满足$g \cdot y = y$的$y \in Y$的个数。

::: theorem thm:pol-burnside (伯恩赛德引理)
设置换群 $G$ 作用于有限集 $Y$。则轨道的个数是
$$ \frac{1}{\lvert G \rvert} \sum_{g \in G} \operatorname{fix}(g) . $$ {#eq:pol-burnside}
:::

::: proof
考虑所有满足$g \in G$、$y \in Y$和$g \cdot y = y$的配对$(g, y)$。对固定的$g$，有$\operatorname{fix}(g)$个这样的配对，所以配对总数为$\sum_g \operatorname{fix}(g)$。对固定的$y$，有$\lvert G_y \rvert$个这样的配对。由@thm:pol-orbit-stabilizer可知，$\lvert G_y \rvert = \lvert G \rvert / \lvert G \cdot y \rvert$。对一个轨道$O$上的全部点$y$求和：每一项是$\lvert G \rvert / \lvert O \rvert$，共有$\lvert O \rvert$项，所以这个轨道贡献$\lvert G \rvert$。因此，配对总数是$\lvert G \rvert$乘轨道数。
:::

::: lean thm:pol-burnside
:::

用这个引理的话来说，轨道的个数等于$G$中每个元素固定点个数的平均值。对于@fig:pol-necklace-orbits的项链，旋转$e$固定全部16个串；$\rho^2$固定4个串：$0000$、$0101$、$1010$和$1111$；$\rho$和$\rho^3$各自固定$0000$和$1111$。平均值是$(16 + 2 + 4 + 2)/4 = 6$。

在着色中，不动点的计算很简单。

::: lemma lem:pol-fixed-colourings (由排列保持的着色方案)
设$g$是$X$上的一个置换，有$c(g)$个循环，并设$K$是含$k$种颜色的集合。染色$f : X \to K$满足$g \cdot f = f$，当且仅当$f$在$g$的每个循环上都取同一个值。所以有$k^{c(g)}$种染色被$g$保持。
:::

::: proof
由@eq:pol-colouring-action可知，$g \cdot f = f$表示$f \circ g^{-1} = f$，这等同于$f \circ g = f$。因此，对每个$x$，都有$f(g(x)) = f(x)$，且$f$在$x, g(x), g^2(x), \dots$上取相同的值，即在$x$的循环中保持不变。反之，若一种染色在循环上为常数，则满足$f(g(x)) = f(x)$。一种在循环上为常数的染色，是为每个$c(g)$循环选择一种颜色。
:::

::: lean lem:pol-fixed-colourings
:::

因此，用$k$种颜色给$X$染色，并在$G$下视为相同，这样的染色数等于
$$ \frac{1}{\lvert G \rvert} \sum_{g \in G} k^{c(g)} . $$ {#eq:pol-colour-count}
对于立方体，绕竖直轴旋转$90$度时，其循环结构为$\{\text{top}\}$、$\{\text{bottom}\}$，以及4个侧面，因此它固定了$2^3 = 8$种使用两种颜色的64种染色方案。@sec:pol-cycle-index求出了所有24种旋转的循环结构，平均值为10。

## 项链

::: definition def:pol-necklace (项链)
含有$n$颗珠子、使用$k$种颜色的**项链**，是在循环群$C_n$作用下，用$k$种颜色给位置$\{0, 1, \dots, n - 1\}$染色的一个轨道。
:::

::: lean def:pol-necklace
:::

给各个位置染色，就是一个长度为$n$的词，所以项链就是转动下视为相同的词，与D1和第七章一样。转动$\rho^r$把$i$变到$i + r$，所以它经过$i$的循环是模$n$的集合$i + \{0, r, 2r, \dots\}$。@fig:pol-fixed-points画出了$n = 6$时的这些循环。

::: figure fig:pol-fixed-points {fig=d2-pol-fixed-points width=1.0}
一颗有6颗珠子的项链的位置共有6种轮换方式。在每个六边形中，箭头把$i$连到$i + r$，而$\rho^r$的每个循环都有自己的颜色。每个六边形下方标出了循环个数$\gcd(r, 6)$，以及被$\rho^r$固定的二进制词的个数$2^{\gcd(r, 6)}$。$64, 2, 4, 8, 4, 2$的平均值是$84/6 = 14$。
:::

::: theorem thm:pol-necklaces (计数项链）需要计算 `k^gcd(r,n`)` of colourings fixed by a rotation, which needs the cycles of rotations of `ZMod n`"}
拥有$n$颗珠子、使用$k$种颜色的项链数量是
$$ N_k(n) = \frac{1}{n} \sum_{d \mid n} \varphi(d) \, k^{n/d} . $$ {#eq:pol-necklaces}
:::

::: proof
设$0 \le r < n$和$g = \gcd(r, n)$，并有$\gcd(0, n) = n$。模$n$下$r$的倍数是$g$的倍数，因为$g$是$r$与$n$的组合$a r + b n$。因此，$\rho^r$到$i$的循环为$i + \{0, g, 2g, \dots\}$，共$n/g$个位置，且$\rho^r$有$g$个循环。由@lem:pol-fixed-colourings可知，它固定了$k^g$个词。

满足$\gcd(r, n) = n/d$的$r$恰好是那些满足$0 \le j < d$和$\gcd(j, d) = 1$的$r = (n/d) j$，共有$\varphi(d)$个。把@eq:pol-burnside中的项按$d$分组。
:::

对于$n = 6$和$k = 2$，公式给出$(2^6 + 2^3 + 2 \cdot 2^2 + 2 \cdot 2)/6 = 14$，如@fig:pol-fixed-points和@eq:smb-necklaces所示。具有$n$个珠子的项链与第九章中的本原项链有关。每个项链是长度为$d \mid n$的词$u^{n/d}$的轨道，其中$u$是本原的，依据@lem:mob-primitive。因此$N_k(n) = \sum_{d \mid n} M_k(d)$，其中$M_k$是@eq:mob-lyndon的计数。

该公式有一个数论推论。

::: corollary cor:pol-fermat (费马小定理)
设$p$为质数且$k \ge 1$。则$N_k(p) = (k^p - k)/p + k$，且$p$整除$k^p - k$。
:::

::: proof
$p$的约数是$1$和$p$，以及$\varphi(p) = p - 1$。所以$p \, N_k(p) = k^p + (p - 1) k$，这给出了公式。由于$N_k(p)$是整数，$p$整除$k^p - k$。
:::

::: lean cor:pol-fermat
:::

这个证明也计入了项链。那$k$个常量词在每一次轮换下都保持不变。对其余每个词来说，它的轨道长度整除$p$除以@thm:pol-orbit-stabilizer，且不为1。所以其余$k^p - k$个词分成了$p$个轨道。S. W. Golomb 在1956年发表了用项链证明费马小定理的方法。

## 手镯

一条穿在绳上的珠子项链也可以翻转。翻转后的项链读出的词是原词的反向。

::: definition def:pol-bracelet (手链)
用$n$颗珠子、$k$种颜色做的**手镯**，是在二面体群$D_n$作用下，对位置$\{0, 1, \dots, n - 1\}$用$k$种颜色着色得到的轨道。
:::

::: lean def:pol-bracelet
:::

每个手镯要么是一条项链，要么是两条互为镜像的项链的并集。@fig:pol-bracelets展示了最简单的二进制例子，它有6颗珠子。

::: figure fig:pol-bracelets {fig=d2-pol-bracelets width=0.85}
词$001011$和$001101$在不同的项链中：没有旋转能把一个变成另一个。但有一个反射可以做到，所以它们属于同一个手镯。右边的圆圈是左边圆圈关于虚线的镜像，每个词都从带颜色标记的珠子开始，按顺时针方向读。
:::

::: theorem thm:pol-bracelets (计数手镯) {lean="none: rests on necklaces and the reflections"}
用$n$颗珠子、$k$种颜色做的手镯的个数是
$$ \frac{1}{2} N_k(n) + \begin{cases} \tfrac{1}{2} k^{(n+1)/2} & n \text{ odd} , \\ \tfrac{1}{4} \bigl( k^{n/2} + k^{n/2 + 1} \bigr) & n \text{ even} . \end{cases} $$ {#eq:pol-bracelets}
:::

::: proof
兰兰的$n$次$D_n$得到求和式@eq:pol-burnside中的$n N_k(n)$个固定项，由@thm:pol-necklaces的证明可知。除以$\lvert D_n \rvert = 2n$，得$N_k(n)/2$。

反射$\tau_r$将$i$映射到$r - i$，且$\tau_r^2 = e$。因此，$\tau_r$的每个循环包含1个或2个位置，当$2i \equiv r \pmod{n}$时，$i$是固定点。当$n$为奇数时，此同余方程有唯一解，所以$\tau_r$有$1 + (n - 1)/2 = (n + 1)/2$个循环。当$n$为偶数时，若$r$为偶数，则有两个解，若$r$为奇数，则无解。因此，$n/2$个反射有$2 + (n - 2)/2 = n/2 + 1$个循环，其余$n/2$个有$n/2$个循环。应用@lem:pol-fixed-colourings，并除以$2n$。
:::

当$n = 6$和$k = 2$时，有$7 + (8 + 16)/4 = 13$个手镯。14条项链中失去了一对，就是@fig:pol-bracelets中的那一对。当$n \le 5$且只有两种颜色时，每条项链都是它自己的镜像，所以手镯就是项链。

::: check chk:pol-burnside
1. 计数用4颗珠子、3种颜色做的项链。
2. 计数用5颗珠子、2种颜色做的手镯，并与项链作比较。
3. 一条有12颗珠子的项链旋转8个位置，有多少个循环？在2种颜色下，它固定多少个词？
:::
