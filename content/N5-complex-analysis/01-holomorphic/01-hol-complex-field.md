---
title: 复数域
---

方程$x^2 + 1 = 0$无实数解，因为实数的平方永远非负。我们构建一个更大的数域，使其有解。这种构造仅使用实数对，因此基于N1中的实数，无需引入新的公理。

## 定义

::: definition def:hol-complex-field (复数)
**复数域**$\mathbb{C}$是实数对$\mathbb{R}^2$的集合，配有和与积
$$ (a, b) + (c, d) = (a + c, \; b + d), \qquad (a, b)(c, d) = (ac - bd, \; ad + bc) . $$ {#eq:hol-product}
$\mathbb{C}$的一个元素是复数。
:::

::: lean def:hol-complex-field
:::

数对$(a, 0)$按实数$a$的方式相加、相乘，依据@eq:hol-product。因此我们记$a$为$(a, 0)$，$\mathbb{R}$便成为$\mathbb{C}$的子集。我们记$i$为数对$(0, 1)$。于是@eq:hol-product给出$i^2 = (0, 1)(0, 1) = (-1, 0) = -1$和$(a, b) = a + bi$。做乘法时，展开后把$i^2$换成$-1$。对于$z = a + bi$，我们称$a = \operatorname{Re} z$为实部，$b = \operatorname{Im} z$为虚部。二者都是实数。实部为$0$的数称为纯虚数。

::: theorem thm:hol-field (复数构成一个域。)
在运算@eq:hol-product下，$\mathbb{C}$是一个域（@def:field）。它包含$\mathbb{R}$作为子域，并且有$i^2 = -1$。每个$z = a + bi \neq 0$都有逆元。
$$ \frac{1}{z} = \frac{a - bi}{a^2 + b^2} . $$ {#eq:hol-inverse}
:::

::: proof
和就是$\mathbb{R}^2$中的向量和，因此满足结合律和交换律，零元为$0 = (0, 0)$，负元为$-(a, b) = (-a, -b)$。乘法满足交换律，因为交换$(a, b)$与$(c, d)$时，$ac - bd$和$ad + bc$不变。数$1 = (1, 0)$是乘法单位元。结合律和分配律都是六个实变量多项式的恒等式；展开两边作比较即可。例如，$((a + bi)(c + di))(e + fi)$和$(a + bi)((c + di)(e + fi))$的实部都是$ace - bde - adf - bcf$。当$z \neq 0$时，由$a^2 + b^2 > 0$和$(a + bi)(a - bi) = a^2 + b^2$可知@eq:hol-inverse是逆元。
:::

::: lean thm:hol-field
:::

::: example ex:hol-quotient (一个商)
要除以$1 - i$，将分子和分母同时乘以$1 + i$：
$$ \frac{2 + 3i}{1 - i} = \frac{(2 + 3i)(1 + i)}{(1 - i)(1 + i)} = \frac{-1 + 5i}{2} = -\frac12 + \frac52 i . $$
:::

## 共轭与模

::: definition def:hol-conjugate (共轭复数)
对于$z = a + bi$，数$\bar z = a - bi$是$z$的共轭。映射$z \mapsto \bar z$是**复共轭**。
:::

::: lean def:hol-conjugate
:::

共轭是$\mathbb{R}^2$关于实轴的反射。它保持和与积：$\overline{z + w} = \bar z + \bar w$和$\overline{zw} = \bar z \, \bar w$，由@eq:hol-product得出。它自逆，并且恰好固定实数。实部和虚部为
$$ \operatorname{Re} z = \frac{z + \bar z}{2}, \qquad \operatorname{Im} z = \frac{z - \bar z}{2i} . $$ {#eq:hol-re-im}

::: definition def:hol-modulus (模)
**复数的模** $z = a + bi$ 是实数 $|z| = \sqrt{a^2 + b^2}$。
:::

::: lean def:hol-modulus
:::

模是向量$(a, b)$的欧几里得长度，$|z - w|$是平面上点$z$与点$w$之间的距离。实数的模就是 N1 中实数的绝对值。@thm:hol-field的证明给出了法则
$$ z \bar z = |z|^2 , $$ {#eq:hol-z-zbar}
这给出了$1/z = \bar z / |z|^2$，是模运算中大多数计算的来源。

::: theorem thm:hol-triangle (模的规则)
对所有 $z, w \in \mathbb{C}$：

1. $|z| \ge 0$，等号成立当且仅当 $z = 0$，和 $|\bar z| = |z|$；
2. $|zw| = |z| \, |w|$;
3. $|\operatorname{Re} z| \le |z|$ 和 $|\operatorname{Im} z| \le |z|$；
4. $|z + w| \le |z| + |w|$（三角不等式），和 $\big| |z| - |w| \big| \le |z - w|$。
:::

::: proof
第 1 部分由定义得出。对第 2 部分，@eq:hol-z-zbar给出$|zw|^2 = zw \, \overline{zw} = z \bar z \, w \bar w = |z|^2 |w|^2$，且两个模都至少为$0$。第 3 部分成立，因为$a^2 \le a^2 + b^2$。对第 4 部分，利用@eq:hol-z-zbar和@eq:hol-re-im展开：
$$ |z + w|^2 = (z + w)(\bar z + \bar w) = |z|^2 + 2 \operatorname{Re}(z \bar w) + |w|^2 \le |z|^2 + 2|z||w| + |w|^2 , $$
由第 2、3 部分可知，右边为$(|z| + |w|)^2$。第二个不等式由第一个不等式分别用于$z = (z - w) + w$和$w = (w - z) + z$得到。
:::

::: lean thm:hol-triangle
:::

第 4 部分证明中的恒等式就是余弦定理，因为$\operatorname{Re}(z \bar w)$是$\mathbb{R}^2$中向量$z$和$w$的点积。

## 无顺序

域$\mathbb{R}$是有序域（@def:reals-ordered-field）。域$\mathbb{C}$更大，代价是$-1$的平方根：它为此放弃了序。

::: proposition prop:hol-no-order (复数没有顺序关系。)
不存在能使$\mathbb{C}$成为有序域的顺序。
:::

::: proof
在有序域中，每个平方都至少为$0$，且$1 = 1^2 > 0$。所以$-1 = i^2 \ge 0$，加上$1$得$0 \ge 1$，矛盾。
:::

::: lean prop:hol-no-order
:::

本书中的每一个不等式都是实数之间的不等式：模、实部、虚部或幅角。

::: pitfall
数$i$在任何公式可用的意义上都不是$-1$的“那个”平方根。数$-i$是另一个根，复共轭交换这两个根，并保持所有运算。像$\sqrt{zw} = \sqrt z \sqrt w$这样的法则因此失效：取$\sqrt{-1} = i$会得到$1 = \sqrt{(-1)(-1)} = i \cdot i = -1$。@sec:hol-polar精确说明了根的选择。
:::

::: check chk:hol-complex-field
1. 计算 $(1 + 2i)(3 - i)$、$(1 + i)^4$ 和 $1/(3 + 4i)$。
2. 证明$|z| = 1$当且仅当$1/z = \bar z$。
3. 在$|z + w| \le |z| + |w|$中，等号成立的条件是什么？
:::
