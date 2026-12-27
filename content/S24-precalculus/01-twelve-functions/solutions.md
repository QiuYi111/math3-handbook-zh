---
title: 答案与解法
---

## 自我检测

::: answer chk:twf-powers
1. 对于$x = 0.3$：$x^4 = 0.0081 < x^3 = 0.027 < x = 0.3$。对于$x = 3$：$x = 3 < x^3 = 27 < x^4 = 81$。
2. $x^3 - x = x(x - 1)(x + 1)$，所以$x^3 = x$恰好在$x = -1$，$0$和$1$处。这些是曲线$x$与$x^3$在@fig:twf-powers相交的三个点。
3. $\frac{1}{(-x)^2} = \frac{1}{x^2}$，所以它是偶函数。定义域是$x \ne 0$。值域是$y > 0$：每个满足$y > 0$的$x = \frac{1}{\sqrt{y}}$的函数值就是它。
4. 对于$x > 0$，两边同除以$\sqrt{x}$：$\sqrt{x} > x$即$1 > \sqrt{x}$，也就是$x < 1$。所以$\sqrt{x} > x$恰好当$0 < x < 1$时成立。在0和1处，两者相等。
:::

::: answer chk:twf-exp-log
1. $x = \ln 5 \approx 1.609$ 和 $x = e^{-2} \approx 0.135$。
2. $L(3) = \frac{1}{1 + e^{-3}} \approx 0.9526$，$L(-3) = \frac{1}{1 + e^{3}} \approx 0.0474$。它们的和是$1.0000$。
3. 将$\frac{1}{1 + e^{-x}}$的分子和分母同时乘以$e^x$，并使用$e^x e^{-x} = 1$。
4. $N(t) = 900$表示$1 + 999 e^{-t} = \frac{10}{9}$，所以$999 e^{-t} = \frac{1}{9}$和$e^t = 8991$。因此是$t = \ln 8991 \approx 9.1$天。
:::

::: answer chk:twf-waves
1. $x = -\frac{3\pi}{2}$，$-\frac{\pi}{2}$，$\frac{\pi}{2}$和$\frac{3\pi}{2}$。
2. 振幅是2，周期是$\frac{2\pi}{3}$。零点：$3x = \frac{\pi}{2} + k\pi$，所以对整数$k$，有$x = \frac{\pi}{6} + \frac{k\pi}{3}$。
3. 在@prop:twf-shift中把$x$换成$x - \frac{\pi}{2}$：$\cos\left(x - \frac{\pi}{2}\right) = \sin x$。余弦是偶函数，所以$\cos\left(x - \frac{\pi}{2}\right) = \cos\left(\frac{\pi}{2} - x\right)$。
:::

::: answer chk:twf-corners-steps
1. $\lfloor 3.99 \rfloor = 3$，$\lfloor -3.99 \rfloor = -4$，$\lfloor \pi \rfloor = 3$和$\lfloor -\pi \rfloor = -4$。
2. $-2 \le x < -1$：在数轴上，$-2$处画实心点，$-1$处画空心点，并画出两点之间的线段。
3. $x - 1 = 3$ 或 $x - 1 = -3$，所以 $x = 4$ 或 $x = -2$。
4. 59克：$1.20 \times (\lfloor 2.95 \rfloor + 1) = 1.20 \times 3 = 3.60$欧元。61克：$1.20 \times (\lfloor 3.05 \rfloor + 1) = 4.80$欧元。
:::

::: answer chk:twf-features
1. $x^2$、$\sqrt{x}$、$e^x$和$|x|$。四个值均至少为0。地板函数既无上界也无下界。
2. $x$，$x^3$和$\ln x$。
3. $|x|$.
4. 是的。因为$1 + x^2 \ge 1$，所以$0 < \frac{1}{1 + x^2} \le 1$。图像位于带域$0 \le y \le 1$中。
:::

## 练习题

::: solution exr:twf-sketch
把每个草图与@sec:twf-powers至@sec:twf-corners-steps中的图形比较。一些好用的精确点：$(1, 1)$在$x$、$x^2$、$x^3$、$\frac{1}{x}$和$\sqrt{x}$上；$(0, 1)$在$e^x$上；$(1, 0)$在$\ln x$上；$(\frac{\pi}{2}, 1)$在$\sin x$上；$(0, 1)$在$\cos x$上；$(-1, 1)$在$|x|$上；$(1.5, 1)$在$\lfloor x \rfloor$上；$(0, \frac{1}{2})$在$L$上。
:::

::: solution exr:twf-order
(a) $x^3 = 0.125 < x^2 = 0.25 < x = 0.5 < \sqrt{x} \approx 0.707 < \frac{1}{x} = 2$. (b) $\frac{1}{x} = 0.5 < \sqrt{x} \approx 1.414 < x = 2 < x^2 = 4 < x^3 = 8$.
:::

