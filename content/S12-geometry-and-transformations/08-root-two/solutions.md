---
title: 答案与解法
---

::: answer chk:irr-diagonal
1. $5\sqrt{2}$ 厘米，约 $7.1$ 厘米。
2. $\sqrt{8}$。它是@fig:irr-meno(c)中倾斜正方形的边，也就是边长为2的正方形的对角线。所以$\sqrt{8} = 2\sqrt{2} \approx 2.83$。
3. $1.414^2 = 1.999396 < 2 < 2.002225 = 1.415^2$，所以 $1.414 < \sqrt{2} < 1.415$。
:::

::: answer chk:irr-search
1. $p = 4$，因为$\frac{4}{3} \approx 1.33$比$\frac{5}{3} \approx 1.67$更接近。然后$p^2 - 2q^2 = 16 - 18 = -2$。
2. $\left(\frac{7}{5}\right)^2 = \frac{49}{25} = 1.96$，小于 2。
3. 学生没有检验大于1000的分母。其中某个可能成立。搜索无法检验所有整数。
:::

::: answer chk:irr-proof
1. 奇数，因为15是奇数。所以这是@prop:irr-odd-square。
2. 每个分数都有一个值相同的最简形式：将分子和分母同时除以它们的最大公约数。所以如果$\sqrt{2}$是一个分数，它也是一个最简形式的分数。
3. $2q - p = 7$和$p - q = 5$。然后$(2q - p)^2 = 49$和$2(p - q)^2 = 50$。它们不相等，因为$17^2 = 289$不是$2 \cdot 12^2 = 288$。只有在精确解的情况下，图示才表示相等的面积。
:::

::: answer chk:irr-other-roots
1. $\sqrt{49} = 7$和$\sqrt{121} = 11$是有理数。$\sqrt{50}$和$\sqrt{200}$是无理数，因为$50 = 2 \cdot 5^2$和$200 = 2^3 \cdot 5^2$中2的指数为奇数。
2. 它是无理数。数 $\sqrt{3}$由 @thm:irr-whole-root可知是无理数，5 是有理数，因此 $5 + \sqrt{3}$由 @prop:irr-sum可知是无理数。
3. $\sqrt{3}$和$\sqrt{3}$。另一组是$\sqrt{6}$和$\frac{\sqrt{6}}{2}$，因为$\sqrt{6} \cdot \sqrt{6} = 6$。
:::

::: answer chk:irr-real-line
1. 在从0到1的线段上画一个边长为1的正方形。把圆规的针尖放在0处，张开到对角点。把圆规向右下方转到$\sqrt{2}$，再向左下方转到$-\sqrt{2}$，各做一个标记。
2. 平均数：$\frac{1}{2}\left(\frac{41}{29} + \frac{3}{2}\right) = \frac{1}{2} \cdot \frac{82 + 87}{58} = \frac{169}{116}$。
3. 有理数：$0.75 = \frac{3}{4}$，$\sqrt{16} = 4$和$0.\overline{12} = \frac{4}{33}$。无理数：$\sqrt{17}$，因为17不是完全平方数；以及$2\pi$，由@prop:irr-sum可知是无理数。
:::

::: solution exr:irr-diagonals
1. $3\sqrt{2} \approx 4.24$ 厘米。
2. $10\sqrt{2} \approx 14.14$ m.
3. $0.5\sqrt{2} \approx 0.71$ m.
:::

::: solution exr:irr-even-odd
1. 1. 奇数。2. 偶数。3. 奇数。4. 是：因为$n^2$是偶数，所以由@prop:irr-odd-square可知$n$是偶数。事实上$n = 12$。
:::

::: solution exr:irr-sort
1. 有理数：$\sqrt{25} = 5$。
2. 无理数：26 不是一个平方数。
3. 有理数：$\sqrt{0.36} = 0.6$。
4. 有理数：一个分数。
5. 无理数：$8 = 2^3$的指数是奇数。
6. 无理数：因为$\sqrt{5}$是无理数，所以由@prop:irr-sum可知$2 + \sqrt{5}$是无理数。
:::

::: solution exr:irr-closest
对于$q = 4$：$p = 6$，以及$36 - 32 = 4$。对于$q = 6$：$p = 8$，以及$64 - 72 = -8$。对于$q = 8$：$p = 11$，以及$121 - 128 = -7$。它们都不是0。
:::

::: solution exr:irr-squeeze-three
$1.7^2 = 2.89$和$1.8^2 = 3.24$，所以$1.7 < \sqrt{3} < 1.8$。然后$1.73^2 = 2.9929$和$1.74^2 = 3.0276$，所以$1.73 < \sqrt{3} < 1.74$。
:::

::: solution exr:irr-on-line
标出$\sqrt{2}$和$-\sqrt{2}$，如@alg:irr-compass和@chk:irr-real-line所示。对于$1 + \sqrt{2}$，把圆规的针尖放在1处，张开到从1到2的线段上边长为1的正方形的对角点，再向右下方转。
:::

::: solution exr:irr-root-three
每个整数都是$3k$、$3k + 1$或$3k + 2$。平方数都可以写成$(3k + 1)^2 = 3(3k^2 + 2k) + 1$或$(3k + 2)^2 = 3(3k^2 + 4k + 1) + 1$，它们都不是3的倍数。所以如果$p^2$是3的倍数，那么$p$就是3的倍数。现在假设$\frac{p}{q}$是最简形式，并且$p^2 = 3q^2$。那么$p^2$是3的倍数，所以$p = 3m$。于是$9m^2 = 3q^2$，所以$q^2 = 3m^2$，且$q$也是3的倍数。这与最简形式矛盾。
:::

