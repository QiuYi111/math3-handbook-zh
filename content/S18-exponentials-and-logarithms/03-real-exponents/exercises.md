---
title: 练习
---

::: exercise exr:rexp-order-list {level=1}
不用计算器，将下列数字从小到大排列：$4^{0.3}$，$4^{1/4}$，$4^{1/3}$，$4^{-0.5}$。
:::

::: exercise exr:rexp-order-small {level=1}
不用计算器，将下列数字从小到大排列：$\left(\frac{2}{3}\right)^{1.5}$，$\left(\frac{2}{3}\right)^{-1}$，$\left(\frac{2}{3}\right)^{0.5}$，$\left(\frac{2}{3}\right)^{0}$。
:::

::: exercise exr:rexp-solve-rational {level=1}
求有理数$r$的值。

(a) $4^r = 8$ (b) $27^r = \frac{1}{3}$ (c) $\left(\frac{1}{2}\right)^r = 16$ (d) $100^r = 0.001$
:::

::: exercise exr:rexp-squeeze-three {level=1}
先用$1.7 < \sqrt{3} < 1.8$，再用$1.73 < \sqrt{3} < 1.74$，把$5^{\sqrt{3}}$夹在两个幂之间。用计算器算出这两个界，并给出每个区间的宽度。
:::

::: exercise exr:rexp-simplify {level=1}
化简。

(a) $4^{\sqrt{2}} \cdot 4^{-\sqrt{2}}$ (b) $\left(3^{\sqrt{5}}\right)^{\sqrt{5}}$ (c) $\dfrac{6^{\pi}}{2^{\pi}}$ (d) $\left(2^{\sqrt{2} + 1}\right)^{\sqrt{2} - 1}$
:::

::: exercise exr:rexp-graph-points {level=1}
下列点$(-1, 3)$、$\left(2, \frac{1}{9}\right)$、$(0, 0)$和$\left(\frac{1}{2}, \frac{\sqrt{3}}{3}\right)$中，哪些点在函数$y = \left(\frac{1}{3}\right)^x$的图像上？
:::

::: exercise exr:rexp-same-exponent {level=1}
哪个数更大？给出理由。

(a) $3^{\sqrt{2}}$ 或 $4^{\sqrt{2}}$ (b) $0.7^{-\pi}$ 或 $0.8^{-\pi}$ (c) $5^{-0.3}$ 或 $5^{0.3}$
:::

::: exercise exr:rexp-races {level=2}
不使用计算器进行比较。

(a) $2^{300}$ 和 $3^{200}$ (b) $5^{40}$ 和 $3^{60}$ (c) $2^{\sqrt{8}}$ 和 $4^{\sqrt{2}}$
:::

::: exercise exr:rexp-roots-bases {level=2}
$\sqrt{2}^{\,\sqrt{3}}$ 和 $\sqrt{3}^{\,\sqrt{2}}$ 哪个更大？使用 @ex:rexp-roots-race。
:::

::: exercise exr:rexp-bound-check {level=2}
(a) 用计算器检验 @prop:rexp-root-bound 对 $b = 3$ 和 $n = 1, 2, 3, 4$ 是否成立。

(b) 利用该命题证明 $10^{1/100} \le 1.09$。
:::

::: exercise exr:rexp-width {level=2}
我们用$\sqrt{2}$的十进制数去挤压$3^{\sqrt{2}}$，如@sec:rexp-squeeze所示。证明具有$k$位小数的行宽度小于$\frac{11}{10^k}$。多少位小数才能使宽度小于0.001？
:::

::: exercise exr:rexp-solve-real {level=2}
求实数$x$的值。

(a) $2^x = 4 \cdot 2^{\sqrt{3}}$ (b) $\left(\frac{1}{3}\right)^x = 9^{\sqrt{2}}$ (c) $5^{x^2} = 5^{4}$
:::

::: exercise exr:rexp-base-order {level=2}
设 $0 < u < v$，且设 $q > 0$为有理数。证明 $u^q < v^q$。从 $q = \frac{1}{n}$开始。
:::

::: exercise exr:rexp-estimate-pi {level=2}
不用计算器，证明$8 < 2^{\pi} < 12$。再用$3.1 < \pi < 3.2$和计算器，找出一对更接近的上下界。
:::

::: exercise exr:rexp-minus-27 {level=2}
(a) 计算 $\sqrt[3]{-27}$ 和 $\left(\sqrt[3]{-27}\right)^2$。

(b) 计算$\sqrt[6]{(-27)^2}$，并说明为什么这说明符号$(-27)^{1/3}$会引起麻烦。
:::

::: exercise exr:rexp-irrational-power {level=3}
证明存在两个无理数 $a$ 和 $b$，使得 $a^b$ 为有理数。观察 $c = \sqrt{2}^{\,\sqrt{2}}$。你无需知道 $c$ 是否为有理数。
:::

::: exercise exr:rexp-product-bases {level=3}
设$a > 1$和$b > 1$，且$x$是实数。用夹逼法证明$(ab)^x = a^x b^x$，方法同@thm:rexp-laws的证明。
:::

::: exercise exr:rexp-near-zero {level=3}
设$n \ge 1$为整数，且$-\frac{1}{n} \le x \le \frac{1}{n}$。证明$1 - \frac{1}{n} \le 2^x \le 1 + \frac{1}{n}$。因此当$x$接近0时，$2^x$接近1。
:::

## 讨论

1. 朋友说：“$2^{\sqrt{2}}$表示把2自乘$\sqrt{2}$次。”这句话哪里不对？你会怎样用两分钟解释$2^{\sqrt{2}}$的含义？
2. 本章把实数的完备性当作已知事实。不经证明就接受一个事实，合理吗？你还这样接受过哪些事实？
3. 为什么计算器对$(-8)^{0.5}$会报错，而对$(-8)^{3}$能给出答案？尝试几个计算器并进行比较。
4. 项目。选一个数，比如$3^{\sqrt{2}}$或$2^{\pi}$。用电子表格做出它的夹逼表，精确到小数点后6位，并像@fig:rexp-nested那样，在数轴上画出前三个区间。
