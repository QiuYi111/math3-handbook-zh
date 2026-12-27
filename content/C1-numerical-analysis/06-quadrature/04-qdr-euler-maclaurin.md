---
title: 复合规则与欧拉-麦克劳林公式
---

N1中的复合梯形法则$T_n$的误差为$c_1 h^{2} + O(h^{4})$（@prop:num-trapezoid-expansion），而龙贝格方法假定误差按$c_1 h^{2} + c_2 h^{4} + c_3 h^{6} + \cdots$延续下去。第5章发现了相反的极端情况：对于整个周期上的周期解析函数，同一法则的误差按几何级数下降（@prop:tgi-trapezoid-periodic）。这两个事实都来自同一个公式，它是L. 欧拉和C. 麦克劳林在1730年代至1740年代发现的。这个公式需要一族多项式。

## 伯努利多项式

::: definition def:qdr-bernoulli (伯努利多项式与伯努利数)
**伯努利多项式** $B_0, B_1, B_2, \dots$由 $B_0(x) = 1$定义，且对于 $k \ge 1$，
$$ B_k'(x) = k \, B_{k - 1}(x) , \qquad \int_0^1 B_k(x) \, dx = 0 . $$
**伯努利数**是 $B_k = B_k(0)$。
:::

::: lean def:qdr-bernoulli
:::

第一个条件确定了$B_k$直到一个常数，第二个条件确定了这个常数。从$B_0 = 1$开始：
$$ B_1(x) = x - \tfrac{1}{2} , \quad B_2(x) = x^{2} - x + \tfrac{1}{6} , \quad B_3(x) = x^{3} - \tfrac{3}{2} x^{2} + \tfrac{1}{2} x , \quad B_4(x) = x^{4} - 2x^{3} + x^{2} - \tfrac{1}{30} . $$
@fig:qdr-bernoulli画出它们。下面使用了三个性质。

1. $B_k(1) = B_k(0)$对于$k \ge 2$，因为$B_k(1) - B_k(0) = \int_0^1 B_k' = k \int_0^1 B_{k - 1} = 0$。
2. $B_k(1 - x) = (-1)^{k} B_k(x)$. 这些多项式$(-1)^{k} B_k(1 - x)$满足定义中的两个条件，因此它们是$B_k$。
3. $B_{2k + 1} = 0$对于$k \ge 1$。由性质2结合$x = 0$、$B_{2k + 1}(1) = -B_{2k + 1}(0)$，以及性质1可知，这两个值相等。

