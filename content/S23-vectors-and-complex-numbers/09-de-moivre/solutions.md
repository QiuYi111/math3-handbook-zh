---
title: 答案与解法
---

## 自我检测

::: answer chk:moivre-powers
1. $\cos\frac{6\pi}{12} + i\sin\frac{6\pi}{12} = \cos\frac{\pi}{2} + i\sin\frac{\pi}{2} = i$.
2. $1 - i = \sqrt{2}\left(\cos\left(-\frac{\pi}{4}\right) + i\sin\left(-\frac{\pi}{4}\right)\right)$，所以 $(1 - i)^8 = 16(\cos(-2\pi) + i\sin(-2\pi)) = 16$。
3. $2^{-5}(\cos(-\pi) + i\sin(-\pi)) = -\frac{1}{32}$.
4. 不是。$-1 + i = \sqrt{2}\left(\cos\frac{3\pi}{4} + i\sin\frac{3\pi}{4}\right)$，所以该幂的模为$32$，辐角为$\frac{30\pi}{4} = \frac{15\pi}{2}$，指向$-\frac{\pi}{2}$的方向。因此$(-1 + i)^{10} = -32i$。
:::

::: answer chk:moivre-multiple
1. $\cos 3\theta = 4 \cdot \frac{1}{27} - 3 \cdot \frac{1}{3} = -\frac{23}{27}$.
2. $3 \cdot \frac{1}{2} - 4 \cdot \frac{1}{8} = 1$，且$\sin\frac{\pi}{2} = 1$。
3. $(z - z^{-1})^3 = (z^3 - z^{-3}) - 3(z - z^{-1})$由@prop:moivre-z-plus-inverse可知，左边是$(2i\sin\theta)^3 = -8i\sin^3\theta$，右边是$2i\sin 3\theta - 6i\sin\theta$。除以$-8i$。
:::

::: answer chk:moivre-sums
1. 和是$\frac{i^8 - 1}{i - 1} = 0$。另外，$1 + i + i^2 + i^3 = 0$，接下来的四项重复这些。
2. 取$n = 5$时，$1 + \cos 72^\circ + \cos 144^\circ + \cos 216^\circ + \cos 288^\circ = 0$。由于$\cos 216^\circ = \cos 144^\circ$和$\cos 288^\circ = \cos 72^\circ$，这个式子等于$1 + 2(\cos 72^\circ + \cos 144^\circ) = 0$。
3. 当$\theta = 2\pi$时，有$z = 1$和$\sin(\theta/2) = 0$，所以该公式除以$0$。每一项$\cos 2\pi k$都是$1$，每一项$\sin 2\pi k$都是$0$，因此这两个和分别是$n$和$0$。
:::

::: answer chk:moivre-exp
1. $-3i = 3e^{-i\pi/2}$和$1 - \sqrt{3}\,i = 2e^{-i\pi/3}$。
2. $e^{8i\pi/12} = e^{2\pi i/3} = -\frac{1}{2} + \frac{\sqrt{3}}{2}\,i$.
3. $i = e^{i\pi/2}$，所以根据@prop:moivre-exp-rules中的规则4，$3\theta = \frac{\pi}{2} + 2\pi k$。因此$\theta = \frac{\pi}{6} + \frac{2\pi k}{3}$对整数$k$成立。
:::

## 练习题

::: solution exr:moivre-powers-basic
(a) $\cos\frac{\pi}{2} + i\sin\frac{\pi}{2} = i$. (b) $1 + \sqrt{3}\,i = 2\left(\cos\frac{\pi}{3} + i\sin\frac{\pi}{3}\right)$，所以幂是 $64(\cos 2\pi + i\sin 2\pi) = 64$。 (c) $-2 + 2i = 2\sqrt{2}\left(\cos\frac{3\pi}{4} + i\sin\frac{3\pi}{4}\right)$，所以幂是 $64(\cos 3\pi + i\sin 3\pi) = -64$。
:::

