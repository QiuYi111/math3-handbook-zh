---
title: 赫尔米特积分
---

我们希望找到使得所有数 $qe^k - p_k$ 都较小的整数 $q, p_1, \dots, p_m$。通过反复分部积分可以得到它们。

对于具有复系数的多项式 $f$，设
$$ F(z) = f(z) + f'(z) + f''(z) + \dots $$ {#eq:dliu-sum-derivatives}
和是有限的。定义给出 $F - F' = f$。

::: lemma lem:dliu-hermite-identity (埃尔米特恒等式) {lean="none: exercise exr:dliu-lean proves the real case"}
设 $f \in \mathbb{C}[x]$ 和 $t \in \mathbb{C}$。沿从 $0$ 到 $t$ 的线段积分。然后
$$ I(t) = \int_0^te^{t-u}f(u)\,du = e^tF(0) - F(t) . $$ {#eq:dliu-hermite-identity}
如果$\lvert f(u)\rvert \leq M$在该线段上，则$\lvert I(t)\rvert \leq \lvert t\rvert e^{\lvert t\rvert}M$。
:::

::: proof
设 $G(u) = -e^{t-u}F(u)$。则 $G'(u) = e^{t-u}(F(u) - F'(u)) = e^{t-u}f(u)$。因此 $G$是被积函数在 $\mathbb{C}$上的一个原函数，且由 @thm:cint-primitive-integral得 $I(t) = G(t) - G(0) = -F(t) + e^tF(0)$。在线段 $\lvert t - u\rvert \leq \lvert t\rvert$上，故有 $\lvert e^{t-u}\rvert \leq e^{\lvert t\rvert}$。长度估计（@thm:cint-estimate）给出了该上界。
:::

@eq:dliu-hermite-identity的左边可以很小，右边具有形式$qe^t - p$。如果$f$有整数系数且$t$是整数，那么$q = F(0)$和$p = F(t)$都是整数。怎样使积分变小？我们可以除以$F(0)$和$F(t)$的公因子。$f$的高阶零点会产生这样的因子。

::: lemma lem:dliu-factorials (零点产生阶乘) {lean="none: Mathlib has it inside LindemannWeierstrass.exp_polynomial_approx"}
设 $f \in \mathbb{Z}[x]$ 和 $k \in \mathbb{Z}$。

1. 如果 $f(x + k) = \sum_jc_jx^j$，那么 $F(k) = \sum_jj!\,c_j$。
2. 如果在$\mathbb{Z}[x]$中，$(x - k)^s$整除$f$，那么$s!$整除$F(k)$。
:::

::: proof
(1) 由多项式泰勒公式，$f^{(j)}(k) = j!\,c_j$。把这些数相加。(2) 在此条件下，对$j < s$有$c_j = 0$。对$j \geq s$，数$s!$整除$j!$。
:::

## $e$的幂的分数形式

