---
title: 当 p 整除阶时
---

马施克定理（@thm:msk-maschke）要求$|G|$在$k$中可逆。本章中，$k$是特征为$p$的域，且$p \mid |G|$。在这种域上，$G$的表示称为模表示。第2章至第4章的理论还剩下什么？

## $S_3$的置换模块

让 $S_3$ 对 $k^3$ 的坐标进行排列。它保持由 $u = (1, 1, 1)$ 张成的直线 $L$ 以及所有坐标和为 $0$ 的向量所张成的平面 $V_0$。向量 $u$ 的坐标和为 $3$。

设$U$是子模，且既不是$0$，也不是$L$。则$U$含有一个坐标不全相同的向量$v$，不妨设$v_1 \ne v_2$。利用$s = (1\,2)$，向量$v - sv = (v_1 - v_2)(1, -1, 0)$属于$U$，所以$(1, -1, 0) \in U$。它在$S_3$下的像张成$V_0$，所以$V_0 \subseteq U$。因此每个子模是$0$、$L$，或者包含$V_0$。

当$p = 2$时，和$3$为$1$，所以$u \notin V_0$且$k^3 = L \oplus V_0$。子模是$0$、$L$、$V_0$和$k^3$，且$V_0$是单的。当$p = 3$时，和$3$为$0$，所以$L \subset V_0$。这些子模构成链$0 \subset L \subset V_0 \subset k^3$，且$L$没有补模（@fig:modr-opening）。各个因子是平凡模、符号模（因为$s$在$V_0/L$上作用为$-1$），以及再次出现的平凡模。

因此当$p = 3$时，模$k^3$不是单模的和，也不是单模。在$\mathbb{F}_2$上同一个模会分解，但由@prop:msk-converse，群代数$\mathbb{F}_2[S_3]$仍不分解。

## 阶为$p$的循环群

当$G = C_p$时，情形完全失效。回顾A4的若尔当块@thm:canf-jordan。

::: proposition prop:modr-cyclic-p ($C_p$在特征$p$下的模（Lean="none：该命题需要 k[x]/((x - 1)^p) 上模的结构), which is long and left to a later pass"}
设$G = \langle g \rangle$的阶为$p$，且$\operatorname{char} k = p$。

1. $k[G] \cong k[x]/((x - 1)^p)$，其中 $g \mapsto x$。
2. 对于$1 \le j \le p$，设$J_j = k[x]/((x - 1)^j)$。每个有限维$k[G]$-模都是若干个$J_j$的直和，且每种维数的直和项个数唯一。
3. $J_j$的子模是满足$0 \le i \le j$的$(x - 1)^i J_j$，这些子模构成一条链。所以$J_j$不可分解，并且仅当$j = 1$时它是单模。
:::

::: proof
1. 代数$k[G]$以$1, g, \dots, g^{p-1}$为基，满足$g^p = 1$，所以$k[G] \cong k[x]/(x^p - 1)$。当$0 < i < p$时，二项式系数$\binom{p}{i}$能被$p$整除，所以$(x - 1)^p = x^p - 1$在$k[x]$中成立。

2. 令$g$通过矩阵$A$作用在$V$上。由第1部分，$(A - I)^p = 0$，所以$A$的特征多项式为$(x - 1)^n$，它可分解。由A4知，@thm:canf-jordan，$A$相似于若尔当块$J_e(1)$的直和，其顺序唯一，且满足$e \le p$，因为$(A - I)^p = 0$。若尔当块$J_e(1)$是$x$在$J_e$上的矩阵，关于基$(x - 1)^{e-1}, \dots, (x - 1), 1$给出。

3. 设$N$是$x - 1$在$J_j$上的作用。则$\ker N^d = (x - 1)^{j-d} J_j$的维数为$d$。设$U$是维数为$d$的子模。则$N$在$U$上幂零，因此$N^d U = 0$且$U \subseteq \ker N^d$。维数相同，故$U = \ker N^d$。两个非零子模都包含$\ker N$，所以它们有交集，且$J_j$不可分解。当$j \ge 2$时，直线$\ker N$是一个真子模。
:::

@fig:modr-jordan展示了情形$p = 5$。包`examples/A8/modular`通过穷举检验了$p \le 5$时的第3部分。它的主要工具是找出由一个向量张成的子模。

::: algorithm alg:modr-spin (旋转一个向量)
输入：生成元$G$在$\mathbb{F}_p$上的矩阵$A_1, \dots, A_r$，以及一个向量$v$。输出：由$v$张成的子模的一组基。

1. 把$v$放入栈中，从空基开始。
2. 从栈中取出一个向量$w$。如果$w$不在基的张成空间中，就把它加入基，并把$A_1w, \dots, A_rw$放入栈中。
3. 重复步骤2，直到栈为空。
:::

```go file=examples/A8/modular/modular.go region=spin
todo := [][]int{v}
for len(todo) > 0 {
    w := todo[len(todo)-1]
    todo = todo[:len(todo)-1]
    if insert(&rows, &piv, w, p) {
        for _, g := range gens {
            todo = append(todo, apply(g, w, p))
        }
    }
}
```

所得张成空间包含$v$，且在每一个$A_i$下都映到自身；每个加入的向量都位于包含$v$的每个子模中。

::: figure fig:modr-jordan {fig=a8-modr-jordan width=0.95}
五个模$J_1, \dots, J_5$，即$\mathbb{F}_5[C_5]$的模，其中$J_5 = \mathbb{F}_5[C_5]$。每个点都是一个基向量$(x - 1)^i$，$x - 1$把每个点向下移动一步。$J_5$的非零子模是它的五条下段，它们构成一条链。
:::

::: algorithm alg:modr-jordan ($J_j$的子模)
输入：$p$和$j \le p$。输出：对于每个$d$，张成$d$维子模的向量个数，以及每个这样的子模是否由前$d$个基向量张成。

1. 对于每个非零的$v \in \mathbb{F}_p^j$，用@alg:modr-spin对$v$执行“旋转”算法，并令$d$为所得结果的维数。
2. 检验它的每个基向量在第$d$位之后是否全为0。
:::

```go file=examples/A8/modular/modular.go region=jordan
for {
    i := 0
    for i < k && v[i] == p-1 {
        v[i] = 0
        i++
    }
    if i == k {
        break
    }
    v[i]++
    S := Spin(g, v, p)
    d := len(S)
    count[d]++
    for _, row := range S {
        for j := d; j < k; j++ {
            ok = ok && row[j] == 0
        }
    }
}
```

对于每个$d$，计数为$p^d - p^{d-1}$，即在$\ker N^{d-1}$之外的$\ker N^d$中向量的个数。

## 两个生成元

$C_p$的模已被分类，因为$k[C_p]$是主理想整环$k[x]$的商，所以A4，@thm:snf-structure适用。克莱因四元群不同。在$\mathbb{F}_2$上，令$x = a - 1$和$y = b - 1$。则$\mathbb{F}_2[C_2 \times C_2] \cong \mathbb{F}_2[x, y]/(x^2, y^2)$，并且@exr:modr-klein对每个偶数维构造一个不可分解模。所以A4第9章的结构定理对该代数没有类比。

::: check chk:modr-opening
1. 在$\mathbb{F}_5$上，$L = k(1, 1, 1)$是$S_3$的置换模的直和项吗？
2. $J_3$中有多少个$\mathbb{F}_3$上的向量张成整个$J_3$？
3. 为什么$J_2$作为$\mathbb{F}_2$上的模只有一个$1$维子模？
:::
