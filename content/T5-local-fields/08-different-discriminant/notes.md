---
title: 补充阅读
---

## 历史

戴德金于1882年为数域引入分歧微分。他称之为*基本理想*，并证明其范数是判别式@dedekind1882。对 tame 素数，他求出了指数$e - 1$。野素数则一直难以处理。亨泽尔寻找素数在判别式中的精确幂次，这个问题正是他在$p$的幂级数展开方面的动机之一@hensel1897。文献@thm:ldif-exponent中的上界可追溯到他。

希尔伯特1897年的报告给出了用各分歧群的阶表示的公式@hilbert1897。它早于完备域的一般理论。希尔伯特研究的是数域的理想，而非完备化。

奥雷于1926年研究了哪些指数会出现@ore1926。设$K$是$\mathbb{Q}_p$的有限扩张。我们把次数为$n$的完全分歧扩张的指数记为$d = n - 1 + j$，作带余除法：$j = an + b$写成$0 \leq b < n$。那么$j$出现当且仅当
$$ \min(v_L(b), v_L(n)) \leq j \leq v_L(n) , $$
其中$v_L(b) = n\,v_K(b)$，且$v_L(0) = \infty$。对于$K = \mathbb{Q}_2$和$n = 4$，这就排除了$j = 2$和$j = 4$，因此得到$d = 5$和$d = 7$，如@ex:ldif-exponents所示。一个方向可以直接从@eq:ldif-eisenstein读出：含$i$的项恰好是$n - 1 + j$，当且仅当$n\,v_K(ia_i) + i = n + j$。

## 后续内容

第10章回到特征为$p$的局部域，在那里分歧微分的指数没有上界。在T6中，阿贝尔伽罗瓦群的每个同态$\chi$都有一个导子，其指数为$c(\chi)$，见@exr:ldif-conductors。判别式是各导子的乘积，对局部域和数域都成立。在T20中，@sec:ldif-finite的问题变成计数问题：有多少个次数为$n$的域满足$\lvert d_E \rvert \leq X$？

Mathlib 定义了 Dedekind 域扩张的分歧微分（`differentIdeal`）。它有关于塔的公式（`differentIdeal_eq_differentIdeal_mul_differentIdeal`），以及@prop:ldif-derivative的两部分（`aeval_derivative_mem_differentIdeal`，`conductor_mul_differentIdeal`），还有定理：恰好是分歧素数整除分歧微分（`dvd_differentIdeal_iff`）[@mathlib2026]。希尔伯特公式在本手册的 Lean 文本中仍是一个待完成的任务。

## 其他参考书

[@serre1979，第 III、IV 章] 讨论了 Dedekind 域的分歧微分，以及带分歧群的希尔伯特公式。[@neukirch1999，第 III 章第 2 节] 把分歧微分与微分一并讨论，并赋予判别式几何意义。[@cohen1993，第 6 章] 给出了制作三次域表的算法。