设$m \geq 1$和$s \geq 1$。我们选择一个多项式，它在每个$1, \dots, m$处有$s$重零点，在$0$处有$s - 1$重零点：
$$ f(x) = x^{s-1}(x-1)^s(x-2)^s \cdots (x-m)^s . $$ {#eq:dliu-hermite-function}
@fig:dliu-hermite-function展示了其中一种情形。函数在其零点附近变化平缓，在零点之间数值较小。

::: figure fig:dliu-hermite-function {fig=t8-dliu-hermite-function width=0.8}
多项式$f(x) = x^2(x-1)^3(x-2)^3$，情形$m = 2$，$s = 3$。在应用因子$e^{1-u}$之前，阴影部分的面积为$I(1)$。
:::

::: proposition prop:dliu-hermite-fractions (埃尔米特分数) {lean="none: Mathlib has the version LindemannWeierstrass.exp_polynomial_approx"}
设$f$如@eq:dliu-hermite-function所示，并设
$$ Q = \frac{F(0)}{(s-1)!}, \qquad P_k = \frac{F(k)}{(s-1)!} \qquad (1 \leq k \leq m) . $$

1. $Q$和$P_1, \dots, P_m$是整数，且$s$整除每一个$P_k$。
2. $Q \equiv \bigl((-1)^mm!\bigr)^s$模$s$。
3. $\displaystyle\lvert Qe^k - P_k\rvert \leq ke^k\frac{m^{(m+1)s-1}}{(s-1)!}$，且当$m$固定时，在$s \to \infty$的过程中它趋于$0$。
:::

::: proof
(1) 由@lem:dliu-factorials，$(s-1)!$整除$F(0)$，且对$1 \leq k \leq m$，$s!$整除$F(k)$。(2) 写出$f = \sum_jc_jx^j$。于是$F(0) = \sum_{j \geq s-1}j!\,c_j$。含$j \geq s$的项都能被$s!$整除。第一个系数是$\prod_k(x-k)^s$在$0$处的值，所以$c_{s-1} = ((-1)^mm!)^s$。再除以$(s-1)!$。

(3) 由@lem:dliu-hermite-identity，左边为$\lvert I(k)\rvert/(s-1)!$。在$[0, m]$上，$f$的$(m+1)s - 1$个线性因子中每一个的绝对值都至多为$m$。所以在该区间上$\lvert f\rvert \leq m^{(m+1)s-1}$。阶乘的增长比任何幂$C^s$都快。
:::

这些整数有公分母$Q$，这正是@prop:dliu-criterion所需要的。第二部分将给出非零整数。

::: example ex:dliu-first-fractions ($e$的首批分数)
设 $m = 1$。对于 $s = 2$，我们有 $f(x) = x(x-1)^2 = x^3 - 2x^2 + x$ 和
$$ F(x) = (x^3 - 2x^2 + x) + (3x^2 - 4x + 1) + (6x - 4) + 6 = x^3 + x^2 + 3x + 3 . $$
所以$Q = F(0) = 3$，$P_1 = F(1) = 8$和$3e - 8 = 0.1548\ldots$

当$s = 3$时，我们有$f(x) = x^2(x-1)^3 = x^5 - 3x^4 + 3x^3 - x^2$。由@lem:dliu-factorials，$F(0) = 120 - 72 + 18 - 2 = 64$。对于$F(1)$，使用$f(x+1) = (x+1)^2x^3 = x^5 + 2x^4 + x^3$，所以$F(1) = 120 + 48 + 6 = 174$。除以$2! = 2$得$Q = 32$、$P_1 = 87$和$32e - 87 = -0.0149\ldots$。分数$\frac83$和$\frac{87}{32}$是$e$的连分数。
:::

::: example ex:dliu-hermite-two ($e$和$e^2$的分数)
设$m = 2$，$s = 5$。则
$$ Q = 1214222672, \qquad P_1 = 3300599425, \qquad P_2 = 8971959440 , $$
并且两个式子$Qe - P_1$和$Qe^2 - P_2$分别约为$0.00059$和$0.0015$。正如第一部分所说，两个分子都以$0$或$5$结尾。
:::

这些数字来自一个简短的程序。它使用$f(x+k)$的系数，如@lem:dliu-factorials所示。

```go file=examples/T8/hermite/dliu_fractions.go region=values
// DerivativeSum returns F(k) = f(k) + f'(k) + ... for the coefficients c of f.
func DerivativeSum(c []*big.Int, k int64) *big.Int {
    c, x := append([]*big.Int(nil), c...), big.NewInt(k)
    sum, fact := new(big.Int), big.NewInt(1)
    for i := range c {
        for j := len(c) - 2; j >= i; j-- {
            c[j] = new(big.Int).Add(c[j], new(big.Int).Mul(x, c[j+1]))
        }
        sum.Add(sum, new(big.Int).Mul(fact, c[i])) // c[i] belongs to x^i in f(x+k)
        fact.Mul(fact, big.NewInt(int64(i+1)))
    }
    return sum
}
```

## 步骤分为四步

埃尔米特的证明有一种在第4章至第9章中反复出现的形式。那些章节中的每个超越性证明都有四个步骤，如@fig:dliu-four-steps所示。

1. 假设一个关系成立。选择一个**辅助函数**，即具有许多高阶零点的多项式或解析函数。
2. 分析表明，由它构成的某个数很小。
3. 算术或代数表明这个数不为零。
4. 一个非零整数的绝对值至少为$1$，一个非零代数数也有类似的下界。这与步骤2相矛盾。

::: figure fig:dliu-four-steps {fig=t8-dliu-four-steps width=0.95}
关于数$N$的四个步骤。第2步和第4步中的界限相互矛盾。
:::

这里的辅助函数是$f$，见@eq:dliu-hermite-function，并且被具体写出来了。在第5章至第9章中，没有人能把它写出来。那里通过抽屉原理或行列式来证明它存在，第3步因此成为最难的一步。

::: check chk:dliu-hermite
1. 计算$F$和$I(t)$，取$f(x) = x^2$。
2. 设$m = 1$，$s = 1$。$Q$和$P_1$是什么？$Qe - P_1$是什么？
3. @prop:dliu-hermite-fractions的第二部分给出了$Q$模$s$的结果。在哪些$s$的情况下，如果$m = 2$，它表明$s \nmid Q$？
:::