::: solution exr:twf-parity
(a) 偶函数：$(-x)^4 = x^4$。(b) 奇函数：$(-x)^5 - (-x) = -(x^5 - x)$。(c) 既不是偶函数也不是奇函数：1处的值是2，$-1$处的值是0。(d) 偶函数：$(-x)\sin(-x) = (-x)(-\sin x) = x \sin x$。(e) 偶函数：把$x$换成$-x$，两项互换。(f) 偶函数，因为$|-x| = |x|$。
:::

::: solution exr:twf-domains
(a) 定义域 $x \ge 3$，值域 $y \ge 0$。 (b) 定义域 $x > -2$，值域所有实数。 (c) 定义域 $x \ne 1$，值域 $y \ne 0$。 (d) 定义域所有实数，值域 $y > 1$。
:::

::: solution exr:twf-exp-log-values
$e^{\ln 7} = 7$和$\ln(e^{-3}) = -3$。由$e^{2x} = 9$：$2x = \ln 9$，所以$x = \ln 3 \approx 1.099$。由$\ln x = 3$：$x = e^3 \approx 20.09$。
:::

::: solution exr:twf-floor-values
$\lfloor 7.5 \rfloor = 7$，$\lfloor -7.5 \rfloor = -8$，$\lfloor \sqrt{50} \rfloor = 7$因为$49 < 50 < 64$，并且$\lfloor -e \rfloor = -3$因为$e \approx 2.718$。$\lfloor 2x \rfloor = 3$表示$3 \le 2x < 4$，即$1.5 \le x < 2$。
:::

::: solution exr:twf-waves-values
(a) 振幅为4，周期为$4\pi$，零点为$x = 2k\pi$。(b) 振幅为1，周期为2，零点为$x = \frac{1}{2} + k$，其中$k$为整数。
:::

::: solution exr:twf-logistic-values
$e^{-\ln 3} = \frac{1}{3}$，所以 $L(\ln 3) = \frac{1}{1 + \frac13} = \frac{3}{4}$。$e^{\ln 3} = 3$，所以 $L(-\ln 3) = \frac{1}{4}$。和为1，正如 @prop:twf-logistic 所说。
:::

::: solution exr:twf-news
$N(0) = \frac{500}{125} = 4$。一半的人知道这个消息是在$124 e^{-t} = 1$时，即$t = \ln 124 \approx 4.8$小时。随着$t$增大，$e^{-t}$趋近于0，所以$N(t)$趋近于500。
:::

::: solution exr:twf-power-four
对于$0 < x < 1$，将$x < 1$乘以$x^3 > 0$：$x^4 < x^3$。一般情况下$x^4 - x^3 = x^3(x - 1)$。当$x^3$和$x - 1$同号时，此式为正：对于$x > 1$和对于$x < 0$。
:::

::: solution exr:twf-unbounded
设$M$为任意一个数，设$K = |M| + 1$，于是有$K > M$和$-K < M$。在$x = K^2$处得到$\sqrt{x} = K > M$，所以没有$M$是$\sqrt{x}$的上界。在$x = \frac{1}{K}$处得到$\frac{1}{x} = K > M$，在$x = -\frac{1}{K}$处得到$\frac{1}{x} = -K < M$。因此没有$M$是$\frac{1}{x}$的上界或下界。
:::

::: solution exr:twf-bounded-sum
$|\sin x + \cos x| \le |\sin x| + |\cos x| \le 2$，所以$\sin x + \cos x$是有界的。函数$x \sin x$不是有界的：在$x = \frac{\pi}{2} + 2k\pi$处其值为$\frac{\pi}{2} + 2k\pi$，当$k$增大时，该值会超过任何上界。在$x = \frac{3\pi}{2} + 2k\pi$处其值为$-\left(\frac{3\pi}{2} + 2k\pi\right)$，因此它也没有下界。
:::

::: solution exr:twf-name
(a) $\sin x$. 余弦是偶函数，而逻辑函数不是奇函数。 (b) $\ln x$. (c) $\lfloor x \rfloor$. (d) $e^x$. 递归函数永远不会为零，但它也取负值。
:::

::: hint exr:twf-logistic-inverse
写出$1 + e^{-x} = \frac{1}{y}$，最后再取对数。
:::

::: solution exr:twf-logistic-inverse
由$y = \frac{1}{1 + e^{-x}}$得$1 + e^{-x} = \frac{1}{y}$，所以$e^{-x} = \frac{1 - y}{y}$。因为$0 < y < 1$，所以这是正的。两边取对数，得$-x = \ln \frac{1 - y}{y}$，所以$x = \ln \frac{y}{1 - y}$。逆函数的定义域是$0 < y < 1$，即$L$的值域；它的值域是所有实数，即$L$的定义域。
:::

