---
title: 本章小结
---

- 单子范畴有一个乘积$\otimes$、一个单位$I$，以及同构$\alpha$、$\lambda$和$\rho$，满足五边形和三角形关系。例子包括表示（@def:mnct-rep）和分次空间（@def:mnct-graded）。线性单子范畴在态射上有双线性的$\otimes$（@def:mnct-linear）。
- 函子$I \otimes -$和$- \otimes I$是忠实的（@lem:mnct-cancel）。所以由公理可推出$\lambda_{A \otimes B} \circ \alpha_{I, A, B} = \lambda_A \otimes 1_B$、其镜像以及$\lambda_I = \rho_I$（@thm:mnct-kelly）。两个单位之间恰好有一个保持$\lambda$的同构（@prop:mnct-unit-unique）。
- 两个带单位、满足交换律的乘积相等，并且既可交换又可结合（@thm:mnct-eckmann-hilton）。所以标量$\operatorname{End}(I)$可交换（@cor:mnct-scalars）。它们从两侧作用在态射上，两种作用可能不同（@prop:mnct-two-actions）。
- 松（lax）、余松（oplax）（@def:mnct-oplax）和强单子函子分别通过一个方向的映射、反方向的映射或同构来保持乘积。复合函子具有相同的类型（@prop:mnct-compose），且$\operatorname{Hom}(I, -)$是松的（@prop:mnct-points）。单子自然变换保持这些映射（@def:mnct-monoidal-transformation）。
- 对$L \dashv R$，$L$上的余松结构对应于$R$上的松结构（@thm:mnct-adjoint）。单子等价的伴随准逆恰好有一个适配的强单子结构（@thm:mnct-equivalence）。单子结构可以沿等价移动（@prop:mnct-transport）。
- $G$-分次空间上的标量$\omega(a, b, c)$恰好给出结合子，当且仅当$\omega$是3-上循环；通常的单位映射恰好适配，当且仅当$\omega$是正规化的（@thm:mnct-vec-omega）。乘积映射恰好可以消去上边界（@prop:mnct-coboundary）。
- 对$\mathbb{Z}/2$，符号$\omega(1, 1, 1) = -1$是上循环；当$-1 \neq 1$时，它不是上边界（@prop:mnct-z2）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $I$ | 单子范畴的单位对象 | @sec:mnct-examples |
| $A \otimes B$ | 单子范畴中两个对象或两个态射的乘积 | @sec:mnct-examples |
| $\alpha_{A, B, C}$ | 结合子，从 $(A \otimes B) \otimes C$ 到 $A \otimes (B \otimes C)$ | @sec:mnct-examples |
| $\lambda_A$ | 左单位映射，从 $I \otimes A$ 到 $A$ | @sec:mnct-examples |
| $\rho_A$ | 右单位映射，从 $A \otimes I$ 到 $A$ | @sec:mnct-examples |
| $\operatorname{Rep}_K(G)$ | $G$在$K$上的有限维表示的范畴 | @sec:mnct-examples |
| $\mathsf{Vect}_K(G)$ | $K$上的$G$-分次向量空间范畴 | @sec:mnct-examples |
| $K_a$ | 次数为$a$的分次空间$K$ | @sec:mnct-examples |
| $\operatorname{End}(I)$ | 单位对象的自同态，单子范畴的标量 | @sec:mnct-scalars |
| $\varphi_{A, B}$ | 松单子函子的映射$F(A) \otimes F(B) \to F(A \otimes B)$ | @sec:mnct-functors |
| $\psi_{A, B}$ | 余松单子函子的映射$F(A \otimes B) \to F(A) \otimes F(B)$ | @sec:mnct-functors |
| $\omega(a, b, c)$ | 3-上循环$\omega$的取值，$K$中的非零元 | @sec:mnct-cocycle |
| $\partial \beta$ | 从$G^2$到$K^\times$的映射$\beta$的上边界 | @sec:mnct-cocycle |
| $\mathsf{Vect}_K(G, \omega)$ | 带结合子$\alpha^\omega$的$G$-分次空间 | @sec:mnct-cocycle |
