---
title: 本章小结
---

- $\mathbb{P}$-名称是由名称与条件配对$(\sigma, p)$组成的集合（@def:fnam-name）。它的值$\tau_G$是那些$\sigma_G$构成的集合，其中有一个条目$(\sigma, p)$和$p \in G$（@def:fnam-value）。
- $M[G]$是$M$中名字的值组成的集合。它可数且传递，含有$M$中的序数，并且是含有$M$和$G$的最小传递ZF模型（@thm:fnam-extension）。
- $p \Vdash \varphi$表示：对每个满足$p \in G$的泛型$G$，$\varphi$在$M[G]$中为真（@def:fnam-forces）。关系$\Vdash^*$只谈论名字与条件（@def:fnam-star）。
- 如果在$p$下方的某个稠密条件集中成立，那么它对$p$也成立；并且每个条件都有一个决定$\varphi$的扩展（@lem:fnam-star-rules，@cor:fnam-rules）。
- 力迫定理：$M[G]$中为真的内容都由某个$p \in G$强制（@thm:fnam-truth）；对每个公式，关系$\Vdash$在$M$中可定义（@thm:fnam-definability）。
- $M[G]$是ZFC的一个模型。对于$M[G]$中的每一个有限公理列表，$M$中的一个有限列表就足够了（@thm:fnam-zfc）。稠密嵌入不会改变扩展（@prop:fnam-dense-embedding）。
- 名字可以沿反链粘合（@lem:fnam-mixing）。所以一个被强制的存在性陈述有一个名字作为见证（@lem:fnam-maximum），并且$M[G]$中$A \in M$的每个子集都有一个好名字（@prop:fnam-nice-names）。
- 一个力迫论证证明：若ZFC一致，则ZFC加上$\psi$也一致。它不需要ZFC的模型（@thm:fnam-consistency）。
- 强制$\varphi$的条件在完备化中构成元素$\lVert \varphi \rVert$，逻辑符号变成代数的运算（@def:fnam-boolean-value，@prop:fnam-boolean-rules）。
- 对于有限偏序集、有限名称和有界的公式，一个程序可以计算值以及forcing关系（@alg:fnam-evaluate，@alg:fnam-force）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $M^{\mathbb{P}}$ | $M$中$\mathbb{P}$-名字的类 | @sec:fnam-names |
| $\operatorname{level}(\tau)$ | 名字 $\tau$ 的递归步骤数，一个序数 | @sec:fnam-names |
| $\tau_G$ | 名字$\tau$在滤子$G$下的值 | @sec:fnam-names |
| $M[G]$ | $M$经$G$的泛型扩张 | @sec:fnam-names |
| $\check{x}$ | $x$的典范名字 | @sec:fnam-names |
| $\dot{G}$ | 泛型滤子的名字 | @sec:fnam-names |
| $\operatorname{up}(\sigma, \tau)$，$\operatorname{op}(\sigma, \tau)$ | 值的对与有序对的名字 | @sec:fnam-names |
| $p \Vdash \varphi$ | $p$的条件迫使 $\varphi$ | @sec:fnam-forcing |
| $p \Vdash^* \varphi$ | $M$中所定义的关系，仅包含名称与条件 | @sec:fnam-star |
| $\lVert \varphi \rVert$ | $\varphi$的布尔值 | @sec:fnam-metatheory |
