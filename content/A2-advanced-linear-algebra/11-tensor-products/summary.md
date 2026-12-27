---
title: 本章小结
---

- 双线性映射在固定另一个参数时，对每个参数都是线性的（@def:tp-bilinear）。它由其在基向量对上的取值决定，这些基向量的选取可以自由进行（@prop:tp-bilinear-basis）。
- 张量积$V \otimes W$结合双线性映射$(v, w) \mapsto v \otimes w$，将定义在$V \times W$上的每一个双线性映射恰好对应为作用于$V \otimes W$上的一个线性映射（@def:tp-tensor-product）。它存在，作为自由空间的商空间，且在同构意义下是唯一的（@thm:tp-universal）。
- 纯张量$v \otimes w$张成$V \otimes W$（@prop:tp-sum-of-pure），但大多数张量不是纯张量（@pit:tp-not-pure）。
- 若$e_i$和$f_j$是基，则$e_i \otimes f_j$构成一组基，且$\dim(V \otimes W) = \dim V \dim W$（@thm:tp-basis）。一个位于$F^m \otimes F^n$中的张量是一个$m \times n$矩阵，其张量秩等于该矩阵的秩（@def:tp-tensor-rank，@prop:tp-rank-matrix）。
- 张量积是可交换的、结合的，具有$F$作为单位元，并且在直和上分配，直到自然同构（@thm:tp-isomorphisms）。
- 三个因子时秩的计算很困难，依赖于数域，并且在极限处可能跳跃（@eq:tp-w-tensor）。
- 矩阵$S \otimes T$（@prop:tp-map-product）是克罗内克积$A \otimes B$（@def:tp-kronecker，@thm:tp-kronecker-matrix）。其乘积、逆、迹、特征值和行列式来源于因子（@prop:tp-kronecker-rules，@prop:tp-kronecker-eigen，@prop:tp-kronecker-det）。
- vec 恒等式$\operatorname{vec}(AXB) = (B^{\mathsf T} \otimes A)\operatorname{vec} X$把矩阵方程化为线性方程组（@prop:tp-vec），并能与 Kronecker 矩阵快速相乘（@alg:tp-vec-trick）。当$A$和$-B$没有公共特征值时，Sylvester 方程$AX + XB = C$恰好有一个解（@cor:tp-sylvester）。
- 在有限维情况下 $V^{*} \otimes W \cong \operatorname{Hom}(V, W)$由 $\alpha \otimes w \mapsto (v \mapsto \alpha(v) w)$（@thm:tp-hom）。张量的秩是该映射的秩。
- 收缩 $\alpha \otimes v \mapsto \alpha(v)$ 得到无基底的迹（@def:tp-contraction，@prop:tp-trace-contraction），映射的复合也是收缩。
- 复化空间$V_{\mathbb{C}} = \mathbb{C} \otimes_{\mathbb{R}} V$是维数与$V$相同的复空间，且$T_{\mathbb{C}} = \mathrm{id} \otimes T$的矩阵与$T$相同（@def:tp-complexification，@prop:tp-complex-basis）。对于一个非实特征值$a + ib$，其对应的特征向量$x + iy$在实平面上给出，使得$T$在此平面上作用为$\begin{bmatrix} a & b \\ -b & a \end{bmatrix}$（@prop:tp-real-plane）。
- 双线性映射是$U^{*} \otimes V^{*} \otimes W$中的一个张量，其秩是双线性算法所需乘积的最少数量（@eq:tp-bilinear-algorithm）。Strassen的七乘积表明，$2 \times 2$矩阵乘法的张量$\langle 2, 2, 2 \rangle$的秩至多为7（@prop:tp-strassen）；Winograd证明其恰好为7。
- 应用于块矩阵时，斯特拉森恒等式用 $n \times n$ 次运算（$O(n^{\log_2 7})$）乘以 @alg:tp-strassen 阶矩阵。对 $\langle m, m, m \rangle$ 的秩的每一个上界，都限制了指数 $\omega$（@def:tp-omega，@thm:tp-rank-omega）。在 @fig:tp-omega-bounds 中的最佳上界是 $2 \le \omega < 2.3714$。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $V \otimes W$ | 向量空间 $V$ 与 $W$ 的张量积 | @sec:tp-construction |
| $v \otimes w$ | $v \in V$与$w \in W$的纯张量 | @sec:tp-construction |
| $x^{\otimes 3}$ | 张量 $x \otimes x \otimes x$ | @sec:tp-bases |
| $S \otimes T$ | 两个线性映射的张量积 | @sec:tp-kronecker |
| $A \otimes B$ | 两个矩阵的克罗内克积，其块为 $a_{ij} B$ | @sec:tp-kronecker |
| $\operatorname{vec} X$ | 矩阵 $X$ 的列堆叠成一列 | @sec:tp-kronecker |
| $V \otimes_{\mathbb{R}} W$ | 张量积关于 $\mathbb{R}$，当需注明数域时 | @sec:tp-extension |
| $V_{\mathbb{C}}$, $T_{\mathbb{C}}$ | 实空间及其实线性映射的复化 | @sec:tp-extension |
| $x + iy$ | 元素 $1 \otimes x + i \otimes y$  of $V_{\mathbb{C}}$ | @sec:tp-extension |
| $\langle m, n, p \rangle$ | 兰兰与一个$m \times n$和一个$n \times p$矩阵的乘积的张量 | @sec:tp-rank |
| $M_1, \dots, M_7$ | 斯特拉森的七乘积 | @sec:tp-rank |
| $\omega$ | 矩阵乘法的指数 | @sec:tp-rank |
