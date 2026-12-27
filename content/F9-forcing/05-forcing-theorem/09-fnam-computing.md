---
title: 使用名字进行计算
---

在第5.1节的三个条件下，你曾手动找出所有值。程序对每个有限偏序集和每个有限名称也做同样的事。它还能检验forcing定理：它以两种方式计算“$p$ 强制 $\varphi$”，然后进行比较。这些程序位于`examples/F9/names`中。函数`NewPoset`构建出是树状结构的偏序集。对于另一个偏序集，请自行填写字段`Below`。

## 这是哪个模型？

设$\mathbb{P}$为一个具有反对称关系的有限偏序集，以一个良基有限集合的形式给出，设$M$为任意的可数传递的ZFC模型。则$\mathbb{P} \in M$成立，且$\mathbb{P}$的每一个子集都在$M$中。因此，一个滤子在$M$上是通用的，当且仅当它与$\mathbb{P}$中的所有稠密子集相交。这样的滤子$G$属于$M$，且$M[G] = M$由@thm:fnam-extension的第4部分得出。

一个密集集包含每一个最小条件$m$，因为$m$是$m$的唯一扩展。最小条件的集合是密集的。因此，一个通用滤子$G$包含一个最小条件$m$。每个$p \in G$都与$m$有公共扩展，且这个公共扩展就是$m$。所以，通用滤子是针对最小条件$m$的集合$\{p : m \le p\}$。程序列出了它们。

程序中的名字是有限的：一个有限的条目列表，条目中的名字本身也是有限的。它们的值是原始递归有限集。这些语句是有界公式，因此它们在$M[G]$中为真，当且仅当它们在$\mathbf{V}$中为真。所以该程序并不使用一个 forcing 的小副本。它计算的是本章中对有限偏序集、有限名字和有界公式的 forcing 关系。它无法展示的是一个不在$M$中的滤子。

## 数值

一个值以它的阿克曼码（@thm:zfc-ackermann）存储。代码$\emptyset$是$0$，且集合$x$的码中的第$y$位是$1$，如果集合$y$是集合$x$的元素。集合$0, 1, 2$的码是$0, 1, 3$。

::: algorithm alg:fnam-evaluate (名字的价值)
输入一个有限名称 $\tau$ 和一个滤子 $G$。输出 $\tau_G$ 的代码。

1. 集合 $v = 0$。
2. 每项$(\sigma, p) \in \tau$与$p \in G$：
   用这个算法计算$\sigma_G$的码$y$；
   2. 将 $v$ 的位 $y$ 设置为 $1$。
3. 分发$v$。
:::

递归会终止，因为$\sigma$的层级低于$\tau$。如果两个条目得到相同的$y$，那么该位被设置两次，而该值中这个元素只出现一次。在程序中，`t`是名字，而滤子是一个数，它的各个位表示其中的条件。

```go file=examples/F9/names/names.go region=evaluate
value := uint64(0)
for _, e := range t {
    if filter>>e.Cond&1 == 1 {
        value |= 1 << e.Name.Value(filter)
    }
}
return value
```

对于第5.1节中的8个名字，程序给出了该处的表格。对于$\rho$的@ex:fnam-level-two这个名字，它对两个滤子都给出编码$3$，即集合$2$。这里的编码有64位，所以一个名字的层级最多为$4$。所有16个$V_4$构成的集合的编码是$2^{16} - 1$，再增加一个层级需要$2^{16}$位。

## 有界公式的 forcing 关系

@def:fnam-star的第5条涉及所有名字，而名字有无穷多个。对于有界量词，只有某一个域中的名字才起作用。

::: proposition prop:fnam-bounded (限定量词)
设$\tau \in M^{\mathbb{P}}$，设$\varphi(x)$为forcing语言中带自由变量$x$的一个命题，且设$p \in \mathbb{P}$。

1. $p \Vdash \forall x \in \tau\ \varphi(x)$当且仅当 $q \Vdash \varphi(\sigma)$对每个元素 $(\sigma, r) \in \tau$以及每个 $q$满足 $q \le p$和 $q \le r$。
2. $p \Vdash \exists x \in \tau\ \varphi(x)$ 当且仅当满足以下性质的 $q \le p$ 集合在 $p$ 之下是稠密的：存在一个条目 $(\sigma, r) \in \tau$，使得 $q \le r$ 且 $q \Vdash \varphi(\sigma)$。
:::

::: proof
*第一部分.* 设$p$使该命题成立，且设$(\sigma, r) \in \tau$和$q \le p, r$。则$q \Vdash \sigma \in \tau$和$q \Vdash \forall x \in \tau\ \varphi(x)$，因此$q \Vdash \varphi(\sigma)$。对于逆命题，设$G$为一般元，满足$p \in G$，且设$x \in \tau_G$。则对某项$(\sigma, r) \in \tau$有$x = \sigma_G$，且满足$r \in G$。$q \in G$是$p$与$r$的一个公共扩张，它迫使$\varphi(\sigma)$成立。所以$\varphi(x)$在$M[G]$中成立。

