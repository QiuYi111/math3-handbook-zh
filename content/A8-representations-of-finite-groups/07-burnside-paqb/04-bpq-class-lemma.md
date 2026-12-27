---
title: Burnside 类引理
---

值$\chi(g)$是$\chi(1)$个单位根的和，因此$|\chi(g)| \le \chi(1)$。本节说明，互素的类大小会将该值推向两个端点之一：$\chi(g) = 0$或$|\chi(g)| = \chi(1)$。证明使用了关于单位根平均值的一个事实。我们通过原始单位根的求和来证明这一事实，因此无需使用伽罗瓦理论。

## 本原单位根之和

固定 $n \ge 1$，令 $\zeta = e^{2\pi i/n}$。第 $n$ 个单位根是 $\zeta^j$（其中 $1 \le j \le n$）。当 $\zeta^j$ 与 $j$ 互素时，这个根是本原根。它的各次幂给出全部 $n$ 个单位根。设 $n$ 是满足 $s$ 的 $j$ 的个数，于是 $s$ 就是欧拉函数在 $n$ 处的值。

::: proposition prop:bpq-primitive-sums (本原单位根的求和) is rational, which is long and left to a later pass"}
对每个整数$k$，对所有满足$j$且$1 \le j \le n$与$n$互素的$r_n(k) = \sum_j \zeta^{jk}$，其和都是整数。
:::

::: proof
我们对 $n$ 作归纳。对每个 $k$，当 $n \mid k$ 时，从 $1$ 到 $n$ 的所有 $j$ 对应的 $\zeta^{jk}$ 之和为 $n$，否则为 $0$；因为这是公比为 $\zeta^k$ 的等比数列求和。设 $e = \gcd(j, n)$ 和 $d = n/e$。则 $\zeta^j = \exp(2\pi i(j/e)/d)$，且 $j/e$ 与 $d$ 互素，所以 $\zeta^j$ 是一个本原的 $d$ 次单位根。这个 $d$ 是 $\zeta^j$ 的阶，因此是唯一的。所以 $n$ 次单位根按 $d$ 的因数 $d$ 分成各组的本原 $n$ 次单位根，并且
$$ \sum_{d \mid n} r_d(k) = \sum_{j=1}^n \zeta^{jk} \in \{0, n\} . $$
由归纳法，每个满足$d < n$的$r_d(k)$都是整数。因此$r_n(k)$是整数。
:::

当$n = 4$时，本原根是$\pm i$，$r_4(k) = i^k + (-i)^k$的取值依次为$2, 0, -2, 0$。当$n = p$为素数时，若$p \nmid k$，则和为$r_p(k) = -1$，否则为$r_p(k) = p - 1$。

::: lemma lem:bpq-galois-average (不变值是有理数) {lean="none: the proof needs the action of a Galois group on the values of characters, which is long and left to a later pass"}
设$c(x)$是有理系数多项式。若对每个与$n$互素的$j$都有$c(\zeta^j) = c(\zeta)$，则$c(\zeta)$是有理数。
:::

::: proof
写出$c(x) = \sum_k c_kx^k$。把$s$个相等的数$c(\zeta^j)$相加：
$$ s\,c(\zeta) = \sum_j \sum_k c_k\zeta^{jk} = \sum_k c_k\,r_n(k) . $$
右边由@prop:bpq-primitive-sums可知为有理数。除以$s$。
:::

## 单位根的平均

设 $\varepsilon_1, \dots, \varepsilon_d$ 是 $n$ 次单位根，设 $\alpha = (\varepsilon_1 + \dots + \varepsilon_d)/d$ 是它们的平均值。由三角不等式得 $|\alpha| \le 1$。当 $j$ 与 $n$ 互素时，我们称
$$ \alpha_j = \frac{\varepsilon_1^j + \dots + \varepsilon_d^j}{d} $$
为$\alpha$的伙伴。因此$\alpha_1 = \alpha$，且每个伙伴仍是$d$个单位根的平均值。

::: lemma lem:bpq-average (单位根的平均值) {lean="none: the proof needs the action of a Galois group on the values of characters, which is long and left to a later pass"}
设$\alpha$为$d$个$n$次单位根的平均值。若$\alpha$的所有伙伴$\alpha_j$都是代数整数，则$\alpha = 0$或$|\alpha| = 1$。
:::

