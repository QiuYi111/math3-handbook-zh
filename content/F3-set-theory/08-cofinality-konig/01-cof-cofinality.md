---
title: 共尾性
---

序数$\alpha$的某些子集能达到$\alpha$的顶端，另一些则停在顶端之下。$\alpha$的共尾性是能达到顶端的子集的最小序型。

::: definition def:cof-cofinal (共尾子集)
设$\alpha$为一个序数。若对每个$\beta < \alpha$，存在$\gamma \in X$使得$\beta \le \gamma$，则集合$X \subseteq \alpha$称为$\alpha$的**共尾子集**。若一个取值于$\alpha$的函数的值域是$\alpha$的共尾子集，则称该函数在$\alpha$中是共尾的。
:::

::: lean def:cof-cofinal
:::

所以当$\alpha$中没有元素位于$X$的所有元素之上时，$X$在$\alpha$中是共尾的。空集在$0$中是共尾的。如果$\alpha = \beta + 1$，则$\alpha$的子集是共尾的，当且仅当它包含$\beta$。如果$\alpha$是极限序数，则子集$X$是共尾的，当且仅当$\sup X = \alpha$。

::: definition def:cof-cofinality (共尾性)
序数$\alpha$的**共尾性**记作$\operatorname{cf} \alpha$，是$\alpha$的共尾子集的最小序型。
:::

::: lean def:cof-cofinality
:::

序数$\alpha$是它自身的共尾子集，所以$\operatorname{cf} \alpha \le \alpha$。如果$X$是序型为$\operatorname{cf} \alpha$的共尾子集，那么$X$按递增顺序的枚举是一个从$\operatorname{cf} \alpha$到$\alpha$的严格递增的共尾映射。

::: example ex:cof-small (小的共尾性)
1. $\operatorname{cf} 0 = 0$，因为$\emptyset$在$0$中是共终的。
2. $\operatorname{cf} (\beta + 1) = 1$，因为$\{\beta\}$是共尾的，而$\beta + 1$的共尾子集非空。
3. $\operatorname{cf} \omega = \omega$。$\omega$的有限非空子集有最大元$n$，且$n + 1$位于其上方。所以$\omega$的每个共尾子集都是无限的，其序型为$\omega$。
4. $\operatorname{cf} (\omega + \omega) = \omega$。集合$\{\omega + n : n < \omega\}$是共尾的，而有限集合不是共尾的，如第 3 部分所述。
5. $\operatorname{cf} \omega_\omega = \omega$。集合$\{\omega_n : n < \omega\}$在$\omega_\omega$中是共尾的，因为$\omega_\omega$是各$\omega_n$的上确界。
:::

@fig:cof-cofinal显示了第 4 部分。序数$\omega + \omega$有许多共尾子集，每个的序型至少为$\omega$。

::: figure fig:cof-cofinal {fig=f3-cof-cofinal width=0.85}
序数$\omega + \omega$。彩色的点$\omega + 2n$构成一个序型为$\omega$的共终子集。第一个块$\omega$不是共终的，因为$\omega$位于它所有点之上。
:::

共尾映射不必是递增的。下一个引理把任意共尾映射变成一个序型不更大的共尾子集。

::: lemma lem:cof-any-map (共尾映射给出共尾子集)
设$\beta$和$\alpha$为序数。若函数$h : \beta \to \alpha$在$\alpha$中是共尾的，则$\operatorname{cf} \alpha \le \beta$。
:::

::: proof
若对每个$\eta < \xi$都有$h(\eta) < h(\xi)$，就称$\xi < \beta$为记录点，并记$R$为所有记录点的集合。映射$h$在$R$上是严格递增的。所以$h[R]$的序型就是$R$，至多为$\beta$，因为$R \subseteq \beta$。

我们证明 $h[R]$ 在 $\alpha$ 中是共终的。设 $\gamma < \alpha$。某些 $\xi$ 包含 $h(\xi) \ge \gamma$，因为 $h$ 是共终的。取最小的这样的 $\xi$。对于每个 $\eta < \xi$，都有 $h(\eta) < \gamma \le h(\xi)$，因此 $\xi$ 是一个记录，且 $h(\xi) \in h[R]$ 位于或高于 $\gamma$。所以 $\operatorname{cf} \alpha$ 的类型最多等于 $h[R]$ 的类型，而该类型最多为 $\beta$。
:::

::: lean lem:cof-any-map
:::

::: proposition prop:cof-cof-cof (共尾性是基数)
设$\alpha$为一个序数。

1. $\operatorname{cf} \alpha$是一个基数。
2. $\operatorname{cf} \operatorname{cf} \alpha = \operatorname{cf} \alpha$.
3. 如果$\alpha$是极限序数，则$\operatorname{cf} \alpha \ge \omega$。
:::

::: proof
1. 设$\theta = \operatorname{cf} \alpha$，又设$f : \theta \to \alpha$严格递增且共尾。设$g : |\theta| \to \theta$为一个双射。映射$f \circ g$的值域与$f$相同，因此它在$\alpha$中是共尾的，而@lem:cof-any-map给出$\theta \le |\theta|$。所以$\theta = |\theta|$，且$\theta$是一个基数。
2. 这是@exr:cof-cof-cof。
3. 极限序数$\alpha$的有限非空子集有最大元$\gamma$，且$\gamma + 1 < \alpha$位于其上方。所以$\alpha$的共尾子集是无限的。
:::