::: solution exr:moivre-negative-powers
(a)$1 + i = \sqrt{2}\left(\cos\frac{\pi}{4} + i\sin\frac{\pi}{4}\right)$，所以$(1 + i)^{-6} = \frac{1}{8}\left(\cos\left(-\frac{3\pi}{2}\right) + i\sin\left(-\frac{3\pi}{2}\right)\right) = \frac{1}{8}\,i$。验证：计算可知$(1 + i)^6 = (2i)^3 = -8i$，且$\frac{1}{-8i} = \frac{i}{8}$。(b)$\cos\left(-\frac{\pi}{3}\right) + i\sin\left(-\frac{\pi}{3}\right) = \frac{1}{2} - \frac{\sqrt{3}}{2}\,i$。
:::

::: solution exr:moivre-exp-convert
(a) $5e^{0i}$. (b) $4e^{i\pi}$. (c) $3e^{i\pi/2}$. (d) $2e^{-i\pi/6}$. (e) $2\left(\frac{1}{2} - \frac{\sqrt{3}}{2}\,i\right) = 1 - \sqrt{3}\,i$. (f) $\sqrt{2}\left(-\frac{\sqrt{2}}{2} + \frac{\sqrt{2}}{2}\,i\right) = -1 + i$.
:::

::: solution exr:moivre-exp-compute
(a) $6e^{i\pi/3} = 3 + 3\sqrt{3}\,i$. (b) $4e^{i\pi/3} = 2 + 2\sqrt{3}\,i$. (c) $8e^{i\pi/2} = 8i$.
:::

::: solution exr:moivre-sin3-check
对于$\theta = \pi/3$：$\cos\pi = -1$和$4 \cdot \frac{1}{8} - 3 \cdot \frac{1}{2} = -1$；$\sin\pi = 0$和$3 \cdot \frac{\sqrt{3}}{2} - 4 \cdot \frac{3\sqrt{3}}{8} = 0$。对于$\theta = \pi/2$：$\cos\frac{3\pi}{2} = 0 = 4 \cdot 0 - 3 \cdot 0$，且$\sin\frac{3\pi}{2} = -1 = 3 - 4$。
:::

::: solution exr:moivre-real-power
(a)$(1 + \sqrt{3}\,i)^n = 2^n\left(\cos\frac{n\pi}{3} + i\sin\frac{n\pi}{3}\right)$。当$\sin\frac{n\pi}{3} = 0$时，它是实数，即当$n$是$3$的倍数时。当同时$\cos\frac{n\pi}{3} = 1$时，它是正实数，即当$n$是$6$的倍数时。(b)$(1 + i)^n = 2^{n/2}\left(\cos\frac{n\pi}{4} + i\sin\frac{n\pi}{4}\right)$。我们需要$\cos\frac{n\pi}{4} = 0$，所以$\frac{n\pi}{4} = \frac{\pi}{2} + m\pi$，即$n = 2 + 4m$。因此$n = 2, 6, 10, \dots$。
:::

::: solution exr:moivre-cos5
$(c + is)^5$的实部是$c^5 - 10c^3 s^2 + 5cs^4$。由$s^2 = 1 - c^2$可知，这等于$c^5 - 10c^3(1 - c^2) + 5c(1 - c^2)^2 = 16c^5 - 20c^3 + 5c$。
:::

::: solution exr:moivre-tan3
由@prop:moivre-triple的证明可得$\cos 3\theta = c^3 - 3cs^2$和$\sin 3\theta = 3c^2 s - s^3$。将$\sin 3\theta/\cos 3\theta$的分子和分母同除以$c^3$：
$$ \tan 3\theta = \frac{3t - t^3}{1 - 3t^2}. $$
对于$t = \frac{1}{2}$：$\tan 3\theta = \frac{3/2 - 1/8}{1 - 3/4} = \frac{11}{2}$。
:::

