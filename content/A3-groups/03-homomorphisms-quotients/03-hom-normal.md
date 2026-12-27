---
title: 正规子群
---

在@sec:cos-cosets中，$\langle (1\ 2) \rangle$在$S_3$中的左陪集与右陪集不同（@fig:cos-left-right）。对于旋转$A_3 = \langle (1\ 2\ 3) \rangle$，左、右陪集相同：两个划分都是$A_3$，即三个对换的集合。左陪集与右陪集相同的子群，是我们可以用来做除法的子群，正如@sec:hom-quotients所示。

## 定义与检测方法

::: definition def:hom-normal (正规子群)
群$G$的子群$N$称为**正规子群**，如果对$G$中的每个$g$都有$gNg^{-1} = N$，其中$gNg^{-1} = \{gng^{-1} : n \in N\}$。我们记作$N \trianglelefteq G$。
:::

::: proposition prop:hom-normal-test (正规性的检验)
对于$G$的子群$N$，下列条件等价：

1. 对所有$g \in G$和$n \in N$，$gng^{-1} \in N$；
2. 对所有$g \in G$，$gNg^{-1} = N$，所以$N$是正规的；
3. 对所有$g \in G$，$gN = Ng$；
4. $N$的每个左陪集都是$N$的右陪集。
:::

::: proof
（$1 \Rightarrow 2$）第1部分给出：对每个$g$都有$gNg^{-1} \subseteq N$。把它应用到$g^{-1}$，就得到$g^{-1}Ng \subseteq N$；再用$g$作共轭，就得到$N \subseteq gNg^{-1}$。

（$2 \Rightarrow 3$）把$gNg^{-1} = N$在右边乘以$g$：$gN$的每个元素$gn$都等于$(gng^{-1})g$，它属于$Ng$；同样地，$Ng \subseteq gN$。

（$3 \Rightarrow 4$）左陪集$gN$就是右陪集$Ng$。

（$4 \Rightarrow 1$）假设对某个$g'$有$gN = Ng'$。陪集$gN$和右陪集$Ng$都包含$g$。右陪集构成一个划分，所以$Ng' = Ng$，从而$gN = Ng$。于是对$N$中的$n$，都有$gn = n'g$，其中某个$n'$属于$N$，因此$gng^{-1} = n' \in N$。
:::

实际中常用检验1。它说的是：$N$在$G$的所有共轭作用下封闭，也就是说，正规子群是若干个完整共轭类的并。在@fig:hom-conjugation中，正六边形的反射$s$的共轭是$r^2 s$，所以$\langle s \rangle$不是$D_6$的正规子群。

::: proposition prop:hom-kernel-normal (核是正规子群)
同态$\varphi : G \to H$的核是$G$的正规子群。
:::

::: proof
若$\varphi(n) = e$，则$\varphi(gng^{-1}) = \varphi(g)\,e\,\varphi(g)^{-1} = e$。
:::

::: proposition prop:hom-index-two (指数为二)
在$G$中指数为2的子群$N$是正规子群。
:::

::: proof
有两个左陪集：$N$和它的补集$G \setminus N$；同样也有两个右陪集：$N$和$G \setminus N$。因此，对$N$中的$g$，有$gN = N = Ng$；对不在$N$中的$g$，有$gN = G \setminus N = Ng$。于是@prop:hom-normal-test的检验3成立。
:::

::: example ex:hom-normal-examples (正规子群)
1. 交换群的每个子群都是正规子群，因为$gng^{-1} = n$。任何群的子群$\{e\}$和$G$都是正规子群。
2. 中心$Z(G)$是正规子群，因为对其中任意$z$，有$gzg^{-1} = z$。
3. $\mathrm{SL}_n(\mathbb{R})$是$\mathrm{GL}_n(\mathbb{R})$的正规子群，$A_n$是$S_n$的正规子群，它们分别是$\det$和$\operatorname{sgn}$的核。
4. 旋转$\langle r \rangle$在$D_n$中的指数为2，所以它们构成一个正规子群。
5. $\langle (1\ 2) \rangle$不是$S_3$的正规子群：它的共轭$(1\ 3)(1\ 2)(1\ 3)^{-1} = (3\ 2)$不在其中。
6. 在$S_4$中，子群$V = \{e, (1\ 2)(3\ 4), (1\ 3)(2\ 4), (1\ 4)(2\ 3)\}$是正规的。由@ex:hom-conjugate-permutations可知，两个不相交对换的乘积的共轭仍是这样的乘积，而$V$包含全部三个这样的乘积。
:::

## 正规性不具有传递性

::: pitfall pit:hom-normal-not-transitive (一个正规子群的正规子群)
若$K \trianglelefteq N$且$N \trianglelefteq G$，则$K$不一定是$G$的正规子群。在$D_4$中，令$N = \{e, r^2, s, r^2 s\}$和$K = \langle s \rangle = \{e, s\}$。那么$N$在$D_4$中的指数为2，$K$在$N$中的指数也为2，所以由@prop:hom-index-two可知两者都是正规子群。但$rsr^{-1} = r^2 s$不属于$K$，所以$K$不是$D_4$的正规子群。
:::

## 用生成元检验

要用@prop:hom-normal-test的第1部分检验一个子群是否为正规子群，我们不必试遍每个$g$和每个$n$。

::: algorithm alg:hom-normal-test (正规性检验)
输入：有限群$G$，其生成元为$g_1, \dots, g_k$；子群$N$，其生成元为$n_1, \dots, n_l$。输出：$N$在$G$中是否为正规子群。

1. 对从 1 到$k$的每个$i$，以及从 1 到$l$的每个$j$：
2. | 若$g_i n_j g_i^{-1}$不在$N$中，返回“不是正规子群”。
3. 返回“是正规子群”。
:::

这个检验是正确的。如果每个$g_i n_j g_i^{-1}$都属于$N$，那么同态$c_{g_i}$把$N$的一组生成元都映到$N$中。因此，它把这些生成元构成的每个词都映到$N$中，从而$g_i N g_i^{-1} \subseteq N$。由于$c_{gh} = c_g c_h$，满足$gNg^{-1} \subseteq N$的$g$构成的集合对乘法封闭。在有限群中，$g$的逆是$g$的某个幂，所以这个集合也包含$\langle g_1, \dots, g_k \rangle = G$。程序包`quotient`在凯莱表上运行这个循环，其中`t[a][b]`是乘积$ab$：

```go file=examples/A3/quotient/quotient.go region=normal
for _, g := range gGens {
    for _, x := range nGens {
        y := t[t[g][x]][inv[g]] // g x g^(-1)
        if !slices.Contains(n, y) {
            return false
        }
    }
}
```

程序包中的检验在所有四个群的全体子群上，把这个检验与对每个$g$和每个$n$进行的完全检验作了比较。在$S_3$的6个子群中，有3个是正规子群。在$D_4$的10个子群中，有6个是正规子群；在$A_4$的10个子群中，有3个是正规子群；在$S_4$的30个子群中，有4个是正规子群：$\{e\}$、$V$、$A_4$和$S_4$。

::: check chk:hom-normal
1. $\langle r^2 \rangle$在$D_4$中是正规子群吗？$\langle s \rangle$呢？
2. 证明$\{1, -1, i, -i\}$是$Q_8$的正规子群。
3. 设$N \le G$，并假设$N$是同阶子群中唯一的子群。为什么$N$是正规子群？
:::
