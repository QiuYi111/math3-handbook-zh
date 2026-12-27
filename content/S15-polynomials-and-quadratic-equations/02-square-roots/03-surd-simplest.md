---
title: 化简根式
---

$\sqrt{8} + \sqrt{18}$等于$\sqrt{50}$吗？计算器给出$2.828 + 4.243 = 7.071$和$\sqrt{50} = 7.071$，所以看起来相等。但$\sqrt{8} + \sqrt{18}$不等于$\sqrt{8 + 18} = \sqrt{26} \approx 5.10$。为了看清原因，我们从每个根号中提取最大的平方因子：$\sqrt{8} = \sqrt{4 \cdot 2} = 2\sqrt{2}$、$\sqrt{18} = \sqrt{9 \cdot 2} = 3\sqrt{2}$和$\sqrt{50} = \sqrt{25 \cdot 2} = 5\sqrt{2}$。现在和是$2\sqrt{2} + 3\sqrt{2} = 5\sqrt{2}$，就像2个苹果加3个苹果等于5个苹果。

@fig:surd-multiples用长度表示这些数。方格的对角线长为$\sqrt{2}$。横跨2个方格的对角线长为$\sqrt{2^2 + 2^2} = \sqrt{8}$，它由两条小对角线组成。因此可以看出$\sqrt{8} = 2\sqrt{2}$。

::: figure fig:surd-multiples {fig=s15-surd-multiples width=0.85}
网格上的对角线。一个方格的对角线长为$\sqrt{2}$。2乘2正方形的对角线经过中间的格点，由两段这样的线段组成，所以$\sqrt{8} = 2\sqrt{2}$。3乘3和5乘5正方形的对角线分别给出$\sqrt{18} = 3\sqrt{2}$和$\sqrt{50} = 5\sqrt{2}$。
:::

## 最简形式

::: definition def:surd-simplest (最简根式形式)
根式$k\sqrt{n}$（其中$k$是有理数，$n \ge 2$是整数）满足$n$中没有大于1的平方因子时，就处于**最简根式形式**。也就是说，没有平方数$4, 9, 16, 25, \ldots$能整除$n$。另外，根号下不能有分数，分母中也不能有根号。
:::

所以$5\sqrt{2}$、$3\sqrt{10}$和$\frac{1}{2}\sqrt{3}$是最简根式形式。根式$\sqrt{50}$、$2\sqrt{12}$和$\sqrt{\frac{1}{2}}$不是：25整除50，4整除12，而$\sqrt{\frac{1}{2}}$的根号下有分数。

要把$\sqrt{n}$化为最简形式，把$n$写成质因数的乘积。每对相同的质因数组成一个平方，开方后成为根号外的一个因数。

::: example ex:surd-simplify
(a) $\sqrt{72} = \sqrt{2^3 \cdot 3^2} = \sqrt{2^2 \cdot 3^2} \cdot \sqrt{2} = 2 \cdot 3 \cdot \sqrt{2} = 6\sqrt{2}$.

(b) $\sqrt{300} = \sqrt{100 \cdot 3} = 10\sqrt{3}$.

(c) $\sqrt{252} = \sqrt{2^2 \cdot 3^2 \cdot 7} = 6\sqrt{7}$.

(d) $5\sqrt{48} = 5\sqrt{16 \cdot 3} = 5 \cdot 4\sqrt{3} = 20\sqrt{3}$.

(e) $\sqrt{\dfrac{3}{4}} = \dfrac{\sqrt{3}}{\sqrt{4}} = \dfrac{\sqrt{3}}{2}$.
:::

::: example ex:surd-not-simplest
根式$2\sqrt{18}$不是最简根式形式，因为9整除18。第一步$2\sqrt{18} = 2\sqrt{9}\sqrt{2}$是对的，但有些学生停在了$2 \cdot 9\sqrt{2}$。正确形式是$2 \cdot 3\sqrt{2} = 6\sqrt{2}$，因为$\sqrt{9} = 3$，而不是9。
:::

一个好的习惯是先找最大的平方因子。如果你选较小的，就必须继续：$\sqrt{72} = \sqrt{4 \cdot 18} = 2\sqrt{18} = 2 \cdot 3\sqrt{2} = 6\sqrt{2}$。结果相同，但步骤更多。

## 同类根式

::: definition def:surd-like (同类根式)
两个处于最简根式形式的根式，如果根号下的数相同，就称为**同类根式**。所以$k\sqrt{n}$和$m\sqrt{n}$是同类根式。
:::

所以$2\sqrt{3}$和$-7\sqrt{3}$是同类根式，$\sqrt{8}$和$\sqrt{50}$化简后也变成同类根式。根式$\sqrt{2}$和$\sqrt{3}$不是同类根式。