::: proof
写出$\varepsilon_i = \zeta^{k_i}$和$a(x) = (x^{k_1} + \dots + x^{k_d})/d$，使得$\alpha_j = a(\zeta^j)$成立。设$j_1, \dots, j_s$为从$1$到$n$且与$n$互素的$j$，并设
$$ P(x) = \prod_{t=1}^s (x - \alpha_{j_t}) . $$
除符号外，$x^{s-m}$的系数是初等对称函数$e_m(\alpha_{j_1}, \dots, \alpha_{j_s}) = c_m(\zeta)$，其中
$$ c_m(x) = e_m\bigl(a(x^{j_1}), \dots, a(x^{j_s})\bigr) . $$
这个$c_m(x)$是有理系数多项式。设$i$与$n$互素。则$c_m(\zeta^i) = e_m(a(\zeta^{ij_1}), \dots, a(\zeta^{ij_s}))$。乘以$i$会把模$n$且与$n$互素的剩余类重新排列，且$a(\zeta^{ij})$只取决于$ij$模$n$。所以数列$a(\zeta^{ij_t})$就是数列$\alpha_{j_t}$换了顺序。由于$e_m$是对称函数，所以$c_m(\zeta^i) = c_m(\zeta)$，并且由@lem:bpq-galois-average可知$c_m(\zeta)$是有理数。

此外，$c_m(\zeta)$是代数整数$\alpha_j$的乘积之和，所以由@thm:bpq-ring可知它是代数整数。因此由@prop:bpq-rational可知它是整数，从而$P(x)$的系数是整数。写出$P(x) = x^rQ(x)$，其中$Q(0) \ne 0$。则$Q(0)$是非零整数，且
$$ |Q(0)| = \prod_{\alpha_j \ne 0} |\alpha_j| \le 1 . $$
所以 $|Q(0)| = 1$，并且每个非零伙伴的绝对值都是 $1$。这对 $\alpha = \alpha_1$ 成立。
:::

当$n = 5$时，平均值$\alpha = (1 + \zeta)/2$满足$|\alpha| \approx 0.809$，它既不是$0$也不是$1$。所以由@lem:bpq-average可知，某个伙伴不是代数整数。@fig:bpq-average画出了四个伙伴。它们的乘积$1/16$是$P$的常数项，且不是整数。第7.8节说明$\alpha$本身也不是代数整数。

::: figure fig:bpq-average {fig=a8-bpq-average width=0.85}
左图：单位圆上的五次单位根，以及平均值$\alpha = (1 + \zeta)/2$和它的四个伙伴$(1 + \zeta^j)/2$。当$j = 1, 4$时，它们的绝对值是$0.809$；当$j = 2, 3$时，是$0.309$。右图：用条形表示这些值，并标出它们的乘积$1/16$。多项式$P(x) = x^4 - \frac{3}{2}x^3 + x^2 - \frac{1}{4}x + \frac{1}{16}$的系数不是整数。
:::

## 共轭类引理

::: theorem thm:bpq-class-lemma (Burnside 共轭类引理) {lean="none: the proof needs the action of a Galois group on the values of characters, which is long and left to a later pass"}
设 $\chi \in \operatorname{Irr}(G)$，设 $C$ 是 $G$ 的一个类（共轭类），且 $\gcd(|C|, \chi(1)) = 1$。则对 $g \in C$，要么 $\chi(g) = 0$，要么 $|\chi(g)| = \chi(1)$。
:::

::: proof
设$\rho$是特征标为$\chi$的表示，设$d = \chi(1)$，并选取整数$a, b$满足$a|C| + bd = 1$。设$n$为$g$的阶。由@prop:chor-basic的第2部分可知，$\rho(g)$的特征值$\varepsilon_1, \dots, \varepsilon_d$是$n$次单位根，且$\alpha = \chi(g)/d$是它们的平均值。当$j$与$n$互素时，矩阵$\rho(g^j)$的特征值为$\varepsilon_i^j$，因此伙伴$\alpha_j$为$\chi(g^j)/d$。

因为$j$与$n$互素，$g$是$g^j$和$\langle g^j \rangle = \langle g \rangle$的幂，所以$g$与$g^j$和同样的元素可交换，并且有相同的中心化子。由 A3 的@prop:act-class-size可知，$g^j$所在的类$C_j$的大小为$|C|$。所以
$$ \alpha_j = \bigl(a|C| + bd\bigr)\frac{\chi(g^j)}{d} = a\,\omega_\chi(C_j) + b\,\chi(g^j) . $$
由@prop:bpq-central-integral、@prop:bpq-character-values和@thm:bpq-ring可知，这是代数整数。由@lem:bpq-average可知，$\alpha = 0$或$|\alpha| = 1$。
:::

第二种情况意味着，由@prop:chor-basic的第4部分可知，$\rho(g)$是数量矩阵。在$A_5$中，表里有五个格子的次数大于$1$，且其类的大小大于$1$，两者互素。@fig:bpq-a5-check标出了这些格子。每个格子中都取$0$。在$S_4$中，$(1\ 2)(3\ 4)$所在的类有$3$个元素，次数为$2$的$\chi_2$在该类上取值为$2$。这里$\rho(g) = I$，因为$(1\ 2)(3\ 4)$在$\chi_2$的核$V_4$中。