由定义进行归纳，得$B_k(x) = \sum_{j = 0}^{k} \binom{k}{j} B_j \, x^{k - j}$。在$x = 1$处利用性质1可得递推关系。
$$ \sum_{j = 0}^{k} \binom{k + 1}{j} B_j = 0 , \qquad k \ge 1 , $$ {#eq:qdr-bernoulli-recurrence}
它可用来计算$B_1 = -\frac{1}{2}, B_2 = \frac{1}{6}, B_4 = -\frac{1}{30}, B_6 = \frac{1}{42}, B_8 = -\frac{1}{30}, B_{10} = \frac{5}{66}, B_{12} = -\frac{691}{2730}$。Go函数用精确分数运行它：

```go file=examples/C1/quad/quad.go region=euler-maclaurin
B := make([]*big.Rat, m+1)
B[0] = big.NewRat(1, 1)
for k := 1; k <= m; k++ {
    s := new(big.Rat)
    for j := 0; j < k; j++ {
        c := new(big.Rat).SetInt(new(big.Int).Binomial(int64(k+1), int64(j)))
        s.Add(s, c.Mul(c, B[j]))
    }
    B[k] = s.Quo(s.Neg(s), big.NewRat(int64(k+1), 1)) // C(k+1, k) = k + 1
}
return B
```

::: figure fig:qdr-bernoulli {fig=c1-qdr-bernoulli width=0.85}
伯努利多项式$B_1$至$B_4$画在$[0, 1]$上。$B_1$和$B_3$（虚线）关于$x = \frac{1}{2}$为奇函数，$B_2$和$B_4$（高亮色）为偶函数，正如性质2所述。每个多项式在$[0, 1]$上的积分都是0。偶函数在两端取相同的值$B_{2k}$，而$B_3$在两端的值都是0。
:::

## 公式

::: theorem thm:qdr-euler-maclaurin (欧拉-麦克劳林公式) {lean="none: Mathlib has the Bernoulli polynomials, but not the Euler-Maclaurin formula"}
设$f \in C^{2m}[a, b]$与$m \ge 1$，设$h = (b - a)/n$，设$\tilde{B}_{2m}$为周期为1的函数，在$[0, 1)$上等于$B_{2m}$。则
$$ T_n(f) - \int_a^b f = \sum_{k = 1}^{m} \frac{B_{2k}}{(2k)!} \, h^{2k} \bigl( f^{(2k - 1)}(b) - f^{(2k - 1)}(a) \bigr) + R_m , $$ {#eq:qdr-euler-maclaurin}
其中
$$ R_m = -\frac{h^{2m}}{(2m)!} \int_a^b \tilde{B}_{2m}\Bigl( \frac{x - a}{h} \Bigr) f^{(2m)}(x) \, dx , \qquad \lvert R_m \rvert \le C_m \, (b - a) \, h^{2m} \max_{[a, b]} \lvert f^{(2m)} \rvert , $$
其中 $C_m = \max_{[0, 1]} \lvert B_{2m} \rvert/(2m)!$。
:::

::: proof
首先令 $g \in C^{2m}[0, 1]$、$n = 1$ 和 $h = 1$。由于 $B_1' = 1$ 和 $B_1(1) = -B_1(0) = \frac{1}{2}$，分部积分得到
$$ \int_0^1 g = \int_0^1 B_1' g = \frac{g(0) + g(1)}{2} - \int_0^1 B_1 g' . $$
所以梯形公式的误差是 $\int_0^1 B_1 g'$。再用 $B_1 = B_2'/2$分部积分，然后用 $B_2/2 = B_3'/3!$分部积分，依此类推。每一步都具有如下形式
$$ \int_0^1 \frac{B_{j}}{j!} g^{(j)} = \Bigl[ \frac{B_{j + 1}}{(j + 1)!} g^{(j)} \Bigr]_0^1 - \int_0^1 \frac{B_{j + 1}}{(j + 1)!} g^{(j + 1)} . $$
由性质1可知括号为$\frac{B_{j + 1}}{(j + 1)!} (g^{(j)}(1) - g^{(j)}(0))$，由性质3可知当$j + 1$为奇数时括号为零。步骤的符号交替变化，因此剩下的括号均为$j + 1$为偶数的情况，且它们均带有符号$+$。经过$2m - 1$步后，
$$ \frac{g(0) + g(1)}{2} - \int_0^1 g = \sum_{k = 1}^{m} \frac{B_{2k}}{(2k)!} \bigl( g^{(2k - 1)}(1) - g^{(2k - 1)}(0) \bigr) - \int_0^1 \frac{B_{2m}}{(2m)!} g^{(2m)} . $$
现在取区间$[x_i, x_i + h]$，令$g(s) = f(x_i + sh)$，于是$g^{(j)}(s) = h^{j} f^{(j)}(x_i + sh)$。将该恒等式乘以$h$。左边成为该区间上的梯形误差，括号项变成$\frac{B_{2k}}{(2k)!} h^{2k} (f^{(2k - 1)}(x_{i + 1}) - f^{(2k - 1)}(x_i))$，最后的积分变成$\frac{h^{2m}}{(2m)!} \int_{x_i}^{x_{i + 1}} \tilde{B}_{2m}((x - a)/h) f^{(2m)}(x) \, dx$。对$n$个区间求和。括号项相消后，只留下$b$和$a$处的值；各积分合并为$R_m$。$R_m$的界由$\lvert \tilde{B}_{2m} \rvert \le (2m)! \, C_m$得出。
:::

恒等式@eq:qdr-euler-maclaurin是**欧拉-麦克劳林公式**。对于$m = 1$，第一项是$\frac{B_2}{2} h^{2} (f'(b) - f'(a)) = \frac{h^{2}}{12} (f'(b) - f'(a))$，即@prop:num-trapezoid-expansion项。接下来的项是$-\frac{h^{4}}{720} (f'''(b) - f'''(a))$和$\frac{h^{6}}{30240} (f^{(5)}(b) - f^{(5)}(a))$。

## 三个推论

*兰兰的方法。* @eq:qdr-euler-maclaurin 表明 $T_n(f) = I + c_1 h^{2} + c_2 h^{4} + \dots + c_{m - 1} h^{2m - 2} + O(h^{2m})$ 中含有与 $c_k$ 无关的常数 $h$。这是 @alg:romberg 的前提：表格的第 $j$ 列消除了项 $c_j h^{2j}$。@fig:qdr-romberg 给出了 $\int_0^1 e^{x} \, dx$ 的结果。每一列的收敛速度都快于前一列，表格的右上角在 $2.2 \cdot 10^{-16}$ 处达到，使用了 $f$ 的 33 个值。

::: figure fig:qdr-romberg {fig=c1-qdr-romberg width=0.95}
罗姆伯格表中 $R(k, j)$ 到 $\int_0^1 e^{x} \, dx$ 对 $k$ 的误差，使用 $2^{k} + 1$ 的 $f$ 值；$j = 0$ 列为梯形法则，每行误差减少 4 倍；$j = 1$（带重音）列为辛普森法则，每行误差减少 16 倍。$j$ 列每行误差减少 $4^{j + 1}$ 倍，直到达到舍入水平。底部的短线表示第 5 列。
:::

*端点修正。* 已知两端点的奇数阶导数时，可以把这些项减去。对于$\int_0^1 e^{x}$，取 $n = 8$，$T_8$的误差减去前$m$项后，在$m = 0, 1, 2, 3$时依次为$2.2 \cdot 10^{-3}$、$5.8 \cdot 10^{-7}$、$2.2 \cdot 10^{-10}$和$8.5 \cdot 10^{-14}$。Go 函数`TrapezoidCorrected`实现了这一过程。把导数换成端点附近函数值的差，就得到经典的格雷戈里公式。

*周期函数。* 若$f$光滑且以$b - a$为周期，则所有端点项都为零，对每个$m$都有$\lvert T_n(f) - I \rvert \le C_m (b - a) h^{2m} \max \lvert f^{(2m)} \rvert$成立。误差比$h$的任何幂次都衰减得快。对解析函数$f$，第 5 章把这一点加强为几何衰减率。@fig:qdr-trapezoid-periodic比较了$f(x) = e^{\cos x}$在整个周期$[0, 2\pi]$上和在$[0, \frac{\pi}{2}]$上的情形。在整个周期上，$n = 16$给出$4.4 \cdot 10^{-15}$。在四分之一周期上，$f'(\frac{\pi}{2}) = -1 \ne f'(0) = 0$存在，@eq:qdr-euler-maclaurin的首项不为零，$n^{2}$倍误差趋于$\frac{1}{12} (\frac{\pi}{2})^{2} = 0.2056$。

::: figure fig:qdr-trapezoid-periodic {fig=c1-qdr-trapezoid-periodic width=0.95}
梯形法则$T_n$对$\int e^{\cos x} \, dx$的误差随$n$变化。在整个周期$[0, 2\pi]$（带重音的曲线）上，误差按几何级数衰减，在$n = 14$时达到舍入误差水平。在$[0, \frac{\pi}{2}]$（黑色曲线）上，端点项不抵消，误差只按$n^{-2}$衰减，从$n = 4$时的$1.3 \cdot 10^{-2}$降到$n = 64$时的$5.0 \cdot 10^{-5}$。
:::

当$m \to \infty$时，级数一般并不收敛，因为$B_{2k}/(2k)!$的增长像$\pm 2/(2\pi)^{2k}$，而$B_{2k}$比任何幂函数增长得都快。该公式在使用时取固定的较小$m$。

反例：对$f(x) = \sqrt{x}$在$[0, 1]$上，导数在 0 处无界，即使取$m = 1$，定理也不适用，且不存在按$h^{2}$的幂展开的级数。$T_n$的误差按$h^{3/2}$衰减，从$n = 4$时的$-2.3 \cdot 10^{-2}$降到$n = 256$时的$-5.0 \cdot 10^{-5}$。罗姆伯格方法在这里假定了错误的规律，收益很小。

::: pitfall pit:qdr-periodic-full-period
周期函数的快速收敛要求区间恰好包含整数个周期。同一个光滑周期函数$f$只取部分周期时，只能得到一般函数的$h^{2}$收敛速度，如@fig:qdr-trapezoid-periodic中的黑点所示。
:::

::: check chk:qdr-euler-maclaurin
1. 利用@def:qdr-bernoulli中的两个条件，由$B_2$求$B_3$。
2. 取$m = 1$，对$f(x) = x^{2}$在$[0, 1]$上验证@eq:qdr-euler-maclaurin，并取$n = 1$，此时$R_1 = 0$。
3. 兰兰解释：为什么当$k$不是$n$的倍数时，用$n$个点的梯形法则可以精确算出$\cos kx$在$[0, 2\pi]$上的积分。
:::
