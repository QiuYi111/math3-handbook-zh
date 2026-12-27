---
title: 自对偶码与格雷森定理
---

本节中，$C$是一个长度为$n$的二元自对偶码，其所有码字的重量都能被4整除。例子有$\mathcal{G}_{24}$、扩展汉明码$[8, 4, 4]$（参数为$x^8 + 14x^4y^4 + y^8$），以及当素数$p \equiv 7 \pmod 8$满足@exr:cycc-qr-self-dual时，长度为$p + 1$的扩展二次剩余码。由@thm:lcod-dual-dimension可知，$n$是偶数，且$|C| = 2^{n/2}$。

::: proposition prop:macw-invariant (两个代换) {lean="none: the order 192 of the group of substitutions needs a list of its elements over the complex numbers; the proof is long"}
权重生成函数$W_C(x, y)$在变量代换下不变。
$$ \sigma \colon (x, y) \mapsto \Bigl( \frac{x + y}{\sqrt 2}, \frac{x - y}{\sqrt 2} \Bigr) , \qquad \tau \colon (x, y) \mapsto (x, iy) , $$ {#eq:macw-substitutions}
其中$i^2 = -1$。它们生成一个包含192个线性变换的群$G$。
:::

::: proof
恒等式给出 $W_C(x, y) = 2^{-n/2} W_C(x + y, x - y)$。由于 $W_C$是次数为 $n$的齐次式，这即是关于 $\sigma$的陈述。对于 $\tau$使用 $i^4 = 1$。

要计算$G$，观察其在$z = x/y$上的作用。它将$z$映射到$(z + 1)/(z - 1)$，并映射到$-iz$。这两个映射分别对六个值$0, \infty, 1, -1, i, -i$进行置换，也对三个配对$\{0, \infty\}$$\{1, -1\}$$\{i, -i\}$进行置换。一个映射$z \mapsto (az + b)/(cz + d)$由$\infty$、0 和 1 的像所确定。对于$\infty$，有6种选择，然后0映射到其配对，1还有4种选择。因此最多存在24个映射。这些映射将六个值全部归入一个轨道，且$z \mapsto -iz$的四个幂保持$\infty$不变。由@thm:pol-orbit-stabilizer可知，至少有$6 \cdot 4 = 24$个映射。

$G$中的两个元素给出同一映射，当且仅当它们相差一个数量因子$c$。$\sigma$和$\tau$的行列式分别为$-1$和$i$。因此$G$中的数量因子满足$(c^2)^4 = 1$，即$c^8 = 1$。按顺序$\sigma, \tau, \sigma, \tau, \sigma, \tau$的矩阵乘积为
$$ \left( \frac{1}{\sqrt 2} \begin{pmatrix} 1 & 1 \\ 1 & -1 \end{pmatrix} \begin{pmatrix} 1 & 0 \\ 0 & i \end{pmatrix} \right)^{3} = \zeta I , \qquad \zeta = \frac{1 + i}{\sqrt 2} = e^{2\pi i/8} . $$ {#eq:macw-zeta}
所以所有8个标量都出现，且$|G| = 24 \cdot 8 = 192$。
:::

::: proposition prop:macw-doubly-even-length (长度能被8整除) {lean="none: rests on prop:macw-invariant"}
二元自对偶码若其所有码字的重量都能被4整除，则其长度能被8整除。
:::

::: proof
由@prop:macw-invariant和@eq:macw-zeta得$W_C(x, y) = W_C(\zeta x, \zeta y) = \zeta^n W_C(x, y)$。因为$W_C \ne 0$，所以$\zeta^n = 1$；而8整除$n$。
:::

下一个定理刻画在$G$作用下不变的多项式。我们不加证明地叙述它。

::: theorem thm:macw-gleason (格雷森定理) {lean="none: the ring of the invariants of this group is not in Mathlib; the proof is long"}
设$\varphi = x^8 + 14x^4y^4 + y^8$和$\xi = x^4y^4(x^4 - y^4)^4$。设$C$是长度为$n$的二元自对偶码，且所有码字的重量都能被4整除。则存在唯一一组整数$c_0, \dots, c_m$，满足$m = \lfloor n/24 \rfloor$、$c_0 = 1$，并且
$$ W_C(x, y) = \sum_{j=0}^{m} c_j \, \varphi^{n/8 - 3j} \, \xi^j . $$ {#eq:macw-gleason}
:::

这就是**格雷森关于重量枚举式的定理**（@gleason1971）。困难之处在于这些数$c_j$的存在性。一种证明用Molien公式统计每一阶的不变多项式，并说明$\varphi$与$\xi$的幂的乘积已经足够（@rainssloane2002）。其余部分很短：在$\varphi^{n/8-3j} \xi^j$中$y$的最低次幂是$y^{4j}$，系数为1。因此，作为整数的$A_0, A_4, \dots, A_{4m}$依次确定了$c_0, \dots, c_m$。

::: example ex:macw-golay (扩展戈莱码)
对于$n = 24$，定理给出$W = \varphi^3 + c_1 \xi$。$x^{20}y^4$的系数是$42 + c_1$，且$\mathcal{G}_{24}$中没有次数为4的项。所以$W = \varphi^3 - 42\xi$（@fig:macw-golay）。对于$y^8$，这给出$591 + 168 = 759$，而对于$y^{12}$，它给出$2828 - 252 = 2576$，如@prop:macw-golay-weights所示。
:::

::: figure fig:macw-golay {fig=d5-macw-golay width=1}
$\varphi^3$的系数、$-42\xi$的系数以及二者之和的系数。这个和就是$\mathcal{G}_{24}$的权枚举式。它们在权4和权20处相互抵消。三幅图的比例尺不同。
:::

## 最小距离

::: theorem thm:macw-mallows-sloane (马洛斯与索罗的界限) {lean="none: rests on thm:macw-gleason"}
设$C$为一个长度为$n$的二元自对偶码，其所有码字的权均为4的倍数。其最小距离满足
$$ d \le 4 \Bigl\lfloor \frac{n}{24} \Bigr\rfloor + 4 . $$ {#eq:macw-mallows}
:::

::: proof
设$N = n/8 = 3m + v$，其中$v \in \{0, 1, 2\}$，故$m = \lfloor n/24 \rfloor$。假设$d > 4m + 4$。那么$d \ge 4m + 8$。令$x = 1$，$y^4 = z$，并令$f = 1 + 14z + z^2$和$h = z(1 - z)^4/f^3$。由@thm:macw-gleason得$W_C = f^N \sum_{j \le m} c_j h^j$，由假设得$W_C = 1 + O(z^{m+2})$。这里$O(z^r)$是不含次数低于$z^r$项的幂级数。所以$f^{-N} = \sum_{j \le m} c_j h^j + O(z^{m+2})$。级数$h$从$z$开始，因此$z$中的每个幂级数都属于$h$，且$O(z^{m+2})$变为$O(h^{m+2})$。所以$f^{-N}$中$h^{m+1}$的系数为0。

我们计算这个系数。有$z = h \, \phi(z)$，其中$\phi(z) = f^3 (1 - z)^{-4}$。对幂级数$F(z)$中的每一$z$次幂应用@thm:lgi-lagrange-powers，可知当$r \ge 1$时，$F$中$h^r$的系数为$\frac{1}{r} [z^{r-1}] F'(z) \phi(z)^r$。取$F = f^{-N}$和$r = m + 1$。由$f' = 14 + 2z$和$-N - 1 + 3(m + 1) = 2 - v$，该系数为
$$ -\frac{N}{m + 1} \, [z^m] \, (14 + 2z) \, f^{2-v} \, (1 - z)^{-4m-4} . $$ {#eq:macw-extremal-count}
三个因式的所有系数均为非负数，因为$2 - v \ge 0$。前两个因式常数项的乘积，乘以第三个因式中$z^m$的系数，结果为正。所以这个数为负，矛盾。
:::

若$d = 4m + 4$，则该码称为极值码。在$W_C$中对该$A_{4m+4} z^{m+1}$项进行同样的计算，可知此时$A_{4m+4}$等于@eq:macw-extremal-count去掉符号后的数。对于$n = 24$，它是$\frac{3}{2} \cdot 506 = 759$。长度为48的扩展二次剩余码有$d = 12$，因此它是极值码，有17296个权为12的码字。

长度不超过64且能被8整除时，都存在极值码 [@rainssloane2002]。对于$n = 72$，界为16（@fig:macw-mallows）。是否存在具有$d = 16$的码尚不清楚，2026年12月的一篇预印本仍将此问题列为开放问题 [@baekkim2026]。

::: figure fig:macw-mallows {fig=d5-macw-mallows width=0.9}
界@eq:macw-mallows与已知的最大最小距离，对应长度$8, 16, \dots, 72$。它们直到$n = 64$都相同。
:::

::: check chk:macw-gleason
1. 该$[8, 4, 4]$码有$W = \varphi$。一个长度为16、所有码字的权都能被4整除的自对偶码，其权枚举式是什么？
2. 一个长度为32的二元自对偶码，其所有码字的权都能被4整除。由@thm:macw-mallows-sloane，$d$最大可以是多少？
3. 码$\{00, 11\}$是自对偶的。两种代换中，哪一种会改变它的权枚举式？
:::
