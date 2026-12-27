---
title: 有限域上的不可约多项式
---

在$\mathbb{F}_p$处，恰好有$p^n$个首一多项式，次数为$n$，因为位于顶部下方的$n$个系数每个都可以取$p$种值。因此我们可以问：其中有多少个是不可约的？高斯找到了答案。这个答案来自一个多项式$x^{p^n} - x$，它恰好包含所有次数整除$n$的首一不可约多项式，每个出现一次。

## 计数

记$N_p(n)$为$\mathbb{F}_p$上$n$次首一**不可约多项式的个数**。$\mathbb{F}_2$上最初的几个值容易列举：

- 1次：$x$和$x + 1$，所以$N_2(1) = 2$；
- 2次：只有$x^2 + x + 1$，所以$N_2(2) = 1$；
- 3次：$x^3 + x + 1$和$x^3 + x^2 + 1$，所以$N_2(3) = 2$；
- 4次：$x^4 + x + 1$、$x^4 + x^3 + 1$和$x^4 + x^3 + x^2 + x + 1$，所以$N_2(4) = 3$。

由@thm:irrt-degree-three，三次多项式不可约当且仅当它没有根；四次多项式不可约当且仅当它没有根且不被$x^2 + x + 1$整除。@fig:irrt-f2-tree列出了$\mathbb{F}_2$上所有次数不超过4的首一多项式，不可约的多项式用【标记】表示。

::: figure fig:irrt-f2-tree {fig=a4-irrt-f2-tree width=0.98}
$\mathbb{F}_2$上次数1到4的首一多项式构成的树。每个多项式按其系数从上到下书写，所以$10011$对应$x^4 + x + 1$。$f$的两个子结点是$xf$和$xf + 1$。不可约多项式画成实心圆。第$n$列有$2^n$个多项式，其中有$N_2(n)$个实心圆，分别为2、1、2和3。
:::

## 根为一个整体域的多项式

主要事实是因式分解。其证明使用了域上多项式的形式导数$F$：对于$f = \sum a_i x^i$，令$Df = \sum i a_i x^{i - 1}$。这不需要取极限。导数是线性的，且满足乘积法则$D(fg) = (Df) g + f (Dg)$。乘积法则的两边关于$f$和$g$都是线性的，因此只需验证它在$f = x^i$和$g = x^j$的情况，此时两边均为$(i + j) x^{i + j - 1}$。

::: lemma lem:irrt-squarefree (一个平方因子能整除导数)
设$F$为一个域，$f, g \in F[x]$。若$g^2$整除$f$，则$g$整除$Df$。
:::

::: proof
写成$f = g^2 h$。由乘积法则，两边求导得$Df = 2g(Dg)h + g^2 Dh = g \cdot (2(Dg)h + g Dh)$。
:::

::: lean lem:irrt-squarefree
:::

::: proposition prop:irrt-frobenius-product ($x^{p^n} - x$的因式)
设$p$为素数，$n \geq 1$。在$\mathbb{F}_p[x]$中，
$$ x^{p^n} - x = \prod g , $$
其中$g$遍历$\mathbb{F}_p$上所有首一不可约多项式，且其次数整除$n$，每个多项式仅出现一次。
:::

::: proof
设$F = x^{p^n} - x$。证明分三步。

*无平方因子。* 假设$g^2 \mid F$，其中$\deg g \geq 1$。由@lem:irrt-squarefree，$g$整除$DF = p^n x^{p^n - 1} - 1$。但在$\mathbb{F}_p$中，$p^n = 0$，所以$DF = -1$，而不存在次数至少为1的多项式整除$-1$。

