---
title: 移动窗口的框架
---

连续变换在平面的每个点上都使用原子$g_{x, \xi}$。我们只保留格点上的点。

::: definition def:tfrq-gabor (Gabor 系统)
设$g \in L^2(\mathbb{R})$和$a, b > 0$。由$g$生成的**Gabor系统**，步长为$a$和$b$，是指一族
$$ g_{na, mb}(t) = e^{2\pi i m b t} \, g(t - na) , \qquad n, m \in \mathbb{Z} . $$ {#eq:tfrq-gabor}
如果它是$L^2(\mathbb{R})$的框架，就称为**Gabor框架**。
:::

::: lean def:tfrq-gabor
:::

在时间-频率平面的每个面积为$ab$的单元格中有一个原子（@fig:tfrq-lattice）。当$ab < 1$时，原子很密集，我们预期会有冗余。Gabor本人的选择是$ab = 1$。

::: figure fig:tfrq-lattice {fig=c6-tfrq-lattice width=0.95}
高斯窗$g_\sigma$、$\sigma = \frac{1}{2\sqrt\pi}$下的Gabor系统的格点，以及每个原子的方框。左：$ab = \frac12$，方框有重叠。中：$ab = 1$。右：$ab = 2$。这里原子不构成框架。
:::

对于支撑有界的窗，我们可以精确计算框架算子。

::: theorem thm:tfrq-painless (短支撑的窗) {lean="none: the painless Gabor expansion needs the Fourier series of a function on an interval of length 1/b and Parseval on L^2 of the line, which Mathlib does not combine"}
设$a, b > 0$，设$g$有界可测，且在长度为$\frac1b$的区间外$g = 0$。令$G(t) = \sum_{n \in \mathbb{Z}} |g(t - na)|^2$。则对所有$f \in L^2(\mathbb{R})$
$$ \sum_{n, m \in \mathbb{Z}} |\langle g_{na, mb}, f \rangle|^2 = \frac1b \int_{\mathbb{R}} G(t) \, |f(t)|^2 \, dt . $$ {#eq:tfrq-painless}
这个Gabor系统是界为$A$、$B$的框架，当且仅当$bA \le G \le bB$几乎处处成立。此时$\Phi^* \Phi$是乘以$\frac1b G$的乘法算子，对偶框架是同一组步长下由$\tilde g = b \, \frac gG$生成的Gabor系统。
:::

::: proof
设$g = 0$在长度为$\frac1b$的区间$J$外成立，并固定$n$。函数$k_n(t) = \overline{g(t - na)} f(t)$属于$L^2(\mathbb{R})$，且在$J + na$外为$0$。由@thm:hilb-trig-complete，经过变量替换，函数$\sqrt b \, e^{2\pi i m b t}$、$m \in \mathbb{Z}$构成$L^2(J + na)$的一个完备正交归一系。因为$\langle g_{na, mb}, f \rangle = \int e^{-2\pi i m b t} k_n(t) \, dt$，由帕塞瓦尔恒等式（@thm:hilb-parseval）可得
$$ \sum_{m \in \mathbb{Z}} |\langle g_{na, mb}, f \rangle|^2 = \frac1b \int_{\mathbb{R}} |g(t - na)|^2 \, |f(t)|^2 \, dt . $$
$n$的和是@eq:tfrq-painless。

若$bA \le G \le bB$几乎处处成立，则框架不等式成立。反之，设该系统是框架，并设$E$是有界集，在其上$G < bA$。对$f = \mathbf{1}_E$，框架不等式给出$\int_E (G - bA) \, dt \ge 0$，所以$E$的测度为$0$。上界同理。

由@eq:tfrq-painless，$\langle f, \Phi^* \Phi f \rangle = \langle f, \frac1b G f \rangle$对所有$f$成立。在复希尔伯特空间上，满足这一性质的两个有界算子相等，这是由极化恒等式得到的。所以$(\Phi^* \Phi)^{-1}$是乘以$\frac bG$的乘法算子。因为$G$的周期是$a$，它把$g_{na, mb}$映到$e^{2\pi i m b t} \, b \, \frac{g(t - na)}{G(t - na)} = \tilde g_{na, mb}(t)$。
:::

因此，这样的框架是紧框架，当且仅当$G$是常数。这就是@sec:tfrq-discrete中当$v = w$时的重叠相加条件@eq:tfrq-cola。若$\inf G > 0$，我们可以强制做到这一点：窗$g_0 = \sqrt{\frac bG} \, g$满足$\sum_n |g_0(t - na)|^2 = b$，所以它的Gabor系统是紧框架，且$A = 1$。

::: example ex:tfrq-cosine-bump (一个来自余弦脉冲的紧框架)
令$g(t) = \cos \pi t$在$|t| \le \frac12$时成立，否则$g(t) = 0$。支撑长度为$1$，所以我们取$b = 1$。取$a = \frac12$时，两个平移后的窗几乎处处重叠，且
$$ G(t) = \cos^2 \pi t + \cos^2 \pi \big( t - \tfrac12 \big) = \cos^2 \pi t + \sin^2 \pi t = 1 \quad \text{for } 0 \le t \le \tfrac12 . $$
所以函数$e^{2\pi i m t} g(t - \frac n2)$构成紧框架，且$A = 1$。每个函数的平方范数为$\int \cos^2 \pi t \, dt = \frac12$。窗是连续的，具有$\hat g(\xi) = \frac{2 \cos \pi \xi}{\pi (1 - 4\xi^2)}$，且两个宽度都有限：$\Delta(g) = 0.1808$和$\Delta(\hat g) = \frac12$。它们的乘积$0.0904$接近界$\frac{1}{4\pi} = 0.0796$。代价是冗余：$ab = \frac12$，所以每个面积为$1$的单元格中有两个原子。
:::

::: proposition prop:tfrq-smooth-tight (光滑紧框架) {lean="none: the existence of a smooth window with compact support and a tight Gabor frame needs smooth partitions of unity for the sum of squares, which has no short proof from Mathlib"}
设$a, b > 0$，且$ab < 1$。存在一个无穷次可微的紧支撑窗$g$，其步长为$a$、$b$的Gabor系统是紧框架。
:::

::: proof
取一个无穷次可微的函数$h \ge 0$，它恰好在开区间$(0, \frac1b)$（@exr:tay-bump）上为正。因为$\frac1b > a$，每个$t$都落在某个区间$(na, na + \frac1b)$内。因此$G(t) = \sum_n h(t - na)^2$为正，并且它在每点附近都是有限个光滑函数之和。它的周期为$a$，且连续，所以$\inf G > 0$。窗$g = h/\sqrt G$是光滑的，且$\sum_n g(t - na)^2 = 1$。由@thm:tfrq-painless，它的Gabor系统是紧框架，且$A = \frac1b$。
:::

这样的窗属于$\mathcal{S}(\mathbb{R})$，所以它的两个宽度都有限。当$ab > 1$时，任何窗都不行：没有$ab > 1$的Gabor系统能成为$L^2(\mathbb{R})$的框架。对@thm:tfrq-painless中的窗，这一点立刻可见，因为长度为$\frac1b < a$的平移支撑会留下空隙，使那里$G = 0$。对于一般的窗，我们不加证明地陈述；参见@grochenig2001第7章。临界情况是$ab = 1$。

::: check chk:tfrq-gabor
1. 在@thm:tfrq-painless中，令$g = \mathbf{1}_{[0, 1/b)}$和$a = \frac{1}{3b}$。求$G$以及帧界。
2. 有多少个原子$g_{na, mb}$的中心位于尺寸为$2$s 乘$100$Hz 的盒子中，其中$a = 0.01$s，$b = 50$Hz？$ab$有多大？
3. 为何@thm:tfrq-painless不适用于高斯窗？
:::
