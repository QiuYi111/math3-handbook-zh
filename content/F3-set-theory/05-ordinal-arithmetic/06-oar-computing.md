---
title: 用正规形进行计算
---

若正规形的树是有限的，它就是有限的对象。这时程序只需在树上操作，无需其他信息，就能比较两个序数、相加和相乘。本节给出规则和算法，然后找出使树不再有限的序数 $\varepsilon_0$。

## 比较

::: proposition prop:oar-normal-compare (比较正规形)
设 $\alpha = \omega^{\beta_1} \cdot c_1 + \dots + \omega^{\beta_k} \cdot c_k$ 和 $\alpha' = \omega^{\beta'_1} \cdot c'_1 + \dots + \omega^{\beta'_m} \cdot c'_m$ 处于康托尔正规形。则 $\alpha < \alpha'$ 当且仅当下列情形之一成立：

1. $\alpha$ 的各项就是 $\alpha'$ 的前 $k$ 项，并且 $k < m$；
2. 在各项首次不同的位置 $i$，$\beta_i < \beta'_i$；或 $\beta_i = \beta'_i$ 且 $c_i < c'_i$。
:::

::: proof
设 $\delta$ 是两个形式开头共有各项之和，于是 $\alpha = \delta + \rho$ 且 $\alpha' = \delta + \rho'$。由 @prop:oar-add-laws 的第3部分，$\alpha < \alpha'$ 当且仅当 $\rho < \rho'$。在情形1中，$\rho = 0 < \rho'$。在情形2中，设 $\omega^\beta \cdot c$ 和 $\omega^{\beta'} \cdot c'$ 分别为 $\rho$ 和 $\rho'$ 的首项。若 $\beta < \beta'$，则由 @lem:oar-normal-bound 得 $\rho < \omega^{\beta + 1} \le \omega^{\beta'} \le \rho'$。若 $\beta = \beta'$ 且 $c < c'$，则得 $\rho < \omega^\beta \cdot (c + 1) \le \omega^\beta \cdot c' \le \rho'$。这两种情形及其对称情形涵盖了所有不同的数对 $\alpha \ne \alpha'$，所以反过来也成立。
:::

因此，正规形的比较就像词典中单词的比较：指数也按同样的规则比较，只是在树中低一层进行。

::: algorithm alg:oar-compare (比较两种范式)
1. 对 $i = 1, 2, \dots$，当 $\alpha$ 和 $\alpha'$ 都有第 $i$ 项时
2. | 用这个算法比较 $\beta_i$ 与 $\beta'_i$；若它们不同，就返回结果
3. | 若 $c_i \ne c'_i$：当 $c_i < c'_i$ 时返回 $\alpha < \alpha'$，否则返回 $\alpha > \alpha'$
4. 若 $\alpha'$ 项更多：返回 $\alpha < \alpha'$
5. 若 $\alpha$ 项更多：返回 $\alpha > \alpha'$
6. 返回 $\alpha = \alpha'$
:::

程序包 `examples/F3/cnf` 把序数存成其各项的列表，每个项存为一个指数（指数本身又用列表表示）和一个系数。空列表是 $0$。函数 `Compare` 是 @alg:oar-compare：

```go file=examples/F3/cnf/cnf.go region=compare
for i := 0; i < len(a) && i < len(b); i++ {
    if c := Compare(a[i].Exp, b[i].Exp); c != 0 {
        return c // the larger leading exponent wins
    }
    if a[i].Coef != b[i].Coef {
        if a[i].Coef < b[i].Coef {
            return -1
        }
        return +1
    }
}
switch {
case len(a) < len(b):
    return -1 // a is an initial part of b
case len(a) > len(b):
    return +1
}
return 0
```

递归会终止，因为每次调用都下到树中的一层，而树是有限的。

## 和与积

两个正规形相加时还要用一个事实：位于 $\omega$ 的幂左边的较小序数会消失。

::: lemma lem:oar-absorb (吸收)
若 $\xi < \omega^\gamma$，则 $\xi + \omega^\gamma = \omega^\gamma$。
:::

::: proof
由 @prop:oar-add-laws 的第6部分，$\xi + \omega^\gamma \ge \omega^\gamma$；我们对 $\gamma$ 进行归纳来证明 $\le$。对于 $\gamma = 0$，由 $\xi < 1$ 得 $\xi = 0$。设 $\gamma = \delta + 1$。则 $\omega^\gamma = \omega^\delta \cdot \omega = \sup_n \omega^\delta \cdot n$，所以对某个 $n$，$\xi < \omega^\delta \cdot n$。由 @prop:oar-add-laws 的第7部分，

