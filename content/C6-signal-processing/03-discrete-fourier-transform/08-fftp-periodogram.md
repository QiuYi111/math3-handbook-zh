---
title: 谱中的噪声
---

一段真实录音含有噪声，而噪声也有其频谱。它的频谱是什么样子？在什么情况下，频谱中的峰值代表一个音调？

::: definition def:fftp-periodogram (周期图)
设$x[0], \dots, x[N-1]$为一个实数记录，其变换为$X$。其**周期图**是列表
$$ I[k] = \frac{1}{N} \lvert X[k] \rvert^2 , \qquad 0 \le k \le \tfrac N2 . $$
它的$I[k]$是其纵坐标。
:::

::: lean def:fftp-periodogram
:::

有了因子$\frac1N$，噪声的$I[k]$大小不依赖于$N$。设$x[n]$为方差为$\sigma^2$的白噪声，则$\mathbb{E}\, \lvert X[k] \rvert^2 = \sum_{n, m} \mathbb{E}(x[n]\, x[m])\, e^{-2\pi i k(n - m)/N} = N\sigma^2$，因为只有$n = m$的项保留下来。因此在每个频点处$\mathbb{E}\, I[k] = \sigma^2$。要得到$I[k]$的分布，仅有方差还不够。我们采用高斯白噪声：$x[n]$相互独立，服从$\mathcal{N}(0, \sigma^2)$分布。

::: lemma lem:fftp-rotation (旋转的法向量)
设$Z = (Z_1, \dots, Z_N)$的各个元素是相互独立的标准正态随机变量，且$Q$是正交矩阵$N \times N$。则$QZ$的各个元素仍然是相互独立的标准正态随机变量。
:::

::: lean lem:fftp-rotation
:::

你将在@exr:fftp-rotation中证明这一点。原因是联合密度仅依赖于到原点的距离。

::: theorem thm:fftp-periodogram (高斯白噪声的周期图) {lean="none: the independence and the exponential laws of the periodogram ordinates need the rotation of a Gaussian vector and the chi-squared law with two degrees, which Mathlib does not combine"}
设$N$为偶数，且$x[0], \dots, x[N-1]$相互独立，服从$\mathcal{N}(0, \sigma^2)$，其中$\sigma > 0$。则

(a) $\frac N2 + 1$个纵坐标$I[0], \dots, I[\frac N2]$相互独立；

(b) 当$0 < k < \frac N2$时，纵坐标$I[k]$服从均值为$\sigma^2$的指数分布，因此当$s \ge 0$时$\mathbb{P}(I[k] > s\sigma^2) = e^{-s}$，其方差为$\sigma^4$；

(c) $I[0]$和$I[\frac N2]$服从$\sigma^2 Y$的分布，其中$Y$服从$\chi^2(1)$。均值为$\sigma^2$，方差为$2\sigma^4$。
:::

