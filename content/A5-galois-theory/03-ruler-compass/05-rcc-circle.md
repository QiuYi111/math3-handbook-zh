---
title: 化圆为方
---

半径为 1 的圆面积是$\pi$。面积相同的正方形边长是$\sqrt\pi$。所以圆化方当且仅当$\sqrt\pi$可构造。

## 林德曼定理

如果$\sqrt\pi$是可构造的，那么它的平方$\pi$也可构造，依据是@prop:rcc-field。由@thm:rcc-wantzel可知，$\pi$是$\mathbb{Q}$上的代数数。1882年，费迪南德·冯·林德曼证明了它不属于@lindemann1882。

::: proposition prop:rcc-squaring (圆不能化为正方形) {lean="none: the proof rests on the link between the steps of ruler and compass and quadratic extensions, which is long and left to a later pass"}
数$\pi$关于$\mathbb{Q}$是超越的（林德曼，@thm:cns-lindemann）。因此$\sqrt\pi$不可构造，圆不能用直尺和圆规化为正方形。
:::

::: proof
第二句由第一句，根据上面的论证得出。第一句是林德曼定理，我们不证明它；它的证明用到了分析。
:::

旺策尔的方法把问题归结为关于数$\pi$的一个命题，而代数无法证明该命题。林德曼的证明表明更多：对每个代数数$\alpha \neq 0$，$e^\alpha$都是超越数。由于$e^{i\pi} = -1$是代数数，所以$i\pi$不是代数数，$\pi$也不是。

## 大多数数都不是可构造的

看出大多数实数不是可构造的，比找出一个不可构造的实数更容易。一个构造是一列有限的步骤，每一步都从有限条直线、圆和交点中选取。所以构造只有可数多个，可构造的数也只有可数多个。而实数是不可数的。第11章用同样的计数方法证明超越数存在，但没有指出具体的数。这两种计数对$\pi$都说不了什么，这就是为什么需要林德曼定理。

::: example ex:rcc-355-113 (一个很好的近似值)
分数$\frac{355}{113} = 3.14159292\ldots$与$\pi = 3.14159265\ldots$的差小于$3 \cdot 10^{-7}$。边长为$\sqrt{355/113}$的正方形是可构造的，它的面积与单位圆面积之差小于千万分之一。照@pit:rcc-approximate的说法，这不算把圆化为正方形。
:::

::: check chk:rcc-circle
1. 证明：若圆能被化为正方形，则可构造长度为$\pi$的线段。
2. 数$\pi + \sqrt 2$是可构造的吗？$\pi^2$呢？
3. 可构造数是可数的。$\mathbb{Q}$上的二次代数数也是可数的吗？
:::
