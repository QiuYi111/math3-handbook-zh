---
title: 群的结构
---

群 $E(\mathbb{F}_q)$是有限且阿贝尔的，因此根据 @thm:fab-structure，它可表示为循环群的乘积。第二章曾承诺只需两个因子。本节将证明这一点，并借助哈塞不等式快速求出点的阶。

## 两个循环因子

::: theorem thm:ecff-structure (群的结构)
设$E$是定义在$\mathbb{F}_q$上的椭圆曲线。存在整数$n_1, n_2 \ge 1$，满足$n_1 \mid n_2$且
$$ E(\mathbb{F}_q) \cong \mathbb{Z}/n_1 \times \mathbb{Z}/n_2 . $$
此外 $p \nmid n_1$，$E[n_1] \subseteq E(\mathbb{F}_q)$ 和 $n_1 \mid q - 1$。
:::

::: proof
由@thm:fab-structure，结合$d_1 \mid d_2 \mid \dots \mid d_t$和$d_1 \ge 2$由$E(\mathbb{F}_q) \cong \mathbb{Z}/d_1 \times \dots \times \mathbb{Z}/d_t$可得。设$t \ge 3$，令$\ell$为整除$d_1$的一个素数。则$\ell$整除每个$d_i$，且每个因子有$\ell$个被$\ell$零化的元素。因此$E(\mathbb{F}_q)$至少有$\ell^3$个满足$\ell P = O$的点$P$。这些点位于$E[\ell]$中，当$\ell \ne p$时该集合有$\ell^2$个点，当$\ell = p$时至多有$p$个点，依据@prop:ecff-degree(d)。这是不可能的，故$t \le 2$。当$t \le 1$时，由$n_1 = 1$即得所述形式。

如果 $p \mid n_1$，那么 $p \mid n_2$，阶整除 $p$ 的点组成一个阶为 $p^2$ 的群，这同样不可能。所以 $p \nmid n_1$。因为 $n_1 \mid n_2$，子群 $\{P \in E(\mathbb{F}_q) : n_1P = O\}$ 有 $n_1^2$ 个元素。它包含在 $E[n_1]$ 中，而由 @prop:ecff-degree 的（d）可知，后者也有 $n_1^2$ 个元素。因此 $E[n_1] \subseteq E(\mathbb{F}_q)$。

对于最后一个结论，我们使用第九章中的韦伊配对。对于$p \nmid n$，它是一个从$e_n$到群$E[n] \times E[n]$的映射，该群由$\mu_n$在$n$中的$\overline{\mathbb{F}}_q$次单位根构成，具有三个性质。它是双线性的，取遍$\mu_n$的所有值，并且满足$e_n(\varphi P, \varphi Q) = e_n(P, Q)^q$。第九章定义了$e_n$，并从双线性、非退化性和与同态的相容性推导出后两个性质，其引用文献为[@silverman2009，第三章第8节]。

取 $n = n_1$。每一个 $P, Q \in E[n_1]$都在 $E(\mathbb{F}_q)$中，因此 $\varphi P = P$且 $\varphi Q = Q$。那么 $\zeta = e_{n_1}(P, Q)$满足 $\zeta^q = \zeta$，所以 $\zeta \in \mathbb{F}_q$。当 $\zeta$遍历 $\mu_{n_1}$的所有元素时，得到 $\mu_{n_1} \subseteq \mathbb{F}_q^\times$。多项式 $x^{n_1} - 1$的非零导数为 $n_1x^{n_1 - 1}$，且与它互素，因此它有 $n_1$个不同的根。所以 $\mu_{n_1}$是 $\mathbb{F}_q^\times$的一个阶为 $n_1$的子群，并且 $n_1 \mid q - 1$由拉格朗日定理得出。
:::

曲线$y^2 = x^3 + 2$在$\mathbb{F}_7$上的点有9个：$O$、$(0, 3)$、$(0, 4)$，以及$(x, 1)$、$(x, 6)$对应$x = 3, 5, 6$。加法公式给出每个仿射点$P$的值为$3P = O$，因此每个仿射点的阶为3。所以$E(\mathbb{F}_7) \cong \mathbb{Z}/3 \times \mathbb{Z}/3$，其中$n_1 = 3$整除$7 - 1$（@fig:ecff-structure）。相比之下，$y^2 = x^3 + x + 1$在$\mathbb{F}_5$上构成循环群$\mathbb{Z}/9$（@prop:glaw-f5-cyclic），且此处$n_1 = 1$。

