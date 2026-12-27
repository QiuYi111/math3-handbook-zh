---
title: 练习
---

::: exercise exr:twf-sketch {level=1}
在方格纸上，凭记忆画出十二个基本函数，每个函数单独使用一组坐标轴。在每条曲线上至少标出两个精确点。然后将你的草图与@fig:twf-opening进行比较。
:::

::: exercise exr:twf-order {level=1}
将数字$x$、$x^2$、$x^3$、$\sqrt{x}$和$\frac{1}{x}$按递增顺序排列，(a) 当$x = 0.5$时，(b) 当$x = 2$时。
:::

::: exercise exr:twf-parity {level=1}
判断每个函数是偶函数、奇函数还是既非偶函数也非奇函数，并证明你的答案：(a) $x^4$, (b) $x^5 - x$, (c) $x^2 + x$, (d) $x \sin x$, (e) $e^x + e^{-x}$, (f) $|x|^3$。
:::

::: exercise exr:twf-domains {level=1}
给出 (a) $\sqrt{x - 3}$、(b) $\ln(x + 2)$、(c) $\frac{1}{x - 1}$、(d) $e^x + 1$ 的定义域和值域。
:::

::: exercise exr:twf-exp-log-values {level=1}
计算 $e^{\ln 7}$ 和 $\ln(e^{-3})$。然后解方程 $e^{2x} = 9$ 和 $\ln x = 3$。
:::

::: exercise exr:twf-floor-values {level=1}
计算 $\lfloor 7.5 \rfloor$、$\lfloor -7.5 \rfloor$、$\lfloor \sqrt{50} \rfloor$ 和 $\lfloor -e \rfloor$。然后求解 $\lfloor 2x \rfloor = 3$。
:::

::: exercise exr:twf-waves-values {level=2}
给出 (a) $4 \sin \frac{x}{2}$、(b) $\cos \pi x$ 的振幅、周期和零点。分别画出它们在$0 \le x \le 4\pi$和$0 \le x \le 4$上的图像。
:::

::: exercise exr:twf-logistic-values {level=2}
精确计算$L(\ln 3)$和$L(-\ln 3)$，其中$L$是逻辑斯蒂函数。用这两个值验证@prop:twf-logistic。
:::

::: exercise exr:twf-news {level=2}
在一个有500人的村庄里，开始时有四个人知道一则消息。经过$t$小时后知道这则消息的人数的模型是$N(t) = \frac{500}{1 + 124 e^{-t}}$。验证$N(0) = 4$。多少小时后一半的人知道这则消息？$N(t)$趋近于什么数值？
:::

::: exercise exr:twf-power-four {level=2}
证明当$0 < x < 1$时$x^4 < x^3$。对哪些实数$x$有$x^4 > x^3$？
:::

::: exercise exr:twf-unbounded {level=2}
证明$\sqrt{x}$无上界，且$\frac{1}{x}$既无上界也无下界。
:::

::: exercise exr:twf-bounded-sum {level=2}
$\sin x + \cos x$有界吗？$x \sin x$有界吗？证明你的答案。
:::

::: exercise exr:twf-name {level=2}
根据给出的特征，给相应的基本函数命名。(a) 它对所有$x$有定义，它是奇函数，并且是有界的。(b) 它的定义域是$x > 0$，值域是全体实数。(c) 它的值域是整数集。(d) 它永不为零，且它的值域是$y > 0$。
:::

::: exercise exr:twf-logistic-inverse {level=3}
设$0 < y < 1$。解方程$L(x) = y$，求$x$。证明逻辑斯蒂函数的反函数是$\ln \frac{y}{1 - y}$，并给出它的定义域和值域。
:::

::: exercise exr:twf-ceiling {level=3}
实数$x$的上取整$\lceil x \rceil$是大于或等于$x$的最小整数。(a) 证明$\lceil x \rceil = -\lfloor -x \rfloor$。(b) 证明在@ex:twf-postage中，对于每一个重量$w > 0$，包括20的倍数在内，信件的价格都是$1.20 \lceil \frac{w}{20} \rceil$欧元。
:::

::: exercise exr:twf-frac-part {level=3}
$x$的小数部分是$x - \lfloor x \rfloor$。画出它在$-2 \le x \le 3$时的图像。给出它的值域，证明它是以1为周期的周期函数，并判断它是否有界。
:::

::: exercise exr:twf-sin-x {level=3}
证明对任意实数 $x$都成立 $|\sin x| \le |x|$。
:::

::: exercise exr:twf-hermite {level=4}
证明对任意实数 $x$都成立 $\lfloor 2x \rfloor = \lfloor x \rfloor + \left\lfloor x + \frac{1}{2} \right\rfloor$。
:::

::: exercise exr:twf-reciprocal-close {level=4}
找出曲线$y = \frac{1}{x}$上离原点最近的点，并证明其他任何点都不比它更近。
:::

## 谈谈它

1. 如果你只能保留三个基本函数，你会选择哪三个？解释其余的函数如何能用第2章中的工具由这三个函数构建出来。
2. 逻辑函数可以用来描述一个城镇中谣言的传播、一部手机的销量以及一种疾病的扩散。找出另一个在增长后趋于停止的过程。它的上限在哪里？该模型会遗漏什么？
3. 朋友说，向下取整函数就是去掉小数部分。找出朋友说得对的数，并用一幅图说明两者的区别。

项目：从报纸、网站或其他学科的教科书中收集三幅图。对每幅图，判断它的形状最接近十二个基本函数中的哪一个，并列出你判断时用到的特征：零点、对称性、有界性和端行为。然后描述一处实际图形与基本函数不同的地方，并解释原因。