*第二部分.* 这个命题是$\neg \forall x \in \tau\ \neg \varphi(x)$。根据@cor:fnam-rules的规则2，它在$p$下被强制成立，当且仅当没有$s \le p$强制$\forall x \in \tau\ \neg \varphi(x)$。由第一部分可知：对于每一个$s \le p$，都存在一个项$(\sigma, r)$和$q' \le s, r$，使得$q'$不强制$\neg \varphi(\sigma)$。因此，某个$q \le q'$强制$\varphi(\sigma)$。所以该集合在$p$下方是稠密的。如果该集合在$p$下方是稠密的，那么我们可以取$q' = q$。
:::

对于有限偏序集、有限名称和一个有界的公式，每条子句都提出有限多个问题，且该关系可以被计算出来。

::: algorithm alg:fnam-force (没有滤子的强迫关系)
输入：一个条件$p$和一个带有有限名字的有界语句。输出：若$p$强制它成立，则回答“是”，否则回答“否”。字母$q$和$s$代表条件。

1. 对于$\sigma = \tau$：若对两个域中的所有$q \le p$和所有$\pi$，$q$强制$\pi \in \sigma$当且仅当$q$强制$\pi \in \tau$，则回答“是”。
2. 对于$\pi \in \tau$：若每个$s \le p$都有一个$q \le s$和一个条目$(\sigma, r) \in \tau$，使得$q \le r$且$q$强制$\pi = \sigma$，则回答“是”。
3. 对于$\neg \varphi$：若没有$q \le p$迫使$\varphi$，则回答“是”。
4. 对于$\varphi \wedge \psi$：若$p$迫使两者都成立，则回答是。
5. 对于$\forall x \in \tau\ \varphi(x)$：使用@prop:fnam-bounded的第一部分。
:::

该程序有相同的五种情况。其函数`each`、`dense`、`all`和`some`分别说“对每个$q \le p$”、“在$p$之下密集”、“对每个项”和“对某个项”。

```go file=examples/F9/names/force.go region=force
switch f := f.(type) {
case Eq:
    same := func(q int, x Name) bool { return P.Forces(q, In{x, f.A}) == P.Forces(q, In{x, f.B}) }
    return P.each(p, func(q int) bool {
        return all(f.A, func(e Entry) bool { return same(q, e.Name) }) &&
            all(f.B, func(e Entry) bool { return same(q, e.Name) })
    })
case In:
    return P.dense(p, func(q int) bool {
        return some(f.B, func(e Entry) bool { return P.Le(q, e.Cond) && P.Forces(q, Eq{f.A, e.Name}) })
    })
case Not:
    return P.each(p, func(q int) bool { return !P.Forces(q, f.F) })
case And:
    return P.Forces(p, f.F) && P.Forces(p, f.G)
case All:
    return P.each(p, func(q int) bool {
        return all(f.T, func(e Entry) bool { return !P.Le(q, e.Cond) || P.Forces(q, f.Body(e.Name)) })
    })
}
```

## 一个强迫定理的检验

取具有五个条件$\mathbb{1}, a, b, a_1, a_2$的偏序集。其中$a$和$b$不相容，且都位于$\mathbb{1}$之下；$a_1$和$a_2$不相容，且都位于$a$之下。共有三个通用滤子：$\{\mathbb{1}, a, a_1\}$、$\{\mathbb{1}, a, a_2\}$和$\{\mathbb{1}, b\}$。令$\tau = \{(\emptyset, a_1), (\check{1}, b)\}$。程序求出了这些答案。

| 命题 | 强制产生该命题的条件 |
|---|---|
| $\tau = \check{0}$ | $a_2$ |
| $\check{0} \in \tau$ | $a_1$ |
| $\check{1} \in \tau$ | $b$ |
| $\neg\, \tau = \check{0}$ | $b$, $a_1$ |
| $\tau = \check{0} \vee \check{0} \in \tau$ | $a$, $a_1$, $a_2$ |
| $\exists x \in \tau\ (x = \check{0})$ | $a_1$ |
| $\forall x \in \tau\ (x = \check{0})$ | $a$, $a_1$, $a_2$ |

第五行中$a$强制析取式成立，但两部分都不成立。每一行中的集合是一个布尔值：对每个条件，它包含所有更强的条件；若它包含$a_1$和$a_2$，则它也包含$a$。

第二种计算方法使用定义：$p$强制$\varphi$，当且仅当对每个包含$p$的通用滤子，$\varphi$对名字取值的实例成立。用8个名字的3237个有界语句列表和全部五个条件对两种方法进行测试。它们总是给出相同结果，正如 forcing 定理所说。

这是对程序的检验，并不是定理的证明。对于有限偏序集，两种方法都会终止。对于$\operatorname{Fn}(\omega, 2)$，第二种方法谈的是不可数多个滤子，而只有第一种方法能在$M$中被阅读。第5.4节和第5.5节正是为此而设。

::: check chk:fnam-computing
1. 哪段编码是$\{(\check{1}, \mathbb{1}), (\check{2}, \mathbb{1})\}$的值？
2. 在表格中，找出迫使$\tau = \check{1}$成立的条件。
3. 为何程序不需要$\mathbb{P}$的所有稠密子集集合？
:::