::: figure fig:ecff-structure {fig=t4-ecff-structure width=0.6}
在$\mathbb{F}_7$上，$y^2 = x^3 + 2$的 9 个点排成一个 3×3 的矩形，记作$iP + jQ$；沿行依次加上$P = (0, 3)$，沿列依次加上$Q = (3, 1)$。角上的点$i = j = 0$就是$O$。
:::

## 哈塞区间内的序关系

要找出点的阶$P \in E(\mathbb{F}_q)$，我们需要一个倍数$M$和$MP = O$。拉格朗日定理给出$M = \#E(\mathbb{F}_q)$，我们可能不了解它。哈塞界告诉我们它的位置。代入$W = \lfloor 2\sqrt{q} \rfloor$。*哈塞区间*是$[q + 1 - W, q + 1 + W]$，其中包含$2W + 1$个整数。婴儿步与巨人步（@alg:ord-bsgs）在约$2\sqrt{2W} \approx 4q^{1/4}$步内搜索该区间。

::: algorithm alg:ecff-order (点在哈塞区间中的阶)
一条椭圆曲线 $E$ 在 $\mathbb{F}_q$ 上，以及一个点 $P \in E(\mathbb{F}_q)$。
1. $W \gets \lfloor 2\sqrt{q} \rfloor$、$L \gets q + 1 - W$和$m$是具有$m^2 \ge 2W + 1$的最小整数
2. 对于$j = 0, \dots, m - 1$，将$jP$与$j$存入表格中。
3. $Q \gets LP$ 和 $G \gets mP$
4. 对于$k = 0, \dots, m - 1$：
5. | 若$-Q = jP$在表中，则设定$M \gets L + km + j$，转至第7步
6. | $Q \gets Q + G$
7. 对于每个整除$M$的素数$\ell$，按重数计：若$(M/\ell)P = O$，则设$M \gets M/\ell$
8. 返回 $M$
:::

::: proposition prop:ecff-bsgs-order (按婴儿步与巨人步求解顺序)
设 $P \in E(\mathbb{F}_q)$。则 @alg:ecff-order返回 $P$的阶，最多经过 $2m$次加法和两次乘法（步骤1至6）。若阶超过 $4\sqrt{q}$，则步骤5中的值 $M$等于 $\#E(\mathbb{F}_q)$。
:::

::: proof
代入 $N = \#E(\mathbb{F}_q)$。由 @thm:ecff-hasse，$N = L + t$与$0 \le t \le 2W$。由于 $t < m^2$，写出 $t = km + j$与$0 \le k, j < m$。在第 $k$ 步我们有 $Q = (L + km)P$，且 $NP = O$给出 $-Q = jP$。因此，第 5 步最晚在此 $k$ 成功，存在某个 $M$，使得 $MP = O$。

