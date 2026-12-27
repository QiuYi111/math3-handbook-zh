---
title: 链接：李群
---

第1.8节通过曲线和矩阵指数，将经典代数视为矩阵群的切向量。G4则对每一个李群使用光滑流形的工具完成同样的工作。来自G4的读者可将本卷视为G4中李群的代数基础。

## 李群的李代数 {#sec:lalg-link-g4-groups link=G4}

G4 将李群定义为一个光滑流形，其群运算的乘法与逆运算均为光滑映射（@def:lgp-lie-group）。左不变向量场是指在所有左平移作用下保持不变的向量场（@def:lgp-left-invariant）。两个这样的向量场的括号仍是左不变的。因此，单位元处的切空间$T_eG$获得了一个括号结构，而@thm:lgp-lie-algebra证明该结构满足李代数的公理。由此，$T_eG$是李群$G$的李代数。

G4 陈述的是实向量空间的公理，其中用反称性代替$[x, x] = 0$（@def:lgp-lie-algebra）。在$\mathbb{R}$上，由第1.2节，这两条规则等价。所以，G4 意义下的李代数就是@def:lalg-lie-algebra意义下的实李代数。

对于 G4 的矩阵李群，@prop:lgp-commutator表明左不变向量场的括号就是单位元处的交换子$AB - BA$。所以第1.8节中的代数就是 G4 意义下各群的李代数。@prop:lgp-so3-cross是@prop:lalg-so3-cross，而@prop:lgp-det-exp是@prop:lalg-det-exp。由映射$x \mapsto ax + b$构成的仿射群，其中$a > 0$，其李代数满足$[v_1, v_2] = v_2$，属于@prop:lalg-dim-two。

## 同态与子群 {#sec:lalg-link-g4-subgroups link=G4}

光滑李群同态在单位元处有导数，且@thm:lgp-homomorphism表明该导数是李代数的同态。另一方面，@prop:lgp-subalgebra从李代数$G$的每一个子代数出发，构造出$G$的一个连通子群，其李代数即为该子代数。因此，第1.4节中的子代数对应于连通子群。

这种对应并不完美，因为不同的群可以有相同的李代数。G4 构造了一个从$SU(2)$（单位四元数）到$SO(3)$的满同态，其核为$\{\pm 1\}$（@thm:lgp-su2-so3）。它的导数是李代数同构，而@exr:lalg-su2用矩阵求出它。这两个群的中心和基本群不同，但李代数相同。

## 李的第三定理 {#sec:lalg-link-g4-third link=G4}

李第三定理说，每个李代数都来自一个群。我们不加证明地陈述它。

每一个有限维的实李代数$L$都是一个连通李群$G$的李代数，且该李群的基本群平凡。这样的$G$在同构意义下是唯一的[@hall2015, 第5.10节]。

一种证明用阿多定理把$L$嵌入某个$\mathfrak{gl}_n(\mathbb{R})$。然后，@prop:lgp-subalgebra给出$GL_n(\mathbb{R})$的一个连通子群，其李代数为$L$，再取它的万有覆盖。群$SU(2)$和$SO(3)$有相同的李代数$\mathfrak{so}_3$，而$SU(2)$，即球面$S^3$，是基本群平凡的那个。
