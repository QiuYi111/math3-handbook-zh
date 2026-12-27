---
title: 指数函数与正弦函数的斜率
---

回到本章的问题：函数$y = 2^x$的图像在$(0, 1)$处有多陡？到横坐标$h$处点的割线斜率是$\frac{2^h - 1}{h}$。这里的代数运算无法约去$h$，所以我们先从两侧做表格。

| $h$ | 1 | 0.1 | 0.01 | 0.001 |
|---|---|---|---|---|
| $\frac{2^h - 1}{h}$ | 1 | 0.7177 | 0.6956 | 0.6934 |
| $\frac{2^{-h} - 1}{-h}$ | 0.5 | 0.6697 | 0.6908 | 0.6929 |

从右侧取的斜率逐渐下降，从左侧取的斜率逐渐上升，两者都稳定在$0.693$附近。在 S18 中，由@prop:logd-slope证明了用一组弦线可以得到数$\ln 2 = 0.693\,147\ldots$。为了证明任意步长数列都能得到它，我们先处理底数$e$。

## 以 e 为底的 x 次方的斜率

S18中@prop:enum-chord的弦来自两行$\left(1 + \frac1k\right)^k$和$\left(1 + \frac1k\right)^{k+1}$，它们趋向于$e$，通过@prop:sql-e-limit。它们给出了步骤$h = \frac1k$的界限$1 < \frac{e^h - 1}{h} < \frac{1}{1 - h}$。其他步骤位于这两者之间。

::: lemma lem:sec-exp-bounds (e 的 x 次方的弦的界)
设$0 < |h| \le \frac12$，并设$k$是满足$k \le \frac{1}{|h|} < k + 1$的整数。则$k \ge 2$，并且
$$ \frac{k - 1}{k + 1} < \frac{e^h - 1}{h} < \frac{k + 1}{k - 1}. $$
:::

::: proof
由于$\frac{1}{|h|} \ge 2$，我们有$k \ge 2$，且$\frac{1}{k + 1} < |h| \le \frac1k$。先设$h > 0$。由序的规则@prop:rexp-order-real，得$e^{1/(k+1)} < e^h \le e^{1/k}$。对步长$\frac{1}{k + 1}$和$\frac1k$应用@prop:enum-chord，得
$$ 1 + \frac{1}{k + 1} < e^h < \frac{1}{1 - \frac1k} = \frac{k}{k - 1}, \qquad \text{so} \qquad \frac{1}{k + 1} < e^h - 1 < \frac{1}{k - 1}. $$
除以$h$，并使用$k \le \frac1h < k + 1$：商介于$\frac{k}{k + 1}$与$\frac{k + 1}{k - 1}$之间，且$\frac{k}{k + 1} > \frac{k - 1}{k + 1}$。

现在令 $h = -u$与$u > 0$。然后
$$ \frac{e^{-u} - 1}{-u} = \frac{1 - e^{-u}}{u} = e^{-u} \cdot \frac{e^u - 1}{u}. $$
第一个情形得到$\frac{k}{k + 1} < \frac{e^u - 1}{u} < \frac{k + 1}{k - 1}$和$1 < e^u < \frac{k}{k - 1}$，所以$\frac{k - 1}{k} < e^{-u} < 1$。将两个界限相乘：下方为$\frac{k - 1}{k} \cdot \frac{k}{k + 1} = \frac{k - 1}{k + 1}$，上方为$\frac{k + 1}{k - 1}$。
:::

::: theorem thm:sec-exp (e 的 x 次方的斜率)
$y = e^x$ 在点 $(a, e^a)$ 处的斜率为 $e^a$。特别地，它在点 $(0, 1)$ 处的斜率为 1。
:::

::: proof
首先令$a = 0$，并令$h_n \ne 0$与$h_n \to 0$。从某个下标开始，有$|h_n| \le \frac12$。令$k_n$为@lem:sec-exp-bounds的整数部分。则$k_n + 1 > \frac{1}{|h_n|}$，且由@prop:sql-reciprocal得$\frac{1}{|h_n|} \to \infty$，所以$k_n \to \infty$。该引理的界限是
$$ \frac{k_n - 1}{k_n + 1} = 1 - \frac{2}{k_n + 1} \qquad \text{and} \qquad \frac{k_n + 1}{k_n - 1} = 1 + \frac{2}{k_n - 1}, $$
且两者都趋近于 1。夹逼 @thm:sql-squeeze 得 $\frac{e^{h_n} - 1}{h_n} \to 1$。

对于任何 $a$，幂的运算法则给出 $e^{a + h} - e^a = e^a\left(e^h - 1\right)$。因此，点 $a$处的割线斜率是点 0 处割线斜率的 $e^a$倍，并依倍数法则趋近于 $e^a \cdot 1$。
:::

所以函数$e^x$在每一点上的斜率等于其高度。其他底数随后出现，自然对数便是其中之一。

::: corollary cor:sec-base (b到x的斜率)
设 $b > 0$。函数 $y = b^x$在点 $(a, b^a)$处的斜率为 $(\ln b)\, b^a$。对于 $b = 2$，在点 $(0, 1)$处的斜率为 $\ln 2 = 0.693\,147\ldots$
:::

