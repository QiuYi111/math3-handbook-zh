---
title: 五次方程 x⁵ − 4x + 2
---

本节证明$f = x^5 - 4x + 2$在$\mathbb{Q}$上的伽罗瓦群为$S_5$。A3介绍了群论，并引用了两个域论的事实（@sec:solv-galois）。这两个事实现在都被证明了。论证分为四个步骤：不可约性、实根、复共轭以及关于$S_p$生成元的一个引理。

## 不可约性与实根

多项式$f$在2处是艾森斯坦多项式：素数2整除$-4$和$2$，不整除首项系数1，4也不整除2。所以$f$在$\mathbb{Q}$上不可约（@thm:irrt-eisenstein）。它在特征0下是可分的（@thm:sepn-char-zero），因此在$\mathbb{C}$中有五个互异的根。

::: proposition prop:quin-real-roots (三个实根)
多项式$f = x^5 - 4x + 2$有且仅有三个实根，分别位于区间$(-2, -1)$、$(0, 1)$和$(1, 2)$内。
:::

::: proof
值$f(-2) = -22$、$f(-1) = 5$、$f(0) = 2$、$f(1) = -1$和$f(2) = 26$在这三个区间上各自变号。由介值定理（@thm:intermediate-value），$f$在每个区间内都有一个根。假设$f$有四个实根$a < b < c < d$。由罗尔定理（@thm:rolle），$f'$会在$(a, b)$、$(b, c)$和$(c, d)$内各有一个零点，这是三个不同的点。但$f'(x) = 5x^4 - 4$只有两个实零点$\pm(4/5)^{1/4}$。所以$f$恰好有三个实根。
:::

::: lean prop:quin-real-roots
:::

另外两个根不是实数。由于$f$的系数是实数，$f(\bar z) = \overline{f(z)}$，所以它们构成一对共轭复数$z, \bar z$。数值上，这些根约为$-1.5185$、$0.5085$、$1.2436$和$-0.1168 \pm 1.4384\,i$（@fig:quin-x5-roots）。

::: figure fig:quin-x5-roots {fig=a5-quin-x5-roots width=0.95}
$x^5 - 4x + 2$的根。左图：图像三次穿过坐标轴，临界点$\pm(4/5)^{1/4} \approx \pm 0.9457$已标出。右图：平面上的五个根，按$\alpha_1, \dots, \alpha_5$编号。复共轭固定$\alpha_1, \alpha_2, \alpha_3$，交换$\alpha_4$和$\alpha_5$，即换位$(4\ 5)$。
:::

用导数数实根，前提是导数比较简单。斯图姆序列可以对任何系数为有理数的多项式精确地数出实根。设$p$是$\mathbb{Q}$上没有重根的多项式。令$p_0 = p$，$p_1 = p'$，再令$p_{k+1}$是$p_{k-1}$除以$p_k$所得余式的相反数，如此继续，直到余式为0。对于$a \in \mathbb{R}$，令$V(a)$为$p_0(a), p_1(a), \dots$中符号变化的次数，跳过零。斯图姆定理[@sturm1835]指出，如果$a < b$，且二者都不是根，那么$p$在$(a, b)$中恰有$V(a) - V(b)$个根。再结合首项系数的符号，就能数出全部实根。

::: algorithm alg:quin-sturm (用斯图姆序列数实根的个数)
输入：$p$无重根，$a < b$不是$p$的根。

1. $p_0 \gets p$ 和 $p_1 \gets p'$
2. 当$p_{k-1}$除以$p_k$的余数$r$不为0时，令$p_{k+1} \gets -r$
3. 返回$V(a) - V(b)$，即符号变化次数的减少量
:::

```go file=examples/A5/quintic/quintic.go region=sturm
seq := []Poly{p.trim(), p.Derivative()}
for {
    r := rem(seq[len(seq)-2], seq[len(seq)-1])
    if len(r) == 0 {
        break // the last entry is a gcd of p and p'
    }
    for i := range r {
        r[i].Neg(r[i]) // the next entry is minus the remainder
    }
    seq = append(seq, r)
}
```

```go file=examples/A5/quintic/quintic.go region=count
seq := Sturm(p)
return variations(signsAt(seq, a)) - variations(signsAt(seq, b))
```

对$f = x^5 - 4x + 2$，这个序列很短。$f$除以$5x^4 - 4$的余数是$-\tfrac{16}{5}x + 2$，所以$p_2 = \tfrac{16}{5}x - 2$。它的根是$x = 5/8$，且$p_1(5/8) = -13259/4096$，因此$p_3 = 13259/4096$。在$-\infty$处，符号为$-, +, -, +$，变化三次。在$+\infty$处，符号为$+, +, +, +$，没有变化。所以$f$有$3 - 0 = 3$个实根，与@prop:quin-real-roots的结论一致。

## 复共轭

设$L \subseteq \mathbb{C}$为$f$关于$\mathbb{Q}$的分裂域，由五个根生成。

::: proposition prop:quin-conjugation (伽罗瓦群中的复共轭)
设$f \in \mathbb{Q}[x]$可分离，其分裂域为$L \subseteq \mathbb{C}$。复共轭将$L$映射到自身，其在$L$上的限制$c$属于$\operatorname{Gal}(L/\mathbb{Q})$。作为根的置换，$c$固定所有实根，并将每个非实根与其共轭根互换。若$f$恰好有两个非实根，则$c$是一个对换。
:::