::: proof
向量$e^{2\pi i jk/N}$（$0 \le k < N$）在$\mathbb{C}^N$中正交，其平方范数为$N$（@prop:cip-dft-unitary）。取实部和虚部。这$N$个实向量的分量为
$$ \tfrac{1}{\sqrt N} , \quad \tfrac{(-1)^n}{\sqrt N} , \quad \sqrt{\tfrac 2N} \cos \tfrac{2\pi kn}{N} , \quad \sqrt{\tfrac 2N} \sin \tfrac{2\pi kn}{N} \qquad \big( 0 < k < \tfrac N2 \big) $$ {#eq:fftp-real-basis}
是$\mathbb{R}^N$的正交归一基。例如，对于指数向量，$e_k$时，$\cos$为$\frac12 (e_k + e_{N-k})$，其平方范数为$\frac14 (N + N) = \frac N2$。列表中不同$k$的向量使用不同的指数函数，因此它们是正交的。对于相同$k$的余弦和正弦，使用$(e_k + e_{N-k}) \perp (e_k - e_{N-k})$。

设矩阵$Q$的各行是这些向量，且记$Z = \frac1\sigma Qx$。由@lem:fftp-rotation可知，$Z$的各元素相互独立，且服从标准正态分布。按@eq:fftp-real-basis的顺序将它们记为$A_0$、$A_{N/2}$、$A_k$和$B_k$。则$X[0] = \sigma \sqrt N A_0$、$X[\frac N2] = \sigma \sqrt N A_{N/2}$和$X[k] = \sigma \sqrt{\frac N2}\, (A_k - i B_k)$。所以
$$ I[0] = \sigma^2 A_0^2 , \qquad I[\tfrac N2] = \sigma^2 A_{N/2}^2 , \qquad I[k] = \frac{\sigma^2}{2} \big( A_k^2 + B_k^2 \big) . $$ {#eq:fftp-ordinates}
不同的纵坐标使用$Z$中的不同元素；分属不同组独立变量的密度函数，其值相互独立（见@prop:jd-functions-independent及其证明后的附注）。这就得到（a）。和$A_k^2 + B_k^2$服从分布$\chi^2(2)$，即均值为2的指数分布（@def:cl-chi-squared）。它的一半均值为1。这就得到（b），其方差由@prop:cl-exponential-moments给出；以及（c），其中$\chi^2(1)$的均值为1，方差为2。
:::

数字$N$不在（b）的分布中出现。记录长16倍，纵坐标的个数也多16倍，而每个纵坐标的不确定度与原来相同：其标准差等于它的均值。更长的记录不会使噪声的频谱变得更平滑（@fig:fftp-periodogram）。

## 取平均

为了得到平滑的频谱，我们牺牲分辨率。把记录切成$K$段，每段长度为$N$，再取各段周期图的平均值。

::: proposition prop:fftp-averaging (分段的平均值) {lean="none: the mean and variance of an averaged periodogram need the laws of thm:fftp-periodogram, which the Lean files do not state"}
设$x[0], \dots, x[KN - 1]$独立同分布，都服从$\mathcal{N}(0, \sigma^2)$，且$N$为偶数。设$I_j$是段$x[jN], \dots, x[jN + N - 1]$的周期图，并记$P[k] = \frac1K \sum_{j=0}^{K-1} I_j[k]$。对$0 < k < \frac N2$，数$P[k]$的均值为$\sigma^2$，方差为$\frac{\sigma^4}{K}$，且$\frac{2K}{\sigma^2} P[k]$服从分布$\chi^2(2K)$。
:::

::: proof
各段没有共同的样本，所以由同一结论，$I_0[k], \dots, I_{K-1}[k]$相互独立，且由@thm:fftp-periodogram，每个的均值为$\sigma^2$，方差为$\sigma^4$。由@thm:variance-of-sum，和的方差为$K\sigma^4$；再乘上因子$\frac1K$，得到$\frac{\sigma^4}{K}$。由@eq:fftp-ordinates，$\frac{2K}{\sigma^2} P[k]$是$2K$个相互独立的标准正态变量的平方和。
:::

使用窗函数时，每段两端的样本几乎不起作用。因此，韦尔奇在1967年提出让各段相互重叠。**韦尔奇方法**是各重叠段周期图的平均值，其中每段都乘有一个窗函数。

::: algorithm alg:fftp-welch (韦尔奇方法)
输入：记录$x$，长度为$N$的窗$w$，步长$S$，其中$1 \le S \le N$。

1. $U \leftarrow \sum_n w[n]^2$，以及 $P[k] \leftarrow 0$ 对于 $0 \le k \le \frac N2$
2. 对每个$j = 0, 1, \dots, K - 1$，只要段$x[jS], \dots, x[jS + N - 1]$在记录内
3. | 令$X \leftarrow$ 为$w[n]\, x[jS + n]$的变换，$0 \le n < N$
4. | $P[k] \leftarrow P[k] + \lvert X[k] \rvert^2$
5. 返回$\frac{P[k]}{KU}$
:::

```go file=examples/C6/fft/periodogram.go region=welch
N, K := len(w), 0.0
P := make([]float64, N/2+1)
for s := 0; s+N <= len(x); s += step {
    X := Mixed(complexes(Times(x[s:s+N], w), N))
    for k := range P {
        P[k] += real(X[k])*real(X[k]) + imag(X[k])*imag(X[k])
    }
    K++
}
for k := range P {
    P[k] /= K * dot(w, w)
}
return P
```

对于白噪声，除以$U$后，均值又变为$\sigma^2$（@exr:fftp-noise-bandwidth）。当$S = N$且用矩形窗时，结果为@prop:fftp-averaging。当$S < N$时，各段共享样本，纵坐标相互依赖，所以该命题不适用。对于汉宁窗且$S = \frac N2$时，这种依赖很弱。在我们用15个这样的段做的模拟中，远离频谱两端处方差约为$1.05 \cdot \frac{\sigma^4}{15}$。同一记录只有8个互不重叠的段。所以重叠几乎使方差减半。

::: figure fig:fftp-periodogram {fig=c6-fftp-periodogram width=1}
白噪声，$\sigma = 1$。左图：256个样本的周期图。中图：4096个样本的周期图，纵坐标更多，但散布并未减少。右图：从同一组4096个样本中取出16个互不重叠的段，每段256个样本，再取各段周期图的平均值。横轴是频率占采样率的比例。虚线是所有纵坐标的平均值$\sigma^2 = 1$。
:::

## 有纯音吗？

一个振幅为$A$的纯音，在第$k$个频段中，因$0 < k < \frac N2$而使$I[k]$的平均值升高$\frac{A^2 N}{4}$。这一项随$N$增大而增长，而噪声则不会。因此，记录时间越长，越有助于发现纯音。但峰值必须达到多高？单个纵坐标超过$3.00\, \sigma^2$的概率为$0.05$。在511个纵坐标中，有些几乎必然会超过该值，所以我们必须考察其中的最大值。

::: proposition prop:fftp-largest-ordinate (最大的纵坐标) {lean="none: the law of the largest ordinate needs the independence and the exponential laws of thm:fftp-periodogram, which the Lean files do not state"}
设$x$如@thm:fftp-periodogram中所述，令$m = \frac N2 - 1 \ge 1$，并设$\sigma^2$已知。对$s \ge 0$，
$$ \mathbb{P}\Big( \max_{0 < k < N/2} I[k] > s \sigma^2 \Big) = 1 - (1 - e^{-s})^m . $$ {#eq:fftp-largest}
这个概率是$\alpha \in (0, 1)$对于$s = s_\alpha = -\log\big( 1 - (1 - \alpha)^{1/m} \big)$。
:::

你将在@exr:fftp-largest-ordinate中证明这一点。当$N = 1024$时，有$m = 511$；当$\alpha = 0.05$时，$s_\alpha = 9.207$，而当$\alpha = 0.01$时，$10.84$。数$s_\alpha$只随$\log m$增长。

这给出一个检验方法。查看$0$到$\frac N2$之间的各频点，若最大的纵坐标超过$s_\alpha \sigma^2$，就报告有纯音。若记录是方差为$\sigma^2$的噪声，则这种误报的概率为$\alpha$。方差必须已知，例如来自一段没有纯音的长期记录。若用同样的这些纵坐标来估计它，就需要另一条分布律，这是费歇尔在1929年发现的[@fisher1929]。

::: example ex:fftp-hidden-tone (噪声中的纯音)
我们取$N = 1024$个噪声值，$\sigma = 1$。最大纵坐标是$6.62$，位于第52个频点。它低于$9.207$，所以我们什么也不报告。

现在我们加入440 Hz、振幅为$A = 0.3$的纯音。在样本的图上你看不到它：它的平均功率$\frac{A^2}{2} = 0.045$比噪声的功率1低13.5 dB。最大的纵坐标现在是$21.34$，位于第56个频点。由@eq:fftp-largest，噪声达到这个高度的概率为$2.8 \cdot 10^{-7}$。第二大的纵坐标是$6.03$。从对称性可知纯音的这一部分：$\frac{A^2 N}{4} \cdot 0.840^2 = 16.26$。

这个检验有两类错误。在种子1到8中，种子4的噪声没有纯音，却有纵坐标$9.47$，这是误报。种子6的记录有纯音，却只达到$9.02$，我们漏掉了这个纯音。
:::

如果噪声不是白噪声，$I[k]$的均值会随频率变化，因此对所有频段使用同一水平是错误的。第四章将对此进行讨论。

::: check chk:fftp-periodogram
1. 一段噪声记录有2048个样本。把它切成8个互不重叠的段。当$\sigma = 1$时，$P[k]$的均值和标准差是多少？$0$和折叠频率之间还剩多少个频点？
2. 有人在第100栏发现一个纵坐标值为$5\sigma^2$，共有511个纵坐标值。该值出现在此栏的概率是多少？最大值达到如此高度的概率是多少？
3. 为什么$0$和$\frac N2$两个频点不能用在@eq:fftp-largest中？
:::
