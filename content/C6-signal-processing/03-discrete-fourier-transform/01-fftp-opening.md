---
title: 频谱的读取
---

开音的记录包含$N = 1024$个值$x[0], \dots, x[N-1]$，以每秒$F = 8000$次的采样率获取。离散傅里叶变换将它们转化为
$$ X[k] = \sum_{n=0}^{N-1} x[n]\, e^{-2\pi i kn/N} , \qquad k = 0, \dots, N - 1 . $$ {#eq:fftp-dft}
本卷中，变换前没有系数。@def:cip-dft的酉形式为$\frac{1}{\sqrt N} X$。逆变换为$x[n] = \frac1N \sum_k X[k]\, e^{2\pi i kn/N}$。

条目$X[k]$代表什么频率？波$e^{2\pi i kn/N}$在$N$个样本中完成$k$圈，即在$\frac NF$秒内。因此，它每秒有$\frac{kF}{N}$圈。

::: definition def:fftp-bin (频谱栏位)
以速率$F$取$N$个样本。**频率栏** $k$ 是@eq:fftp-dft的指标$k$连同频率$\frac{kF}{N}$。相邻两栏的距离是$\frac FN$。频率$\nu$在栏中的[位置]{.idx}是数$p = \frac{\nu N}{F}$，它不一定是整数。
:::

::: lean def:fftp-bin
:::

相差$F$的频率具有相同的样本（@prop:smpl-folding）。因此，区间$k > \frac N2$也代表负频率$\frac{(k - N)F}{N}$。下一个命题说明数$X[k]$从哪里来。对所有其他$n \in \mathbb{Z}$，令$x[n] = 0$，从而扩展该记录。这是[截断信号]{.idx}，由@eq:ltis-transform可知它的变换为$\hat x(\omega) = \sum_{n=0}^{N-1} x[n]\, e^{-in\omega}$。

::: proposition prop:fftp-bins (各栏是同一条曲线上的点）{lean="none: 本库只含（c 部分) on real records, not that the bins are samples of one curve"}
设$x[0], \dots, x[N-1]$为变换$X$由@eq:fftp-dft给出的记录，并设$\hat x$为截断信号的变换。

（a）当$k = 0, \dots, N - 1$时，$X[k] = \hat x\big( \frac{2\pi k}{N} \big)$。

（b）设$L \ge N$。把$x$补$L - N$个零后得到的变换$Y$满足$Y[k] = \hat x\big( \frac{2\pi k}{L} \big)$。

（c）如果$x$是实的，那么当$1 \le k \le N - 1$时$X[N - k] = \overline{X[k]}$。因此，各项$X[0], \dots, X[\lfloor N/2 \rfloor]$决定了所有其他项。
:::

证明是 @exr:fftp-bins。第（c）部分说明，用于实信号的程序仅打印从 $0$ 到 $\frac N2$ 的频谱栏，这些对应于频率从 $0$ 到折叠频率 $\frac F2$ 的范围。

在图@fig:fftp-bins中，各栏相距$7.8125$ Hz，440 Hz 的位置是$\frac{440 \cdot 1024}{8000} = 56.32$。最大的项在第 56 栏，它代表$437.5$ Hz。从这个项读出，振幅将是$\frac2N \lvert X[56] \rvert = 0.840$，而不是 1。曲线的峰顶落在两栏之间，我们只看到这些点。

## 更多点或更长的记录

由（b）部分可知，补零会算出同一条曲线上的更多点。补 3072 个零后，长度为 4096，各栏的间距缩小为原来的四分之一。现在最大的项在第 225 栏，它代表$439.45$ Hz。原来的值仍在，位于每第四栏。

补上更多点并不能分开曲线已经合并的音调。取两个音调 440 Hz 和 442 Hz，振幅都是 1，形如$\cos(2\pi \nu n/F)$。在 1024 个样本中，它们相隔$0.26$栏。曲线$\lvert \hat x \rvert$只有一个高峰，位于$441.0$ Hz，无论补多少零都不会出现第二个峰。长度为 4096 个样本的记录持续半秒，在那里两个音调相隔$1.02$栏。它的曲线有两个高峰，分别在$439.7$和$442.3$ Hz。

所以，记录的时长（以秒计）决定了我们能分开哪些音调。一般地，两个音调需要至少相距一栏或两栏，也就是在记录时间内相差一圈或两圈。

::: check chk:fftp-opening
1. 一个记录以每秒 48000 个样本的速率取了 2000 个样本。各栏相距多远？哪一栏最接近 440 Hz？
2. 一个长度为8的实数记录有$X[1] = 2 - i$和$X[3] = 4i$。你还知道哪些其他条目？
3. 你需要分离两个相差 1 Hz 的音调。根据上述规则，至少需要记录多长时间？更高的采样率有帮助吗？
:::