::: solution exr:irr-factors
$12 = 2^2 \cdot 3$、$48 = 2^4 \cdot 3$、$50 = 2 \cdot 5^2$和$1000 = 2^3 \cdot 5^3$中2的指数是奇数，所以它们的平方根是无理数。$225 = 3^2 \cdot 5^2$和$1764 = 2^2 \cdot 3^2 \cdot 7^2$中只有偶指数，所以$\sqrt{225} = 15$和$\sqrt{1764} = 2 \cdot 3 \cdot 7 = 42$是有理数。
:::

::: solution exr:irr-half
$\sqrt{\frac{9}{4}} = \frac{3}{2}$是有理数。数$\frac{\sqrt{2}}{2}$是0或正数，而且$\left(\frac{\sqrt{2}}{2}\right)^2 = \frac{2}{4} = \frac{1}{2}$。所以$\sqrt{\frac{1}{2}} = \frac{\sqrt{2}}{2} = \frac{1}{2} \cdot \sqrt{2}$。由@prop:irr-sum（取$r = \frac{1}{2}$），可知它是无理数。
:::

::: solution exr:irr-meno-three
在边长为6的正方形内画出四个边长为3的正方形，再沿四条对角线画出斜放的正方形。这个斜放的正方形由四个面积为9的半正方形组成，所以面积是18。它的边长是$\sqrt{18} = 3\sqrt{2} \approx 4.24$。
:::

::: solution exr:irr-next
这些分数是$\frac{3}{2}$、$\frac{7}{5}$、$\frac{17}{12}$、$\frac{41}{29}$和$\frac{99}{70}$。数$p^2 - 2q^2$对于$\frac{1}{1}$是$-1$，之后是$1, -1, 1, -1, 1$。每一步符号都变化，大小保持为1。所以这些分数依次在$\sqrt{2}$的左右两侧出现。
:::

::: solution exr:irr-four
由$4m^2 = 4q^2$得到$m^2 = q^2$，所以$m = q$且$p = 2q$。没有说$q$是偶数，所以不存在矛盾。最简形式是$q = 1$和$p = 2$。证明必须到此结束，因为$\sqrt{4} = \frac{2}{1}$是分数，而正确的证明不能推出假命题。
:::

::: solution exr:irr-paper-a0
设短边为$s$米。长边是$\sqrt{2}\,s$，所以面积是$\sqrt{2}\,s^2 = 1$。于是$s^2 = \frac{1}{\sqrt{2}} \approx 0.7071$，得$s \approx 0.8409$米，约841毫米。长边是$\sqrt{2}\,s \approx 1.1892$米，约1189毫米。每对折一次，长边减半：A1约594毫米×841毫米，A2约420毫米×594毫米，A3约297毫米×420毫米，A4约210毫米×297毫米。
:::

::: hint exr:irr-pell
展开两个平方项并合并同类项。
:::

::: solution exr:irr-pell
$(p + 2q)^2 - 2(p + q)^2 = p^2 + 4pq + 4q^2 - 2p^2 - 4pq - 2q^2 = -(p^2 - 2q^2)$。所以$1$变成$-1$，$-1$变成$1$。新分母$p + q$比$q$大。如果$p^2 - 2q^2 = \pm 1$，那么$\left(\frac{p}{q}\right)^2 - 2 = \pm\frac{1}{q^2}$。所以这个分数的平方与2相差$\frac{1}{q^2}$，而且每步相差都更小。
:::

::: hint exr:irr-cube-root
参照@thm:irr-root-two的证明，取$p^3 = 2q^3$。奇数的立方是奇数。
:::

::: solution exr:irr-cube-root
假设$\left(\frac{p}{q}\right)^3 = 2$，其中$\frac{p}{q}$是最简形式。那么$p^3 = 2q^3$，所以$p^3$是偶数。奇数的立方是三个奇数的乘积，所以是奇数。因此$p$是偶数，即$p = 2m$。于是$8m^3 = 2q^3$，所以$q^3 = 4m^3$是偶数，且$q$是偶数。这与最简形式矛盾。
:::

::: hint exr:irr-two-roots
假设$\sqrt{2} + \sqrt{3} = s$是有理数，计算$s^2$。
:::

::: solution exr:irr-two-roots
假设$\sqrt{2} + \sqrt{3} = s$是有理数。由@thm:sqr-product可知$s^2 = 2 + 2\sqrt{2}\sqrt{3} + 3 = 5 + 2\sqrt{6}$。所以$\sqrt{6} = \frac{s^2 - 5}{2}$是有理数。但6不是完全平方数，所以由@thm:irr-whole-root可知$\sqrt{6}$是无理数。这是矛盾。
:::

::: hint exr:irr-between
先证明$0 < \frac{\sqrt{2}}{2} < 1$。再把@prop:irr-sum用两次。
:::

::: solution exr:irr-between
由于 $1 < 2 < 4$，我们有 $1 < \sqrt{2} < 2$，所以 $0 < \frac{\sqrt{2}}{2} < 1$。然后 $0 < (b - a) \cdot \frac{\sqrt{2}}{2} < b - a$，因此该数位于 $a$ 和 $b$ 之间。数 $\frac{b - a}{2}$ 是有理数且不为 0，所以 $\frac{b - a}{2} \cdot \sqrt{2}$ 是无理数（由 @prop:irr-sum）。然后 $a$ 加上这个数是无理数，由 @prop:irr-sum 再次得出。
:::
