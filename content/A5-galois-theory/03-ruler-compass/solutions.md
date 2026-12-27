---
title: 答案与解法
---

## 自我检测

::: answer chk:rcc-rules
1. 在 1 处垂直于实轴的直线与以 1 为圆心且过 0 的圆相交于 $1 + i$ 和 $1 - i$。以 0 和 1 为圆心、半径为 1 的圆相交于 $\frac12 \pm \frac{\sqrt 3}{2}i$。过这两点的直线与实轴相交于 $\frac12$。
2. 以 0 为圆心、经过 $z$ 的圆，与以 1 为圆心、经过 $z$ 的圆相交于 $z$ 和 $\bar z$，因为这两个点关于实轴对称。若 $z = \bar z$ 为实数，则 $\bar z = z$ 已经可以构造出来。过 0 和 $z$ 的直线与以 0 为圆心、经过 $z$ 的圆相交于 $z$ 和 $-z$。
3. 相减得 $x^2 - (x - 2)^2 = 0$，即 $4x - 4 = 0$。公共弦是直线 $x = 1$。于是 $y^2 = 3$，两圆交于 $1 + i\sqrt 3$ 和 $1 - i\sqrt 3$。
:::

::: answer chk:rcc-field
1. 对于$i$：$a = 0$，$b = 1$，$r = 1$，所以$x = y = \frac{1}{\sqrt 2}$和$\sqrt i = \frac{1 + i}{\sqrt 2}$。对于$-3 + 4i$：$r = 5$，所以$x = \sqrt{1} = 1$和$y = \sqrt 4 = 2$。确实$(1 + 2i)^2 = -3 + 4i$。
2. 将$y = x$代入$x^2 + y^2 = 2$：则得到$x^2 = 1$，交点为$1 + i$和$-1 - i$。它们的坐标位于$\mathbb{Q}$，因此这一步的次数为1。
3. $\mathbb{Q} \subset \mathbb{Q}(\sqrt 2) \subset \mathbb{Q}(\sqrt 2, \sqrt{1 + \sqrt 2})$。每一步都添加下方域中某个元素的平方根。
:::

::: answer chk:rcc-degree
1. $\sqrt[4]{3} = \sqrt{\sqrt 3}$是可构造的；它的次数是4，因为$x^4 - 3$在素数3处满足艾森斯坦判别法。数$\sqrt[5]{3}$的次数是5（由艾森斯坦判别法得出），而5不是2的幂，所以它不可构造。
2. 有理根必须是整除4的整数。在$1, -1, 2, -2, 4, -4$处的函数值为$2, 6, 6, 2, 56, -48$。所以该三次多项式没有有理根，因此不可约，它的实根次数为3。它不可构造。
3. 不对。根据@thm:rcc-wantzel，可构造数的次数是2的幂，而12不是。
:::

::: answer chk:rcc-trisect
1. 令$\theta = 40^\circ$。则$\cos 3\theta = \cos 120^\circ = -\frac12$，所以$4c^3 - 3c = -\frac12$，其中$c = \cos 40^\circ$。两边乘以2，令$x = 2c$，得$x^3 - 3x + 1 = 0$。
2. $45^\circ$的角可以三等分，因为$\cos 15^\circ = \frac{\sqrt 6 + \sqrt 2}{4}$是可构造的。$30^\circ$的角不能用直尺和圆规三等分。若$10^\circ$可构造，则它的两倍$20^\circ$也可构造，与@prop:rcc-cos20矛盾。
3. $4 \cdot \frac{27}{64} - 3 \cdot \frac34 = \frac{27}{16} - \frac{36}{16} = -\frac{9}{16}$。所以$\cos\theta = \frac34$是有理数，$\theta$是可构造的，且$e^{i\theta} = \frac34 + \frac{\sqrt 7}{4}i$。
:::

::: answer chk:rcc-circle
1. 面积等于单位圆面积$\pi$的正方形，其边长$s$满足$s^2 = \pi$。若$s$可构造，则$s \cdot s = \pi$也可构造，因为可构造数构成一个域。
2. 两者均不可构造。若$\pi + \sqrt 2$可构造，则$\pi = (\pi + \sqrt 2) - \sqrt 2$也可构造。若$\pi^2$可构造，则它是代数数，于是$\pi$也是代数数，它是$x^2 - \pi^2$的一个根。
3. 是的。每个数都是整系数多项式$ax^2 + bx + c$的根，其中$a, b, c$为整数。这样的多项式有可数多个，而每个最多有两个根。
:::

