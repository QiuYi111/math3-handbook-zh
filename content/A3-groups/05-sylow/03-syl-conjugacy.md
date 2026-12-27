---
title: 共轭与Sylow子群的个数
---

如果$P$是$G$的Sylow$p$子群，那么它的每一个共轭子群$gPg^{-1}$也是，因为由$g$进行的共轭是$G$的一个自同构，并保持阶数。第二定理说明不存在其他这样的子群：Sylow$p$子群在共轭意义下构成一个共轭类。第三定理计算了这类子群的数量。两个证明都让一个$p$群作用并模$p$计数其不动点，通过@prop:act-fixed-points-mod-p。

## 第二个定理

::: theorem thm:syl-second (第二西罗定理)
设$G$是有限群，$P$是$G$的Sylow$p$子群，$Q$是$G$的$p$子群。则对某个$g \in G$，有$Q \subseteq gPg^{-1}$。特别地，$G$的任意两个Sylow$p$子群共轭。
:::

::: proof
设$X = G/P$是$P$的左陪集组成的集合。它有$[G : P] = m$个元素，且$p \nmid m$。让$Q$通过左乘作用于$X$：$q \cdot gP = qgP$。因为$Q$是$p$群，由@prop:act-fixed-points-mod-p得$|X^Q| \equiv m \not\equiv 0 \pmod p$。所以某个陪集$gP$被每个$q \in Q$固定。

现在$qgP = gP$表示$g^{-1} q g \in P$，即$q \in gPg^{-1}$。所以$Q \subseteq gPg^{-1}$。如果$Q$也是Sylow$p$子群，那么$Q$和$gPg^{-1}$都有$p^k$个元素，所以$Q = gPg^{-1}$。
:::

这个定理还有另一种读法。每个$p$子群都包含在一个Sylow$p$子群中，所以Sylow$p$子群是最大的$p$子群。例如，$S_4$中每个阶为2或4的子群，都包含在@fig:syl-s4-two-subgroups中三个$D_4$的副本之一中。

::: figure fig:syl-s4-two-subgroups {fig=a3-syl-s4-two-subgroups width=0.9}
$S_4$的三个Sylow 2子群。每个都是正方形的对称群：正方形的顶点沿一圈按某种顺序标上1到4，每个子群都保持其正方形的两条对角线。$\{1, 2, 3, 4\}$分成两对的方法有三种，所以有三个正方形。
:::

图中的三个子群共轭。置换$(3\ 4)$把第一个正方形重新标记为第二个，所以它把第一个子群共轭为第二个。同样，$(2\ 3)$把第一个子群共轭为第三个。

## 第三个定理

记$N_G(P) = \{g \in G : gPg^{-1} = P\}$为$P$的正规化子，如@def:act-centralizer所示。它是包含$P$的子群。

::: theorem thm:syl-third (第三西罗定理)
设$G$是有限群，$|G| = p^k m$，$p \nmid m$，并设$P$是Sylow$p$子群。则：

1. $n_p = [G : N_G(P)]$;
2. $n_p$整除$m$；
3. $n_p \equiv 1 \pmod p$.
:::

::: proof
让$G$通过共轭作用于$\operatorname{Syl}_p(G)$：$g \cdot Q = gQg^{-1}$。由@thm:syl-second，这个作用只有一个轨道，即$P$的共轭。设$P$的稳定子是$N_G(P)$，则由@prop:act-class-size，该轨道有$[G : N_G(P)]$个元素。这证明了第1部分。

对于第2部分，$P \subseteq N_G(P) \subseteq G$，所以塔定律（@prop:cos-index-tower）给出$m = [G : P] = [G : N_G(P)] \, [N_G(P) : P] = n_p \, [N_G(P) : P]$。因此$n_p$整除$m$。

对于第3部分，让子群$P$通过共轭作用于$\operatorname{Syl}_p(G)$。由@prop:act-fixed-points-mod-p，$n_p$模$p$同余于不动点的个数。子群$P$是不动点。设$Q$是任意一个不动点，即对所有$x \in P$有$xQx^{-1} = Q$，也就是说$P \subseteq N_G(Q)$。于是$P$和$Q$都是$N_G(Q)$的阶为$p^k$的子群。因为$|N_G(Q)|$整除$|G|$，它们是$N_G(Q)$的Sylow$p$子群。在群$N_G(Q)$中应用@thm:syl-second，存在$y \in N_G(Q)$，使$P = yQy^{-1}$。但由$N_G(Q)$的定义，$yQy^{-1} = Q$。所以$P = Q$，恰好有一个不动点，且$n_p \equiv 1 \pmod p$。
:::

