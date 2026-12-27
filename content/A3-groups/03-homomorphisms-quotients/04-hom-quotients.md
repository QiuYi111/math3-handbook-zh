---
title: 商群
---

写出$S_3$的乘法表，行和列都按$A_3$的陪集排序，并按每个格子所属的陪集给它着色。整个表分成四个单色区块（@fig:hom-coset-blocks）。因此，乘积的陪集只取决于两个因子的陪集，而这些区块的乘法就像一个二元素群的乘法表。改按$\langle (1\ 2) \rangle$的陪集排序，这些区块就会混有不同颜色。差别就在于正规性。

::: figure fig:hom-coset-blocks {fig=a3-hom-coset-blocks width=0.95}
$S_3$的乘法表，每个格子按它所属的陪集着色。左图：按正规子群$A_3$的陪集排序，整个表分成$3 \times 3$个单色区块。右图：按$\langle (1\ 2) \rangle$的左陪集排序；由于它不是正规子群，有$2 \times 2$个区块含有两种或三种颜色。
:::

## 陪集的乘法

我们想用规则$(aN)(bN) = abN$来乘两个陪集。这是等价关系@prop:cos-cosets-partition的商集$G/N$上的一个规则。由@prop:well-defined-quotient-map可知，当它不依赖于代表元$a$和$b$的选择时，它才是一个函数。

::: proposition prop:hom-quotient-group (商群)
设$N$是$G$的子群，用$G/N$表示它的左陪集的集合。

1. 规则$(aN)(bN) = abN$有良好定义，当且仅当$N$是正规子群。
2. 若$N$是正规子群，则$G/N$在这个规则下构成群，单位元是$N = eN$，并且$(aN)^{-1} = a^{-1}N$。若$G$是有限群，则$|G/N| = [G : N] = |G|/|N|$。
:::

::: proof
1. 设$N$是正规子群，设$a' = an$和$b' = bm$是另一些代表元，其中$n$和$m$属于$N$。那么
$$ a'b' = anbm = ab\,(b^{-1}nb)\,m . $$
由正规性，元素$b^{-1}nb$属于$N$，所以$a'b' \in abN$，并且$a'b'N = abN$。反之，假设这个规则有良好定义。取$G$中的$g$和$N$中的$n$。陪集$nN$和$eN$相等，所以$(nN)(g^{-1}N) = (eN)(g^{-1}N)$，即$ng^{-1}N = g^{-1}N$。于是由@prop:cos-cosets-partition的第3部分得$g n g^{-1} \in N$，再由@prop:hom-normal-test知$N$是正规子群。
2. 这些公理来自$G$的公理：$(aN)\big((bN)(cN)\big) = a(bc)N = (ab)cN = \big((aN)(bN)\big)(cN)$、$(eN)(aN) = aN = (aN)(eN)$和$(aN)(a^{-1}N) = eN = (a^{-1}N)(aN)$。群的阶就是陪集的个数，拉格朗日定理（@thm:cos-lagrange）给出$|G|/|N|$。
:::

::: definition def:hom-quotient-group (商群)
设$N$是$G$的正规子群。群$G/N$是@prop:hom-quotient-group关于$G$由$N$构成的**商群**，读作“$G$模$N$”。映射$\pi : G \to G/N$、$\pi(a) = aN$是商映射。
:::

商映射是一个同态，因为$\pi(ab) = abN = (aN)(bN)$。它是满射，其核是所有满足$aN = N$的$a$，也就是$N$。结合@prop:hom-kernel-normal，这就给出了正规子群的第二种刻画：正规子群恰好是同态的核。

在用$+$记运算的群里，陪集是$a + N$，规则读作$(a + N) + (b + N) = (a + b) + N$。交换群的每个子群都是正规子群，因此每个子群都给出一个商群。

## 例子