::: answer chk:rcc-polygons
1. $12 = 2^2 \cdot 3$、$20 = 2^2 \cdot 5$和$51 = 3 \cdot 17$都具有@thm:rcc-polygon-necessary的形式，这三个正多边形都可构造。正14边形不可构造，因为$14 = 2 \cdot 7$，而7不是费马素数。
2. $e^{2\pi i/9}$的次数是$3 \cdot 2 = 6$，$e^{2\pi i/25}$的次数是$5 \cdot 4 = 20$。
3. 令$y = 2^2$。则$2^6 + 1 = y^3 + 1 = (y + 1)(y^2 - y + 1)$，所以$5$整除$65 = 5 \cdot 13$。同样，令$y = 2^4$，可得$4097 = 17 \cdot 241$。这两个数都不是素数。
:::

::: answer chk:rcc-converse
1. 导数$4x^3 - 1$有一个实数零点$x_0 = 4^{-1/3} \approx 0.63$。因此$f$在$x_0$前下降，之后上升，且$f(x_0) \approx -1.47 < 0$。由于$f$在两端都趋近于$+\infty$，它恰好有两个实数根。
2. 是的。将它看作关于$x^2$的二次方程，根为$x^2 = 2 \pm \sqrt 2$，所以$x = \pm\sqrt{2 \pm \sqrt 2}$。这些数位于由两步二次扩张构成的塔中。
3. 由一元二次方程的求根公式，次数为 2 的数都是可作图数。次数为 8 的数却未必如此。设 $\beta = \sqrt\alpha$，其中 $\alpha$ 是 @ex:rcc-quartic 中的实根。若 $\beta$ 可以用尺规作出，那么 $\alpha = \beta^2$ 也可以。而 $\beta$ 是 $x^8 - x^2 - 1$ 的根，这个多项式在 $\mathbb{Q}$ 上不可约。
:::

## 练习题

::: solution exr:rcc-sqrt-2-sqrt-3
$\left(\frac{\sqrt 6 + \sqrt 2}{2}\right)^2 = \frac{6 + 2 + 2\sqrt{12}}{4} = \frac{8 + 4\sqrt 3}{4} = 2 + \sqrt 3$。两边都为正数，所以它们相等。

构造时，作底边从$-1$到$1$、腰长为2的三角形，其高为$\sqrt 3$。加2得到$2 + \sqrt 3$。再如@fig:rcc-square-root所示，用直径为$3 + \sqrt 3$的圆开平方。一个塔为$\mathbb{Q} \subset \mathbb{Q}(\sqrt 3) \subset \mathbb{Q}(\sqrt 3, \sqrt{2 + \sqrt 3})$。由恒等式，$\mathbb{Q} \subset \mathbb{Q}(\sqrt 2) \subset \mathbb{Q}(\sqrt 2, \sqrt 3)$是另一个塔。
:::

::: solution exr:rcc-which-polygons
六边形、十边形和十五边形是可构造的，而九边形和十八边形不可构造，因为9整除它们。

- 六边形：将三角形的每一段弧平分。
- 十边形：将五边形的每一段弧平分。
- 15边形：$\frac{2}{5} - \frac{1}{3} = \frac{1}{15}$。因此，从五边形的第二个顶点沿弧回到三角形的第一个顶点，这段弧是整个圆的十五分之一。
:::

::: solution exr:rcc-cos-22
由倍角公式，$\cos^2 22.5^\circ = \frac{1 + \cos 45^\circ}{2} = \frac{2 + \sqrt 2}{4}$，且$\cos 22.5^\circ > 0$。所以$\cos 22.5^\circ = \frac12\sqrt{2 + \sqrt 2}$。它位于塔$\mathbb{Q} \subset \mathbb{Q}(\sqrt 2) \subset \mathbb{Q}(\sqrt 2, \sqrt{2 + \sqrt 2})$中，因此该角可构造。

由$c = \cos 22.5^\circ$、$(4c^2 - 2)^2 = 2$可知，$c$是$8x^4 - 8x^2 + 1$的根。代入$y = 2x$；则$y^4 - 4y^2 + 2$在2处满足艾森斯坦准则。因此$c$的次数为4。
:::

::: solution exr:rcc-golden
由@prop:rcc-pentagon得$2\cos 72^\circ = \frac{\sqrt 5 - 1}{2}$。所以$1 + 2\cos 72^\circ = \frac{1 + \sqrt 5}{2} = \phi$。然后$\phi^2 = \frac{6 + 2\sqrt 5}{4} = \frac{3 + \sqrt 5}{2} = \phi + 1$。这个塔是$\mathbb{Q} \subset \mathbb{Q}(\sqrt 5)$。
:::

