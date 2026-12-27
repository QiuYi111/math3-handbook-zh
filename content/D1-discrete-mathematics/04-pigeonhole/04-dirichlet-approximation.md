---
title: 狄利克雷逼近定理
---

分数$22/7 = 3.142857\ldots$接近$\pi = 3.141592\ldots$，误差约为$0.0013$。分母为$q$时，分数$p/q$之间相隔$1/q$，所以对任意实数，总有一个分母为$q$的分数与它相差不超过$1/(2q)$。当$q = 7$时，这保证误差至多为$1/14 \approx 0.07$，而$22/7$的精度高出五十倍。这是巧合吗？鸽巢原理表明，对每个实数，总有一些分母能使逼近远好于$1/(2q)$。

对实数$\alpha$和整数$k$，定义
$$ f_k = k\alpha - \lfloor k\alpha \rfloor $$
为$k\alpha$的小数部分。它落在$[0, 1)$内，且$k\alpha - f_k = \lfloor k\alpha \rfloor$是整数。

::: theorem thm:dirichlet-approximation (狄利克雷逼近定理)
设$\alpha$为一个实数，$n \ge 1$为一个整数。则存在整数$p$和$q$，满足$1 \le q \le n$。
$$ \lvert q\alpha - p \rvert \le \frac{1}{n + 1} . $$ {#eq:pig-dirichlet}
:::

::: lean thm:dirichlet-approximation
:::

这是**狄利克雷逼近定理**。证明将$n + 2$个数放入$n + 1$个盒子中。

::: proof
考虑$n + 2$个数
$$ 0 = f_0, \ f_1, \ f_2, \ \dots, \ f_n, \ 1 . $$
其中的每一个都具有形式$k\alpha - p_k$，其中$k$是满足$0 \le k \le n$的整数，而$p_k$是整数：数$f_k$就是$k\alpha - \lfloor k\alpha \rfloor$，且$1 = 0 \cdot \alpha - (-1)$。它们全都落在$[0, 1]$中。将$[0, 1]$分成$n + 1$个盒子，
$$ \Bigl[0, \frac{1}{n+1}\Bigr), \ \Bigl[\frac{1}{n+1}, \frac{2}{n+1}\Bigr), \ \dots, \ \Bigl[\frac{n}{n+1}, 1\Bigr] , $$
每个盒子的长度为$1/(n + 1)$。由@thm:pigeonhole可知，这$n + 2$个数中有两个落在同一个盒子里，所以它们的距离至多为$1/(n + 1)$。

这两个数不是0和1，因为0在第一个盒子里，1在最后一个盒子里，而这两个盒子不同，这是因为$n \ge 1$。所以这两个数是$k\alpha - p_k$和$l\alpha - p_l$，且$k \ne l$。不妨设$k > l$，并令$q = k - l$和$p = p_k - p_l$。于是$1 \le q \le n$，且
$$ \lvert q\alpha - p \rvert = \bigl\lvert (k\alpha - p_k) - (l\alpha - p_l) \bigr\rvert \le \frac{1}{n + 1} . $$
:::

用@eq:pig-dirichlet除以$q$：分数$p/q$满足$\lvert \alpha - p/q \rvert \le 1/(q(n + 1))$。由于$q \le n < n + 1$，它小于$1/q^2$。所以误差至多约为间距$1/q$的平方，而不是间距本身。

对于$\alpha = \pi$和$n = 7$，八个数$f_0, \dots, f_7$大约是$0, 0.14, 0.28, 0.42, 0.57, 0.71, 0.85, 0.99$。它们与1一起构成九个数，分布在长度为$1/8$的八个方框中，同一方框中的两个数是$f_7 \approx 0.991$和$1$。这里$f_7 = 7\pi - 21$，因此证明得到$q = 7$、$p = 22$和$\lvert 7\pi - 22 \rvert \approx 0.0088 \le 1/8$。

@fig:dirichlet-circle展示了证明的另一种视角。将$[0, 1]$弯成周长为1的圆，使0和1变成同一点。$n + 1$个点$f_0, \dots, f_n$把圆分成$n + 1$段弧，总长度为1，因此由@prop:pig-average可知，至少有一段弧的长度不超过$1/(n + 1)$。这段弧的两个端点给出与之前相同的$p$和$q$。

::: figure fig:dirichlet-circle {fig=d1-dirichlet-circle width=0.5}
在周长为1的圆上，从顶部开始顺时针方向看，$f_k$表示$k\pi$在$k = 0, \dots, 7$时的分数部分。刻度把圆分成八段弧，每段长为$1/8$。$k = 0$和$k = 7$对应的点最接近，距离为$\lvert 7\pi - 22 \rvert \approx 0.0088$。
:::

该证明还给出了一个算法：计算这些数，把每个数放入对应的方框，在第一个被放入两次的方框处停止。程序`examples/D1/lis`正是这样做的；它的测试检查了若干个数$\alpha$以及所有$n \le 300$时是否满足这一界限，并发现$22/7$适用于$\pi$和$n = 10$。

```go file=examples/D1/lis/lis.go region=dirichlet
type point struct{ q, p int } // the number q*alpha - p in [0, 1]
box := make([]*point, n+1)
put := func(x float64, pt point) (int, int, bool) {
    b := min(int(x*float64(n+1)), n) // the box [b/(n+1), (b+1)/(n+1)), and 1 goes in the last box
    if old := box[b]; old != nil {
        dq, dp := pt.q-old.q, pt.p-old.p
        if dq < 0 {
            dq, dp = -dq, -dp
        }
        return dp, dq, true
    }
    box[b] = &pt
    return 0, 0, false
}
if p, q, ok := put(1, point{0, -1}); ok {
    return p, q
}
for k := 0; k <= n; k++ {
    fl := math.Floor(float64(k) * alpha)
    if p, q, ok := put(float64(k)*alpha-fl, point{k, int(fl)}); ok {
        return p, q
    }
}
panic("unreachable: n + 2 numbers in n + 1 boxes")
```

## 无穷多个优良分数

::: corollary cor:pig-dirichlet-infinite (无穷多个优良分数)
设$\alpha$为无理数。则存在无穷多个分数$p/q$，其中$p$和$q \ge 1$都是整数，使得
$$ \Bigl\lvert \alpha - \frac{p}{q} \Bigr\rvert < \frac{1}{q^2} . $$
:::

::: proof
假设只有有限个有理数$r_1, \dots, r_s$具有这一性质。由于$\alpha$是无理数，对每个$i$都有$\alpha \ne r_i$，因此最小距离$\delta = \min_i \lvert \alpha - r_i \rvert$为正数。（如果根本没有$r_i$，则取$\delta = 1$。）选取$n$使得$1/(n + 1) < \delta$成立。由@thm:dirichlet-approximation可知，存在$p$和$1 \le q \le n$满足$\lvert \alpha - p/q \rvert \le 1/(q(n+1)) < 1/q^2$，所以$p/q$具有该性质。但$\lvert \alpha - p/q \rvert \le 1/(n + 1) < \delta$，因此$p/q$不是任何一个$r_i$。这是矛盾。
:::

::: lean cor:pig-dirichlet-infinite
:::

对于有理数$\alpha = a/b$，该推论不成立：只有有限个分数满足这个不等式，正如@exr:pig-rational-dirichlet所示。因此，该推论可以作为判断无理性的方法，数论正是这样使用它的。Mathlib 把@thm:dirichlet-approximation表述为`Real.exists_int_int_abs_mul_sub_le`。

::: check chk:pig-dirichlet
1. 取$\alpha = \sqrt{2}$和$n = 5$。计算$f_1, \dots, f_5$到两位小数，并像证明中那样求出$p$和$q$。
2. 验证$\lvert \sqrt{2} - 7/5 \rvert < 1/25$和$\lvert \sqrt{2} - 17/12 \rvert < 1/144$。
3. 为什么证明需要在数列中包含数字 1，而不只是$f_0, \dots, f_n$？
:::
