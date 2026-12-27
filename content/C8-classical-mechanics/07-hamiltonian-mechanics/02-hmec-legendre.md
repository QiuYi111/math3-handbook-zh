---
title: 凸函数的勒让德变换
---

固定点$q$，把$L$只看作$v$的函数。要从$p$回到$v$，必须解$\partial L/\partial v = p$。如果$L$关于$v$是凸的，该方程就是取最大值的条件；只要$L$增长得足够快，就总有一个解。

## 变换

设$f \colon \mathbb{R}^n \to \mathbb{R}$属于$C^1$类。本节再假设两个性质：

- $f$是严格凸的：$f((1 - s)v + sw) < (1 - s)f(v) + sf(w)$对于$v \ne w$和$0 < s < 1$；
- $f$的增长速度比每一个线性函数都快：$f(v)/\lvert v\rvert \to \infty$当$\lvert v\rvert \to \infty$时。

::: definition def:hmec-legendre-transform (凸函数的变换)
$f$的勒让德变换是函数
$$ g(p) = \sup_{v \in \mathbb{R}^n} \bigl( p \cdot v - f(v) \bigr) , \qquad p \in \mathbb{R}^n . $$ {#eq:hmec-transform}
:::

::: lean def:hmec-legendre-transform
:::

当$n = 1$时，@fig:hmec-legendre给出了图示。数$p \cdot v - f(v)$是过$0$、斜率为$p$的直线在$f$的图像上方的高度。我们找间隙最大的位置。在那里，图像的切线斜率为$p$。

::: figure fig:hmec-legendre {fig=c8-hmec-legendre width=0.72}
$f(v) = \frac14v^4$在$p = 1.5$处的变换。直线$pv$在$0$和$(4p)^{1/3}$之间位于图像上方。在图像切线与该直线平行的点$v_*$处，间隙最大。其高度为$g(p)$，切线与竖直轴交于$-g(p)$。
:::

::: proposition prop:hmec-legendre-involution (变换的变换)
设$f$属于$C^1$类，严格凸，且增长速度比任何线性函数都快。设$g$为其勒让德变换。

1. 对于每一个$p$，上确界恰好在一点$v$处取得，且这是$\nabla f(v) = p$的唯一解。因此$\nabla f \colon \mathbb{R}^n \to \mathbb{R}^n$是双射，且$g(p) = p \cdot v - f(v)$对$p = \nabla f(v)$成立。
2. 函数$g$属于$C^1$类，且$\nabla g$是$\nabla f$的反函数。两个映射都是连续的。
3. 函数$g$是严格凸的，并且增长速度比每一个线性函数都快，其Legendre变换为$f$。
4. 若$f$光滑且在其每一点的海森矩阵为正定矩阵，则$g$光滑。$f$在$v$处的海森矩阵与$g$在$p = \nabla f(v)$处的海森矩阵互为逆矩阵。
:::

::: proof
1. 修正 $p$。函数 $h(v) = f(v) - p \cdot v$ 是连续的，且 $h(v) \ge \lvert v\rvert\bigl( f(v)/\lvert v\rvert - \lvert p\rvert \bigr) \to \infty$。由 @prop:ext-coercive-min 知，它在某点处取得最小值，该点满足 $\nabla f(v) = p$。如果 $h$ 在两个点处取得最小值，那么它们之间的中点处的函数值会更小，因为 $h$ 严格凸。最后，$h$ 是凸的，因此每个满足 $v$ 且 $\nabla h(v) = 0$ 的点都是最小值点，由 @thm:convex-critical-global 可知。因此这个 $v$ 是唯一的。

2. 记$v(p)$为$\nabla f(v) = p$的解。先证明$v(p)$连续。设$p_j \to p$，且$v_j = v(p_j)$。由于$v_j$是最小值点，$f(v_j) - p_j \cdot v_j \le f(0)$。因此$f(v_j)/\lvert v_j\rvert \le \lvert p_j\rvert + f(0)/\lvert v_j\rvert$，其中$v_j \ne 0$。如果$v_j$无界，则沿某个子列，左边趋于$\infty$，而右边有界。所以它们有界。由@thm:bolzano-weierstrass-rn知，每个子列都有收敛子列，极限记为$w$。由于$\nabla f$连续，$\nabla f(w) = p$，所以$w = v(p)$。因此$v_j \to v(p)$。

    现在以$v(p)$作为动量$p'$的候选，以$v(p')$作为$p$的候选。这给出
    $$ (p' - p) \cdot v(p) \;\le\; g(p') - g(p) \;\le\; (p' - p) \cdot v(p') . $$ {#eq:hmec-squeeze}
    所以$g(p') - g(p) - (p' - p) \cdot v(p)$介于$0$和$\lvert p' - p\rvert\,\lvert v(p') - v(p)\rvert$之间。当$v(p') \to v(p)$时，函数$g$可微，且$\nabla g(p) = v(p)$，并且它是连续的。

3. 设 $p = (1 - s)p_0 + sp_1$，并设 $p_0 \ne p_1$ 和 $0 < s < 1$，且设 $v = v(p)$。则
    $$ g(p) = (1 - s)\bigl( p_0 \cdot v - f(v) \bigr) + s\bigl( p_1 \cdot v - f(v) \bigr) < (1 - s)g(p_0) + sg(p_1) , $$
    因为$\nabla f(v)$不可能既是$p_0$又是$p_1$。对于增长情况，令$R > 0$，取$v = Rp/\lvert p\rvert$。则$g(p) \ge R\lvert p\rvert - \max_{\lvert v\rvert \le R}f(v)$，所以$g(p)/\lvert p\rvert > R - 1$对所有足够大的$\lvert p\rvert$成立。因此，第1和第2部分对$g$成立。函数$p \cdot v - g(p)$在$p$上的上确界在$\nabla g(p) = v$处取得，即在$p = \nabla f(v)$处。其值为$p \cdot v - \bigl( p \cdot v - f(v) \bigr) = f(v)$。

4. $\nabla f$的导数是Hessian，它是可逆的。由@thm:inverse-function可知，逆映射$\nabla g$是光滑的，其在$p$处的导数是逆矩阵。
:::

::: lean prop:hmec-legendre-involution
:::

::: corollary cor:hmec-young (杨不等式)
对所有$\mathbb{R}^n$中的$v$和$p$，
$$ p \cdot v \le f(v) + g(p) , $$ {#eq:hmec-young}
当且仅当$p = \nabla f(v)$时取等。
:::

::: proof
这就是$g(p)$作为上确界的定义；等式情形用@prop:hmec-legendre-involution的第1部分。
:::

::: lean cor:hmec-young
:::

::: example ex:hmec-quadratic (二次型)
设$f(v) = \frac12v \cdot Wv$，矩阵$W$正定。则$p = Wv$，且
$$ g(p) = p \cdot W^{-1}p - \tfrac12p \cdot W^{-1}p = \tfrac12p \cdot W^{-1}p . $$
特别地，$\frac12\lvert v\rvert^2$的变换是它自身，$\frac12m\lvert v\rvert^2$的变换是$\lvert p\rvert^2/(2m)$，而@eq:hmec-young说的是$p \cdot v \le \frac12\lvert v\rvert^2 + \frac12\lvert p\rvert^2$。
:::

::: example ex:hmec-quartic ($\frac14\lvert v\rvert^4$的变换)
这里 $\nabla f(v) = \lvert v\rvert^2v$。如果这是 $p$，那么 $\lvert p\rvert = \lvert v\rvert^3$ 和 $p \cdot v = \lvert v\rvert^4$。所以
$$ g(p) = \lvert v\rvert^4 - \tfrac14\lvert v\rvert^4 = \tfrac34\lvert p\rvert^{4/3} . $$ {#eq:hmec-quartic}
当$n = 1$和$p = 8$时，得到$v = 2$和$g(8) = 16 - 4 = 12$。$f$的海森矩阵在$v = 0$处为$0$，所以第4部分不适用。事实上，$g$属于$C^1$类，但当$n = 1$时，$g''(p) = \frac13p^{-2/3}$在$0$附近无界。
:::

若$L$光滑，且在每个$q$处其海森矩阵$W$正定，$L$的增长速度快于$v$的任何线性函数，则$L$是超正则的。事实上，由@eq:hmec-fl-derivative知$\mathbb{F}L$是局部微分同胚，由第1部分知它是双射。势能对每个$q$只是给$L$加上一个常数。

## 用牛顿法求变换

对于$n = 1$，我们必须求解$f'(v) = p$，并使用一个递增函数$f'$。牛顿法在接近解附近收敛很快。但对于$f = \frac14v^4$，初始值$v = 0$具有$f''(0) = 0$，牛顿步无法定义。因此，该算法保持一个包含解的区间，并在牛顿步效果不佳时将区间一分为二。

::: algorithm alg:hmec-legendre (勒让德变换)
1. 具有本节性质的$f$，$f'$和$f''$适用于$n = 1$，以及一个数$p$
2. 令$a = -1$和$b = 1$；当$f'(a) > p$时，把$a$加倍；当$f'(b) < p$时，把$b$加倍
3. 设 $v = 0$
4. 重复：
5. $\quad$设 $r = f'(v) - p$；若 $r = 0$，则转到第9步
6. $\quad$若$r < 0$，则设$a = v$；否则设$b = v$
7. $\quad$设$w = \frac12(a + b)$；若$f''(v) > 0$且$\lvert r\rvert$至多为其上一值的一半，则将$w$设为距$v - r/f''(v)$最近的$[a, b]$点。
8. $\quad$若$w = v$在计算机的算术中，转到第9步；否则设置$v = w$
9. 返回 $v$ 和 $g(p) = pv - f(v)$
:::

第一轮没有上一次的$\lvert r\rvert$，可以取牛顿步。第2步会结束，因为$f'$取遍所有实数值且递增。在精确算术中，$v$收敛到解。假设第7步无限多次把区间减半，则$b - a \to 0$，解始终在$a$和$b$之间。否则，从某一轮起，每轮都把$\lvert r\rvert$减半，于是$f'(v) \to p$，再由@prop:hmec-legendre-involution的第2部分得$v \to (f')^{-1}(p)$。第5步到第8步是这段代码：

```go file=examples/C8/phaseflow/phaseflow.go region=legendre
v, last := 0.0, math.Inf(1)
for i := 0; i < 300; i++ {
    r := df(v) - p
    if r == 0 {
        break
    } else if r < 0 {
        a = v
    } else {
        b = v
    }
    w := a + (b-a)/2
    if h := d2(v); h > 0 && math.Abs(r) <= last/2 {
        w = math.Min(math.Max(v-r/h, a), b)
    }
    if w == v {
        break
    }
    v, last = w, math.Abs(r)
}
return v, p*v - f(v)
```

对于$f = \frac14v^4$和$p = 10$，初始区间是$[-1, 4]$。$v$的值依次为$0$、$2$、$2.166667$、$2.154504$和$2.154434692$，然后$\sqrt[3]{10} = 2.154434690$精确到所有打印位数。第一步是二分，因为$f''(0) = 0$。函数值为$g(10) = 16.158260$。$v$中有误差$\delta$时，$pv - f(v)$变化很小，因为该函数在解处的导数是$0$。

对于两个变量，函数`Legendre2`用海森矩阵按牛顿步降低$f(v) - p \cdot v$。如果某一步没有把函数降得足够多，它就缩短该步。在海森矩阵不正定的地方，它沿$p - \nabla f(v)$方向移动。

::: check chk:hmec-legendre
1. 求$f(v) = \cosh v$在$\mathbb{R}$上的变换。
2. 用$f = \frac14v^4$时的@cor:hmec-young来证明$pv \le \frac14v^4 + \frac34\lvert p\rvert^{4/3}$。对于$v = 2$，什么时候取等号？
3. 函数$f(v) = e^v$是严格凸的。当$p > 0$、$p = 0$和$p < 0$时，$\sup_v(pv - f(v))$分别是什么？哪一条假设不成立？
:::
