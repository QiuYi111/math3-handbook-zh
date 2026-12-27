---
title: 本章小结
---

- 指标为$\lambda$的柄是一个砖形$D^\lambda \times D^{n-\lambda}$，沿$S^{\lambda-1} \times D^{n-\lambda}$粘合（@def:hndl-handle）。所得的光滑结构是唯一的，相差一个在砖形上以及粘合部分的某个邻域外为恒等映射的微分同胚（@lem:hndl-side）。在同伦意义下，该柄是一个维数为$\lambda$的胞腔（@lem:hndl-core）。
- 粘合映射的同伦不改变流形。粘合的数据是一个嵌入球面及其法丛的标架（@prop:hndl-isotopy）。$S^3$中一个结的标架是整数（@ex:hndl-unknot-framings）。
- 经过一个指标为$\lambda$的临界点，相当于粘上一个指标为$\lambda$的柄（@thm:hndl-morse）。因此，每个满足$\partial W = V \sqcup V'$的紧致流形相对于$V$都有一个柄分解（@cor:hndl-existence），而每个分解都来自一个 Morse 函数（@prop:hndl-function）。
- 各柄可以按指标的次序粘接，并且同一指标的所有柄可以同时粘接（@thm:hndl-rearrangement）。从上往下读，指标为$\lambda$的柄就是指标为$n - \lambda$的柄（@prop:hndl-dual）。在连通流形中，一个0-柄或者没有0-柄就足够了（@prop:hndl-one-zero-handle）。
- 有序分解的链复形对每个柄有一个生成元，其矩阵的元素是附着球面与腰带球面之间的交数$S_\beta \cdot B_\alpha$。它的同调群是$H_*(W, V; \mathbb{Z})$（@thm:hndl-boundary-operator）。
- 对偶分解的矩阵是转置矩阵，只差符号。对于定向的$W$，这证明了$H_k(W, V) \cong H^{n-k}(W, V')$（@thm:hndl-duality）。
- 带边的紧致定向$4k$维流形有一个交形式和一个签名（@def:hndl-form-boundary）。如果边界的每个连通分支的同调群都与球面相同，则这个形式是幺模的（@prop:hndl-radical）。
- 将一个柄滑过另一个柄，相当于把矩阵的一列加到另一列上，其逆操作则作用于下一个矩阵的各行（@prop:hndl-slide）。标准的一对柄可以放入或取出（@prop:hndl-standard-pair）。
- 柄滑动可以对闭曲面进行分类。一条扭转的带子把两条相扣的普通带子变成两条扭转的带子（@lem:hndl-three-bands，@thm:hndl-surfaces）。
- 每个闭的连通定向三维流形都有一个 Heegaard 分裂（@prop:hndl-heegaard）。对一个球面做手术就是柄对边界所起的作用，它的迹就是带有这一个柄的配边（@def:hndl-surgery，@prop:hndl-trace）。
- $S^3$中一个带标架的链环$L$给出一个四维流形$W_L$。它的交形式是链环矩阵，而$H_1(\partial W_L)$是这个矩阵的余核（@prop:hndl-linking-matrix）。每个闭的连通定向三维流形都是这样的边界（@thm:hndl-lickorish-wallace，不予证明）。
- 一个程序利用矩阵，用精确整数计算同调群和闭链，并通过一系列滑动化简矩阵（@alg:hndl-homology，@alg:hndl-slides）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $D^\lambda \times D^{n-\lambda}$ | $n$维空间中指标为$\lambda$的柄 | @sec:hndl-handles |
| $W \cup_\varphi h$ | 沿粘合映射$\varphi$粘上一个柄$h$的流形$W$ | @sec:hndl-handles |
| $W_{(\lambda)}$ | 指标至多为$\lambda$的所有柄上的套环 | @sec:hndl-order |
| $N_\lambda$ | 粘上这些柄之后的上边界 | @sec:hndl-order |
| $S_\beta$，$B_\alpha$ | 一个附着球面和一个腰带球面 | @sec:hndl-complex |
| $D_\lambda$ | 指标为$\lambda$的各柄上的边界映射的矩阵 | @sec:hndl-complex |
| $Q_W$ | 带边的流形$W$的交形式 | @sec:hndl-complex |
| $\sigma(W)$ | $W$的签名 | @sec:hndl-complex |
| $V_g$ | 亏格为$g$的柄体 | @sec:hndl-order |
| $M_\varphi$ | 对$M$做手术的结果 | @sec:hndl-low |
| $W_L$ | 带标架的链环$L$对应的四维流形 | @sec:hndl-low |
| $Q_L$ | 带标架的链环$L$的链环矩阵 | @sec:hndl-low |
