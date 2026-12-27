---
title: 任意域上的绝对值
---

## 赋值域

我们使用绝对值的@def:padl-absolute-value：$\lvert x \rvert \geq 0$等于$0$仅当$x = 0$，大小相乘，且$\lvert x + y \rvert \leq \lvert x \rvert + \lvert y \rvert$。如果即使$\lvert x + y \rvert \leq \max(\lvert x \rvert, \lvert y \rvert)$，绝对值是非阿基米德的。平凡绝对值对所有$x \neq 0$都有$\lvert x \rvert = 1$。这是被允许的。

::: definition def:labs-valued-field (赋值域)
**赋值域**是一个域$K$，连同$K$上的一个绝对值$\lvert x \rvert$。如果它的绝对值具有该性质，就称这个赋值域为非阿基米德的、阿基米德的、平凡的或完备的。这里，*完备*是指$K$关于距离$\lvert x - y \rvert$是完备的。
:::

::: lean def:labs-valued-field
:::

赋值域的子域也是赋值域，其绝对值不变。反之，设$\sigma \colon F \to K$是域同态。则$\lvert \sigma(x) \rvert$是$F$上的绝对值，因为$\sigma$是单射。

::: example ex:labs-first-list (一些赋值域)
- $\mathbb{Q}$赋予$\lvert x \rvert_\infty$或$\lvert x \rvert_p$都不是完备的。其完备化分别是$\mathbb{R}$和$\mathbb{Q}_p$。
- $\mathbb{Q}(\sqrt 2)$有两个到$\mathbb{R}$的嵌入：$\sqrt 2 \mapsto \sqrt 2$和$\sqrt 2 \mapsto -\sqrt 2$。它们给出两个绝对值。数$1 + \sqrt 2$在第一个嵌入下的大小为$2.41\dots$，在第二个嵌入下的大小为$0.41\dots$。
- 对域$k$，域$k((t))$由满足$m \in \mathbb{Z}$和$a_n \in k$的洛朗级数$f = \sum_{n \geq m} a_nt^n$组成。对$f \neq 0$，令$\operatorname{ord}_0(f)$为满足$a_n \neq 0$的最小$n$。则对固定的$c > 1$，$\lvert f \rvert = c^{-\operatorname{ord}_0(f)}$是非阿基米德绝对值。该域是完备的：在柯西序列中，每个系数最终都成为常数。
- 设$e = 2.718\dots$，它是超越数。映射$\mathbb{Q}(t) \to \mathbb{R}$满足$t \mapsto e$是嵌入，且$\lvert f(e) \rvert_\infty$是$\mathbb{Q}(t)$上的阿基米德绝对值。每一个超越实数对应一个。
:::

$\mathbb{Q}_p$和$\mathbb{F}_q((t))$这两个域将在全书中反复出现。特征已经决定了绝对值的某些性质。

::: proposition prop:labs-characteristic-p (绝对值与特征)
1. 每一个特征为$p > 0$的域上的绝对值都是非阿基米德的。
2. 设$K$是有限域的代数扩张。则$K$只有平凡绝对值。
3. 设$K$为阿基米德赋值域。则$K$具有特征$0$，且存在唯一的$s$，满足$0 < s \leq 1$及对所有$x \in \mathbb{Q}$成立的$\lvert x \rvert = \lvert x \rvert_\infty^s$。
:::

::: proof
1. 满足$n \in \mathbb{Z}$的元素$n \cdot 1$构成域$\mathbb{F}_p$。非零元满足$n^{p - 1} = 1$，所以$\lvert n \rvert^{p - 1} = 1$，又$\lvert n \rvert = 1$。所以对所有整数$n$都有$\lvert n \rvert \leq 1$，我们用@prop:padl-nonarchimedean来检验。

2. 设$x \in K$非零。它在有限域上是代数的，因此属于某个含$q$个元素的有限域，其中$q$为某正整数。则$x^{q - 1} = 1$，且$\lvert x \rvert = 1$，因为$\lvert x \rvert$是正实数。

3. 由第1部分可知特征为$0$，因此$\mathbb{Q} \subseteq K$。对整数的检验仅关注$\mathbb{Q}$，所以对$\mathbb{Q}$的限制也是阿基米德的，且特别非平凡。由@thm:padl-ostrowski知其为$\lvert x \rvert_\infty^s$与$0 < s \leq 1$。数$s$由$\lvert 2 \rvert = 2^s$确定。
:::

::: lean prop:labs-characteristic-p
:::

## 位

$K$上的两个绝对值等价，当且仅当其中一个绝对值是另一个的幂，即$\lvert x \rvert_1 = \lvert x \rvert_2^s$与一个数$s > 0$（@def:padl-place）。本定义中无需指定数域。

::: definition def:labs-place (位)
**域的位**$K$是$K$上等价类的非平凡绝对值所构成的一类。对一个位$v$，我们用$\lvert x \rvert_v$表示该类中的一个绝对值。如果无穷多种选法中哪一种有影响，文中会指明所采用的是哪一种。
:::

::: lean def:labs-place
:::

对域而言，这些就是数域的位。平凡绝对值所在的类只有一个元素，不算作一个位。在整数上做检验，$\lvert x \rvert$和$\lvert x \rvert^s$的结果相同，所以说一个位是非阿基米德的或阿基米德的，是有意义的。

位是描述“接近”的一种方式。由@prop:padl-equivalent，两个非平凡绝对值属于同一位，当且仅当相同的序列收敛到$0$。于是它们也有相同的开集，因为对其中一个绝对值而言的开球，换成另一个半径后，就是另一个绝对值的开球。

::: pitfall pit:labs-powers (哪些幂是被允许的)
如果$\lvert x \rvert$是绝对值，那么当$0 < s \leq 1$时，$\lvert x \rvert^s$也是绝对值。对$s > 1$，只有在非阿基米德情形下才有保证。因此，非阿基米德位的类包含所有幂。在阿基米德位的类中，指数有最大值。对$\mathbb{Q}$，这个最大指数对应通常的绝对值。
:::

一个域可以有多少个位？有限域没有位，它的代数扩张也没有。域$\mathbb{Q}$有可数多个。对$\mathbb{Q}(t)$，有不可数多个。两个不同的超越实数$a$和$b$给出不等价的绝对值$\lvert f(a) \rvert_\infty$和$\lvert f(b) \rvert_\infty$。假设第一个是第二个的$s$次幂。常数$f = 2$表明$s = 1$，于是对所有$q \in \mathbb{Q}$都有$\lvert a - q \rvert_\infty = \lvert b - q \rvert_\infty$。当$q$接近$a$时，这是不可能的。

::: check chk:labs-definition
1. 给出$\mathbb{F}_2(t)$的一个非平凡绝对值。为什么@prop:labs-characteristic-p的第2部分不禁止它？
2. 域$K$上的一个绝对值满足$\lvert 2 \rvert = \frac32$。它是阿基米德的吗？$\lvert 3 \rvert$等于多少？
3. 域$K$上的一个绝对值满足$\lvert 3 \rvert = \frac12$。求$\lvert 2 \rvert$、$\lvert 6 \rvert$和$\lvert \frac{5}{9} \rvert$。
:::