::: hint exr:twf-ceiling
对于(a)，设$n = \lfloor -x \rfloor$并写出$n \le -x < n + 1$。两边乘以$-1$。对于(b)，重量为$w$且满足$20(k - 1) < w \le 20k$的物体需要$k$个块。
:::

::: solution exr:twf-ceiling
(a) 设$n = \lfloor -x \rfloor$。则$n \le -x < n + 1$，所以$-n - 1 < x \le -n$。整数$-n$至少为$x$，而下一个更小的整数$-n - 1$小于$x$。所以$-n$是不小于$x$的最小整数，即$\lceil x \rceil = -n = -\lfloor -x \rfloor$。(b) 如果$20(k - 1) < w \le 20k$，则这个字母需要$k$个块。除以20得$k - 1 < \frac{w}{20} \le k$，所以$k = \lceil \frac{w}{20} \rceil$，价钱是$1.20 \lceil \frac{w}{20} \rceil$。对于$w = 40$，这给出$2.40$欧元。如果$w$不是20的倍数，则$\lceil \frac{w}{20} \rceil = \lfloor \frac{w}{20} \rfloor + 1$，该公式与@ex:twf-postage一致。
:::

::: hint exr:twf-frac-part
写出$x = n + t$与$n = \lfloor x \rfloor$。然后用$0 \le t < 1$除以@prop:twf-floor。
:::

::: solution exr:twf-frac-part
图像呈锯齿状：在每个区间$n \le x < n + 1$上，它都是从$(n, 0)$到$(n + 1, 1)$的线段，左端点为实心点，右端点为空心点。由@prop:twf-floor，$0 \le x - \lfloor x \rfloor < 1$，且对每个满足$0 \le t < 1$的$t$，它在$x = t$处取到。因此值域是$0 \le y < 1$，函数是有界的。由于$\lfloor x + 1 \rfloor = \lfloor x \rfloor + 1$，在$x + 1$处的值等于在$x$处的值：周期为1。
:::

::: hint exr:twf-sin-x
对于$|x| \ge 1$使用$|\sin x| \le 1$。对于$0 < x < 1$将点$(\cos x, \sin x)$的高度与从$(1, 0)$到该点的弧长$x$进行比较。
:::

::: solution exr:twf-sin-x
对于$|x| \ge 1$：$|\sin x| \le 1 \le |x|$。在$x = 0$处，两边都为0。设$0 < x < 1$，且设$P = (\cos x, \sin x)$在单位圆上。由于$x < \frac{\pi}{2}$，$P$位于第一象限，而$\sin x$是$P$到$x$轴的距离。该距离不超过从$(1, 0)$到$P$的弦长。这条弦长不超过从$(1, 0)$到$P$的弧长，其长度为$x$。所以$\sin x \le x$。对于$-1 < x < 0$，将其应用于$-x$，并利用正弦是奇函数这一性质。
:::

::: hint exr:twf-hermite
用$n = \lfloor x \rfloor$和$0 \le t < 1$写出$x = n + t$。单独处理$t < \frac{1}{2}$和$t \ge \frac{1}{2}$两种情况。
:::

::: solution exr:twf-hermite
用$n = \lfloor x \rfloor$和$0 \le t < 1$写出$x = n + t$。对于整数$n$，有$\lfloor n + s \rfloor = n + \lfloor s \rfloor$。若$0 \le t < \frac{1}{2}$，则$0 \le 2t < 1$和$\frac12 \le t + \frac12 < 1$。所以$\lfloor 2x \rfloor = 2n$，右边是$n + n = 2n$。若$\frac{1}{2} \le t < 1$，则$1 \le 2t < 2$和$1 \le t + \frac{1}{2} < \frac32$。所以$\lfloor 2x \rfloor = 2n + 1$，右边是$n + (n + 1) = 2n + 1$。
:::

::: hint exr:twf-reciprocal-close
从$(x, \frac{1}{x})$到原点的距离的平方是$x^2 + \frac{1}{x^2}$。写成一个平方加上一个数。
:::

::: solution exr:twf-reciprocal-close
距离的平方是 $x^2 + \frac{1}{x^2} = \left(x - \frac{1}{x}\right)^2 + 2 \ge 2$。当且仅当 $x = \frac{1}{x}$时取等，即 $x^2 = 1$。因此最近的点是 $(1, 1)$ 和 $(-1, -1)$，距离为 $\sqrt{2}$，图上其他所有点都更远。
:::
