---
title: 不用词的自由群
---

遗忘函子$U \colon \mathsf{Grp} \to \mathsf{Set}$有左伴随，即自由群。A3 用约化词构造了它（A3，第11章）。本节用@thm:aft-general来构造它，完全不涉及词。唯一的输入是：由一个集合生成的群的大小上界。

## 大小的上界

::: proposition prop:aft-size-bound (生成子群的大小)
设$H$为一个群，设$T \subseteq H$，且设$\kappa = \max(|T|, \aleph_0)$。则子群$\langle T \rangle$至多有$\kappa$个元素。
:::

::: proof
由@prop:cos-words知，$\langle T \rangle$中的每一个元素都是形如$t_1^{\epsilon_1} \cdots t_n^{\epsilon_n}$与$n \ge 0$、$t_i \in T$和$\epsilon_i = \pm 1$的乘积。设$A_n$为这些长度为$n$的乘积的集合，它是$(T \times \{1, -1\})^n$的像。由@thm:crd-hessenberg、$|T \times \{1, -1\}| \le \kappa \cdot \kappa = \kappa$，并由$n$上的归纳法可知，$|A_n| \le \kappa^n = \kappa$对$n \ge 1$成立。此外，$|A_0| = 1$也成立。由@thm:crd-union-bound知，$|\langle T \rangle| = |\bigcup_n A_n| \le \aleph_0 \cdot \kappa = \kappa$。
:::

::: lean prop:aft-size-bound
:::

这个界限在两个方向上都是最优的。有限非空集合上的自由群是可数无限的，因此需要$\aleph_0$。一个包含$T$个$\kappa$个不同元素的集合至少有$\kappa$个元素，因此需要$|T|$。

## 由一般定理可知，自由群

解集必须是一个集合。至多大小为$\kappa$的群组构成一个真类，但每一个这样的群组都同构于一个元素属于某个固定集合$M$的群，且具有$|M| = \kappa$。为了移动群结构，设$K$是一个群，$\beta \colon K \to A$是映射到集合$A$的双射。那么$a \cdot b = \beta(\beta^{-1}(a) \, \beta^{-1}(b))$使$A$成为一个群，且$\beta$是一个同构。

::: proposition prop:aft-free-group (自由群存在)
遗忘函子 $U \colon \mathsf{Grp} \to \mathsf{Set}$ 有一个左伴随函子。
:::

::: proof
范畴$\mathsf{Grp}$是完备的，且$U$保持极限，依据@prop:lim-grp-creates。设$S$为一个集合，设$\kappa = \max(|S|, \aleph_0)$，且设$M$为一个集合，其具有$|M| = \kappa$。设$\Sigma$为所有满足条件的对$(H, f)$的集合，其中$H$是一个群，其底层集合是$M$的子集，且有一个映射$f \colon S \to H$。在$A \subseteq M$上定义群结构是一个映射$A \times A \to A$，因此$\Sigma$是一个集合。

设$g \colon S \to K$是映射到群$K$的映射，且设$K' = \langle g(S) \rangle$。由@prop:aft-size-bound$|K'| \le \kappa$可知，存在一个双射$\beta$，从$K'$映射到$A$的$M$的一个子集。将群$K'$的结构转移到$A$上，得到$H$，并设$f = \beta \circ g$。则$(H, f) \in \Sigma$成立，且$g = \varphi \circ f$与$\varphi$构成$\beta^{-1}$和包含映射$K' \to K$的复合。因此$\Sigma$是$S$处的解集，而@thm:aft-general给出了左伴随。
:::

::: lean prop:aft-free-group
:::

@thm:aft-general的证明可以在这里明确写出。设$P = \prod_{(H, f) \in \Sigma} H$，设$p \colon S \to P$是具有分量$f$的映射。设$F = \langle p(S) \rangle \subseteq P$。对于一个映射$g \colon S \to K$，选择$(H, f)$和$\varphi$如证明中所述。则$\varphi \circ \pi_{(H, f)}$在$F$上的限制是一个同态，将$p(s)$映射到$g(s)$。两个在$p(S)$上一致的同态，在$F$上也一致。因此，$(F, p)$是从$S$到$U$的万有箭头。

映射$p$是一对一的。对于$s \ne t$，某些数对$(H, f) \in \Sigma$满足$H \cong \mathbb{Z}/2$、$f(s) = 1$和$f(t) = 0$。那么$p(s)$和$p(t)$在$(H, f)$处的分量不同。

自由群$F(S)$的简化词是来自$S$到$U$的普遍箭头（@thm:pres-universal）。根据@thm:adj-unique，它同构于$\langle p(S) \rangle$，通过将每个字母$s$映射到$p(s)$的同构关系。这两种构造揭示了不同的内容。词的形式提供了一种正规形式并解决了词问题。乘积表明自由群可以嵌入到若干群的乘积中，并且$F(S)$中的两个不同元素在最多由$|S|$个元素生成的某个群中的像也不同。

@fig:aft-free-group展示了有限情况下的解集。一个含有两个元素的集合到$S_3$的映射共有$36$个，每个映射都通过其像生成的子群。