*F 的每个次数整除 n 的因式 g 都整除 F。* 设$g$是$d$次首一不可约多项式。由@thm:rquo-adjoin-root，$K = \mathbb{F}_p[x]/(g)$是域，且每个元素都能以唯一的方式写成$c_0 + c_1 \alpha + \dots + c_{d-1}\alpha^{d-1}$，其中$c_i$在$\mathbb{F}_p$中，$\alpha$是$x$的类。所以$K$有$p^d$个元素，其非零元群有$p^d - 1$个元素。由拉格朗日定理（@cor:cos-order-divides），对$K$中每个$\beta \neq 0$都有$\beta^{p^d - 1} = 1$。所以对$K$中每个$\beta$都有$\beta^{p^d} = \beta$，对$\beta = 0$也成立。用弗罗贝尼乌斯映射来说，$\operatorname{Fr}^d$是$K$上的恒等映射。若$d \mid n$，则$\operatorname{Fr}^n = (\operatorname{Fr}^d)^{n/d}$也是恒等映射。所以$\alpha^{p^n} = \alpha$，也就是说，$F$在$K$中的类是$0$，从而$g \mid F$。

F 的每一个不可约因式次数都整除 n。设 $g$ 是 $F$ 的一个首一不可约因式，次数为 $d$，且 $K$ 和 $\alpha$ 如前所述。则 $\alpha^{p^n} = \alpha$。映射 $\operatorname{Fr}^n$ 是一个环同态（@prop:idom-frobenius-hom），它固定了 $\mathbb{F}_p$ 中的每一个 $c$，因为 $c^p = c$（@cor:idom-fermat）。它也固定了 $\alpha$，因此固定了每一个 $c_0 + c_1 \alpha + \dots + c_{d-1}\alpha^{d-1}$。所以 $\operatorname{Fr}^n$ 是 $K$ 的恒等元，$\operatorname{Fr}^d$ 也是恒等元。将 $n = qd + r$ 除以 $0 \leq r < d$。则 $\operatorname{Fr}^r = \operatorname{Fr}^n \circ (\operatorname{Fr}^d)^{-q}$ 也是恒等元，因此 $K$ 中的所有 $p^d$ 元都是 $x^{p^r} - x$ 的根。若 $r \geq 1$，该多项式次数为 $p^r < p^d$，最多有 $p^r$ 个根（@thm:pring-roots）。所以 $r = 0$，且 $d \mid n$。

多项式$F$是首一的，因此它是其首一不可约因式的乘积（@prop:minp-unique-factorization）。根据上述三步，这些因式正是次数整除$n$的首一不可约$g$，且每个仅出现一次。
:::

对于$p = 2$和$n = 3$，该命题指出
$$ x^8 - x = x (x + 1)(x^3 + x + 1)(x^3 + x^2 + 1) , $$
事实上，次数相加得到$1 + 1 + 3 + 3 = 8$。不可约二次式$x^2 + x + 1$未出现，因为$2 \nmid 3$。

## 高斯公式

::: theorem thm:irrt-count (高斯关于不可约多项式的计数)
对每一个素数 $p$ 和每一个 $n \geq 1$，
$$ \sum_{d \mid n} d \, N_p(d) = p^n . $$
:::

::: proof
比较等式@prop:irrt-frobenius-product两边的次数。左边次数为$p^n$。右边，$n$的每个因式$d$贡献$N_p(d)$个$d$次因式。
:::

这个恒等式由$n$的真因式处的值确定$N_p(n)$，所以它给出了一个递推。这就是**高斯公式**。几个情形：

- $N_p(1) = p$，多项式 $x - c$；
- $N_p(2) = (p^2 - p)/2$;
- 对素数$\ell$，$N_p(\ell) = (p^\ell - p)/\ell$，因为$\ell$的因式是$1$和$\ell$；
- $N_p(4) = (p^4 - p^2)/4$，因为$p^4 = N_p(1) + 2N_p(2) + 4N_p(4)$和$N_p(1) + 2N_p(2) = p^2$。

第三行再次出现费马小定理：$N_p(\ell)$是整数，因此$\ell$整除$p^\ell - p$。莫比乌斯反演将递推关系转化为闭式公式（@exr:irrt-count-formula）。

::: corollary cor:irrt-exists (每一阶的不可约多项式)
对每一个素数 $p$ 和每一个 $n \geq 1$，
$$ \frac{p^n - p^{\lfloor n/2 \rfloor + 1}}{n} < N_p(n) \leq \frac{p^n}{n} . $$
特别地，$N_p(n) \geq 1$，且存在一个含$p^n$个元素的域。
:::

