---
title: 本章小结
---

- 圆柱面 $E_0$ 和莫比乌斯带 $E_1$ 是覆盖 $S^1$ 的线丛。圆柱面有一个无零点的截面，而莫比乌斯带的每一个截面都有一个零点（@ex:vbd-mobius-section）。切丛 $TS^1$ 是圆柱面。
- 一个秩为$k$的向量丛是光滑映射$\pi \colon E \to M$，其纤维是维数为$k$的向量空间，并且在局部平凡化（@def:vbd-vector-bundle，@def:vbd-trivialization）下，它在小的开集上是乘积结构。
- 两个平凡化之间相差一个取值于$\mathrm{GL}(k, \mathbb{R})$的过渡函数（@def:vbd-transition）。过渡函数满足上循环条件，每个上循环都来自一个丛（@thm:vbd-cocycle）。莫比乌斯带来自两条弧上的上循环$\pm 1$（@prop:vbd-mobius）。对于$TM$，过渡函数是坐标变换的雅可比矩阵。
- 在每个纤维上都是同构的丛同态，是丛的同构（@lem:vbd-fibrewise-iso）。
- 局部标架是$k$个截面组成的一族，它构成每个纤维的基（@def:vbd-frame）。一个丛平凡，当且仅当它有全局标架（@thm:vbd-frame-trivial）。圆、环面和$S^3$是可平行化的（@prop:vbd-ts3-trivial），而$S^2$不是（@thm:vbd-ts2-nontrivial）。
- Whitney 和、对偶丛、张量积、Hom 丛和拉回都是逐纤维构造的，过渡函数上也有相应的运算（@def:vbd-whitney-sum，@def:vbd-pullback）。每个丛都有丛度量@eq:vbd-bundle-metric。丛$TS^2 \oplus \varepsilon^1$是平凡的，尽管$TS^2$不是（@prop:vbd-ts2-sum）。
- 子流形$\mathbb{R}^n$的法丛是一个具有$TM \oplus NM$平凡（@def:vbd-normal-bundle，@prop:vbd-normal-subbundle）的子丛。$S^2$的法丛是平凡的，莫比乌斯面的核心圆的法丛是莫比乌斯带（@ex:vbd-mobius-core）。
- 对于$\mathbb{R}^n$中的紧致子流形$M$和较小的$\varepsilon$，映射$(p, v) \mapsto p + v$是从长度小于$\varepsilon$的法向量到$M$的$\varepsilon$-邻域上的微分同胚（@thm:vbd-tubular）。在$\mathbb{R}^3$中，闭合曲线周围的管状邻域是一个实心环面。
- $\mathbb{R}P^n$上的平凡线丛$\gamma^1_n$在$[\mathbf{x}]$上的纤维是直线$[\mathbf{x}]$（@def:vbd-tautological）。它不是平凡的（@prop:vbd-tautological-nontrivial），并且$\gamma^1_1$是莫比乌斯带（@prop:vbd-tautological-mobius）。
- $S^2$上的丛由两个乘积通过一个粘合函数粘合而成，这个粘合函数是赤道上的可逆矩阵构成的环（@def:vbd-clutching）。第一列的绕数在变形下不变（@lem:vbd-winding-homotopy）。$TS^2$的粘合函数绕两圈（@prop:vbd-clutching-degree），这证明了$TS^2$不是平凡的。
- $S^1$上的每个线丛都是圆柱面或莫比乌斯带，二者的区别在于其过渡函数的符号乘积（@thm:vbd-line-bundles-circle）。
- 通过计算可知，$TS^2$的上闭链条件在随机点处成立到约$10^{-14}$（@alg:vbd-cocycle），并且把角度步长加起来可求得$TS^2$的粘合函数的绕数$2$（@alg:vbd-clutching）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $g_{\alpha\beta}$ | 向量丛两个局部平凡化之间的过渡函数 | @sec:vbd-definition |
| $\Gamma(E)$ | 向量丛$E$的光滑截面构成的向量空间 | @sec:vbd-sections |
| $\varepsilon^k$ | 平凡丛 $M \times \mathbb{R}^k$ | @sec:vbd-sections |
| $f^*E$ | 向量丛$E$由光滑映射$f$诱导的拉回 | @sec:vbd-constructions |
| $NM$ | $\mathbb{R}^n$的子流形$M$的法丛 | @sec:vbd-normal |
| $N_pM$ | $M$在$p$处的法空间，即$T_pM$的正交补 | @sec:vbd-normal |
| $\gamma^1_n$ | $\mathbb{R}P^n$上的自然线丛 | @sec:vbd-tautological |
| $\gamma^k(\mathbb{R}^n)$ | 格拉�斯曼流形$\mathrm{Gr}(k, \mathbb{R}^n)$上的自然丛 | @sec:vbd-tautological |
| $E_c$ | $S^2$上具有粘合函数$c$的丛 | @sec:vbd-clutching |
