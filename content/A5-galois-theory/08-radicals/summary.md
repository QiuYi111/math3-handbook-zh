---
title: 本章小结
---

- 卡尔丹公式把$x^3 + px + q$的根写成$u + v$，其中$u^3 = -q/2 + d$满足$d^2 = q^2/4 + p^3/27$，且$v = -p/(3u)$（@prop:kumm-cardano，@alg:kumm-cardano）。对于$x^3 - 15x - 4$，根4是$(2 + i) + (2 - i)$，即$2 \pm 11i$的立方根之和（@ex:kumm-bombelli）。
- 根式塔的每一步都添加前一步中某个元素的$n$次根。当$f$的分裂域位于某个根式塔的顶端时，称多项式$f$在$K$上可由根式求解（@def:kumm-radical-extension，@def:kumm-solvable-radicals）。根式扩张的正规闭包仍是根式扩张（@prop:kumm-radical-galois-closure）。
- 若$K$含有一个本原$n$次单位根，则添加$x^n - a$的一个根会得到一个伽罗瓦扩张。其群嵌入$\mathbb{Z}/n$中，因此它是循环群，阶整除$n$（@thm:kumm-pure）。这样的扩张称为库默尔扩张（@def:kumm-kummer）。在$\mathbb{Q}$上，$x^5 - 2$的群是$F_{20}$，即$\mathbb{Z}/5$上的映射$k \mapsto ak + b$组成的群（@prop:kumm-x5-minus-2）。
- 在$\sigma$的作用下，拉格朗日预解式$(\zeta, \theta) = \sum_k \zeta^k\sigma^k(\theta)$乘以$\zeta^{-1}$，所以它的$n$次幂属于$K$（@def:kumm-resolvent）。利用特征的独立性可证明逆命题：若一个域包含$n$次单位根，则它的$n$次循环扩张为$K(\beta)$的形式，其中$\beta^n \in K$（@thm:kumm-cyclic）。
- 在伽罗瓦扩张中，范数是共轭元素的乘积（@prop:kumm-norm-product）。希尔伯特定理90：在由生成元$\sigma$生成的循环扩张中，一个元素的范数为1当且仅当它可以写成$\gamma/\sigma(\gamma)$（@thm:kumm-hilbert90）。对于$\mathbb{Q}(i)$，它给出单位圆的所有有理点以及所有勾股三元组（@prop:kumm-pythagorean）。
- 在特征 $p$下，次数为 $p$的循环扩张由方程 $x^p - x - a$的根生成，即 Artin-Schreier 扩张（@prop:kumm-artin-schreier）。
- 伽罗瓦判别准则：在特征0的情形下，$f$可由根式求解，当且仅当其分裂域的伽罗瓦群是可解群（@thm:kumm-criterion）。每个次数不超过4的多项式都可由根式求解。
- 对于三次方程，预解式$r_1, r_2$满足$r_1r_2 = -3p$和$r_1^3 + r_2^3 = -27q$，卡尔丹公式的各步对应于$S_3 \supset A_3 \supset 1$（@thm:kumm-cubic）。对于四次方程，两两和$s_i$的平方是$-\theta_i$，它们是三次方程$R$的根，其各步对应于$S_4 \supset A_4 \supset V_4 \supset \mathbb{Z}/2 \supset 1$（@thm:kumm-quartic，@alg:kumm-ferrari）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $N_{L/K}(\beta)$ | $\beta$的域范数，即乘以$\beta$所对应线性变换的行列式 | @sec:kumm-hilbert90 |