::: corollary cor:syl-normal-iff-unique (正规的Sylow子群)
设$P$是$G$的Sylow$p$子群。则$n_p = 1$当且仅当$P$在$G$中是正规子群。
:::

::: proof
由@thm:syl-second，Sylow$p$子群是共轭$gPg^{-1}$。所以$n_p = 1$当且仅当对所有$g$都有$gPg^{-1} = P$，这正是正规子群的定义。
:::

::: example ex:syl-counts (S4 和 A5 中的计数)
1. 在$S_4$中，阶为$24 = 8 \cdot 3$。定理允许$n_2 \in \{1, 3\}$和$n_3 \in \{1, 4\}$。$D_4$的一个副本不是正规子群：$(3\ 4)$把它共轭为另一个副本。所以$n_2 = 3$，$N_{S_4}(D_4) = D_4$，指数为3。阶为3的四个子群给出$n_3 = 4$，而$\langle (1\ 2\ 3) \rangle$的正规化子就是固定4的那个$S_3$副本，指数为4。
2. 在$A_5$中，阶为$60 = 4 \cdot 3 \cdot 5$的定理允许$n_5 \in \{1, 6\}$、$n_3 \in \{1, 4, 10\}$和$n_2 \in \{1, 3, 5, 15\}$。阶为5的24个元素位于阶为5的子群中，每个子群包含4个这样的元素，且两个这样的子群仅在$e$处相交。因此$n_5 = 24/4 = 6$。同样地，阶为3的20个元素给出$n_3 = 20/2 = 10$。最后，设$V$是固定5的那个$V_4$的副本。一个正规化$V$的元素$g$会将其元素共轭到固定$g(5)$的元素上，因此$g(5) = 5$。故$N_{A_5}(V)$是固定5的12个偶置换的群，且$n_2 = 60/12 = 5$。
:::

## 可能的个数

在寻找Sylow子群之前，第三定理会告诉你可能出现什么情况。写出$|G| = p^k m$，其中$p \nmid m$。那么$n_p$是$m$的约数$d$，且$d \equiv 1 \pmod p$。一个简短的程序可以列出这些约数。

::: algorithm alg:syl-admissible (Sylow子群的可能个数)
输入：阶$n$和素数$p$。输出：对于阶为$n$的群，@thm:syl-third允许的个数$n_p$。

1. 只要商是整数，就用$p$除$n$，得到$n = p^k m$，其中$p \nmid m$。
2. 对$d = 1, 2, \dots, m$，当$d$整除$m$且$d \equiv 1 \pmod p$时，保留$d$。
3. 返回保留的$d$组成的列表。
:::

```go file=examples/A3/sylow/sylow.go region=admissible
_, m := Split(n, p)
var ds []int
for d := 1; d <= m; d++ {
    if m%d == 0 && d%p == 1%p {
        ds = append(ds, d)
    }
}
return ds
```

当$n = 60$时，该函数在$p = 2$时返回$\{1, 3, 5, 15\}$，在$p = 3$时返回$\{1, 4, 10\}$，在$p = 5$时返回$\{1, 6\}$，见@ex:syl-counts。该程序包还有一个函数`Subgroups`，能根据小群的凯莱表找出它的Sylow子群。它从$\{e\}$开始，每次添加一个阶为$p$的幂的元素，用的是第2章中闭包的算法。测试检查了$S_3$、$S_4$、$A_4$、$A_5$、$D_5$和$\mathbb{Z}/12$的个数，以及$\mathrm{GL}_3(\mathbb{F}_2)$中@sec:syl-matrix的个数。

::: check chk:syl-conjugacy
1. 一个群的阶为21，它恰好有一个阶为7的子群。为什么这个子群是正规的？
2. 列出$n_2$和$n_3$的取值，使得@thm:syl-third允许存在一个阶为 48 的群。
3. 一个阶为 24 的群有 $n_3 = 4$。一个 Sylow 3-子群的正规化子的阶是多少？
4. 为什么一个群中两个不同的 5 阶子群除了$e$之外没有公共元素？
:::
