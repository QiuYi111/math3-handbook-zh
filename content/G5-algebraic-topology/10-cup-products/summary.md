---
title: 本章小结
---

- 一个$p$-余链与一个$q$-余链的杯积，是第一个余链在前$p$-面上的值乘以第二个余链在后$q$-面上的值。它满足莱布尼茨公式，因此可传到上同调上（@def:cup-cup，@prop:cup-leibniz）。
- 上同调环$H^*(X; R)$是结合的，有单位元，对映射自然，可在Δ复形上计算，并且是分次交换的：$a b = (-1)^{p q} b a$。（@def:cup-ring，@thm:cup-properties，@thm:cup-commutative）。
- 在环面$\alpha \beta = \gamma = - \beta \alpha$上，平方项为零。在$M_g$上，$H^1$上乘积的矩阵有$g$个块。模$2$时，$\mathbb{R}P^2$中次数为$1$的类的平方不是$0$，克莱因瓶中的一个类也是如此（@prop:cup-torus，@prop:cup-surfaces，@ex:cup-rp2，@ex:cup-klein）。
- 在楔和中，来自不同项的类的乘积为零（@prop:cup-wedge，@prop:cup-torus-not-wedge）。两种算法计算乘积以及$H^1$上的矩阵（@alg:cup-aw，@alg:cup-table）。
- 当$Y$的群是有限秩自由群时，叉积$a \times b = p_1^* a \smile p_2^* b$给出Künneth公式$H^*(X; R) \otimes_R H^*(Y; R) \cong H^*(X \times Y; R)$。因此$H^*(T^n)$是外代数（@def:cup-cross，@thm:cup-kunneth，@prop:cup-tn）。
- 环$H^*(\mathbb{R}P^n; \mathbb{Z}/2)$和$H^*(\mathbb{C}P^n)$是截断多项式环。（@thm:cup-projective，@lem:cup-local）。
- 一个奇映射$S^n \to S^{n-1}$会诱导一个消去$\alpha^n$的环映射。因此不存在这样的映射，每个映射$S^n \to \mathbb{R}^n$在两个对径点处取相同的值。一个超平面将$\mathbb{R}^n$中的$n$集分成@thm:cup-borsuk-ulam和@cor:cup-ham-sandwich。
- $f \colon S^{2n-1} \to S^n$的霍普夫不变量是空间$C_f$中次数为$n$的类的平方。霍普夫的映射$h$具有$C_h = \mathbb{C}P^2$和不变量$\pm 1$，因此它不是零伦的。（@def:cup-hopf-invariant，@thm:cup-hopf-map）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\varphi \smile \psi$ | 两个余链或两个类的杯积 | @sec:cup-product |
| $a \times b$ | $X$与$Y$的类的叉积，是$X \times Y$中的一个类 | @sec:cup-kunneth |
| $H(f)$ | 映射$f \colon S^{2n-1} \to S^n$的霍普夫不变量 | @sec:cup-hopf |