::: solution exr:rcc-first-step
直线是实轴$y = 0$。它与圆$x^2 + y^2 = 1$相交于$\pm 1$，与圆$(x - 1)^2 + y^2 = 1$相交于0和2。两圆方程相减得$2x - 1 = 0$，所以两圆相交于$\frac12 \pm \frac{\sqrt 3}{2}i$。新点是$-1$、$2$和$\frac12 \pm \frac{\sqrt 3}{2}i$。它们的坐标在$\mathbb{Q}(\sqrt 3)$中。

取$F = \mathbb{Q}$时，@prop:rcc-new-point-degree预测$F(\sqrt d)$（$d \in \mathbb{Q}$）。这里前两个交点取$d = 1$，它们是有理点；第三个交点取$d = 3$。
:::

::: solution exr:rcc-trisect-some
$30^\circ$的角可构造，因为$\cos 30^\circ = \frac{\sqrt 3}{2}$，且它三等分$90^\circ$。$15^\circ$的角是$30^\circ$的一半，且它三等分$45^\circ$。如果$\theta$可构造，那么$\theta$本身三等分$3\theta$。

对于$\cos\varphi = \frac{11}{16}$，将$c = \frac{a}{4}$代入$4c^3 - 3c = \frac{11}{16}$。乘以16得$a^3 - 12a - 11 = 0$。这里$a = -1$是一个根，且
$$ a^3 - 12a - 11 = (a + 1)(a^2 - a - 11) . $$
所以$c$的三个根是$-\frac14$和$\frac{1 \pm 3\sqrt 5}{8}$，都可构造。$4c^3 - 3c = \cos\varphi$的根是$\frac{\varphi}{3}$、$\frac{\varphi + 2\pi}{3}$、$\frac{\varphi + 4\pi}{3}$的余弦值。数值上，$\varphi \approx 46.57^\circ$，且$\cos(\varphi/3) = \frac{1 + 3\sqrt 5}{8} \approx 0.9635$。所以角$\varphi/3$可构造，并且$\varphi$可以三等分。
:::

::: solution exr:rcc-nine-gon
第一部分是@sec:rcc-trisect中检查的第一项。$x^3 - 3x + 1$的有理根将是$\pm 1$，其中的值为$-1$和$3$。因此，该三次多项式由@thm:irrt-degree-three不可约，且$2\cos 40^\circ$的次数为3。

如果正九边形可构造，那么$e^{2\pi i/9}$可构造，它的实部$\cos 40^\circ$也可构造。3不是2的幂，所以这是不可能的。@lem:rcc-prime-power也一致：$e^{2\pi i/9}$的次数是$3 \cdot 2 = 6$，不是2的幂。
:::

::: solution exr:rcc-fourth-root
$\sqrt[4]{2} = \sqrt{\sqrt 2}$在$\mathbb{Q} \subset \mathbb{Q}(\sqrt 2) \subset \mathbb{Q}(\sqrt[4]{2})$内，因此是可构造的。$\sqrt[3]{2}$不是，由@thm:rcc-cube可知。

和$s = \sqrt[4]{2} + \sqrt[3]{2}$不可构造。如果它可构造，那么$s - \sqrt[4]{2} = \sqrt[3]{2}$也可构造，因为可构造数构成一个域。积$\sqrt[3]{2}\cdot\sqrt[3]{4} = \sqrt[3]{8} = 2$可构造。所以不可构造的数，它们的和或积可以可构造。
:::

::: solution exr:rcc-cos-2pi-9
由@exr:rcc-nine-gon可知，$2\cos(2\pi/9)$是不可约三次多项式$x^3 - 3x + 1$的根。因此$\cos(2\pi/9)$的次数为3。由@lem:rcc-prime-power可知，$\zeta = e^{2\pi i/9}$的次数为6。

设$c = \cos(2\pi/9)$。则$\zeta + \zeta^{-1} = 2c$，所以$\zeta$是$x^2 - 2cx + 1$在$\mathbb{Q}(c)$上的根。因为$\zeta$不是实数，且$\mathbb{Q}(c) \subset \mathbb{R}$，这个二次多项式在$\mathbb{Q}(c)$上不可约。所以$[\mathbb{Q}(\zeta) : \mathbb{Q}(c)] = 2$，由塔律得$6 = 2 \cdot 3$。
:::

