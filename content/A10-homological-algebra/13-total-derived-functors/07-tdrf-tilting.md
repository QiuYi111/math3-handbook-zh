---
title: 倾斜与导出等价
---

## 倾斜模块

两个环的模范畴等价，当且仅当其中一个环有一个有限生成的投射生成元，其自同态环是另一个环（@thm:mrt-morita）。对导出范畴，可以用更弱的对象代替生成元。记$\operatorname{add} T$为$T$的有限个直和的直和项。

::: definition def:tdrf-tilting (倾斜模块) {lean="none: Mathlib has no tilting modules and tilting complexes"}
左$R$-模$T$称为**倾斜模**，如果

1. $T$有由有限生成投射模构成的有限分解；
2. $\operatorname{Ext}^i_R(T, T) = 0$ 对所有 $i > 0$；
3. 存在正合列$0 \to R \to T^0 \to \dots \to T^r \to 0$，其中所有$T^i$都在$\operatorname{add} T$中。
:::

设$S = \operatorname{End}_R(T)^{\mathrm{op}}$。则$T$是$(R, S)$-双模，满足$x \cdot s = s(x)$。由@thm:tdrf-adjunction，函子
$$ \Psi = T \otimes^{\mathbf{L}}_S -\colon \mathsf{D}(S) \to \mathsf{D}(R) \quad \text{is left adjoint to} \quad \Phi = \mathbf{R}\operatorname{Hom}_R(T, -) . $$ {#eq:tdrf-tilting-pair}

::: theorem thm:tdrf-tilting (倾斜模给出等价关系) {lean="none: the statement uses tilting modules and tilting complexes, which Mathlib does not have"}
设$T$是$R$上的倾斜模，并设$S = \operatorname{End}_R(T)^{\mathrm{op}}$。则$\Phi\colon \mathsf{D}(R) \to \mathsf{D}(S)$和$\Psi$是三角范畴之间互逆的等价。$\Phi$把$T$映到$S$。
:::

::: proof
设$u\colon P \to T$是条件1中的分解，因此$P$是有界复形。

*单位。*复形$\operatorname{Hom}^\bullet_R(P, T)$的上同调是$\operatorname{Ext}^i_R(T, T)$。由条件2，映射$S \to \operatorname{Hom}^\bullet_R(P, T)$、$s \mapsto s \circ u$是右$S$-模复形的拟同构。设$E$是左$S$-模的 K-投射复形。对锥复形应用@lem:tdrf-flat，
$$ E \to \operatorname{Hom}^\bullet_R(P, T) \otimes_S E $$
是拟同构。这里$P$有界，各项都有限生成且投射。如同@thm:tdrf-perfect-dual中，映射
$$ \operatorname{Hom}^\bullet_R(P, T) \otimes_S E \to \operatorname{Hom}^\bullet_R(P, T \otimes_S E), \qquad (f \otimes y)(p) = (-1)^{|y||p|}f(p) \otimes y , $$
是同构。复合映射把$y$映到映射$p \mapsto u(p) \otimes y$，因为对$|p| \neq 0$有$u(p) = 0$。这就是单位$E \to \Phi\Psi(E)$。因此，对$\mathsf{D}(S)$中每个对象，单位都是同构。

*余单位。*对$\mathsf{D}(R)$中的$X$，把余单位补成好三角$\Psi\Phi(X) \to X \to Y \to \Psi\Phi(X)[1]$。单位在$\Phi(X)$上的映射与余单位在$\Phi$上的映射之复合是恒等映射。所以余单位在$\Phi$上的映射是同构，且$\Phi(Y) = 0$。即对所有$n$有$\operatorname{Hom}_{\mathsf{D}(R)}(T, Y[n]) = 0$。对$\operatorname{add} T$中每个模也一样。把条件3中的序列拆成短正合列，并从右到左使用它们对应的三角。所以对所有$n$有$H^n(Y) = \operatorname{Hom}_{\mathsf{D}(R)}(R, Y[n]) = 0$，且$Y = 0$。余单位是同构。
:::

对有限生成的投射生成元$T$，该定理就是复形层面的 Morita 定理。

## 三个顶点排成一行

::: example ex:tdrf-tilting (开场问题的答案)
设$R$和模$[i, j]$如@ex:tdrf-opening中，且设
$$ T = P_1 \oplus P_3 \oplus S_3, \qquad S_3 = [3, 3] = P_3/P_2 . $$ {#eq:tdrf-tilting-module}
@fig:tdrf-summands显示了三个直和项。分解$0 \to P_2 \to P_3 \to S_3 \to 0$对每个模$X$给出
$$ \operatorname{Hom}_R(S_3, X) = \ker(X_3 \to X_2), \qquad \operatorname{Ext}^1_R(S_3, X) = \operatorname{coker}(X_3 \to X_2) . $$ {#eq:tdrf-ext-s}
第二个空间对$X = P_1$、$P_3$和$S_3$为$0$，所以条件2成立。由于$R = P_1 \oplus P_2 \oplus P_3$，条件3是序列$0 \to R \to P_1 \oplus P_3 \oplus P_3 \to S_3 \to 0$。所以$T$是倾斜模。

不同直和项之间的非零映射（相差非零标量）是$P_1 \to P_3$和$P_3 \to S_3$，且它们的复合是$0$。所以$\operatorname{End}_R(T)$的维数是$5$。左$S = \operatorname{End}_R(T)^{\mathrm{op}}$-模是一行$N_c \to N_b \to N_a$，复合为$0$，其中$a$、$b$、$c$分别属于$P_1$、$P_3$、$S_3$。这就是@eq:tdrf-relation的代数$R/ke_{13}$。所以$\mathsf{D}(R) \simeq \mathsf{D}(R/ke_{13})$。
:::

::: figure fig:tdrf-summands {fig=a10-tdrf-summands width=0.85}
$T$的三个直和项及它们之间的映射。实心点表示空间$k$。两个箭头的复合为$0$，因为$P_1$在$P_3$中的像包含于$P_3 \to S_3$的核$P_2$中。
:::

$\Phi(X)$这一行在$a$、$b$、$c$处的分量分别是$X_1$、$X_3$和$\mathbf{R}\operatorname{Hom}_R(S_3, X)$。由@eq:tdrf-ext-s可得所有像。我们按$(a, b, c)$的顺序写出维数。

| $X$ | $[1,1]$ | $[2,3]$ | $[1,3]$ | $[3,3]$ | $[2,2]$ | $[1,2]$ |
|---|---|---|---|---|---|---|
| $H^0(\Phi(X))$ | $(1,0,0)$ | $(0,1,0)$ | $(1,1,0)$ | $(0,1,1)$ | $0$ | $(1,0,0)$ |
| $H^1(\Phi(X))$ | $0$ | $0$ | $0$ | $0$ | $(0,0,1)$ | $(0,0,1)$ |

四个模映到模，而$[2, 2]$映到次数为$1$的模。模$[1, 2] = P_2$映到一个有两个上同调群的复形。它不可分解，因为$P_2$不可分解，所以它不是其上同调群的直和。由@eq:tdrf-relation-resolution，原因是$\operatorname{Ext}^2_S(S_c, S_a) = k$。@fig:tdrf-tilting在同一幅图中显示了两个环。

::: figure fig:tdrf-tilting {fig=a10-tdrf-tilting width=1.0}
范畴$\mathsf{D}^b(R) \simeq \mathsf{D}^b(S)$的一部分。点是不可分解对象，箭头是相邻对象之间的映射。填充区域：六个$R$-模。圆圈：被$\Phi$映到$S$-模的五个对象。
:::

每个环都选取自己的模作为次数$0$的对象。两种选择有四个共同对象。

::: algorithm alg:tdrf-quiver (箭图代数上的 Ext 群)
输入：一个有限箭图，无回路，带零关系，以及它在有限域上的两个表示$M$和$N$。输出：$\operatorname{Ext}^i(M, N)$的维数。

1. 对每个顶点$v$，选取$M_v$模去指向$v$的箭头的像后的一组基。这给出从模的直和$P_v$到$M$的满射。
2. 求核，并用核回到步骤1，直到核为$0$。
3. 用$\operatorname{Hom}(P_v, N) = N_v$应用$\operatorname{Hom}(-, N)$，求出矩阵的秩。
:::

第二步会结束，因为核只落在较后的顶点上。程序求出$\operatorname{End}_R(T)$的维数$5$，以及条件2中的那些零。

```go file=examples/A10/tdrf/quiver.go region=ext
    var dims, ranks []int
    amb, sub := m, whole(m) // sub is the module to cover, inside amb
    var last []Gen
    for {
        gens := q.generators(amb, sub, p) // step 1
        if len(gens) == 0 {
            break
        }
        dim := 0 // of Hom(sum of P_v, N) = sum of N_v
        for _, g := range gens {
            dim += n.Dim[g.Vertex]
        }
        if len(dims) > 0 {
            ranks = append(ranks, q.rank(last, gens, n, p)) // step 3
        }
        dims = append(dims, dim)
        amb, sub = q.cover(amb, gens, p) // step 2
        last = gens
    }
    ext := append([]int(nil), dims...)
    for i, r := range ranks { // the matrix from term i to term i+1
        ext[i] -= r
        ext[i+1] -= r
    }
```

## 导出等价

一个环可以有与$R$相同的导出范畴，却不存在倾斜模。这时用复形代替模$T$。

::: definition def:tdrf-equivalence (导出等价与倾斜复形) {lean="none: Mathlib has no tilting modules and tilting complexes"}
环$R$与$S$之间的**导出等价**是三角范畴间的等价$\mathsf{D}(R) \to \mathsf{D}(S)$。$R$上的**倾斜复形**是一个完美复形$T$，满足两个性质。首先，对所有$n \neq 0$有$\operatorname{Hom}_{\mathsf{D}(R)}(T, T[n]) = 0$。其次，$R$属于$\mathsf{D}(R)$中包含$T$且对直和项封闭的最小三角子范畴。
:::

倾斜模是倾斜复形。等价$\mathsf{D}(S) \to \mathsf{D}(R)$把$S$映到倾斜复形，因为完美复形就是紧对象（@thm:dcat-perfect）。Rickard 证明了逆命题。

::: theorem thm:tdrf-rickard (里卡德) {lean="none: the statement uses tilting modules and tilting complexes, which Mathlib does not have"}
对于环$R$和$S$，这些是等价的。

1. 存在一个导出等价$\mathsf{D}(R) \to \mathsf{D}(S)$。
2. $R$和$S$上由有限生成投射模构成的有界复形的同伦范畴，作为三角范畴是等价的。
3. 存在$R$上的倾斜复形$T$，满足$\operatorname{End}_{\mathsf{D}(R)}(T)^{\mathrm{op}} \cong S$。
:::

我们不证明这个定理。见@rickard1989，无界复形的情形见@keller1994。问题在于$S$作用在$T$上只到同伦为止，所以$T$不是双模复形。

::: check chk:tdrf-tilting
1. $R$是$R$上的倾斜模吗？$S$是哪个环？
2. 证明$[1, 1] \oplus [2, 2] \oplus [3, 3]$不是$R$上的倾斜模。
3. $\Phi(P_3)$在@ex:tdrf-tilting中是什么？它在$S$上是投射模吗？
:::
