---
title: 本章小结
---

- 所有共根上的整数权重构成权重格 $\Lambda$，其基本权重作为基底（@prop:hwm-lattice-basis）。$Q$在$\Lambda$中的指数是矩阵$(\langle\alpha_i, \alpha_j\rangle)$的行列式（@prop:hwm-index）。
- 有限维模的权都位于$\Lambda$中，且$W$置换这些权并保持重数（@prop:hwm-weights-integral）。$\Lambda$中的每个轨道都有一个支配权，而@alg:hwm-orbit列出了这个轨道。
- 一个最高权向量是使$\mathfrak{n}^+$作用为零的权向量。它生成的模的所有权都是$\leq \lambda$，权空间维数有限，且有一个极大子模（@thm:hwm-structure）。
- Verma 模$M(\lambda)$以$y^av_\lambda$为基（@prop:hwm-verma-free），并且映满每一个最高权为$\lambda$的最高权模（@prop:hwm-verma-universal）。它的重数是这些数$p(\lambda - \mu)$（@cor:hwm-verma-dims，@alg:hwm-verma-dims）。
- 对每个$\lambda \in H^*$，在至多同构的意义下，恰好存在一个最高权为$\lambda$的不可约模$L(\lambda)$（@thm:hwm-classification）。
- $\dim L(\lambda)$是有限的，当且仅当$\lambda$是主导的（@thm:hwm-dominant-finite）。具有$\lambda \in \Lambda^+$的模块$L(\lambda)$，在同构意义下，都是有限维不可约模块（@cor:hwm-finite-classification）。
- $L(\lambda)$（其中$\lambda \in \Lambda^+$）的权是支配权$\mu \leq \lambda$的轨道（@prop:hwm-weight-set，@alg:hwm-dominant）。
- 对于$\mathfrak{sl}_n$，$L(\omega_k) \cong \Lambda^k\mathbb{C}^n$（@prop:hwm-sl-n-fundamental）。$L(\lambda)$的对偶是$L(-w_0\lambda)$（@prop:hwm-dual）。
- 对$\mathfrak{sl}_2$，除非$\lambda$是整数$\geq 0$（@prop:hwm-sl2-verma），否则$M(\lambda)$是不可约的。一般而言，Verma 模之间的同态是单射（@prop:hwm-verma-injective），而链$\mu \preceq \lambda$决定了哪些同态存在（@sec:hwm-limits）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $V_\mu$ | $\mu$ 在模块 $V$ 中的权重空间 | @sec:hwm-highest |
| $\mathfrak{n}^+$, $\mathfrak{n}^-$ | 正根的根空间之和，以及负根的根空间之和 | @sec:hwm-highest |
| $\mu \leq \lambda$ | $\lambda - \mu$是单根之和 | @sec:hwm-highest |
| $\Lambda$ | 权格 | @sec:hwm-weights |
| $\omega_i$ | 基本权重在$\alpha_i$的余根上取值为1，在其他基本根的余根上取值为0 | @sec:hwm-weights |
| $\Lambda^+$ | 支配权的集合 | @sec:hwm-weights |
| $M(\lambda)$, $v_\lambda$ | $\lambda$的Verma模及其生成元 | @sec:hwm-verma |
| $p(\gamma)$ | Kostant 分拆函数 | @sec:hwm-verma |
| $N(\lambda)$，$L(\lambda)$ | $M(\lambda)$的最大真子模，以及不可约商模 | @sec:hwm-verma |
| $L(a, b)$ | 秩为二时对应于权$a \omega_1 + b \omega_2$的模$L(\lambda)$ | @sec:hwm-examples |
| $\rho$ | 正根之和的一半 | @sec:hwm-limits |
| $\mu \preceq \lambda$ | 一串步骤从$\lambda$向下到达$\mu$ | @sec:hwm-limits |