::: example ex:hom-quotients (商群)
1. $\mathbb{Z}$模$n\mathbb{Z}$的商群$\mathbb{Z}/n\mathbb{Z}$的陪集是$a + n\mathbb{Z}$，也就是 F1 的剩余类，其加法为$(a + n\mathbb{Z}) + (b + n\mathbb{Z}) = (a + b) + n\mathbb{Z}$（即@ex:rel-addition-mod-n）。这就是我们用$\mathbb{Z}/n$表示模$n$的整数的原因。
2. 旋转$R = \langle r \rangle$是$D_n$的一个正规子群，有两个陪集：旋转和反射。在$D_n/R$中，反射的陪集自乘得到$R$：两个反射构成一个旋转。因此$D_n/R$是一个阶为2的群。
3. 在$D_4$中，中心$Z = \{e, r^2\}$有四个陪集$Z$、$rZ$、$sZ$和$rsZ$。每个陪集的平方都得到$Z$，因为$r^2$、$s^2$和$(rs)^2$都属于$Z$。所以$D_4/Z$是一个阶为4的群，其中每个元素都是自身的逆元，即克莱因四元群。@fig:hom-opening在$D_4$的运算表中用分块展示了它的运算表。
4. 商群$\mathbb{R}/\mathbb{Z}$有陪集$x + \mathbb{Z}$，每个$x$对应$[0, 1)$中的一个数。加法把两个数相加并舍去整数部分：$(0.7 + \mathbb{Z}) + (0.6 + \mathbb{Z}) = 0.3 + \mathbb{Z}$。@fig:hom-circle-quotient把直线缠绕到长度为1的圆上，使每个陪集成为一个点。
5. 商群$\mathbb{Z}/12$模$\{0, 4, 8\}$有四个陪集，来自@fig:hom-fibres。1的陪集能生成这个商群。因此它是阶为4的循环群。
:::

::: figure fig:hom-circle-quotient {fig=a3-hom-circle-quotient width=0.7}
把实数轴缠绕到长度为1的圆上。$\mathbb{Z}$的一个陪集中的点$0.25$、$1.25$和$2.25$映射到圆上的同一个点，另一个陪集中的点$0.6$、$1.6$和$2.6$也映射到圆上的同一个点。这个圆是$\mathbb{R}/\mathbb{Z}$。
:::

::: pitfall pit:hom-quotient-not-subgroup (商群不是子群)
$G/N$的元素是$G$的子集，而不是$G$的元素。因此，$G/N$不是$G$的子群。商群也可能具有$G$所不具备的性质。$S_3/A_3$是阿贝尔群，而$S_3$不是。商群$\mathbb{Z}/n$是有限群，其中每个元素的阶都是有限的，而$\mathbb{Z}$除了$0$之外，没有元素具有有限阶。
:::

## 商群的运算表

程序用$G$的运算表造出$G/N$的运算表。它列出$N$的陪集，给它们编号，再用每对的第一个元素相乘。

::: algorithm alg:hom-quotient-table (商群的运算表)
输入：有限群$G$的运算表和正规子群$N$。输出：$N$的陪集和$G/N$的运算表。

1. 列出左陪集$C_0 = N, C_1, \dots, C_{m-1}$，并记录每个元素$x$所在的陪集编号$\mathrm{class}(x)$。
2. 对于每一对 $i$, $j$，令 $a$为 $C_i$的第一个元素，$b$为 $C_j$的第一个元素。
3. | 把运算表的第$(i, j)$项设为$\mathrm{class}(ab)$。
:::

```go file=examples/A3/quotient/quotient.go region=quotient
q = make([][]int, len(cosets))
for i, c := range cosets {
    q[i] = make([]int, len(cosets))
    for j, d := range cosets {
        q[i][j] = class[t[c[0]][d[0]]] // (aN)(bN) = abN
    }
}
```

由@prop:hom-quotient-group，用第一个元素相乘与其他元素的结果相同，因为$N$是正规子群。程序包中的函数`WellDefined`对每种选法都检查这一点，并且在$S_3$、$D_4$、$A_4$和$S_4$的所有子群上，结果都与正规性检验一致。对$D_4$及其中心，程序返回克莱因四元群的运算表，如@fig:hom-opening所示。

::: check chk:hom-quotients
1. 写出$\mathbb{Z}/12$模$\{0, 4, 8\}$的运算表。
2. $0.75 + \mathbb{Z}$在$\mathbb{R}/\mathbb{Z}$中的阶是什么？是否存在无限阶的元素？
3. 在$Q_8/\{1, -1\}$中，计算$(i\{1, -1\})(j\{1, -1\})$以及每个陪集的平方。
:::
