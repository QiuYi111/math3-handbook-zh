---
title: 用窗函数设计
---

截止滤波器的纹波来自抽头的突然截断。窗函数有帮助，就像第3章中窗函数有助于缓解记录突然截断的问题一样。

## 窗函数使响应变得模糊

::: proposition prop:fltr-window (滤波器响应与窗函数的乘积) {lean="none: the response of a windowed filter as a convolution on the circle needs the identification of l^2 signals with L^2 of the circle and a convolution there, which the Lean files do not develop"}
设 $h \in \ell^2$，设 $w$为一有限信号。滤波器 $g[n] = w[n]\, h[n]$的响应为
$$ \hat g(\omega) = \frac{1}{2\pi} \int_{-\pi}^{\pi} \hat h(\nu)\, \hat w(\omega - \nu)\, d\nu . $$ {#eq:fltr-window}
:::

新的响应是旧响应的圆周平均值，窗函数的变换作为权重。你证明公式@exr:fltr-window。

设$h$为截止频率为$\omega_c$的理想滤波器，且$w$关于$0$对称。则$\hat w$为实数，且@eq:fltr-window是$\frac{1}{2\pi} \hat w$在$\omega - \omega_c$到$\omega + \omega_c$区间上的积分。当$\omega$经过截止频率时，该区间的某一端越过$\hat w$的主瓣。因此，过渡带的宽度大约等于主瓣的宽度。边瓣导致两个带内的纹波。

矩形窗的旁瓣高，得到@ex:fltr-gibbs中的 21 dB。旁瓣低的窗函数产生小纹波和宽过渡带。抽头数越多，主瓣越窄。因此，我们先按衰减要求选择窗函数的形状，再按过渡带宽度确定抽头数。这就是**窗设计法**。

## 凯泽准则

凯泽窗有一个参数$\beta$，用于这一选择（@def:fftp-window）。对于$M + 1$个抽头，我们使用其对称形式
$$ w[n] = \frac{I_0\big( \beta \sqrt{1 - (\tfrac{2n}{M} - 1)^2} \big)}{I_0(\beta)} , \qquad 0 \le n \le M , $$ {#eq:fltr-kaiser-window}
这是第3章长度为$M$的窗函数，其中加入了$n = M$的值。

::: algorithm alg:fltr-kaiser (具有凯撒窗的低通滤波器)
**输入：**两个频带的边界$\omega_p < \omega_s$，以及两个频带的分贝衰减$\alpha \ge 21$。

1. $\Delta\omega \leftarrow \omega_s - \omega_p$ 和 $\omega_c \leftarrow \frac12 (\omega_p + \omega_s)$
2. $\beta \leftarrow 0.1102\, (\alpha - 8.7)$若 $\alpha > 50$。对于 $\alpha \le 50$，$\beta \leftarrow 0.5842\, (\alpha - 21)^{0.4} + 0.07886\, (\alpha - 21)$
3. $M \leftarrow \big\lceil \frac{\alpha - 8}{2.285\, \Delta\omega} \big\rceil$；若需类型 I 且 $M$为奇数，则加上 $1$
4. 对于$n = 0, \dots, M$：$h[n] \leftarrow w[n]\, \frac{\sin \omega_c (n - M/2)}{\pi (n - M/2)}$，以$w$来自@eq:fltr-kaiser-window，并在$n = \frac M2$处有因子$\frac{\omega_c}{\pi}$。

**输出：** 抽头 $h[0], \dots, h[M]$。
:::

第2步和第3步中的两个公式不是定理。J. F. Kaiser 将它们拟合到许多计算设计中[@oppenheimschafer2010, 第7章]。该程序是`examples/C6/filters/kaiser.go`。

::: example ex:fltr-kaiser (衰减 60 分贝)
我们希望通带上至$0.45\pi$，阻带从$0.55\pi$开始，两个频带内的误差均不超过$\delta = 0.001$。本章余下部分都采用这一指标。这里$\alpha = 60$，$\Delta\omega = 0.1\pi$。该规则给出$\beta = 0.1102 \cdot 51.3 = 5.65326$和$M = \lceil 52/0.71785 \rceil = \lceil 72.44 \rceil = 73$，因此共需 74 个抽头。

这个滤波器属于类型 II，其测得的衰减为 $59.26$ dB。下一个奇数是 75。在相同的 $\beta$ 条件下，衰减为 $59.62$ dB（@fig:fltr-kaiser）。该规则接近但不精确。在 $\beta = 5.777$ 的情况下，$61.1$ dB、75 个抽头的形状达到 $60.60$ dB。
:::

::: figure fig:fltr-kaiser {fig=c6-fltr-kaiser width=1}
75个抽头的设计及$\beta = 5.65326$。（a）窗函数。（b）以分贝为单位的增益（实线），以及未加窗的理想滤波器截取75个抽头的增益（虚线）。细线位于$-59.62$分贝。
:::

::: example ex:fltr-telephone (嗡鸣声与人声)
去嗡鸣声的低通滤波器具有$\Delta\omega = 0.05\pi$和截止频率$0.05\pi$，即 200 Hz。它的高通配对滤波器$S^{M/2} \delta - h$保留人声。对于$\alpha = 40$，该规则给出$\beta = 3.395$和$M = 90$，因此共需 91 个抽头。测得的衰减只有$37.5$ dB。这里理想响应在$\pm\omega_c$处的两个跃变彼此靠近，它们的纹波相互叠加。

因此我们要求 43 分贝。该规则给出$\beta = 3.746$和 99 个抽头，两个频带内的测量误差至多为$0.0096$。输出延迟$49$个样本，即$6.1$毫秒。
:::

该方法并不保证误差尽可能小。接下来两节从误差出发。

::: check chk:fltr-window
1. 仅截取到$\lvert n \rvert \le K$的滤波器，对应的是哪个窗函数$w$？@eq:fltr-window对它说明了什么？
2. 你将滤波器的抽头数加倍并保持$\beta$。过渡带和衰减会发生什么变化？
3. 计算 30 dB 和$\Delta\omega = 0.1\pi$时的$\beta$及抽头数。
:::