::: solution exr:moivre-sin-power
设 $z = \cos\theta + i\sin\theta$。（a）$(z - z^{-1})^4 = (z^4 + z^{-4}) - 4(z^2 + z^{-2}) + 6$。左边是 $(2i\sin\theta)^4 = 16\sin^4\theta$，右边是 $2\cos 4\theta - 8\cos 2\theta + 6$。除以 $16$。（b）$(z + z^{-1})^5 = (z^5 + z^{-5}) + 5(z^3 + z^{-3}) + 10(z + z^{-1})$，所以 $32\cos^5\theta = 2\cos 5\theta + 10\cos 3\theta + 20\cos\theta$。除以 $32$。
:::

::: solution exr:moivre-sum-check
(a)直接计算：$0 + \frac{\sqrt{2}}{2} + 1 + \frac{\sqrt{2}}{2} = 1 + \sqrt{2}$。取$n = 4$和$\theta = \pi/4$，该定理给出$\frac{\sin(\pi/2)}{\sin(\pi/8)}\sin\frac{3\pi}{8} = \frac{\cos(\pi/8)}{\sin(\pi/8)}$。这等于$\cot\frac{\pi}{8} = 1 + \sqrt{2}$，因为$\tan\frac{\pi}{8} = \sqrt{2} - 1$。(b)这里$\frac{\pi}{6} = \frac{2\pi}{12}$，所以由@cor:moivre-full-turn（取$n = 12$），这个和是$0$。
:::

::: solution exr:moivre-cos-pi5
由@cor:moivre-full-turn，得$1 + \cos\frac{2\pi}{5} + \cos\frac{4\pi}{5} + \cos\frac{6\pi}{5} + \cos\frac{8\pi}{5} = 0$。后两项等于中两项，因此$1 + 2\cos\frac{2\pi}{5} + 2\cos\frac{4\pi}{5} = 0$。由于$\cos\frac{4\pi}{5} = -\cos\frac{\pi}{5}$，得$\cos\frac{\pi}{5} - \cos\frac{2\pi}{5} = \frac{1}{2}$。
:::

::: solution exr:moivre-exp-equal
(a)$2\theta = \frac{\pi}{3} + 2\pi k$，所以$\theta = \frac{\pi}{6} + \pi k$。在$(-\pi, \pi]$中：$\theta = \frac{\pi}{6}$和$\theta = -\frac{5\pi}{6}$。(b)$-1 = e^{i\pi}$，所以$4\theta = \pi + 2\pi k$和$\theta = \frac{\pi}{4} + \frac{\pi k}{2}$。在$[0, 2\pi)$中：$\frac{\pi}{4}$、$\frac{3\pi}{4}$、$\frac{5\pi}{4}$和$\frac{7\pi}{4}$。
:::

::: hint exr:moivre-odd-cos-sum
用@cor:moivre-full-turn，取$n = 7$，并用$\cos(\pi - x) = -\cos x$。
:::

::: solution exr:moivre-odd-cos-sum
由@cor:moivre-full-turn与$n = 7$，得$\sum_{k = 0}^{6} \cos\frac{2\pi k}{7} = 0$。由于$\cos\frac{2\pi(7 - k)}{7} = \cos\frac{2\pi k}{7}$，因此有$1 + 2\left(\cos\frac{2\pi}{7} + \cos\frac{4\pi}{7} + \cos\frac{6\pi}{7}\right) = 0$。由$\cos(\pi - x) = -\cos x$可知，三个余弦值分别为$-\cos\frac{5\pi}{7}$、$-\cos\frac{3\pi}{7}$和$-\cos\frac{\pi}{7}$。所以$\cos\frac{\pi}{7} + \cos\frac{3\pi}{7} + \cos\frac{5\pi}{7} = \frac{1}{2}$。
:::

::: hint exr:moivre-cos36
写出$\cos\frac{2\pi}{5} = 2c^2 - 1$。
:::

::: solution exr:moivre-cos36
由@exr:moivre-cos-pi5，$c - (2c^2 - 1) = \frac{1}{2}$，可知$4c^2 - 2c - 1 = 0$。根为$c = \frac{1 \pm \sqrt{5}}{4}$。由于$\frac{\pi}{5}$位于$0$与$\frac{\pi}{2}$之间，$c > 0$，故$c = \frac{1 + \sqrt{5}}{4}$。
:::

