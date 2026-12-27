---
title: 本章小结
---

- 一个词是由字母组成的字符串，其符号取自 $x \in S$（@def:pres-word），字母为 $x$ 和 $x^{-1}$。删除一对 $x x^{-1}$ 或 $x^{-1} x$ 会使词缩短，且每个词恰有一个约简形式（@def:pres-reduced，@thm:pres-reduced-unique）。栈可一次遍历求出它（@alg:pres-reduce）。
- 自由群 $F(S)$ 是约简词构成的集合，乘法为连接后再约简（@def:pres-free-group，@prop:pres-free-is-group）。其凯莱图是一棵树。从 $S$ 到群的任一映射可唯一延拓为 $F(S)$ 上的同态（@thm:pres-universal）。因此每个群都是某自由群的商群（@prop:pres-every-group），且自由群的秩有明确定义（@prop:pres-rank）。
- 一个展示 $\langle S \mid R \rangle$ 是 $F(S)$ 模去由关系元 $R$ 生成的正规闭包得到的群（@def:pres-normal-closure，@def:pres-presentation，@def:pres-relator）。由冯·迪克定理，满足这些关系的群元素定义了从所展示的群到该群的同态（@thm:pres-dyck）。例子有 $D_n = \langle r, s \mid r^n, s^2, (sr)^2 \rangle$（@prop:pres-dihedral）、$\mathbb{Z}^2 = \langle a, b \mid a b a^{-1} b^{-1} \rangle$（@prop:pres-z2）和 $Q_8$，而平凡群的展示可能看起来并不平凡。
- 托德-考克斯特方法根据关系元填写陪集表（@def:pres-coset-table，@alg:pres-todd-coxeter）。当表闭合时，其行数就是该子群的指数（@prop:pres-todd-coxeter）。利用冯·迪克定理，它求出 $A_4 = \langle a, b \mid a^2, b^3, (ab)^3 \rangle$ 和 $A_5$ 的阶。
- 自由群的每个子群都是自由的（@thm:pres-nielsen-schreier）。施赖埃尔图中脱离生成树的边的箭头给出一组基，且 $F_k$ 中指数为 $n$ 的子群的秩为 $n(k - 1) + 1$（@prop:pres-schreier-index）。
- 字问题问的是某个词是否等于 $e$（@def:pres-word-problem）。它在自由群、$\mathbb{Z}^2$、有限群和辫群中可解，而某些有限展示对它不存在算法（@thm:pres-novikov-boone）。辫群 $B_3 = \langle \sigma_1, \sigma_2 \mid \sigma_1 \sigma_2 \sigma_1 = \sigma_2 \sigma_1 \sigma_2 \rangle$ 满射到 $S_3$ 和 $\mathbb{Z}$。
