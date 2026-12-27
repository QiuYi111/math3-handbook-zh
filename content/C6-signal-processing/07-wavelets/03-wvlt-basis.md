---
title: 小波
---

设$(V_j)$为多分辨率分析，尺度函数为$\varphi$，滤波器为$h$。两个尺度之间的细节构成空间
$$ W_j = \{ f \in V_{j + 1} : f \perp V_j \} , \qquad V_{j + 1} = V_j \oplus W_j . $$ {#eq:wvlt-details}
对 Haar 而言，函数$\psi = \mathbf{1}_{[0, 1/2)} - \mathbf{1}_{[1/2, 1)}$及其平移张成$W_0$。我们一般地寻找这样的函数。它属于$V_1$，因此也有一个滤波器。正确的做法是：把$h$反转，改变每隔一个的符号，再把结果移位：
$$ g[n] = (-1)^n \, \overline{h[1 - n]} , \qquad \psi(x) = \sqrt2 \sum_{n \in \mathbb{Z}} g[n] \, \varphi(2x - n) . $$ {#eq:wvlt-psi}
对 Haar 而言，这给出$g[0] = \frac{1}{\sqrt2}$和$g[1] = -\frac{1}{\sqrt2}$，所以$\psi$是 Haar 小波。设$m_1 = \frac{1}{\sqrt2} \hat g$。求和中取$l = 1 - n$时，
$$ m_1(\omega) = \frac{1}{\sqrt2} \sum_l (-1)^{1 - l} \, \overline{h[l]} \, e^{-i(1 - l)\omega} = -e^{-i\omega} \, \overline{m_0(\omega + \pi)} . $$ {#eq:wvlt-m1}
当$h$通过某一频率时，$g$会阻止它。因此$g$是一个高通滤波器。

::: lemma lem:wvlt-unitary (酉矩阵) {lean="none: the unitary matrix of the two filters needs their responses m_0 and m_1 as functions in L^2 of the circle with the conjugate mirror condition almost everywhere, which the Lean files do not develop"}
设$h$为共轭镜像滤波器。对几乎每一个$\omega$，矩阵
$$ M(\omega) = \begin{pmatrix} m_0(\omega) & m_0(\omega + \pi) \\ m_1(\omega) & m_1(\omega + \pi) \end{pmatrix} $$ {#eq:wvlt-matrix}
是幺正的。将一对$(a, d) \in \ell^2(\mathbb{Z}) \times \ell^2(\mathbb{Z})$映射到序列
$$ c[n] = \sum_k h[n - 2k] \, a[k] + \sum_k g[n - 2k] \, d[k] $$ {#eq:wvlt-synthesis}
是到$\ell^2(\mathbb{Z})$的幺正映射。
:::

::: proof
$M$的行具有范数$1$，依据@eq:wvlt-cmf和@eq:wvlt-m1。由@eq:wvlt-m1及周期$2\pi$，其乘积为
$$ m_0(\omega) \, \overline{m_1(\omega)} + m_0(\omega + \pi) \, \overline{m_1(\omega + \pi)} = -e^{i\omega} m_0(\omega) \, m_0(\omega + \pi) + e^{i\omega} m_0(\omega + \pi) \, m_0(\omega) = 0 . $$
所以$M(\omega)$是幺正的。对于有限序列$a$、$d$，@eq:wvlt-synthesis的变换是
$$ \tfrac{1}{\sqrt2} \, \hat c(\omega) = m_0(\omega) \, \hat a(2\omega) + m_1(\omega) \, \hat d(2\omega) . $$ {#eq:wvlt-synthesis-hat}
由于$\hat a(2\omega)$和$\hat d(2\omega)$具有周期$\pi$，因此在$\omega$和$\omega + \pi$处的值共同是
$$ \tfrac{1}{\sqrt2} \, \big( \hat c(\omega), \ \hat c(\omega + \pi) \big) = \big( \hat a(2\omega), \ \hat d(2\omega) \big) \, M(\omega) . $$ {#eq:wvlt-pair}
一个幺正矩阵保持行的范数，所以 $\frac12 |\hat c(\omega)|^2 + \frac12 |\hat c(\omega + \pi)|^2 = |\hat a(2\omega)|^2 + |\hat d(2\omega)|^2$。我们在 $[0, \pi]$ 上积分，并使用帕塞瓦尔恒等式：$\lVert c \rVert^2 = \lVert a \rVert^2 + \lVert d \rVert^2$。因此，该映射可扩展为所有配对上的等距映射，且 @eq:wvlt-pair 仍然成立。它是满射的：对于给定的 $c$，求解 @eq:wvlt-pair 并满足 $M(\omega)^{-1} = M(\omega)^*$。在 $\omega + \pi$ 处的解与在 $\omega$ 处的解相同，因为 @eq:wvlt-pair 左侧的两个分量和 $M$ 的两列互换位置。所以它由 $2\omega$ 的函数构成，且这些函数属于 $L^2$。
:::

::: theorem thm:wvlt-mallat-meyer (Mallat 与 Meyer；马拉特与梅耶尔并未出现在原文中，原文只给出了两个姓氏。) {lean="none: Mallat and Meyer's theorem needs a multiresolution analysis on L^2 of the line, which Mathlib does not have"}
设$(V_j)$为多分辨率分析，其尺度函数为$\varphi$，滤波器为$h$，函数$\psi$属于@eq:wvlt-psi。对每个$j$，函数$\psi_{j, k}$、$k \in \mathbb{Z}$构成$W_j$的正交归一基。所有函数$\psi_{j, k}$、$j, k \in \mathbb{Z}$共同构成$L^2(\mathbb{R})$的正交归一基。
:::

::: proof
由@eq:wvlt-refinement和@eq:wvlt-psi，将两者平移$k$，
$$ \varphi_{0, k} = \sum_n h[n - 2k] \, \varphi_{1, n} , \qquad \psi_{0, k} = \sum_n g[n - 2k] \, \varphi_{1, n} . $$ {#eq:wvlt-two-scale}
所以函数$\sum_k a[k] \varphi_{0, k} + \sum_k d[k] \psi_{0, k}$在$V_1$的正交归一基$\varphi_{1, n}$下的系数为$c[n]$中@eq:wvlt-synthesis的系数。由@prop:wvlt-refinement的第2部分，$h$是共轭镜像滤波器，所以由@lem:wvlt-unitary，映射$(a, d) \mapsto c$是幺正且满射的。幺正映射把正交归一基映为正交归一基。因此，$\varphi_{0, k}$与$\psi_{0, k}$合在一起是$V_1$的一个正交归一基。$\varphi_{0, k}$是$V_0$中的一个，因而$\psi_{0, k}$是$W_0$中的一个。幺正映射$f \mapsto 2^{j/2} f(2^j x)$把$V_0$、$V_1$和$W_0$分别映为$V_j$、$V_{j + 1}$和$W_j$，从而对每个$j$都得到了第一个结论。

对于$i < j$，空间$W_i$位于$V_{i + 1} \subseteq V_j$中，且$W_j$垂直于$V_j$。因此所有$\psi_{j, k}$都是正交归一的。为证明它们是完备的，设$f \in L^2(\mathbb{R})$和$J > 0$。由@eq:wvlt-details，
$$ P_J f - P_{-J} f = \sum_{j = -J}^{J - 1} \sum_k \langle \psi_{j, k}, f \rangle \, \psi_{j, k} . $$ {#eq:wvlt-telescope}
当$J \to \infty$时，$P_J f \to f$，因为空间在扩大，且它们的并是稠密的。右边在$L^2$中收敛，因为正交系中的系数是平方可和的。所以$P_{-J} f$也有极限。这个极限属于每一个空间$V_j$，因此是$0$。所以$f = \sum_{j, k} \langle \psi_{j, k}, f \rangle \, \psi_{j, k}$。
:::

**小波**是一个函数$\psi$，使得$\psi_{j, k}$是$L^2(\mathbb{R})$的一个正交归一基。由@thm:wvlt-mallat-meyer，每个多分辨率分析都会给出一个小波。对细尺度的求和是细节之和，就像平均值与差值那样：$P_{j + 1} f = P_j f + \sum_k \langle \psi_{j, k}, f \rangle \, \psi_{j, k}$。

::: example ex:wvlt-two-extremes (哈达玛与沙纳汉小波)
对于$\varphi = \operatorname{sinc}$，我们有$\hat\varphi = \mathbf{1}_{[-1/2, 1/2]}$，而@eq:wvlt-refinement-hat给出：$|\omega| < \frac\pi2$时$m_0(\omega) = 1$，$\frac\pi2 < |\omega| \le \pi$时$0$。所以由@eq:wvlt-m1
$$ \hat\psi(\xi) = m_1(\pi\xi) \, \hat\varphi\big( \tfrac\xi2 \big) = -e^{-i\pi\xi} \, \mathbf{1}_{\{1/2 < |\xi| \le 1\}}(\xi) , \qquad \psi(x) = \operatorname{sinc}(y) - 2 \operatorname{sinc}(2y) , \quad y = x - \tfrac12 . $$
Shannon 的$\psi_{j, k}$恰好占据倍频程$2^{j - 1} < |\xi| \le 2^j$，但它只按$\frac{1}{|x|}$的速率衰减。所以它的扩散是无限的。Haar 则相反：$\psi$支集在$[0, 1)$上，但$|\hat\psi(\xi)|$的大小为$\frac{1}{|\xi|}$，且$\Delta(\hat\psi) = \infty$。
:::

这与@sec:tfrq-balian-low中是同样的两个极端。在那里，Balian-Low 定理说，任何由平移和调制窗口构成的正交归一基都介于两者之间。对小波而言则没有这样的障碍。把$\hat\varphi$中的方框换成光滑函数后，Meyer 找到了一个属于 Schwartz 空间的正交小波$\psi$[@daubechies1992，第4章]。在@sec:wvlt-daubechies中我们将遇到紧支集的连续小波。

差异在于方框的形状（@fig:wvlt-tilings）。$\psi_{j, k}$的方框在频率$0$两侧宽度均为$2^{-j}$，高度均为$2^{j - 1}$。细尺度在短时间内看到高频，粗尺度在长时间内看到低频。这适合带有短促点击声和长时间缓慢部分的信号。长而持续的高频声则不适合。

::: figure fig:wvlt-tilings {fig=c6-wvlt-tilings width=0.95}
一个基向量描述时间（横向）与频率（纵向）平面中的哪一部分？左：单个样本，仅在时间上尖锐。中：Gabor 系统，方框大小相同。右：小波，频率加倍时方框宽度减半。所有方框面积相同。每个深色方框是一个基向量的例子。
:::

::: check chk:wvlt-basis
1. 对于滤波器$h[0], h[1], h[2], h[3]$，哪些$g[n]$非零？若$\varphi$在区间$[0, 3]$上，则$\psi$在哪个区间上？
2. 设$\hat\varphi$在$\hat\varphi(0) = 1$上连续，且$h$为有限值。为何$\int \psi = 0$成立？
3. Shannon 的$\psi_{3, k}$位于哪个倍频程？
:::
