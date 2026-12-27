---
title: 答案与解法
---

## 自我检测

::: answer chk:nfo-sums-products
1. 根需要$x \ge -2$，分数需要$x \neq 0$。定义域是$x \ge -2$，包含$x \neq 0$。
2. 由于$-1 \le \cos x \le 1$，图像位于$y = 2x - 1$与$y = 2x + 1$之间。它在$\cos x = 1$时接触上边界，于$x = 2k\pi$处；在$\cos x = -1$时接触下边界，于$x = (2k + 1)\pi$处，对于整数$k$。
3. $x^3$是奇函数，$\cos x$是偶函数，所以由@prop:nfo-parity可知，$x^3 \cos x$是奇函数。和$x + \cos x$两者都不是：它在 0 处的值是$1 \neq 0$，所以不是奇函数；它在 1 和$-1$处的值约为$1.54$和$-0.46$，所以也不是偶函数。
4. $e^x > 0$ 对所有 $x$ 成立，因此 $(x - 2) e^x$ 与 $x - 2$ 的符号相同。对于 $x > 2$，它是正的。
:::

::: answer chk:nfo-quotients
1. 分母$x^2 - 9 = (x - 3)(x + 3)$在$\pm 3$处为 0，所以定义域是$x \neq \pm 3$。当$x \neq -3$时，商是$\frac{1}{x - 3}$。图像在$(-3, -\frac{1}{6})$处有一个间断点，并有一条垂直渐近线$x = 3$。
2. 零点是 0 和 3，分母在$-1$处为 0。符号表给出：$x < -1$时为负，$-1 < x < 0$时为正，$0 < x < 3$时为负，$x > 3$时为正。所以商在$x < -1$时和在$0 < x < 3$时为负。
3. 数值大约是$0.49958$和$0.4999958$。商似乎接近于$\frac{1}{2}$。@exr:nfo-cos-ratio解释了原因。
4. $\frac{\sin (-x)}{-x} = \frac{-\sin x}{-x} = \frac{\sin x}{x}$是两个奇函数的商。
:::

::: answer chk:nfo-compositions
1. $\sqrt{\cos x}$：先余弦，再开平方。$e^{\sin x}$：先正弦，再乘方，底数为$e$。第二个对所有$x$都有定义；第一个只在$\cos x \ge 0$时有定义。
2. $f(g(x)) = 2x^2 + 1$和$g(f(x)) = (2x + 1)^2 = 4x^2 + 4x + 1$。当$2x^2 + 4x = 0$时，它们相等，即在$x = 0$和$x = -2$处。
3. 在$x \ge 0$上，内层函数$-x^2$递减而$e^u$递增。由@prop:nfo-monotone可知，$e^{-x^2}$递减。
4. $1 - e^x > 0$表示$e^x < 1$，即$x < 0$。
:::

::: answer chk:nfo-transformations
1. 这里 $a = 3$、$b = 1$、$c = -1$ 和 $d = -4$。向左平移 1 个单位，垂直方向拉伸 3 倍，再向下平移 4 个单位。顶点 $(0, 0)$ 移动到 $(-1, -4)$。
2. 可以写成$-\cos (2x + \pi) + 3 = -\cos \left(2\left(x + \frac{\pi}{2}\right)\right) + 3$。振幅是 1，周期是$\pi$，向左平移$\frac{\pi}{2}$，中线是$y = 3$。事实上$\cos (2x + \pi) = -\cos 2x$，所以这个函数是$\cos 2x + 3$。
3. $|x^2 - 4|$把抛物线在$-2$与 2 之间的弧段关于横轴向上翻折，所以它在$(\pm 2, 0)$处有尖角，在 0 处的值为 4。$|x|^2 - 4 = x^2 - 4$，因为$|x|^2 = x^2$。
4. $2e^{3x - 6} = 2e^{3(x - 2)}$，所以$a = 2$，$b = 3$，$c = 2$和$d = 0$。由@prop:nfo-move可知，点$(1, e)$变到$\left(2 + \frac{1}{3}, 2e\right) = \left(\frac{7}{3}, 2e\right)$。
:::

