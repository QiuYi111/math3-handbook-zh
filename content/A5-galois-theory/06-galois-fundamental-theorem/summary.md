---
title: 本章小结
---

- 有限扩张的伽罗瓦群$\operatorname{Gal}(L/K)$是它的$K$-自同构群（@def:ftgt-galois-group）。可分多项式的群$\operatorname{Gal}(f)$是其分裂域的伽罗瓦群，它忠实地作用在根上（@def:ftgt-poly-group）。不可约因式的根构成一个轨道，所以$f$不可约当且仅当该作用是传递的；此时$\deg f$整除$\lvert\operatorname{Gal}(f)\rvert$（@prop:ftgt-transitive）。
- 贯穿全文的例子有：$\mathbb{Q}(\sqrt 2, \sqrt 3)$的$V_4$，$\mathbb{Q}(\sqrt[3]{2}, \omega)$的$S_3$，$\mathbb{F}_{p^n}/\mathbb{F}_p$的$n$阶循环群，以及$\mathbb{Q}(\zeta_7)$的$(\mathbb{Z}/7)^\times$（@ex:ftgt-four-groups）。
- 自同构群$H$的不动域$L^H$是被每个$h \in H$固定的元素组成的集合（@def:ftgt-fixed-field）。群的互异特征在域上线性无关（@thm:ftgt-dedekind）。对有限群$H$，有$[L : L^H] = \lvert H\rvert$和$\operatorname{Gal}(L/L^H) = H$（@thm:ftgt-artin）。
- 有限扩张是伽罗瓦扩张，当且仅当它既正规又可分（@def:ftgt-galois-extension）。以下条件都等价：既正规又可分；$L$是某个可分多项式的分裂域；$\lvert\operatorname{Aut}(L/K)\rvert = [L : K]$；$\operatorname{Aut}(L/K)$的不动域是$K$（@thm:ftgt-galois-equiv）。$\alpha$的最小多项式是其轨道上各$x - \sigma(\alpha)$的乘积（@prop:ftgt-orbit-minpoly）。对每个中间域$E$，$L/E$都是伽罗瓦扩张（@prop:ftgt-galois-over-intermediate）。
- 基本定理：设$L/K$是有限伽罗瓦扩张，群为$G$，则$H \mapsto L^H$与$E \mapsto \operatorname{Gal}(L/E)$是互逆的双射，且反转包含关系。$[L : E] = \lvert\operatorname{Gal}(L/E)\rvert$，而$[E : K]$是指数。$E/K$是伽罗瓦扩张当且仅当$\operatorname{Gal}(L/E)$在$G$中正规，此时$\operatorname{Gal}(E/K) \cong G/\operatorname{Gal}(L/E)$（@thm:ftgt-fundamental）。共轭域对应共轭子群（@prop:ftgt-conjugate-fields）。
- $L^H$的生成元是一个轨道和：取合适的$\alpha$，对$h \in H$把所有不同的$h(\alpha)$加起来，通过其最小多项式的次数来检验（@alg:ftgt-fixed-generator）。$\mathbb{Q}(\sqrt 2, \sqrt 3)$有五个中间域（@prop:ftgt-v4），$\mathbb{Q}(\sqrt[3]{2}, \omega)$有六个；其中$\mathbb{Q}(\omega)$是唯一严格位于$\mathbb{Q}$和$L$之间、且在$\mathbb{Q}$上伽罗瓦的域（@prop:ftgt-s3）。
- $x^4 - 2$的分裂域次数为8，群为$D_4$，作用在四个根上。它的十个子群对应十个域，其中包括$\mathbb{Q}(\sqrt 2)$、$\mathbb{Q}(i)$、$\mathbb{Q}(i\sqrt 2)$、$\mathbb{Q}(\sqrt[4]{2})$和$\mathbb{Q}((1 + i)\sqrt[4]{2})$（@prop:ftgt-d4）。
- 每个非常数的复系数多项式都有复数根（@thm:ftgt-fta）。证明用到了 Sylow 2-子群、奇数次实系数多项式的实根，以及$\mathbb{C}$中的平方根。
- 代数数$z \in \mathbb{C}$可尺规构造，当且仅当它的最小多项式的分裂域次数是2的幂（@thm:ftgt-constructible-2group）。
- 若$L/K$是伽罗瓦扩张，则对任意$F$，有$\operatorname{Gal}(LF/F) \cong \operatorname{Gal}(L/L \cap F)$。当$F/K$也是伽罗瓦扩张时，$\operatorname{Gal}(LF/K)$嵌入两个群的直积，并且是满射当且仅当$L \cap F = K$（@prop:ftgt-compositum）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\operatorname{Gal}(.)$ | 扩张$L/K$的伽罗瓦群，记作$\operatorname{Gal}(L/K)$，或可分多项式$f$的伽罗瓦群，记作$\operatorname{Gal}(f)$ | @sec:ftgt-group |
| $L^{H}$ | 域$L$的自同构群$H$的不动域 | @sec:ftgt-fixed |