::: proof
上界成立，因为@thm:irrt-count中求和的各项至少为$0$。$n$的每一个真因数$d$都不超过$m = \lfloor n/2 \rfloor$，且$d N_p(d) \leq p^d$由$d$的上界得出。所以
$$ p^n - n N_p(n) = \sum_{d \mid n,\, d < n} d \, N_p(d) \leq \sum_{d=1}^{m} p^d = \frac{p^{m+1} - p}{p - 1} < p^{m + 1} . $$
这是下界。由于$m + 1 \leq n$，下界至少为$0$，所以$N_p(n) \geq 1$。对于一个不可约的$g$，其次数为$n$，域$\mathbb{F}_p[x]/(g)$有$p^n$个元素。
:::

所以，几乎恰好有$1/n$分数的次数为$n$的首一多项式是不可约的。@fig:irrt-count将$N_2(n)$与$2^n/n$进行比较。这与素数之间存在相似之处。一个具有$n$位数字的数是素数的概率大约为$1/(n \ln 10)$，根据素数定理；而一个次数为$n$的多项式不可约的概率大约为$1/n$。对于多项式而言，误差项很小且易于证明。

::: figure fig:irrt-count {fig=a4-irrt-count width=0.9}
记$N_2(n)$为$\mathbb{F}_2$上$n$次首一不可约多项式的个数，取$n = 1, \dots, 12$，在对数尺度上以点画出，旁边是曲线$2^n/n$。这些值是$2, 1, 2, 3, 6, 9, 18, 30, 56, 99, 186, 335$。从$n = 5$起，点与曲线已难以区分。
:::

## 搜索计数

一个程序可以通过测试每个首一多项式是否满足@alg:irrt-finite-field来计算不可约多项式。这种方法很慢，因为它需要测试$p^n$个多项式，但它是独立于理论的，并且能验证该公式。

::: algorithm alg:irrt-count (次数为 n 的首一不可约多项式的个数)
1. 设 $N = 0$
2. 对$\mathbb{F}_p$上$n$次首一的$f$中的每一个，共$p^n$个
3. | 若$f$不可约由@alg:irrt-finite-field，则将1加至$N$
4. 返回 $N$
:::

```go file=examples/A4/irreducible/irreducible.go region=count
// CountIrreducible returns the number of monic irreducible polynomials of
// degree n over F_p, by testing each of the p^n monic polynomials.
func CountIrreducible(p, n int) int {
    count := 0
    for _, f := range Monics(p, n) {
        if IsIrreducibleFp(f) {
            count++
        }
    }
    return count
}

// GaussCount returns the same number by Gauss's formula, in the form
// p^n = sum of d N(d) over the divisors d of n: N(n) is p^n minus the
// terms of the proper divisors, divided by n.
func GaussCount(p, n int) int {
    pw := func(k int) int {
        r := 1
        for i := 0; i < k; i++ {
            r *= p
        }
        return r
    }
    s := pw(n)
    for d := 1; d < n; d++ {
        if n%d == 0 {
            s -= d * GaussCount(p, d)
        }
    }
    return s / n
}
```

该软件包对两个函数在$p = 2$和$n \leq 10$之间、在$p = 3$和$n \leq 6$之间、在$p = 5$和$n \leq 4$之间，以及在$p = 7$和$n \leq 3$之间的比较结果进行检验。所有情况下结果一致。例如，$\mathbb{F}_3$上的首一不可约三次多项式共有$N_3(3) = (27 - 3)/3 = 8$个。

::: check chk:irrt-finite-fields
1. 计算 $N_3(2)$ 和 $N_5(2)$，并列出$\mathbb{F}_3$上的首一不可约二次多项式。
2. 由公式计算 $N_2(6)$。
3. 将$x^4 - x$因式分解为$\mathbb{F}_2$，并验证@prop:irrt-frobenius-product是否等于$n = 2$。
4. 为什么$x^9 - x$除以$\mathbb{F}_3$不能被$x^3 - x + 1$整除？
:::