::: lean prop:cof-cof-cof
:::

对于一个基数$\kappa$，我们用$\operatorname{cf} \kappa$表示$\kappa$作为序数的紧致性，即第六章中的初始序数。由第1部分可知，$\operatorname{cf} \kappa$是一个基数，且$\operatorname{cf} \kappa \le \kappa$。

## 小于 epsilon 零的序数

每个序数$\alpha < \varepsilon_0$都有正规形（@thm:oar-cantor-normal-form），正规形的最后一项给出共尾性。把非零的$\alpha$写成$\alpha = \beta + \omega^\gamma$，其中$\omega^\gamma$是最后一项的一份。若$\gamma = 0$，则$\alpha = \beta + 1$是后继序数，且$\operatorname{cf} \alpha = 1$。若$\gamma > 0$，则$\alpha$是极限序数，而这些项$\alpha[n]$构成一个共尾序列：

$$\alpha[n] = \beta + \omega^\delta \cdot n \text{ if } \gamma = \delta + 1, \qquad \alpha[n] = \beta + \omega^{\gamma[n]} \text{ if } \gamma \text{ is a limit}.$$

当$\gamma = \delta + 1$时，序数$\omega^{\delta + 1} = \omega^\delta \cdot \omega$是各$\omega^\delta \cdot n$的上确界。对于极限序数$\gamma$，序数$\omega^\gamma$是满足$\xi < \gamma$的各$\omega^\xi$的上确界（@def:oar-exponentiation），且由对$\gamma$的归纳，各$\gamma[n]$在$\gamma$中是共尾的。加法对其右参数是连续的，所以在两种情况下，各$\alpha[n]$在$\alpha$中是共尾的。因此，对每个极限序数$\alpha < \varepsilon_0$，都有$\operatorname{cf} \alpha = \omega$。

::: algorithm alg:cof-ordinal (小于 epsilon 零的序数的共尾性)
输入：正规形下的序数$\alpha < \varepsilon_0$。输出：$\operatorname{cf} \alpha$；若$\alpha$是极限序数，还输出一个共尾序列的各项$\alpha[n]$。

1. 若$\alpha = 0$，则返回$0$。若$\alpha$的最后一个指数为$0$，则返回$1$。
2. 否则返回 $\omega$。根据上述两条规则计算 $\alpha[n]$，当 $\gamma$为极限时，再对 $\gamma$应用这些规则。
:::

Go 代码使用第 5 章的`cnf`包来处理正规形。

```go file=examples/F3/cof/cof.go region=cof
// Cof returns the cofinality of a below ε₀: 0 for 0, 1 for a successor and ω for a limit.
func Cof(a cnf.Ord) cnf.Ord {
    switch {
    case a.IsZero():
        return cnf.Nat(0)
    case a.IsSucc():
        return cnf.Nat(1)
    default:
        return cnf.Omega()
    }
}

// Seq returns term n of a cofinal sequence of the limit a. Write a = β + ω^γ. Then term n is β + ω^δ·n when
// γ = δ + 1, and β + ω^(γ[n]) when γ is a limit, where γ[n] is term n of the sequence of γ.
func Seq(a cnf.Ord, n uint64) cnf.Ord {
    last := a[len(a)-1]
    beta := append(cnf.Ord{}, a[:len(a)-1]...)
    if last.Coef > 1 {
        beta = append(beta, cnf.Term{Exp: last.Exp, Coef: last.Coef - 1})
    }
    g := last.Exp
    if g.IsSucc() {
        if n == 0 {
            return beta
        }
        return cnf.Add(beta, cnf.Ord{{Exp: pred(g), Coef: n}})
    }
    return cnf.Add(beta, cnf.OmegaPow(Seq(g, n)))
}

// pred returns δ for a successor γ = δ + 1.
func pred(g cnf.Ord) cnf.Ord {
    d := append(cnf.Ord{}, g[:len(g)-1]...)
    if c := g[len(g)-1].Coef; c > 1 {
        d = append(d, cnf.Term{Coef: c - 1})
    }
    return d
}
```

例如，$\alpha = \omega^2 \cdot 3$有$\beta = \omega^2 \cdot 2$和$\gamma = 2$，所以$\alpha[n] = \omega^2 \cdot 2 + \omega \cdot n$。对于$\alpha = \omega^\omega$，有$\alpha[n] = \omega^n$。这些测试检查第 5 章正规形的共尾性。对于 3000 个随机正规形，测试验证各项$\alpha[n]$位于$\alpha$之下、递增，并通过每个更小的随机序数。

::: check chk:cof-cofinality
1. 求 $\operatorname{cf} (\omega \cdot 3 + 2)$、$\operatorname{cf} \omega^2$ 和 $\operatorname{cf} (\omega^\omega + \omega^2)$。
2. 哪些$\omega + 1$的子集是共尾的？
3. 偶数集在$\omega$中是共尾的吗？质数集呢？
:::