::: figure fig:bpq-a5-check {fig=a8-bpq-a5-check width=0.95}
$A_5$的表格，各列上方标出类的大小$1, 15, 20, 12, 12$。如果一个格子的次数与类的大小互素，且两者都大于$1$，就标记这个格子。五个被标记的格子是：类的大小为$20$时的次数$3$（出现两次）；大小为$15$时的次数$4$；以及两个大小为$12$的类上的次数$5$。每个被标记的格子都取$0$。
:::

## 机器检验

该包`examples/A8/algint`在第4章的表格中检验两种结果。它将一个值表示为$\zeta_m$的多项式，如同第3章所述。当多项式$\prod_j (x - c(\zeta_m^j))$在$j$中，且与$m$互素时，具有整数系数，则值$c(\zeta_m)$是一个代数整数，因为$c(\zeta_m)$是该多项式的一个根。

::: algorithm alg:bpq-central-character (中心特征)
输入：$G$的类，以及取值在$\mathbb{Q}(\zeta_m)$中的表格$T$。输出：值$\omega_\chi(C)$组成的表，或第一个不合格的值。

1. 对每一行$\chi$和满足$g \in C$的类$C$，计算$w = |C|\chi(g)/\chi(1)$。
2. 若$w$为有理数，则检验它是否为整数。
3. 否则，对$w = c(\zeta_m)$构造多项式$\prod_j (x - c(\zeta_m^j))$，并检验其系数是否为整数。
:::

```go file=examples/A8/algint/algint.go region=central
omega := make([][]characters.Cyc, len(T))
for n, chi := range T {
    d, _ := chi[0].Rational()
    for k, v := range chi {
        r := new(big.Rat).Quo(big.NewRat(int64(cl.Size[k]), 1), d)
        w := v.Scale(r)
        ok, err := Integral(w)
        if err != nil {
            return nil, err
        }
        if !ok {
            return nil, fmt.Errorf("the value of row %d at class %d is not an algebraic integer", n, k)
        }
        omega[n] = append(omega[n], w)
    }
}
return omega, nil
```

测试在$S_4$、$A_5$、$S_5$和$\mathrm{GL}_2(\mathbb{F}_3)$上都通过。对$S_5$，每个值都是整数。对$\mathrm{GL}_2(\mathbb{F}_3)$，次数为$2$的两个忠实特征的中心特征，在阶为$8$的元素所在的类上取值为$\pm 3i\sqrt 2$，这些值是$x^2 + 18$的根。

::: algorithm alg:bpq-class-lemma (互素的格子)
输入：$G$的类和表格$T$。输出：满足$\gcd(|C|, \chi(1)) = 1$的格子$(\chi, C)$，每个标为$0$或未标记；或第一个不满足@thm:bpq-class-lemma的格子。

1. 对每一行$\chi$和满足$\gcd(|C|, \chi(1)) = 1$的类$C$，对$g \in C$取$v = \chi(g)$。
2. 若$v = 0$，把该格子记为$0$。若$v\bar v = \chi(1)^2$，把它记为满。否则，失败。
:::

```go file=examples/A8/algint/algint.go region=class-lemma
var cells []Cell
for n, chi := range T {
    d, _ := chi[0].Rational()
    deg := d.Num().Int64()
    for k, v := range chi {
        if gcd(cl.Size[k], int(deg)) != 1 {
            continue
        }
        zero := characters.Equal(v, characters.Int(v.M, 0))
        full := characters.Equal(v.Mul(v.Conj()), characters.Int(v.M, deg*deg))
        if !zero && !full {
            return nil, fmt.Errorf("row %d, class %d: the value is not 0 and not of modulus %d", n, k, deg)
        }
        cells = append(cells, Cell{n, k, zero})
    }
}
return cells, nil
```

对每张表来说，$1$所在的类和一次特征所在的格子都是满格。除这些格子外，$S_5$还有四个格子，全都取$0$：次数$4$对应类型为$2^21$的$15$个元素；次数$5$对应阶为$5$的$24$个元素。在$\mathrm{GL}_2(\mathbb{F}_3)$中，两个次数为$3$的特征，在大小为$8$的两个类上为零，这两个类分别是阶为$3$和阶为$6$的元素。

::: check chk:bpq-class-lemma
1. 对$n = 4$计算$\alpha = (1 + i)/2$的伙伴，并判断$\alpha$是否为代数整数。
2. 在$S_4$中，哪些格子的次数大于$1$，且类的大小大于$1$，并且两者互素？这些格子的取值是多少？
3. 设$\chi(1) = 5$和$|C| = 12$。$\chi(g) = 1$能否对$g \in C$成立？
:::