::: solution exr:rcc-quartic-tower
把$\beta^2$看作二次变量，$\beta^2 = 5 \pm 2\sqrt 6$。所以对$+$号，$\beta = \pm\sqrt{5 \pm 2\sqrt 6}$在塔$\mathbb{Q} \subset \mathbb{Q}(\sqrt 6) \subset \mathbb{Q}(\sqrt 6, \sqrt{5 + 2\sqrt 6})$中。对$-$号，用$\sqrt{5 - 2\sqrt 6}$代替$\sqrt{5 + 2\sqrt 6}$。

因为$(\sqrt 2 + \sqrt 3)^2 = 5 + 2\sqrt 6$，四个根是$\pm\sqrt 2 \pm \sqrt 3$。塔顶是$\mathbb{Q}(\sqrt 2 + \sqrt 3) = \mathbb{Q}(\sqrt 2, \sqrt 3)$，中间域是$\mathbb{Q}(\sqrt 6)$。经过$\mathbb{Q}(\sqrt 2)$或$\mathbb{Q}(\sqrt 3)$的塔都能到达同一个塔顶。
:::

::: solution exr:rcc-polygon-list
对包循环遍历就能做到：

```text
for n := 3; n <= 300; n++ {
    if construct.PowerOfTwo(construct.Phi(n)) != construct.Constructible(n) {
        panic(n)
    }
}
```

循环不会 panic，列表有 37 项，这正是测试`TestPhiAgrees`：

- 100 以内：3，4，5，6，8，10，12，15，16，17，20，24，30，32，34，40，48，51，60，64，68，80，85，96。
- 101 到 300：102，120，128，136，160，170，192，204，240，255，256，257，272。

大于 100 的最小奇数是$255 = 3 \cdot 5 \cdot 17$。下一个奇数是质数 257。
:::

::: solution exr:rcc-lean-power-of-two
如果 3 整除$2^n$，那么 3 整除 2，因为 3 是质数。这不对，`omega`能发现这一点：

```lean
example (n : ℕ) : ¬ (3 ∣ 2 ^ n) := by
  intro h
  have := Nat.Prime.dvd_of_dvd_pow Nat.prime_three h
  omega
```

在@thm:rcc-cube中，这个事实证明$\sqrt[3]{2}$的次数 3 不整除任何$2^n$。
:::

::: solution exr:rcc-phi-power-two
把$n = 2^k \prod p^{a}$写成整除$n$的奇素数$p$的乘积，其中$p^a$恰好整除$n$。那么
$$ \varphi(n) = \varphi(2^k)\prod p^{a - 1}(p - 1) , $$
且$\varphi(2^k)$是 1 或$2^{k-1}$。

假设$\varphi(n)$是 2 的幂。那么每个因子$p^{a-1}(p - 1)$都是 2 的幂。奇素数$p$不能整除它，所以$a = 1$。又$p - 1 = 2^m$，所以$p = 2^m + 1$。由@exr:rcc-fermat-form的第 1 部分，$m$是 2 的幂，且$p$是费马素数。

反过来，如果$n = 2^k p_1 \cdots p_r$，其中是互不相同的费马素数，那么$\varphi(n) = \varphi(2^k)\prod(p_i - 1)$，是若干 2 的幂的乘积。
:::

::: solution exr:rcc-trisect-criterion
1. @prop:rcc-new-point-degree与@thm:rcc-tower的证明里，从不曾用过底域是$\mathbb{Q}$这一点。把$\mathbb{Q}$换成包含各起点坐标的实数域$F$。同样的论证说明，可构造的点位于$F$的实二次扩张组成的塔上。添上$i$，得到一个建立在$F(i)$上的塔。反过来，用同样的归纳法，这个塔中的每个元素都能由 0、1 和$e^{i\varphi}$构造出来。
2. 角$\varphi$能被准确三等分，当且仅当$\cos(\varphi/3)$能由起点构造出来。由@eq:rcc-triple，它是$g = 4x^3 - 3x - \cos\varphi \in F[x]$的根。如果$g$在$F$中有根，那么$g$就是这个一次因式乘上一个二次因式，于是三个根都可构造。如果$g$在$F$中没有根，由于它是三次多项式，它在$F$上不可约。那么$\cos(\varphi/3)$在$F$上的次数是 3。而在$F(i)$上的塔里，每个元素在$F$上的次数都整除$2^{n+1}$。所以$\cos(\varphi/3)$不能由起点构造出来。
:::