::: figure fig:aft-free-group {fig=f6-aft-free-group width=0.95}
从一个有两个元素的集合到$S_3$的映射，按它们生成的子群排序。一个映射$f$从$S = \{a, b\}$到群$G$，通过由$f(a)$和$f(b)$生成的$G$的子群。左图：这个分解，包含子群$\langle f(S) \rangle$到$G$的嵌入。右图：$S_3$的子群按哈塞图排列，每个子群标有生成它的映射$S \to S_3$的数量。这些数值为$1$（平凡群），为每个阶为$2$的三个子群是$3$，为交错群$A_3$是$8$，为$S_3$本身是$18$。程序遍历所有$36$个映射，计算每个像所生成的子群，并验证这些数值。它还检查每个映射$18$到生成对是否恰好对应一个从自由群出发的同态，通过评估长度不超过$3$的约化词。
:::

## 其他代数的相同证明

@prop:aft-free-group的证明使用了三个事实：范畴是完备的，遗忘函子保持极限，且由一个集合生成的结构具有有界大小。许多其他代数也满足这三个事实。

::: proposition prop:aft-abelianization (阿贝尔化存在)
包含关系$I \colon \mathsf{Ab} \to \mathsf{Grp}$具有左伴随。
:::

::: proof
阿贝尔群的积是阿贝尔群，阿贝尔群的子群也是阿贝尔群。所以阿贝尔群的$\mathsf{Grp}$的积和等化子都在$\mathsf{Ab}$中，并且在那里就是积和等化子，因为$\mathsf{Ab}$是全子范畴。由@thm:lim-products-equalizers，$\mathsf{Ab}$完备，并且$I$保持极限，因为它的极限在两个范畴中都同样由积和等化子构造。

设$G$是一个群。从它到阿贝尔群的同态$f \colon G \to A$通过其像分解，$f(G)$是一个阿贝尔群，至多有$|G|$个元素。因此，满足以下条件的对$(B, f)$，其中阿贝尔群$B$的底层集合是$G$的子集，且$f \colon G \to B$是到该子集的同态，在$G$处构成一个解集。由@thm:aft-general, $I$有一个左伴随。
:::

::: lean prop:aft-abelianization
:::

由@thm:adj-unique可知，这个左伴随是@prop:adj-abelianization的$G \mapsto G^{\mathrm{ab}}$。同样的论证得到自由阿贝尔群，以及环$R$上的自由模：由集合$T$生成的子模至多有$\max(|T|, |R|, \aleph_0)$个元素。它也得到自由环和自由幺半群，但不对其元素作具体描述。在每种情况下，@thm:aft-general证明其存在，另有一个论证给出其正规形式。

@sec:aft-question的代数是例外。完备布尔代数具有无穷运算，而且由可数集生成的完备子代数的大小没有上界，这一点由@thm:aft-gaifman-hales可知。因此不存在解集，也不存在$\mathbb{N}$上的自由完备布尔代数。

## 有限群中的解集

对于有限群$G$和集合$\{1, \dots, k\}$，程序包`aft`列出了所有映射$f \colon \{1, \dots, k\} \to G$的子群$\langle f(1), \dots, f(k) \rangle$。这些子群连同映入它们的映射，构成从$\{1, \dots, k\}$到$G$的映射的解集。

::: algorithm alg:aft-solution-set (从有限集到有限群的映射的解集)
1. 对每个映射$f \colon \{1, \dots, k\} \to G$，按里程表的顺序排列
2. | 计算 $H = \langle f(1), \dots, f(k) \rangle$，作为 $\{e\}$ 在每个 $f(i)$ 左乘下的闭包
3. | 如果$H$在列表中，则将其计数增加$1$；否则将$H$添加到列表中，并设置其计数为$1$
:::

::: lean alg:aft-solution-set
:::

在有限群中，非空且对乘积封闭的子集是子群，因为$g^{-1}$是$g$的幂。因此步骤 2 计算的是$\langle f(1), \dots, f(k) \rangle$。共有$|G|^k$个映射，步骤 2 对每个映射做$O(k \, |G|)$次乘积运算，所以该算法共做$O(k \, |G|^{k+1})$次乘积运算。下面是循环。

```go file=examples/F6/aft/aft.go region=solution
for {
    gens := make([]perm.Perm, k)
    for i, j := range f {
        gens[i] = G.Elems[j]
    }
    h := Generated(n, gens)
    key := ""
    for _, s := range h {
        key += s + ";"
    }
    if i, ok := index[key]; ok {
        count[i]++
    } else {
        index[key] = len(subgroups)
        subgroups = append(subgroups, h)
        count = append(count, 1)
    }
    i := 0 // the next map, in the order of an odometer
    for i < k && f[i] == len(G.Elems)-1 {
        f[i] = 0
        i++
    }
    if i == k {
        break
    }
    f[i]++
}
```

这些测试检验@fig:aft-solution-set和@fig:aft-free-group中的数值。对于$G = S_3$和$k = 1$，有$5$个子群，其阶为$1, 2, 2, 2, 3$。对于$k = 2$，有$6$个子群，其计数为$1, 3, 3, 3, 8, 18$。对于$G = S_4$和$k = 2$，$576$个映射所生成的子群的阶都整除$24$，并且其中一些映射生成整个$S_4$。

::: check chk:aft-free-groups
1. 设$T$是群的一个可数子集。$\langle T \rangle$最多可以多大？
2. 在@prop:aft-free-group的证明中，为什么$\Sigma$不能是所有满足$|H| \le \kappa$的对$(H, f)$构成的类？
3. 有多少个映射$\{a, b\} \to \mathbb{Z}/2 \times \mathbb{Z}/2$的像能生成整个群？
:::
