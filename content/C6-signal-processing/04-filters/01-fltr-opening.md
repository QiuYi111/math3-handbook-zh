---
title: 滤波器必须完成的工作
---

通话记录每秒有8000个采样点。频率为$f$Hz的单音，其角频率为$\omega = \frac{2\pi f}{8000}$，所以语音占据从$0.075\pi$到$0.85\pi$的区间。嗡鸣声位于$0.0125\pi$和$0.025\pi$。

差分滤波器$h = (1, -1)$在$0 \le \omega \le \pi$处具有增益$\lvert 1 - e^{-i\omega} \rvert = 2 \sin \frac{\omega}{2}$。在50赫兹时为$0.039$，在300赫兹时为$0.235$，在3400赫兹时为$1.945$。嗡鸣声较弱，但声音的低频成分也较弱。

没有有限长度抽头的滤波器能在一段区间上具有$1$，在下一段区间上具有$0$：它的增益是连续的。因此我们提出更弱的要求。

::: definition def:fltr-specification (低通滤波器的规格)
设$0 < \omega_p < \omega_s < \pi$和$\delta_p, \delta_s > 0$。具有实脉冲响应$h \in \ell^1$的滤波器满足这一规格，若
$$ \big\lvert \lvert \hat h(\omega) \rvert - 1 \big\rvert \le \delta_p \ \text{ for } 0 \le \omega \le \omega_p , \qquad \lvert \hat h(\omega) \rvert \le \delta_s \ \text{ for } \omega_s \le \omega \le \pi . $$ {#eq:fltr-specification}
区间$[0, \omega_p]$是**通带**，$[\omega_s, \pi]$是[阻带]{.idx}，$(\omega_p, \omega_s)$是[过渡带]{.idx}。通过低频、阻止高频的滤波器称为**低通滤波器**。
:::

::: lean def:fltr-specification
:::

$h$为实数时，增益是偶函数，因此区间$[0, \pi]$已经说明了一切。在过渡带中我们不作任何要求（@fig:fltr-specification）。

一个高通滤波器的通带位于$\pi$，阻带位于$0$。一个带通滤波器的通带位于两个阻带之间。电话使用的滤波器是一个高通滤波器，其阻带为$[0, 0.025\pi]$，通带为$[0.075\pi, \pi]$，其过渡带宽为$0.05\pi$。

阻带中的误差通常用分贝表示。滤波器的[衰减]{.idx}定义为$-20 \log_{10} \delta_s$，其中$\delta_s$是可能的最小值。衰减 40 dB 相当于$100$倍。

当设计对两个频带同等对待时，我们称$-20 \log_{10} \delta$为衰减，其中$\delta$是两个误差中较大的那个。

::: example ex:fltr-average (三个平均与一个规格的对照)
设通带结束于$\omega_p = 0.1\pi$，阻带开始于$\omega_s = 0.6\pi$。三个邻点的平均增益为$\frac13 \lvert 1 + 2 \cos \omega \rvert$。在通带内，它的最大误差是$\frac23 (1 - \cos 0.1\pi) = 0.033$。在阻带内，增益在$0.6\pi$处为$0.127$，在$\frac{2\pi}{3}$处为$0$，在$\pi$处为$\frac13$。所以$\delta_s = \frac13$，衰减只有$9.5$ dB。

权重 $\frac14, \frac12, \frac14$ 的增益为 $\cos^2 \frac{\omega}{2}$。在通带中的误差为 $0.024$，在阻带起始点的误差为 $0.345$，即 $0.6\pi$。现在取三个权重的平均值，再应用这些权重。增益相乘，五个抽头 $\frac{1}{12} (1, 3, 4, 3, 1)$ 得到 $\delta_p = 0.056$ 和 $\delta_s = 0.044$，即 $27$ dB。
:::

对于给定的滤波器 taps 数量，误差可以小到什么程度？我们从没有误差的滤波器开始。

::: check chk:fltr-opening
1. 一段录音每秒有 44100 个样本。频率$\omega$为多少时，对应 1000 Hz 的音调？
2. 200 赫兹的音调位于电话滤波器的过渡带内。规格对此有何说明？
3. 滤波器满足$\delta_s = 0.01$的规格。你将其应用两次。你会得到怎样的衰减，以及$\delta_p$会发生什么变化？
:::