::: solution exr:rcc-fermat-form
1. 假设$m$有一个奇数因子$q > 1$，写出$m = jq$。代入$y = 2^j$。由于$q$是奇数，$y + 1$整除$y^q + 1 = 2^m + 1$。且$1 < y + 1 < 2^m + 1$，所以$2^m + 1$不是质数。因此$m$没有大于1的奇数因子，它是2的幂。
2. $5 \cdot 2^7 + 1 = 641$，且$5^4 + 2^4 = 625 + 16 = 641$。所以模 641 有$5 \cdot 2^7 \equiv -1$。四次方得$5^4 \cdot 2^{28} \equiv 1$。因为$5^4 \equiv -2^4$，这给出$-2^{32} \equiv 1$，所以 641 整除$2^{32} + 1$。
3. 设$F_k = 2^{2^k} + 1$。由归纳法得$F_0 F_1 \cdots F_{k-1} = F_k - 2$：$(F_k - 2)F_k = (2^{2^k} - 1)(2^{2^k} + 1) = F_{k+1} - 2$。所以当$j < k$时，$F_j$和$F_k$的公因数整除 2。所有$F_k$都是奇数，因此两两互质。
:::

::: solution exr:rcc-countable
一个作图是一列有限个步骤。每一步从已作出的有限多个点中取两个点，再做三种操作之一。所以长度为$m$的作图只有有限多个，全部作图是可数个有限集的并。每个作图只作出有限多个点。所以可构造数可数。因为$\mathbb{R}$不可数，所以有些实数不可构造。

设$C$是可构造数构成的域。对每个$n$，数$\sqrt[2^n]{2}$在$C$中，因为它是 2 的$n$次方根。它是$x^{2^n} - 2$的根，而由艾森斯坦判别法（质数 2），它不可约。所以对每个$n$，都有$[C : \mathbb{Q}] \geq 2^n$，从而$C$不是有限扩张。$C$的每个元素都位于一个次数为$2^n$的塔中，这是有限扩张，所以它是代数数。
:::

::: solution exr:rcc-wantzel
1. 设这条链为$r_1, \dots, r_n$，其中$r_j^2 = d_j$由$r_1, \dots, r_{j-1}$经域运算得到。设$K_j = \mathbb{Q}(r_1, \dots, r_j)$。则$d_j \in K_{j-1}$，且$[K_j : K_{j-1}]$等于 1 或 2。根在$K_n$中，由塔律，$[K_n : \mathbb{Q}]$整除$2^n$。根的不可约多项式的次数等于根在$\mathbb{Q}$上的次数。它整除$[K_n : \mathbb{Q}]$，所以整除$2^n$。
2. $x^3 - 2$没有有理根，因此是三次不可约多项式，且3不能整除$2^n$。对于$4x^3 - 3x - a$，当$a = \pm\frac{u}{16}$时，令$y = 4x$。则$y^3 - 12y \mp u = 0$。对于$a = \pm\frac12, \pm\frac14, \pm\frac34$，其值$u$为8、4或12。有理根必为$u$的整数因数，逐一尝试可知不存在这样的根。对于$a = \frac{11}{16}$，$y = -1$是一个根；对于$a = -\frac{11}{16}$，$y = 1$也是一个根。这是@exr:rcc-trisect-some。
3. 若$p$边形可构造，则由@lem:rcc-prime-power知$e^{2\pi i/p}$的次数是 2 的幂$p - 1$。若$p^2$边形可构造，则$e^{2\pi i/p^2}$的次数是$p(p - 1)$，奇素数$p$整除它。这并非 2 的幂。
:::

::: solution exr:rcc-gauss
1. @exr:rcc-polygon-list的列表是高斯的列表：每一项都是2的幂乘以3、5、17和257中的不同质数。
2. 高斯断言，只有当$n$取这些值时，$n$边形才可构造。这就是@thm:rcc-polygon-necessary的内容。
3. 设$\eta_0 = \sum_{k \in S}\zeta^k$，$\eta_1$为其余八个非零剩余类的和。由于$1 + \zeta + \dots + \zeta^{16} = 0$，有$\eta_0 + \eta_1 = -1$。乘积$\eta_0\eta_1$展开有64项$\zeta^{s + t}$，其中包含$s \in S$和$t \notin S$。由于$-1 = 16 \in S$，$s + t \equiv 0$永远不会出现：否则$t = -s$将是平方数。乘以平方数$q$，会把和为$r$的配对映成和为$qr$的配对。对非平方数$m$，映射$(s, t) \mapsto (mt, ms)$把它们映成和为$mr$的配对。所以，每个非零$r$都是$64/16 = 4$个配对的和，从而$\eta_0\eta_1 = 4\eta_0 + 4\eta_1 = -4$。因此$\eta_0$和$\eta_1$是$x^2 + x - 4$的根。数值上$\eta_0 \approx 1.562$和$\eta_1 \approx -2.562$，它们等于$\frac{-1 \pm \sqrt{17}}{2}$。
:::