我们利用分配律把同类根式相加，就像在代数中合并同类项一样：$k\sqrt{n} + m\sqrt{n} = (k + m)\sqrt{n}$。不是同类根式的保持原样。和$\sqrt{2} + \sqrt{3}$不能写成一个根式$k\sqrt{n}$（@exr:surd-sum-not-one）。

::: example ex:surd-add
(a) $3\sqrt{5} + 4\sqrt{5} - \sqrt{5} = (3 + 4 - 1)\sqrt{5} = 6\sqrt{5}$.

(b) $\sqrt{12} + \sqrt{27} = 2\sqrt{3} + 3\sqrt{3} = 5\sqrt{3}$.

(c) $\sqrt{50} - \sqrt{18} + \sqrt{3} = 5\sqrt{2} - 3\sqrt{2} + \sqrt{3} = 2\sqrt{2} + \sqrt{3}$.

(d) $\sqrt{20} + \sqrt{\dfrac{1}{5}}$. 首先，$\sqrt{20} = 2\sqrt{5}$. 接着，$\sqrt{\dfrac{1}{5}} = \dfrac{1}{\sqrt{5}} = \dfrac{\sqrt{5}}{5}$，采用下一节的方法。因此，和为 $2\sqrt{5} + \frac{1}{5}\sqrt{5} = \frac{11}{5}\sqrt{5}$。
:::

## 和的乘积

分配律将含根号的和与积的乘积展开，如同处理字母一样。乘积法则将$\sqrt{a}\sqrt{b}$化为$\sqrt{ab}$，并将$\sqrt{a}\sqrt{a}$化为$a$。

::: example ex:surd-expand
(a) $\sqrt{2}\left(3 + \sqrt{2}\right) = 3\sqrt{2} + 2$.

(b) $\left(2 + \sqrt{3}\right)\left(1 + \sqrt{3}\right) = 2 + 2\sqrt{3} + \sqrt{3} + 3 = 5 + 3\sqrt{3}$.

(c) $\left(1 + \sqrt{2}\right)^2 = \left(1 + \sqrt{2}\right)\left(1 + \sqrt{2}\right) = 1 + \sqrt{2} + \sqrt{2} + 2 = 3 + 2\sqrt{2}$.

(d) $\left(\sqrt{5} - \sqrt{2}\right)\left(\sqrt{5} + \sqrt{2}\right) = 5 + \sqrt{10} - \sqrt{10} - 2 = 3$.
:::

在（d）中，根号相消，留下一个整数。这是下一节的思想。

## 根号的和不是和的根号。

::: pitfall pit:surd-sum ($\sqrt{a} + \sqrt{b} = \sqrt{a + b}$成立吗？)
不对。对于$a = 9$和$b = 16$我们得到$\sqrt{9} + \sqrt{16} = 3 + 4 = 7$，但$\sqrt{9 + 16} = \sqrt{25} = 5$。乘积法则$\sqrt{a}\sqrt{b} = \sqrt{ab}$成立，但对和没有这样的法则。同样，$\sqrt{x^2 + 9}$不等于$x + 3$。
:::

示例$3 + 4 > 5$是一个三边分别为3、4和5的直角三角形。@fig:surd-triangle表明，同样的图形适用于所有正数$a$和$b$。

::: figure fig:surd-triangle {fig=s15-surd-triangle width=0.6}
一个直角三角形，两条短边分别为$\sqrt{a}$和$\sqrt{b}$，由勾股定理可知斜边为$\sqrt{a + b}$。沿两条短边走的路程比斜边长，所以$\sqrt{a} + \sqrt{b} > \sqrt{a + b}$。这里$a = 9$和$b = 16$。
:::

图形利用了直线路径最短这一事实。下面是一个只用数字的证明。

::: proposition prop:surd-sum (根的和)
设$a > 0$和$b > 0$。则$\sqrt{a} + \sqrt{b} > \sqrt{a + b}$。
:::

::: proof
设$s = \sqrt{a} + \sqrt{b}$（这是正数）。展开得，
$$ s^2 = \left(\sqrt{a} + \sqrt{b}\right)^2 = a + 2\sqrt{a}\sqrt{b} + b = a + b + 2\sqrt{ab}. $$
由于$ab > 0$，数$2\sqrt{ab}$为正数，所以$a + b < s^2$。两个数均为正数，所以由@prop:surd-increasing得$\sqrt{a + b} < \sqrt{s^2}$。最后由@prop:surd-sqrt-square得$\sqrt{s^2} = s$，因为$s > 0$。所以$\sqrt{a + b} < \sqrt{a} + \sqrt{b}$。
:::

::: check chk:surd-simplest
1. 化为最简根式形式：$\sqrt{45}$, $\sqrt{98}$, $3\sqrt{24}$, $\sqrt{\dfrac{7}{9}}$。
2. 计算 $\sqrt{27} + \sqrt{75} - \sqrt{48}$。
3. 展开 $\left(3 - \sqrt{2}\right)^2$。
4. $\sqrt{16 + 9} = 4 + 3$？说明理由。
:::