$P$的阶$d$整除$M$。第 7 步只在$(M/\ell)P = O$时把$M$除以素数$\ell$，所以$d$仍然整除最终的值$M_f$。假设$M_f \ne d$。那么某个素数$\ell$整除$M_f/d$，从而$d$整除$M_f/\ell$。如果第 7 步中对$\ell$的检查都除了尽，那么$\ell$就不会整除$M_f$。所以对$\ell$的某个检查没有除尽，而进行该检查时的值$M'$是$M_f$的倍数。但$(M'/\ell)P = (M'/M_f) \cdot (M_f/\ell)P = O$，所以那次检查本应除尽。这一矛盾表明$M_f = d$。

步骤2和4至6最多做$2m$次加法，步骤3做两次乘法。最后，哈塞区间内两个$d$的倍数之差是$d$的倍数，且至多为$2W \le 4\sqrt{q}$。若$d > 4\sqrt{q}$，则区间内只有一个，并且$M$和$N$都是区间内$d$的倍数。所以$M = N$。
:::

在$\mathbb{F}_{101}$上考虑$P = (6, 18)$和曲线$y^2 = x^3 + x + 1$。这里$W = 20$、$L = 82$和$m = 7$，因为$7^2 \ge 41$。小步是$0, P, \dots, 6P$，大步是$82P$、$89P$、$96P$、$103P$。在$k = 3$处得到$-103P = 2P$，所以$M = 105$（@fig:ecff-bsgs）。第7步检查$35P$、$21P$和$15P$，它们都不是$O$，所以$P$的阶为105。由于$105 > 4\sqrt{101} \approx 40.2$，该群恰好有105个点。点$(0, 1)$用处不大：它的阶为21，区间内有两个21的倍数，即84和105。

::: figure fig:ecff-bsgs {fig=t4-ecff-bsgs width=0.95}
$p = 101$上曲线$y^2 = x^3 + x + 1$和点$P = (6, 18)$的哈塞区间为$[82, 122]$。大步落在$82, 89, 96, 103$。小步$0, \dots, 6$在$103$之后画出，到达$105 = 103 + 2$，此处$105P = O$。
:::

```go file=examples/T4/ecfp/order.go region=order
// Multiple finds M in the Hasse interval with MP = O. It stores the baby
// steps jP for 0 <= j < m, with m^2 >= 2W + 1, and walks the giant steps
// Q = (p + 1 - W + km)P for 0 <= k < m until -Q is a baby step jP. Then
// (p + 1 - W + km + j)P = O. It uses about 2m additions and two products.
func Multiple(E *ellcurve.Curve[*big.Int], p int64, P ellcurve.Point[*big.Int]) (int64, error) {
    lo, hi := Hasse(p)
    m := isqrt(hi - lo)
    if m*m < hi-lo+1 {
        m++
    }
    baby := map[string]int64{}
    R := E.O()
    for j := range m {
        if _, ok := baby[key(R)]; !ok {
            baby[key(R)] = j
        }
        var err error
        if R, err = E.Add(R, P); err != nil {
            return 0, err
        }
    }
    Q, err := E.Mul(lo, P)
    if err != nil {
        return 0, err
    }
    G, err := E.Mul(m, P)
    if err != nil {
        return 0, err
    }
    for k := range m {
        if j, ok := baby[key(E.Neg(Q))]; ok {
            return lo + k*m + j, nil
        }
        if Q, err = E.Add(Q, G); err != nil {
            return 0, err
        }
    }
    return 0, ErrNoMultiple
}

// Order is the order of P: it takes a multiple M from Multiple and divides
// out each prime l of M while (M/l)P is still O.
func Order(E *ellcurve.Curve[*big.Int], p int64, P ellcurve.Point[*big.Int]) (int64, error) {
    M, err := Multiple(E, p, P)
    if err != nil {
        return 0, err
    }
    for _, l := range factor.Factor(uint64(M)) {
        R, err := E.Mul(M/int64(l), P)
        if err != nil {
            return 0, err
        }
        if R.Inf {
            M /= int64(l)
        }
    }
    return M, nil
}
```

## 两个不变量

指数$n_2$是点的阶的最大值。随机取几个点，大概率就能找到它。

::: algorithm alg:ecff-structure (来自随机点的不变量)
输入：曲线$y^2 = x^3 + ax + b$，定义在$\mathbb{F}_p$上，$p \ge 5$，以及试验次数$t$。
1. 用@alg:ecff-count计算$N \gets \#E(\mathbb{F}_p)$
2. $n_2 \gets 1$
3. 重复$t$次：均匀随机选取一个点$P$，然后根据$P$的阶$d$，令$n_2 \gets \operatorname{lcm}(n_2, d)$（@alg:ecff-order）
4. 返回 $n_1 = N/n_2$ 和 $n_2$
:::

Go函数`Random`绘出$x \in \mathbb{F}_p$（或代表$O$的符号）和一个符号。若两者给不出点，或出现$O$，或第二个符号对应$y = 0$的点，它就再试一次。

最小公倍数总是整除指数$n_2$。对素数$\ell \mid n_2$来说，阶中所含$\ell$的幂低于$n_2$中的幂的点，正是被$n_2/\ell$消去的那些点。它们构成一个真子群，指数至少为$\ell$。所以全部$t$个点都没取满$\ell$的幂的概率至多为$\ell^{-t}$，答案出错的概率至多为$\sum_{\ell \mid n_2} \ell^{-t}$。Go 函数`Structure`找出$y^2 = x^3 - x$在$\mathbb{F}_{1019}$上使点数达到 30 时的$\mathbb{Z}/2 \times \mathbb{Z}/510$。

::: check chk:ecff-structure
1. $E(\mathbb{F}_5)$可以是$\mathbb{Z}/3 \times \mathbb{Z}/3$吗？$E(\mathbb{F}_7)$可以吗？
2. 对于$q = 10007$，在@alg:ecff-order中求$W$和$m$。
3. 为什么$E(\mathbb{F}_q)$是循环的，而$\#E(\mathbb{F}_q)$是无平方因子的？
:::