$$
\xi + \omega^\gamma = \sup_m (\xi + \omega^\delta \cdot m) \le \sup_m \omega^\delta \cdot (n + m) = \omega^\gamma .
$$

设$\gamma$为一个极限。则$\xi < \omega^\delta$对某个$\delta < \gamma$成立，且假设给出$\xi + \omega^\eta = \omega^\eta$对$\delta \le \eta < \gamma$成立。对这些$\eta$取上确界得$\xi + \omega^\gamma = \omega^\gamma$。
:::

::: lean lem:oar-absorb
:::

::: lemma lem:oar-normal-arith (正规形的和与积)
设 $\alpha = \omega^{\beta_1} \cdot c_1 + \rho$ 处于康托尔正规形，其中 $\rho < \omega^{\beta_1}$ 是其余各项。

1. 若 $\beta < \beta_1$ 且 $c \ge 1$，则 $\omega^\beta \cdot c + \omega^{\beta_1} = \omega^{\beta_1}$。因此在和 $\alpha + \alpha'$ 中，$\alpha$ 中指数低于 $\alpha'$ 的首指数 $\beta'$ 的每一项都被吸收，指数为 $\beta'$ 的项则与 $\alpha'$ 的首项合并：$\omega^{\beta'} \cdot c + \omega^{\beta'} \cdot c' = \omega^{\beta'} \cdot (c + c')$。
2. 对自然数 $n \ge 1$，$\alpha \cdot n = \omega^{\beta_1} \cdot (c_1 n) + \rho$。
3. 对 $\beta \ge 1$，$\alpha \cdot \omega^\beta = \omega^{\beta_1 + \beta}$。
:::

::: proof
1. 项 $\omega^\beta \cdot c$ 低于 $\omega^{\beta + 1} \le \omega^{\beta_1}$；应用 @lem:oar-absorb。由 @lem:oar-normal-bound，$\alpha$ 中低于 $\beta'$ 的各项之和仍低于 $\omega^{\beta'}$，所以被 $\omega^{\beta'}$ 吸收，再由结合律被 $\alpha'$ 的首项吸收。合并依据的是左分配律。
2. 对 $n$ 归纳。$n = 1$ 的情形是显然的。接着 $\alpha \cdot (n + 1) = \alpha \cdot n + \alpha = \omega^{\beta_1} \cdot (c_1 n) + \rho + \omega^{\beta_1} \cdot c_1 + \rho$，又由第1部分得 $\rho + \omega^{\beta_1} \cdot c_1 = \omega^{\beta_1} \cdot c_1$。由左分配律得 $\omega^{\beta_1} \cdot (c_1 n + c_1) + \rho$。
3. 由第2部分和@lem:oar-normal-bound，对每个$n \ge 1$有$\omega^{\beta_1} \cdot n \le \alpha \cdot n < \omega^{\beta_1 + 1}$。取上确界，得$\alpha \cdot \omega = \omega^{\beta_1} \cdot \omega = \omega^{\beta_1 + 1}$。对$\beta \ge 1$，由@thm:oar-division写出$\beta = 1 + \beta'$。于是由@prop:oar-exp-laws的第2部分得$\alpha \cdot \omega^\beta = \alpha \cdot \omega \cdot \omega^{\beta'} = \omega^{\beta_1 + 1} \cdot \omega^{\beta'} = \omega^{\beta_1 + \beta}$。
:::

::: lean lem:oar-normal-arith
:::

第1部分给出和，第2、3部分连同左分配律给出积：

$$
\alpha \cdot (\omega^{\beta'_1} \cdot c'_1 + \dots + \omega^{\beta'_m} \cdot c'_m) = \alpha \cdot \omega^{\beta'_1} \cdot c'_1 + \dots + \alpha \cdot \omega^{\beta'_m} \cdot c'_m ,
$$

其中每个$\alpha \cdot \omega^{\beta'_i} \cdot c'_i$都等于$\omega^{\beta_1 + \beta'_i} \cdot c'_i$，只是最后一项在$\beta'_m = 0$时给出的是$\alpha \cdot c'_m$。

::: algorithm alg:oar-add (两个正规形式的和)
1. 如果 $\alpha' = 0$：返回 $\alpha$
2. 设$\omega^{\beta'} \cdot c'$为$\alpha'$的首项，设$s$为空列表
3. 对$\alpha$中的每一项$\omega^\beta \cdot c$，按顺序
4. | 若 $\beta > \beta'$: 将 $\omega^\beta \cdot c$追加至 $s$
5. | 若$\beta = \beta'$：将$\omega^{\beta'} \cdot (c + c')$以及$\alpha'$的其余各项追加到$s$，并返回$s$
6. | 若 $\beta < \beta'$：将 $\alpha'$的项追加到 $s$，并返回 $s$
7. 将$\alpha'$的各项追加到$s$，并返回$s$
:::

::: algorithm alg:oar-mul (两个正规形式的乘积)
1. 如果 $\alpha = 0$ 或 $\alpha' = 0$：返回 $0$
2. 设$\omega^{\beta_1} \cdot c_1$为$\alpha$的首项，$\rho$为$\alpha$的其余部分。
3. 设 $p = 0$
4. 对$\alpha'$中的每一项$\omega^\beta \cdot c$，按顺序
5. | 若 $\beta = 0$：设 $p = p + (\omega^{\beta_1} \cdot (c_1 c) + \rho)$，由 @alg:oar-add
6. | 否则：设$p = p + \omega^{\beta_1 + \beta} \cdot c$，由@alg:oar-add
7. 返回 $p$
:::

第6行中的指数$\beta_1 + \beta$是正规形式的和，所以@alg:oar-mul会向下一层调用@alg:oar-add。用 Go 写为：

```go file=examples/F3/cnf/cnf.go region=add
if b.IsZero() {
    return a
}
e := b[0].Exp
var s Ord
for _, t := range a {
    switch c := Compare(t.Exp, e); {
    case c > 0:
        s = append(s, t) // a term above the head of b survives
    case c == 0:
        s = append(s, Term{Exp: e, Coef: t.Coef + b[0].Coef})
        return append(s, b[1:]...)
    default:
        return append(s, b...) // the rest of a is absorbed by b
    }
}
return append(s, b...)
```

```go file=examples/F3/cnf/cnf.go region=mul
if a.IsZero() || b.IsZero() {
    return nil
}
var p Ord
for _, t := range b { // a · (ω^β₁·c₁ + ⋯) = a·ω^β₁·c₁ + ⋯, by left distributivity
    if t.Exp.IsZero() {
        // a · c = ω^α₁·(a₁·c) + the rest of a, for a natural c > 0
        q := append(Ord{{Exp: a[0].Exp, Coef: a[0].Coef * t.Coef}}, a[1:]...)
        p = Add(p, q)
    } else {
        // a · ω^β = ω^(α₁ + β): the lower terms of a are absorbed
        p = Add(p, Ord{{Exp: Add(a[0].Exp, t.Exp), Coef: t.Coef}})
    }
}
return p
```

::: example ex:oar-computing (一个乘积)
设 $\alpha = \omega^2 + \omega$ 和 $\alpha' = \omega \cdot 2 + 3$。$\alpha$ 的首项是 $\omega^2$，且 $\rho = \omega$。$\alpha'$ 中的项 $\omega \cdot 2$ 给出 $\omega^{2 + 1} \cdot 2 = \omega^3 \cdot 2$。项 $3$ 给出 $\omega^2 \cdot 3 + \omega$。因此 $\alpha \cdot \alpha' = \omega^3 \cdot 2 + \omega^2 \cdot 3 + \omega$。该软件包通过测试来验证此类结果是否符合规律：它随机生成正规形，并检验两个运算的结合律以及左分配律。
:::

## 序数 $\varepsilon_0$

只要每个指数都小于它所属的序数，正规形式的树就是有限的。第一个不满足这一点的序数是$\beta \mapsto \omega^\beta$的不动点。

::: definition def:oar-epsilon-number (ε数)
**ε数**是满足$\omega^\varepsilon = \varepsilon$的序数$\varepsilon$。
:::

::: lean def:oar-epsilon-number
:::

由@prop:oar-exp-laws的第4和第7部分，映射$\beta \mapsto \omega^\beta$是正规函数。因此@thm:tfr-fixed-point说明它在每个序数之上都有不动点，且最小的不动点是该映射迭代的上确界。塔从$\omega$开始：

$$
e_0 = \omega , \qquad e_{n + 1} = \omega^{e_n} , \qquad \varepsilon_0 = \sup \{e_n : n < \omega\} .
$$ {#eq:oar-epsilon-zero}

所以$\varepsilon_0$是$\omega, \omega^\omega, \omega^{\omega^\omega}, \dots$的极限，如@fig:oar-epsilon-tower所示。

::: figure fig:oar-epsilon-tower {fig=f3-oar-epsilon-tower width=0.9}
塔$\omega$、$\omega^\omega$、$\omega^{\omega^\omega}$等，画成趋向$\varepsilon_0$的序数线上的标记。每个标记是$\omega$的“前一个标记”次幂。它们之后的第一个序数是$\varepsilon_0$，且$\omega^{\varepsilon_0} = \varepsilon_0$。
:::

::: proposition prop:oar-epsilon-zero (最小的艾普西隆数)
1. $\omega^{\varepsilon_0} = \varepsilon_0$，且每个ε数$\varepsilon$都有$\varepsilon_0 \le \varepsilon$。
2. 若$0 < \alpha < \varepsilon_0$，则$\alpha$的康托正常形式中的指数小于$\alpha$。
3. 所以每个小于$\varepsilon_0$的序数都是一个正常形式的有限树，如@fig:oar-cnf-tree所示。反过来，每个节点处指数严格递减的有限树，都是一个小于$\varepsilon_0$的序数的正常形式。
:::

::: proof
1. 序数$\varepsilon_0$是极限，而$e_n$在其中是共终的，因此@prop:oar-exp-laws的第7部分给出$\omega^{\varepsilon_0} = \sup_n \omega^{e_n} = \sup_n e_{n + 1} = \varepsilon_0$。令$\omega^\varepsilon = \varepsilon$。没有自然数$n$满足$\omega^n = n$，所以$\varepsilon \ge \omega = e_0$。若$e_n \le \varepsilon$，则$e_{n + 1} = \omega^{e_n} \le \omega^\varepsilon = \varepsilon$。因此每个$e_n \le \varepsilon$，且$\varepsilon_0 \le \varepsilon$。
2. 设$\beta_1$为最高指数。则$\omega^{\beta_1} \le \alpha$，且由@prop:oar-exp-laws的第6部分得$\beta_1 \le \omega^{\beta_1}$。若$\beta_1 = \alpha$，则$\omega^\alpha = \alpha$，这是一个小于$\varepsilon_0$的ε数，第1部分排除了这种情况。所以各指数至多为$\beta_1 < \alpha$。
3. 由第2部分，$\alpha$的每个指数都小于$\alpha$，该指数的每个指数又更小，依此类推。降序的序数序列是有限的（@prop:wo-basic-facts），所以树的每条分支都会终止，再由对$\alpha$的归纳知树是有限的。反之，对树的高度作归纳。空树是$0$。若一棵树的各指数都小于$\varepsilon_0$，则它们只有有限个，所以都小于某个$e_n$。于是由@lem:oar-normal-bound知这棵树小于$\omega^{\beta_1 + 1} \le \omega^{e_n} = e_{n + 1}$。
:::

::: lean prop:oar-epsilon-zero
:::

下一个ε数$\varepsilon_1$是$\varepsilon_0 + 1$、$\omega^{\varepsilon_0 + 1}$、$\omega^{\omega^{\varepsilon_0 + 1}}$等的极限。$\varepsilon_0$的正规形式是$\omega^{\varepsilon_0}$，是一棵永不终止的树。软件包`examples/F3/cnf`只认识有限树，所以它停在$\varepsilon_0$之下。

::: check chk:oar-computing
1. 比较 $\omega^{\omega} \cdot 2 + 1$ 与 $\omega^{\omega + 1}$，以及 $\omega^3 \cdot 5 + \omega$ 与 $\omega^3 \cdot 5 + 7$。
2. 计算 $(\omega^3 + \omega \cdot 2 + 1) + (\omega^2 \cdot 4 + 3)$ 和 $(\omega + 1) \cdot (\omega + 1) \cdot (\omega + 1)$。
3. $\omega^{\omega^{\omega^\omega}} + 1$是否小于$\varepsilon_0$？$\varepsilon_0 + 1$是ε数吗？
:::