::: proof
共轭 $z \mapsto \bar z$ 是 $\mathbb{C}$ 的一个自同构，且固定 $\mathbb{Q}$。由于 $f$ 的系数为有理数，$f(\bar\alpha) = \overline{f(\alpha)} = 0$ 对每个根 $\alpha$ 成立，因此共轭会置换这些根。域 $L$ 由这些根生成，所以共轭将 $L$ 映射到 $L$。它自身是逆运算，因此将 $L$ 映射到 $L$，且其在 $L$ 上的限制是 $\mathbb{Q}$ 上的自同构。一个根被固定当且仅当它是实数根。由于恰好有两个非实根，$c$ 会交换这两个非实根并固定其余根。
:::

::: lean prop:quin-conjugation
:::

## 一个循环与一个对换

::: proposition prop:quin-cycle-transposition (一个$p$-循环和一个对换生成$S_p$)
设$p$为质数。一个$p$-循环与任意一个对换生成$S_p$。
:::

::: proof
设$\sigma$为$p$-循环，$\tau = (a\ b)$为对换。$\sigma$的幂在$\{1, \dots, p\}$上传递地作用，所以对某个$k$有$\sigma^k(a) = b$，且$0 < k < p$。由于$p$是质数，$\sigma^k$的阶为$p$，所以它仍是$p$-循环。它与$\sigma$生成同一个循环群，所以$\sigma$和$\tau$生成的群与$\sigma^k$和$\tau$生成的群相同。重新编号，使得$\sigma^k = (1\ 2\ \dots\ p)$，其中$a = 1$且$b = 2$。共轭得到$\sigma^{kj}(1\ 2)\sigma^{-kj} = (1 + j\ \ 2 + j)$（@eq:alt-relabel）。所以这个群包含所有相邻对换$(1\ 2), (2\ 3), \dots, (p - 1\ \ p)$，而这些对换生成$S_p$（@prop:alt-transpositions-generate）。
:::

::: lean prop:quin-cycle-transposition
:::

素数这个条件很重要。在$S_4$中，4-循环$(1\ 2\ 3\ 4)$和对换$(1\ 3)$生成阶为8的二面体群，即以$1, 2, 3, 4$为顶点（@exr:quin-s4-not-generated）的正方形的对称群。@fig:quin-generate展示了$p = 5$时的证明。

::: figure fig:quin-generate {fig=a5-quin-generate width=0.95}
生成$S_5$。左图：5-循环$\sigma = (1\ 2\ 3\ 4\ 5)$使五边形旋转，$\tau = (1\ 2)$交换两个相邻顶点。右图：对$j = 0, 1, 2, 3$，共轭$\sigma^j\tau\sigma^{-j}$是四个相邻对换$(1\ 2)$、$(2\ 3)$、$(3\ 4)$和$(4\ 5)$，它们生成$S_5$。
:::

计算机用 A3 中的 Schreier-Sims 算法，求出由给定置换生成的群的阶。这个包对它进行了封装。

::: algorithm alg:quin-generate (置换群的阶)
1. 从循环记号解析生成元
2. 用 Schreier-Sims 算法构造稳定化链
3. 返回链上各轨道大小的乘积
:::

```go file=examples/A5/quintic/quintic.go region=generate
ps := make([]perm.Perm, len(gens))
for i, g := range gens {
    ps[i] = perm.MustParse(g, n)
}
return schreiersims.New(n, ps).Order() // the product of the orbit sizes
```

它确认：$(1\ 2\ 3\ 4\ 5)$与$S_5$的十个对换中的任意一个生成阶为120的群，并且$(1\ 2\ 3\ 4)$和$(1\ 3)$生成阶为8的群。

## 这个群是$S_5$

::: theorem thm:quin-example (x⁵ − 4x + 2 的伽罗瓦群)
$f = x^5 - 4x + 2$关于$\mathbb{Q}$的伽罗瓦群是$S_5$，它通过对五个根作所有置换来作用。所以$f$在$\mathbb{Q}$上不能用根式求解。
:::

::: proof
设$G = \operatorname{Gal}(L/\mathbb{Q})$，把它看作五个根的置换群。由于$f$不可约且次数为5，5整除$\lvert G\rvert$（@prop:ftgt-transitive）。由柯西定理（@thm:act-cauchy），$G$中有阶为5的元素。在$S_5$中，阶为5的元素是5-循环，因为它的各循环长度的最小公倍数是5。由@prop:quin-real-roots，$f$恰好有两个非实根，所以由@prop:quin-conjugation，$G$包含一个对换。由@prop:quin-cycle-transposition，$G = S_5$。由于$S_5$不可解（@thm:solv-sn），由伽罗瓦准则（@thm:kumm-criterion），$f$不能用根式求解。
:::

::: lean thm:quin-example
:::

所以 $[L : \mathbb{Q}] = 120$。一个根的域 $\mathbb{Q}(\alpha_1)$的次数为 5，而 $L$要大得多。$L$中的每一个元素都是根的多项式，且不存在以 $\mathbb{Q}$为基域的根式扩张包含 $\alpha_1$。包含 $\alpha_1$的根式扩张将位于一个伽罗瓦根式扩张（@prop:kumm-radical-galois-closure）中，该扩张包含 $f$的所有根，因此 $L$。

::: pitfall pit:quin-one-real-root (一个实根还不够。)
这个论证需要恰好两个非实根。五次方程$x^5 - x - 1$有一个实根和两对共轭根，因此共轭作用是两个对换的乘积。它的群是$S_5$，情况相同，但证明还需要另一个工具，即模一个素数的约化（@thm:cgal-dedekind，@exr:quin-x5-x-1）。
:::

::: check chk:quin-example
1. 证明$x^5 - 6x + 3$在$\mathbb{Q}$上不可约。
2. 求$x^5 - 6x + 3$在$-2, -1, 0, 1, 2$处的符号。它有多少个实根？
3. 为什么$S_5$中阶为5的元素是5-循环？
:::