::: hint exr:moivre-binomial-sum
令 $z = e^{i\theta}$，并展开 $(1 + z)^n$。写出 $1 + z = e^{i\theta/2}\left(e^{-i\theta/2} + e^{i\theta/2}\right)$。
:::

::: solution exr:moivre-binomial-sum
设 $z = e^{i\theta}$。由二项式定理及 @thm:moivre-formula，$(1 + z)^n = \sum_{k = 0}^{n} \binom{n}{k} z^k$的实部为左边。由 @eq:moivre-cos-sin-exp得 $1 + z = e^{i\theta/2}\left(e^{-i\theta/2} + e^{i\theta/2}\right) = 2\cos\frac{\theta}{2}\, e^{i\theta/2}$。因此 $(1 + z)^n = \left(2\cos\frac{\theta}{2}\right)^n e^{in\theta/2}$，其实部为右边。
:::

::: hint exr:moivre-chebyshev
对于（a），将$z + z^{-1}$乘以$z^n + z^{-n}$。对于（b），使用数学归纳法，步骤中包含两种情况$n$和$n - 1$。
:::

::: solution exr:moivre-chebyshev
（a）设 $z = \cos\theta + i\sin\theta$。则 $(z + z^{-1})(z^n + z^{-n}) = (z^{n + 1} + z^{-(n + 1)}) + (z^{n - 1} + z^{-(n - 1)})$。由 @prop:moivre-z-plus-inverse可知 $2\cos\theta \cdot 2\cos n\theta = 2\cos(n + 1)\theta + 2\cos(n - 1)\theta$。

(b) 该命题对 $n = 0$ 和 $n = 1$ 成立。设它对 $n - 1$ 和 $n$ 成立，且设 $x = \cos\theta$。由 (a) 知，$\cos(n + 1)\theta = 2x\cos n\theta - \cos(n - 1)\theta = 2xT_n(x) - T_{n - 1}(x) = T_{n + 1}(x)$。

（c）$T_2 = 2x^2 - 1$、$T_3 = 4x^3 - 3x$和$T_4 = 2x(4x^3 - 3x) - (2x^2 - 1) = 8x^4 - 8x^2 + 1$，如@ex:moivre-cos4所示。项$2xT_n$使首项系数加倍，而$T_{n - 1}$的次数较低。因此，$T_n$的首项系数是$2^{n - 1}$。这些是切比雪夫多项式。
:::

::: hint exr:moivre-cos-squares
使用$\cos^2 x = \frac{1}{2}(1 + \cos 2x)$，然后用@thm:moivre-cos-sum与$\theta = 4\pi/n$。
:::

::: solution exr:moivre-cos-squares
由$\cos^2 x = \frac{1}{2}(1 + \cos 2x)$可知，和为$\frac{n}{2} + \frac{1}{2}\sum_{k = 0}^{n - 1} \cos\frac{4\pi k}{n}$。设$\theta = \frac{4\pi}{n}$。对于$n \ge 3$，$0 < \theta < 2\pi$，因此$\theta$不是$2\pi$的倍数。另外$\sin\frac{n\theta}{2} = \sin 2\pi = 0$。所以由@thm:moivre-cos-sum可知，最后的和为$0$，总和为$\frac{n}{2}$。对于$n = 2$，和为$\cos^2 0 + \cos^2\pi = 2$，不是$1$。存在$\theta = 2\pi$，且该定理不适用。
:::

::: hint exr:moivre-viete
(a)取$(c + is)^5$的虚部，并用$c^2 = 1 - s^2$。(b)在$(c + is)^n$的虚部中，每一项都含有$s$的奇次幂，所以$c$的幂是偶数。用$\sum_{k \text{ odd}} \binom{n}{k} = 2^{n - 1}$求$s^n$的系数。(c)把$\sin 45\theta$写成$\sin 9\theta$的多项式，把$\sin 9\theta$写成$\sin 3\theta$的多项式，把$\sin 3\theta$写成$\sin\theta$的多项式。
:::