::: answer chk:nfo-domain-hunt
1. 根需要$-3 \le x \le 3$，对数需要$x > 0$。定义域是$0 < x \le 3$。
2. 根必须为正数，因为它在分母中：$x^2 - x - 6 = (x - 3)(x + 2) > 0$。定义域是 $x < -2$ 或 $x > 3$。
3. $\sin x > 0$在$0 < x < \pi$上成立，在$2\pi < x < 3\pi$上也成立。这两个区间是$0 < x < 4\pi$内的定义域。
4. 不对。第一个需要$\frac{x}{x - 1} > 0$，即$x < 0$或$x > 1$。第二个需要$x > 0$和$x > 1$，即$x > 1$。它们在$x > 1$上一致，但只有第一个对$x < 0$有定义。
:::

## 练习题

::: solution exr:nfo-domain-sum
(a) $x \ge 1$ 和 $x < 5$：定义域是 $1 \le x < 5$。 (b) $x \neq 0$ 和 $x \ge -4$。 (c) $x > 0$，因为 $e^x$ 处处有定义。
:::

::: solution exr:nfo-parity
(a) 奇函数：偶函数乘奇函数。(b) 奇函数：两个奇函数之和。(c) 偶函数：把$x$换成$-x$，两项互换。(d) 两者都不是：$x \cos x$是奇函数，但那个 1 使它不是奇函数，因为它在 1 处的值约为$1.54$，在$-1$处约为$0.46$。(e) 偶函数：两个奇函数的商。
:::

::: solution exr:nfo-cancel
$x^2 + x - 6 = (x + 3)(x - 2)$，所以对于$x \neq 2$，商是$x + 3$。图像是一条直线$y = x + 3$，在$(2, 5)$处有空缺。
:::

::: solution exr:nfo-chains
(a) 乘以 3 再加 1，然后取五次方。(b) 取余弦，再乘方，底数为$e$。(c) 平方，加 1，然后取对数。(d) 减 2，开平方，然后取倒数。
:::

::: solution exr:nfo-compose-pair
$f(g(x)) = \sqrt{x} + 3$，定义域为$x \ge 0$。$g(f(x)) = \sqrt{x + 3}$，定义域为$x \ge -3$。
:::

::: solution exr:nfo-shift-read
这里$a = -2$、$b = 1$、$c = 1$和$d = 4$。关于$x$轴反射，并垂直方向拉伸2倍，然后向右平移1个单位，向上平移4个单位。点$(0, 0)$变为$(1, 4)$，点$(1, 1)$变为$(2, -2 + 4) = (2, 2)$。
:::

::: solution exr:nfo-damped-cos
信封是$y = \pm e^{-x}$。图形在$\cos 2x = 1$处接触上信封，位于$x = 0$、$\pi$和$2\pi$；在$\cos 2x = -1$处接触下信封，位于$x = \frac{\pi}{2}$和$\frac{3\pi}{2}$。它的零点位于$x = \frac{\pi}{4} + \frac{k\pi}{2}$。振荡每周期缩小$e^{-\pi} \approx 0.043$倍，因此第一次振荡之后波形几乎看不见。
:::

::: solution exr:nfo-sign-chart
$\frac{x^2 - 1}{x^2 - 4x} = \frac{(x - 1)(x + 1)}{x(x - 4)}$。零点是$\pm 1$，垂直渐近线是$x = 0$和$x = 4$。检查各因子的正负号：在$x < -1$时为正，在$-1 < x < 0$时为负，在$0 < x < 1$时为正，在$1 < x < 4$时为负，在$x > 4$时为正。
:::

::: solution exr:nfo-hole-asymptote
$\frac{(x - 1)(x - 2)}{(x - 1)(x + 1)} = \frac{x - 2}{x + 1}$对于$x \neq 1$。在$x = 1$处化简后的商为$-\frac{1}{2}$，因此在$(1, -\frac{1}{2})$处有一个间断点。在$x = -1$处分子为$-3 \neq 0$，所以$x = -1$是一条垂直渐近线。
:::

::: solution exr:nfo-tan-ratio
设 $0 < x < \frac{\pi}{2}$。则 $\cos x > 0$，且由 @thm:nfo-sinc得 $\frac{\tan x}{x} = \frac{\sin x}{x} \cdot \frac{1}{\cos x} > \cos x \cdot \frac{1}{\cos x} = 1$。该函数是偶函数，因此对 $-\frac{\pi}{2} < x < 0$也成立。表格给出了 $1.0926$、$1.00335$ 和 $1.0000333$。当 $x$趋近于 0 时，$\frac{\sin x}{x}$和 $\cos x$都趋近于 1，所以 $\frac{\tan x}{x}$趋近于 1。
:::

