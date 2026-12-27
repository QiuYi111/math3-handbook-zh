---
title: 练习
---

::: exercise exr:moivre-powers-basic {level=1}
用@thm:moivre-formula计算，并将结果表示为$a + bi$的形式。

(a) $\left(\cos\frac{\pi}{8} + i\sin\frac{\pi}{8}\right)^4$ (b) $(1 + \sqrt{3}\,i)^6$ (c) $(-2 + 2i)^4$
:::

::: exercise exr:moivre-negative-powers {level=1}
计算并以$a + bi$的形式表示。

(a) $(1 + i)^{-6}$ (b) $\left(\cos\frac{\pi}{9} + i\sin\frac{\pi}{9}\right)^{-3}$
:::

::: exercise exr:moivre-exp-convert {level=1}
请将(a)至(d)写成带主辐角的指数形式，将(e)和(f)写成$a + bi$的形式。

(a) $5$ (b) $-4$ (c) $3i$ (d) $\sqrt{3} - i$ (e) $2e^{-i\pi/3}$ (f) $\sqrt{2}\,e^{3\pi i/4}$
:::

::: exercise exr:moivre-exp-compute {level=1}
以指数形式计算，然后以形式 $a + bi$表示。

(a) $3e^{i\pi/4} \cdot 2e^{i\pi/12}$ (b) $\dfrac{8e^{i\pi/2}}{2e^{i\pi/6}}$ (c) $\left(2e^{i\pi/6}\right)^3$
:::

::: exercise exr:moivre-sin3-check {level=1}
检验@eq:moivre-cos3和@eq:moivre-sin3在$\theta = \pi/3$和$\theta = \pi/2$时是否成立。
:::

::: exercise exr:moivre-real-power {level=2}
（a）对于哪些正整数$n$，$(1 + \sqrt{3}\,i)^n$是实数？对于哪些正整数，它是正实数？

（b）对于哪些正整数$n$，$(1 + i)^n$是一个纯虚数$bi$，且满足$b \ne 0$？
:::

::: exercise exr:moivre-cos5 {level=2}
用@prop:moivre-triple的方法证明$\cos 5\theta = 16\cos^5\theta - 20\cos^3\theta + 5\cos\theta$。
:::

::: exercise exr:moivre-tan3 {level=2}
设 $t = \tan\theta$，且有 $\cos\theta \ne 0$ 和 $\cos 3\theta \ne 0$。证明
$$ \tan 3\theta = \frac{3t - t^3}{1 - 3t^2}. $$
当$\tan\theta = \frac{1}{2}$时，用公式求$\tan 3\theta$。
:::

::: exercise exr:moivre-sin-power {level=2}
使用@ex:moivre-cos-cubed的方法来证明

(a) $\sin^4\theta = \frac{1}{8}(\cos 4\theta - 4\cos 2\theta + 3)$;

(b) $\cos^5\theta = \frac{1}{16}(\cos 5\theta + 5\cos 3\theta + 10\cos\theta)$.
:::

::: exercise exr:moivre-sum-check {level=2}
(a) 直接计算 $\sin 0 + \sin\frac{\pi}{4} + \sin\frac{\pi}{2} + \sin\frac{3\pi}{4}$，然后用 @thm:moivre-cos-sum进行计算。

(b) 计算 $\sum_{k = 0}^{11} \cos\frac{k\pi}{6}$。
:::

::: exercise exr:moivre-cos-pi5 {level=2}
使用@cor:moivre-full-turn与$n = 5$以及规则$\cos(\pi - x) = -\cos x$来证明
$$ \cos\frac{\pi}{5} - \cos\frac{2\pi}{5} = \frac{1}{2}. $$
:::

::: exercise exr:moivre-exp-equal {level=2}
（a）找出$(-\pi, \pi]$中所有满足$e^{2i\theta} = e^{i\pi/3}$的$\theta$。

(b) 求出$[0, 2\pi)$中所有$\theta$满足$e^{4i\theta} = -1$。
:::

::: exercise exr:moivre-odd-cos-sum {level=3}
证明
$$ \cos\frac{\pi}{7} + \cos\frac{3\pi}{7} + \cos\frac{5\pi}{7} = \frac{1}{2}. $$
:::

::: exercise exr:moivre-cos36 {level=3}
设 $c = \cos\frac{\pi}{5}$。利用 @exr:moivre-cos-pi5 和 $\cos 2x = 2\cos^2 x - 1$ 求出关于 $c$ 的二次方程，并证明 $\cos 36^\circ = \frac{1 + \sqrt{5}}{4}$。
:::

::: exercise exr:moivre-binomial-sum {level=3}
设$n$为正整数，$\theta$为实数。证明
$$ \sum_{k = 0}^{n} \binom{n}{k} \cos k\theta = \left(2\cos\frac{\theta}{2}\right)^n \cos\frac{n\theta}{2}. $$
:::

::: exercise exr:moivre-chebyshev {level=3}
（a）使用@prop:moivre-z-plus-inverse证明$\cos(n + 1)\theta + \cos(n - 1)\theta = 2\cos\theta\cos n\theta$。

（b）设 $T_0(x) = 1$，$T_1(x) = x$ 和 $T_{n + 1}(x) = 2xT_n(x) - T_{n - 1}(x)$。证明 $\cos n\theta = T_n(\cos\theta)$ 对所有 $n \ge 0$ 成立。

(c) 计算$T_4$，并与@ex:moivre-cos4比较。当$n \ge 1$时，$T_n$的首项系数是多少？
:::

::: exercise exr:moivre-cos-squares {level=3}
设 $n \ge 3$。证明
$$ \sum_{k = 0}^{n - 1} \cos^2\frac{2\pi k}{n} = \frac{n}{2}. $$
$n = 2$的和是什么？为什么该证明在那里失效？
:::

::: exercise exr:moivre-viete {level=4 source=oconnor2000a}
（a）证明 $\sin 5\theta = 16\sin^5\theta - 20\sin^3\theta + 5\sin\theta$。

(b) 设$n$为奇数。证明$\sin n\theta = P(\sin\theta)$对次数为$n$的多项式$P$成立。

（c）韦达解了一个次数为$45$的方程，该方程来源于$\sin 45\theta$。使用$45 = 3 \cdot 3 \cdot 5$可以说明如何通过次数为$3$、$3$和$5$的方程来求解此类方程。
:::

## 讨论

1. 一位朋友说 $(-8)^{1/3} = -2$。另一位朋友使用棣莫弗公式，以 $-8 = 8(\cos\pi + i\sin\pi)$ 为依据，得到 $1 + \sqrt{3}\,i$。讨论谁是正确的，以及 @pit:moivre-integer-only 对此说明了什么。
2. 我们定义了$e^{i\theta}$，但没有证明它。请讨论这里的定义与定理有什么区别，以及哪些理由说明这个定义是好的。
3. 用$\cos(2\theta + \theta)$的加法公式证明$\cos 3\theta = 4\cos^3\theta - 3\cos\theta$。将这一过程与@prop:moivre-triple的证明作比较。
4. $e^{i\theta}$在$\theta$以度为单位时也是良好的表示方法吗？请使用@rem:moivre-derivative来回答。