::: proof
设 $c = \ln b$，所以 $b = e^c$ 和 $b^x = e^{cx}$。若 $c = 0$，则 $b = 1$，该函数为常数，其斜率为 $0 = (\ln 1) \cdot 1$。设 $c \ne 0$，且设 $h_n \ne 0$ 满足 $h_n \to 0$。令 $u_n = c h_n$，它非零且趋近于 0。则
$$ \frac{b^{h_n} - 1}{h_n} = c \cdot \frac{e^{u_n} - 1}{u_n} \to c \cdot 1 = c $$
由@thm:sec-exp可知。在点$a$处，因子$b^a$的出现如同定理证明中所示。
:::

这回答了本章开头的问题。函数$2^x$在$(0, 1)$处的斜率是$\ln 2 \approx 0.693$，其该点的切线是$y = 1 + 0.693\,147\ldots \cdot x$。图@fig:sec-exp-slopes绘制了三个指数函数的割线斜率随步长的变化情况。每条曲线在$h = 0$处有一个空缺，空缺的高度即为斜率：$\ln 2$、1 和$\ln 3$。

::: figure fig:sec-exp-slopes {fig=s24-sec-exp-slopes width=0.8}
割线斜率在$\frac{b^h - 1}{h}$处以$(0, 1)$对步长$h$变化，适用于$b = 2$、$e$和$3$。每条曲线在$h = 0$处有一个空缺，高度分别为$\ln 2 = 0.693$、$1$和$\ln 3 = 1.099$。
:::

## 正弦的斜率

在0处的正弦，其割线斜率为$\frac{\sin h - 0}{h} = \frac{\sin h}{h}$，是@thm:nfo-sinc的商。在0处的余弦，其值为$\frac{\cos h - 1}{h}$。

::: lemma lem:sec-sin-zero (0 处的正弦和余弦值)
设 $h_n \ne 0$ 与 $h_n \to 0$。则 $\frac{\sin h_n}{h_n} \to 1$ 和 $\frac{\cos h_n - 1}{h_n} \to 0$。
:::

::: proof
从某个索引开始，$|h_n| < \frac{\pi}{2}$，且@thm:nfo-sinc得出$\cos h_n < \frac{\sin h_n}{h_n} < 1$。由@prop:sql-inside、$\cos h_n \to \cos 0 = 1$，并利用夹逼法得到第一个极限。对于第二个极限，利用倍角公式$\cos 2v = 1 - 2\sin^2 v$与$v = \frac{h}{2}$得出
$$ \frac{\cos h - 1}{h} = \frac{-2\sin^2 \frac{h}{2}}{h} = -\sin\frac{h}{2} \cdot \frac{\sin \frac{h}{2}}{\frac{h}{2}}. $$
由$h = h_n$，第一个因子趋于$\sin 0 = 0$，方式为@prop:sql-inside。第二个因子由第一部分得出，趋于1，使用步骤$\frac{h_n}{2} \to 0$。乘积趋于0。
:::

::: theorem thm:sec-sin (正弦与余弦的导数)
在$x = a$处，$y = \sin x$的图像斜率为$\cos a$，$y = \cos x$的图像斜率为$-\sin a$。
:::

::: proof
由加法公式得，$\sin(a + h) = \sin a \cos h + \cos a \sin h$。所以
$$ \frac{\sin(a + h) - \sin a}{h} = \sin a \cdot \frac{\cos h - 1}{h} + \cos a \cdot \frac{\sin h}{h}. $$
步骤$h_n \to 0$、@lem:sec-sin-zero和@thm:sql-rules得出极限$\sin a \cdot 0 + \cos a \cdot 1 = \cos a$。同样地，$\cos(a + h) = \cos a \cos h - \sin a \sin h$也给出
$$ \frac{\cos(a + h) - \cos a}{h} = \cos a \cdot \frac{\cos h - 1}{h} - \sin a \cdot \frac{\sin h}{h} \to -\sin a. $$
:::

@fig:sec-sin-slopes展示了正弦函数在五个点处的切线。在$0$和$2\pi$处，斜率为$\cos 0 = 1$，且在原点附近切线为直线$y = x$。在$\frac{\pi}{2}$和$\frac{3\pi}{2}$处，斜率为0，而在$\pi$处斜率为$-1$。

::: figure fig:sec-sin-slopes {fig=s24-sec-sin-slopes width=0.9}
$y = \sin x$的图像在$0 \le x \le 2\pi$处，于$x = 0$、$\frac{\pi}{2}$、$\pi$、$\frac{3\pi}{2}$和$2\pi$处有短切线。它们的斜率分别为$1$、$0$、$-1$、$0$和$1$，即在这些点处$\cos x$的值。
:::

::: pitfall pit:sec-degrees (正弦函数的斜率需要使用弧度制)
若$x$以度为单位，该函数在弧度制下为$\sin\left(\frac{\pi x}{180}\right)$，在0处的斜率为$\frac{\pi}{180} \approx 0.017\,45$，而非1。使用度制计算器得到$\frac{\sin 1^\circ}{1} = 0.017\,45$。优美结果$\sin \to \cos$和$\cos \to -\sin$仅在弧度制下成立，这也是为什么微积分以弧度制测量角度。
:::

::: check chk:sec-exp-sin
1. 求$y = e^x$在$x = 2$和$x = \ln 5$处的斜率。
2. 求$y = 3^x$在$(0, 1)$处的斜率，保留三位小数，以及求$y = \left(\frac12\right)^x$在$(0, 1)$处的斜率。
3. 求曲线$y = \sin x$在$(\pi, 0)$处的切线，以及曲线$y = \cos x$在$\left(\frac{\pi}{2}, 0\right)$处的切线。
4. 在$[0, 2\pi]$的哪些点上，$\cos x$的图像斜率为$-1$？
:::
