---
title: 简单反射
---

群$W$是用所有反射来定义的。一个基给出一组更小的生成元，每个简单根对应一个。

::: definition def:wgrp-simple-reflection (简单反射)
设$\Delta = \{\alpha_1, \dots, \alpha_\ell\}$为$\Phi$的一个基。$\Delta$的**简单反射**是$s_i = s_{\alpha_i}$，其中$1 \leq i \leq \ell$。
:::

::: lean def:wgrp-simple-reflection
:::

## 一个简单反射把一个正根移开

::: lemma lem:wgrp-simple-permutes (一个简单反射与正根)
简单反射$s_i$把$\alpha_i$映到$-\alpha_i$，并置换其余正根：$s_i(\Phi^+ \setminus \{\alpha_i\}) = \Phi^+ \setminus \{\alpha_i\}$。
:::

::: proof
设$\beta = \sum_j k_j\alpha_j$是满足$\beta \neq \alpha_i$的正根。由（R2），$\beta$不是$\alpha_i$的倍数。所以存在$j \neq i$使$k_j > 0$。根$s_i(\beta) = \beta - \langle\beta, \alpha_i\rangle\alpha_i$在$\alpha_j$处的系数$k_j > 0$。由（B2），它是正根。它不是$\alpha_i$，因为$k_j \neq 0$。所以$s_i$把有限集$\Phi^+ \setminus \{\alpha_i\}$映入自身，并且是单射。
:::

::: lean lem:wgrp-simple-permutes
:::

对室而言，这意味着：设$\gamma \in C$。对正根$\beta \neq \alpha_i$，有$(s_i\gamma, \beta) = (\gamma, s_i\beta) > 0$，且$(s_i\gamma, \alpha_i) < 0$。所以$C$和$s_iC$位于除$\alpha_i$的镜面以外所有镜面的同一侧。@exr:wgrp-simple-permutes则相反，从而借助室的图形证明了引理。

## 简单反射生成$W$。

::: theorem thm:wgrp-generated (由简单反射生成) {lean="none: Mathlib does not prove that the simple reflections of a base generate the Weyl group"}
设$\Delta$为$\Phi$的一个基。

1. 对每个根$\beta$，都存在$\alpha_i \in \Delta$和简单反射的乘积$w$，使$\beta = w\alpha_i$。
2. $W$由$s_1, \dots, s_\ell$生成。
:::

::: proof
1. 若$\beta$为正，这就是@prop:rsys-add-simple的第3部分。若$\beta$为负，则$-\beta = w\alpha_i$，其中$w$是简单反射的乘积，且$\beta = w(-\alpha_i) = ws_i\alpha_i$。

2. 设$\beta \in \Phi$。由第1部分，$\beta = w\alpha_i$，其中$w$是简单反射的乘积。由@prop:wgrp-finite的第3部分，$s_\beta = ws_iw^{-1}$。简单反射乘积的逆是按相反顺序的乘积。所以$s_\beta$是简单反射的乘积。反射$s_\beta$生成$W$。
:::

所以秩为$\ell$的根系有一个含$\ell$个生成元的韦伊群。对$A_n$，简单反射是相邻字母的对换$(i\ \ i{+}1)$，第2部分就是@prop:alt-transpositions-generate的第2部分。对$B_n$和$C_n$，简单反射是同样的相邻坐标对换，再加一个作用在最后一个坐标上的符号变化。对$D_n$，最后一个简单反射交换最后两个坐标并改变两者的符号。

第1部分说明，$W$在$\Phi$中的每个轨道都包含一个简单根。在$B_2$中有两个轨道，即长根和短根，因为$W$保持长度。在$A_2$中只有一个轨道：$s_1s_2(\alpha_1) = \alpha_2$。

## 计算一个轨道

计算$W$只需整数$a_{ij} = \langle\alpha_i, \alpha_j\rangle$。我们用整数或实数$p_j = \langle v, \alpha_j\rangle$描述向量$v$，其中$1 \leq j \leq \ell$。它们确定$v$，因为$\Delta$是$E$的一组基。向量$s_iv = v - p_i\alpha_i$的数值为
$$ \langle s_iv, \alpha_j\rangle = p_j - p_ia_{ij} . $$ {#eq:wgrp-point}

```go file=examples/A9/weyl/weyl.go region=reflect
q := make([]int, len(p))
for j := range p {
    q[j] = p[j] - p[i]*a[i][j]
}
```

::: algorithm alg:wgrp-orbit (向量的轨道)
输入：整数$a_{ij}$，以及由数值$p_j$给出的向量$v$。输出：轨道$Wv$，以及每个点的最少简单反射个数，即从$v$到该点所需的最少简单反射个数。

1. 把$v$放入列表，编号为$0$。
2. 按列表顺序取点。对每个点$u$和每个$i$，用@eq:wgrp-point计算$s_iu$。若它是新点，就把它加入列表，编号为$u$的编号加$1$。
3. 列表中的每个点都处理完后停止。
:::

轨道有限，所以算法会停止。此时列表对每个$s_i$封闭，所以由@thm:wgrp-generated知它对$W$封闭。这就是A3的轨道算法（@alg:act-orbit），即广度优先搜索。各点按编号顺序出现，且编号是最小的。程序中，`k`是所用简单反射的个数，所以`k`是整个群的$\ell$。

```go file=examples/A9/weyl/weyl.go region=orbit
orbit, steps = [][]int{p}, []int{0}
found := map[string]bool{fmt.Sprint(p): true}
for n := 0; n < len(orbit); n++ {
    for i := 0; i < k; i++ {
        q := Reflect(a, orbit[n], i) // s_i applied to the point
        if !found[fmt.Sprint(q)] {
            found[fmt.Sprint(q)] = true
            orbit = append(orbit, q)
            steps = append(steps, steps[n]+1)
        }
    }
}
```

::: example ex:wgrp-orbit-a2 ($A_2$的两个轨道)
这里$a_{11} = a_{22} = 2$，$a_{12} = a_{21} = -1$，所以$s_1(p_1, p_2) = (-p_1, p_1 + p_2)$，$s_2(p_1, p_2) = (p_1 + p_2, -p_2)$。从$(1, 0)$出发，映射$s_1$给出$(-1, 1)$，接着$s_2$给出$(0, -1)$，没有新点产生。这个轨道有$3$个点。从$(1, 1)$出发，一步后得到$(-1, 2)$和$(2, -1)$，两步后得到$(1, -2)$和$(-2, 1)$，三步后得到$(-1, -1)$。这个轨道有$6$个点。
:::

::: check chk:wgrp-simple
1. 求$B_2$的每个正根的$s_1$，其中$\alpha_1 = \varepsilon_1 - \varepsilon_2$，$\alpha_2 = \varepsilon_2$。
2. 把$A_2$中关于$\alpha_1 + \alpha_2$的反射写成简单反射的乘积。
3. 在$B_2$中，从$(p_1, p_2) = (0, 1)$开始运行算法。轨道有多少个点？
:::