::: solution exr:nfo-domain-hard
(a) 根号要求$-2 \le x \le 2$，对数要求$x > -1$，分母要求$\ln (x + 1) \neq 0$，也就是$x \neq 0$。定义域是$-1 < x \le 2$，且$x \neq 0$。 (b) $e^x > 2$表示$x > \ln 2$。 (c) 对任意$x$都有$x - \lfloor x \rfloor \ge 0$，因此定义域是整条直线。
:::

::: solution exr:nfo-riders
天花板是50万玩家。当指数为0时，达到一半，即$t = 20$。在上线当天，$N(0) = \frac{500}{1 + e^{6}} \approx \frac{500}{404.4} \approx 1.24$，约有1240名玩家。
:::

::: solution exr:nfo-abs-sin
$|\sin x|$是轴上方的一排相等的拱形结构，且具有周期性，周期为$\pi$。$\sin |x|$是$\sin x$在$x \ge 0$上的表现，以及$x < 0$上的镜像。它仅在$x = 0$处有一个拐点，其他位置均无拐点，因此不具备周期性：周期性图形的平移会重复出现拐点。
:::

::: solution exr:nfo-compose-parity
如果 $g$ 是偶函数，则 $f(g(-x)) = f(g(x))$。如果 $f$ 和 $g$ 都是奇函数，则 $f(g(-x)) = f(-g(x)) = -f(g(x))$。因此 $e^{-x^2}$ 是偶函数，因为 $-x^2$ 是偶函数，而 $\sin (x^3)$ 是奇函数，因为 $\sin$ 和 $x^3$ 都是奇函数。
:::

::: hint exr:nfo-wave-fit
中线位于1和5之间，振幅是距离的一半。正弦函数的最高点在$\frac{\pi}{2}$。
:::

::: solution exr:nfo-wave-fit
振幅是 $a = \frac{5 - 1}{2} = 2$。中线是 $d = 3$。周期 $\frac{2\pi}{b} = 4$对应 $b = \frac{\pi}{2}$。正弦曲线的最高点在 $b(x - c) = \frac{\pi}{2}$，我们希望它在 $x = 1$，因此 $\frac{\pi}{2}(1 - c) = \frac{\pi}{2}$，于是 $c = 0$。一个解是 $y = 2 \sin \frac{\pi x}{2} + 3$。对任意整数 $k$，$c = 4k$ 也都成立。
:::

::: hint exr:nfo-cos-ratio
将商写成$\frac{1}{2} \left(\frac{\sin (x/2)}{x/2}\right)^2$。
:::

::: solution exr:nfo-cos-ratio
$\frac{1 - \cos x}{x^2} = \frac{2 \sin^2 (x/2)}{x^2} = \frac{1}{2} \left(\frac{\sin (x/2)}{x/2}\right)^2$。当$x$趋近于 0 时，$\frac{x}{2}$也趋近于 0。由@thm:nfo-sinc，$\frac{\sin (x/2)}{x/2}$随之趋近于 1，所以这个商趋近于$\frac{1}{2}$。
:::

::: hint exr:nfo-two-roots
两个根都需要满足$\sin x$的条件。哪些数同时满足这两个条件？
:::

::: solution exr:nfo-two-roots
第一个根要求$\sin x \ge 0$，第二个根要求$\sin x \le 0$。两者同时成立仅当$\sin x = 0$，即对整数$k$有$x = k\pi$。此时值为 0。因此图像是一串孤立的点$(k\pi, 0)$，它们之间没有连接。
:::

::: hint exr:nfo-x-plus-sin
取 $a > b$ 和 $t = \frac{a - b}{2}$。证明对任意 $t > 0$，有 $|\sin t| < t$。
:::

::: solution exr:nfo-x-plus-sin
设 $a > b$ 和 $t = \frac{a - b}{2} > 0$。则
$$ (a + \sin a) - (b + \sin b) = 2t + 2 \cos \frac{a + b}{2} \sin t. $$
首先，$|\sin t| < t$：当$0 < t < \frac{\pi}{2}$时，这是@thm:nfo-sinc，当$t \ge \frac{\pi}{2}$时，我们有$|\sin t| \le 1 < \frac{\pi}{2} \le t$。因此第二项的绝对值至多为$2|\sin t| < 2t$，所以差值为正。因此只要$a > b$，就有$a + \sin a > b + \sin b$。
:::
