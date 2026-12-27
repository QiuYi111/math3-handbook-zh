---
title: 万有系数定理
---

对于自由阿贝尔群构成的链复形，本节证明：整数同调通过$\operatorname{Hom}$和$\operatorname{Ext}$决定上同调，带系数的同调通过$\otimes$和$\operatorname{Tor}$决定带系数的上同调。

## 该陈述

设$C$为链复形，$G$为阿贝尔群。对余循环$\varphi \in \operatorname{Hom}(C_n, G)$和循环$z \in C_n$，由第9.1节的计算，值$\varphi(z)$只依赖于$\varphi$和$z$的类。因此存在同态
$$ \operatorname{ev} \colon H^n(C; G) \to \operatorname{Hom}(H_n(C), G) , \qquad \operatorname{ev}[\varphi]([z]) = \varphi(z) . $$ {#eq:coh-evaluation}
它是自然的：对链映射$f \colon C \to C'$和$C'$的余循环$\varphi$，有$\operatorname{ev}(f^* [\varphi]) = \operatorname{ev}[\varphi] \circ f_*$。

::: theorem thm:coh-uct (上同调的万有系数定理) {lean="none: Mathlib has no universal coefficient theorem"}
设$C$为自由阿贝尔群构成的链复形，设$G$为一个阿贝尔群。对每个$n$，存在一个短正合序列
$$ 0 \to \operatorname{Ext}(H_{n-1}(C), G) \to H^n(C; G) \xrightarrow{\operatorname{ev}} \operatorname{Hom}(H_n(C), G) \to 0 . $$ {#eq:coh-uct}
它对自由链复形之间的链映射$C \to C'$是自然的。它分裂，所以
$$ H^n(C; G) \cong \operatorname{Hom}(H_n(C), G) \oplus \operatorname{Ext}(H_{n-1}(C), G) , $$
但分裂不是自然的。
:::

这就是**万有系数定理**（@fig:coh-uct-diagram）。它适用于奇异链、单纯链和细胞链，这些都是自由的。对于空间$X$，它写成
$$ H^n(X; G) \cong \operatorname{Hom}(H_n(X), G) \oplus \operatorname{Ext}(H_{n-1}(X), G) . $$ {#eq:coh-uct-space}

::: figure fig:coh-uct-diagram {fig=g5-coh-uct-diagram width=0.9}
万有系数定理写成三个群的短正合序列。左边的群来自$H_{n-1}$的挠部分，右边的群来自$H_n$。虚线返回箭头是分裂。它存在，但依赖于选择。
:::

## 证明

::: proof
记$C$在$n$次的循环和边界分别为$Z_n$和$B_n$，记包含映射为$i_n \colon B_n \to Z_n$。

1. *一个分裂的序列。* 群$Z_n$和$B_{n-1}$是自由群$C_n$和$C_{n-1}$的子群，因此是自由的（@prop:coh-subgroup-free）。序列
$$ 0 \to Z_n \to C_n \xrightarrow{\partial} B_{n-1} \to 0 $$ {#eq:coh-uct-split}
正合；由于$B_{n-1}$是自由的（@prop:modh-free-splits），它分裂。把$Z$和$B$看作边界映射为零的链复形。则@eq:coh-uct-split是链复形的短正合序列$0 \to Z \to C \to B' \to 0$，其中$B'_n = B_{n-1}$，因为$\partial \partial = 0$。
2. *对偶序列。* 由@lem:coh-dual的第2部分，对偶序列$0 \to \operatorname{Hom}(B', G) \to \operatorname{Hom}(C, G) \to \operatorname{Hom}(Z, G) \to 0$正合。两个外层上链复形的余边界为零，所以它们等于各自的上同调。长正合序列@eq:coh-long-exact写成
$$ \cdots \to \operatorname{Hom}(Z_{n-1}, G) \xrightarrow{\delta} \operatorname{Hom}(B_{n-1}, G) \to H^n(C; G) \to \operatorname{Hom}(Z_n, G) \xrightarrow{\delta} \operatorname{Hom}(B_n, G) \to \cdots . $$
3. *连接映射。* 我们证明$\delta$是限制$i_n^*$，其中$i_n^* \varphi = \varphi \circ i_n$。设$\varphi \colon Z_n \to G$。用分裂把它延拓为$\tilde{\varphi} \colon C_n \to G$。则$\delta \tilde{\varphi} = \tilde{\varphi} \circ \partial_{n+1}$，且$\partial_{n+1}$取值于$B_n \subseteq Z_n$。因此$\delta \tilde{\varphi}$是$\varphi \circ i_n$沿$\partial \colon C_{n+1} \to B_n$的拉回。由连接映射的定义，$\delta \varphi = \varphi \circ i_n$。
4. *核与余核。* 长正合序列给出短正合序列
$$ 0 \to \operatorname{coker} i_{n-1}^* \to H^n(C; G) \to \ker i_n^* \to 0 . $$
消去$B_n$的映射$Z_n \to G$是映射$H_n(C) \to G$，所以$\ker i_n^* = \operatorname{Hom}(H_n(C), G)$。映射$H^n(C; G) \to \ker i_n^*$把余循环限制为循环上的映射，所以它是$\operatorname{ev}$。序列$0 \to B_{n-1} \xrightarrow{i_{n-1}} Z_{n-1} \to H_{n-1}(C) \to 0$是$H_{n-1}(C)$的自由消解。因此由@def:coh-ext，$\operatorname{coker} i_{n-1}^* = \operatorname{Ext}(H_{n-1}(C), G)$。这就得到@eq:coh-uct。
5. *自然性与分裂。* 链映射$f$把循环映为循环，把边界映为边界。因此它把步骤1和4中的序列映到$C'$中的序列，而@eq:coh-long-exact的自然性给出@eq:coh-uct的自然性。在$\operatorname{Ext}$项上，$f$把一个自由消解映为另一个，@thm:coh-ext-well-defined表明这是$f_*$诱导的映射。对于分裂，设$\psi \in \operatorname{Hom}(H_n(C), G)$，把$\psi$看作消去$B_n$的映射$Z_n \to G$，用步骤1的分裂把它延拓为$\tilde{\psi} \colon C_n \to G$。则$\delta \tilde{\psi} = \tilde{\psi} \circ \partial = \psi \circ \partial = 0$，因为$\partial$取值于$B_n$。所以$\tilde{\psi}$是余循环，且$\operatorname{ev}[\tilde{\psi}] = \psi$。映射$\psi \mapsto [\tilde{\psi}]$是$\operatorname{ev}$的右逆，由@thm:modh-split，序列分裂。
:::

步骤5的分裂依赖于步骤1的分裂。下一例说明，无论怎样选择分裂，都不能使它们自然。令$q \colon \mathbb{R}P^2 \to S^2$把@prop:cw-projective的CW结构的$1$维骨架$\mathbb{R}P^1$收缩为一点。取$G = \mathbb{Z}/2$。

* 在$S^2$中，$H_1(S^2) = 0$，所以$H^2(S^2; \mathbb{Z}/2) \cong \operatorname{Hom}(H_2(S^2), \mathbb{Z}/2) \cong \mathbb{Z}/2$，没有$\operatorname{Ext}$部分。
* 在$\mathbb{R}P^2$中，$H_2(\mathbb{R}P^2) = 0$，所以$H^2(\mathbb{R}P^2; \mathbb{Z}/2) \cong \operatorname{Ext}(\mathbb{Z}/2, \mathbb{Z}/2) \cong \mathbb{Z}/2$，没有$\operatorname{Hom}$部分。
* 映射$q^*$在$H^2(\cdot; \mathbb{Z}/2)$上是同构。自由复形的链映射$q_\sharp \colon C_\bullet(\mathbb{R}P^2, \mathbb{R}P^1) \to C_\bullet(S^2, \mathrm{pt})$在同调上是同构（@prop:exc-good-pair-quotient），所以由下面的@cor:coh-quasi-iso，它在$H^2(\cdot; \mathbb{Z}/2)$上也是同构。由映射对的序列，$H^2(S^2, \mathrm{pt}; \mathbb{Z}/2) \to H^2(S^2; \mathbb{Z}/2)$是同构，而$H^2(\mathbb{R}P^2, \mathbb{R}P^1; \mathbb{Z}/2) \to H^2(\mathbb{R}P^2; \mathbb{Z}/2)$是满射，因为$H^2(\mathbb{R}P^1; \mathbb{Z}/2) = 0$。阶为$2$的群之间的满射是同构。

一个自然的分解会使$q^*$把$H^2(S^2; \mathbb{Z}/2)$的$\operatorname{Hom}$部分映到$H^2(\mathbb{R}P^2; \mathbb{Z}/2)$的$\operatorname{Hom}$部分，即$0$。于是$q^* = 0$，矛盾。序列@eq:coh-uct是自然的，只是直和不是。

如果所有$H_n(C)$都是自由的，那么$\operatorname{Ext}$项消失且$H^n(C; G) \cong \operatorname{Hom}(H_n(C), G)$。如果$G$是特征为$0$的域，例如$\mathbb{Q}$或$\mathbb{R}$，那么对于有限生成的$A$，有$\operatorname{Ext}(A, G) = 0$，因为$G = n G$，而$H^n(C; G)$是$H_n(C; G)$的对偶向量空间。对于有限生成的群$H_n(C) \cong \mathbb{Z}^{b_n} \oplus T_n$，当$T_n$有限，且$G = \mathbb{Z}$时，
$$ H^n(C) \cong \mathbb{Z}^{b_n} \oplus T_{n-1} . $$ {#eq:coh-uct-z}
自由部分保留在度$n$，扭部分从度$n - 1$移动到度$n$。对于$\mathbb{R}P^2$，这得到$\mathbb{Z}$、$0$、$\mathbb{Z}/2$，即第9.4节的结果。

## 系数同调

同样的证明，用$\cdot \otimes G$代替$\operatorname{Hom}(\cdot, G)$，就得到系数同调。

::: theorem thm:coh-uct-homology (同调的万有系数定理) {lean="none: Mathlib has no universal coefficient theorem"}
设$C$为自由阿贝尔群构成的链复形，设$G$为一个阿贝尔群。对每个$n$，存在一个自然的短正合序列
$$ 0 \to H_n(C) \otimes G \to H_n(C; G) \to \operatorname{Tor}(H_{n-1}(C), G) \to 0 . $$ {#eq:coh-uct-homology}
它会分裂，但分裂不是自然的。
:::

::: proof
将分裂序列@eq:coh-uct-split与$G$作张量积。由@lem:coh-right-exact，所得$0 \to Z \otimes G \to C \otimes G \to B' \otimes G \to 0$是正合的。外层复形的边界为零，同调的长正合序列（@thm:exc-long-exact）为
$$ \cdots \to B_n \otimes G \xrightarrow{i_n \otimes 1} Z_n \otimes G \to H_n(C; G) \to B_{n-1} \otimes G \xrightarrow{i_{n-1} \otimes 1} Z_{n-1} \otimes G \to \cdots . $$
如@thm:coh-uct证明的第3步，连接映射是$i \otimes 1$。于是得到短正合序列$0 \to \operatorname{coker}(i_n \otimes 1) \to H_n(C; G) \to \ker(i_{n-1} \otimes 1) \to 0$。对$B_n \to Z_n \to H_n(C) \to 0$应用@lem:coh-right-exact，余核是$H_n(C) \otimes G$。由@def:coh-tor，核是$\operatorname{Tor}(H_{n-1}(C), G)$。自然性如前。步骤1中分裂的投影$C_n \to Z_n$与$G$张量，得到映射$H_n(C; G) \to H_n(C) \otimes G$，它分裂该序列。
:::

对于$\mathbb{R}P^2$和$G = \mathbb{Z}/2$，该定理给出$H_2(\mathbb{R}P^2; \mathbb{Z}/2) \cong 0 \oplus \operatorname{Tor}(\mathbb{Z}/2, \mathbb{Z}/2) \cong \mathbb{Z}/2$，如@prop:coh-rp2所示。所发现的类$\sigma + \tau$是$\operatorname{Tor}$部分。

::: corollary cor:coh-quasi-iso (同调上是同构的链映射) {lean="none: the proof needs the universal coefficient theorem, which Mathlib does not have"}
设$f \colon C \to C'$是链复形的链映射，其值为自由阿贝尔群，且对每个$n$，$f_* \colon H_n(C) \to H_n(C')$是同构。则对每个阿贝尔群$G$及每个$n$，映射$f^* \colon H^n(C'; G) \to H^n(C; G)$和$f_* \colon H_n(C; G) \to H_n(C'; G)$均为同构。
:::

::: proof
由自然性，$f$把$C'$的序列@eq:coh-uct映到$C$的序列。外端的映射由$H_n$和$H_{n-1}$上的同构$f_*$诱导，所以是同构。对两端为零的情形应用五项引理（@prop:exc-five-lemma），中间的映射$f^*$是同构。同样的论证适用于@eq:coh-uct-homology。
:::

利用@thm:shom-simplicial-singular的链映射，单纯与奇异的带系数同调、上同调一致，@prop:coh-cellular第1部分得证。第八章没有给出细胞链与奇异链之间的链映射。所以带系数的细胞同调只能通过分裂序列与奇异群得到抽象同构，如@prop:coh-cellular第2部分所述。

## 两种算法

::: algorithm alg:coh-coboundary (由余边界矩阵计算上同调)
1. 输入：有限自由链复形的边界矩阵$\partial_n$，其中$c_n$是$n$-胞的个数
2. 对于每一个$n$，令$\delta^n$为$\partial_{n+1}$的转置，是一个具有$c_{n+1}$行和$c_n$列的矩阵
3. 计算每个$\delta^n$的Smith标准形，秩为$r_n$，不变因子为$d_1, \dots, d_{r_n}$
4. 返回$H^n = \mathbb{Z}^{c_n - r_n - r_{n-1}} \oplus \bigoplus_{d_i > 1} \mathbb{Z}/d_i$，其中$d_i$是$\delta^{n-1}$的不变因子
:::

余闭链$\ker \delta^n$的秩是$c_n - r_n$，余边界$\operatorname{im} \delta^{n-1}$的秩是$r_{n-1}$。$\delta^{n-1}$的Smith标准形表明，商群的挠部分为$\mathbb{Z}/d_i$，如@thm:shom-snf-homology。在$\mathbb{Z}/p$上，同样的步骤成立，只需按域$\mathbb{Z}/p$上的秩来计算。

::: algorithm alg:coh-uct (由同调计算上同调)
1. 输入：自由链复形的同调群$H_n = \mathbb{Z}^{b_n} \oplus \bigoplus_i \mathbb{Z}/t_{n,i}$，以及一个群$G$，它是$\mathbb{Z}$或$\mathbb{Z}/m$
2. 对每个$n$，由@prop:modh-hom-cyclic，把$\operatorname{Hom}(H_n, G)$计算为$G^{b_n}$加上每个$i$对应的$\operatorname{Hom}(\mathbb{Z}/t_{n,i}, G)$
3. 由@prop:coh-ext-cyclic，把$\operatorname{Ext}(H_{n-1}, G)$计算为$\operatorname{Ext}(\mathbb{Z}/t_{n-1,i}, G)$的和
4. 由@thm:coh-uct返回$H^n(G) = \operatorname{Hom}(H_n, G) \oplus \operatorname{Ext}(H_{n-1}, G)$
:::

包`examples/G5/cohomology`实现了这两种算法，分别用方法`Cohomology`和函数`UCT`。对第6章的处理空间，两者结果一致，系数取$\mathbb{Z}$、$\mathbb{Z}/2$、$\mathbb{Z}/3$和$\mathbb{Z}/5$：

| 空间 | $H_0, H_1, H_2$ | $H^0, H^1, H^2$ | 系数为$\mathbb{Z}/2$的$H^0, H^1, H^2$ |
| --- | --- | --- | --- |
| 环面 | $\mathbb{Z}, \mathbb{Z}^2, \mathbb{Z}$ | $\mathbb{Z}, \mathbb{Z}^2, \mathbb{Z}$ | $\mathbb{Z}/2, (\mathbb{Z}/2)^2, \mathbb{Z}/2$ |
| $\mathbb{R}P^2$ | $\mathbb{Z}, \mathbb{Z}/2, 0$ | $\mathbb{Z}, 0, \mathbb{Z}/2$ | $\mathbb{Z}/2, \mathbb{Z}/2, \mathbb{Z}/2$ |
| 克莱因瓶 | $\mathbb{Z}, \mathbb{Z} \oplus \mathbb{Z}/2, 0$ | $\mathbb{Z}, \mathbb{Z}, \mathbb{Z}/2$ | $\mathbb{Z}/2, (\mathbb{Z}/2)^2, \mathbb{Z}/2$ |
| $S^1 \vee S^1$ | $\mathbb{Z}, \mathbb{Z}^2, 0$ | $\mathbb{Z}, \mathbb{Z}^2, 0$ | $\mathbb{Z}/2, (\mathbb{Z}/2)^2, 0$ |

程序还在这些复形上检查$\delta \delta = 0$，并在有$7$个顶点的环面三角剖分、有$6$个顶点的$\mathbb{R}P^2$三角剖分上检查，也在第9.6节的射影空间和透镜空间上检查。

::: check chk:coh-uct
1. 一个空间满足$H_0 = \mathbb{Z}$、$H_1 = \mathbb{Z}^2 \oplus \mathbb{Z}/3$、$H_2 = \mathbb{Z}/4$，且对$n \ge 3$有$H_n = 0$。求所有$n$的$H^n$。
2. 对于同一个空间，求$H^n(\cdot; \mathbb{Z}/2)$和$H_n(\cdot; \mathbb{Z}/2)$。
3. 为什么定理要求群$C_n$是自由的？看证明的第1步。
:::
