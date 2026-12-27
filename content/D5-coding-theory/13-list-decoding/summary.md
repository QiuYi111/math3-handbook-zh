---
title: 本章小结
---

- 列表解码返回所有在接收到词周围球内的码字（@def:ldec-list-decodable）。
- 约翰逊界：在相对距离为 $\delta$ 的码中，相对半径小于 $J_q(\delta) = \theta(1 - \sqrt{1 - \delta/\theta})$ 的球至多包含 $qdn$ 个码字（@thm:ldec-johnson）。它证明了埃利亚斯-巴萨利戈界（@prop:ldec-elias-bassalygo）。
- 对于$\operatorname{RS}_q[n, k]$，在半径$n - \sqrt{n(k - 1)}$（@prop:ldec-rs-johnson）以内列表较短。
- 列表解码容量是 $1 - h_q(\rho)$。速率较小的随机码具有固定长度的列表（@thm:ldec-capacity，@prop:ldec-capacity-converse）。
- 苏丹算法求出$Q(x, y) \ne 0$，在接收点处为零，然后求其因式$y - f(x)$。若$R < 1/3$成立，对于长码（@thm:ldec-sudan），可纠正超过一半的距离。
- 某点处的重数 $r$ 等于 $r(r + 1)/2$ 个线性条件。若 $rt > D$，则具有 $t$ 个一致性的多项式会给出一个因式 (@prop:ldec-hasse-conditions, @thm:ldec-multiplicity)。
- 古鲁斯瓦米-苏丹算法对每个满足$e < n - \sqrt{n(k - 1)}$的错误数，都能以重数$r \le n(k - 1)$在多项式时间内完成解码（@thm:ldec-guruswami-sudan）。
- 罗斯与鲁肯斯坦的算法按系数的逐个顺序求出因式$y - f(x)$（@thm:ldec-roth-ruckenstein）。
- 折叠里德-所罗门码在字母表很大时能任意接近容量$1 - R$（@prop:ldec-folded）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $J_q(\delta)$ | 约翰逊界相对半径 | @sec:ldec-johnson |
| $N_k(D)$ | 加权次数不超过 $D$ 的单项式个数 | @sec:ldec-sudan |
| $Q$ | 插值多项式 $Q(x, y)$ 的列表解码器 | @sec:ldec-sudan |
| $Q^{[u,v]}$ | Hasse导数 | @sec:ldec-multiplicity |
| $r$ | 在接收点处插值多项式的重数 | @sec:ldec-gs |
| $D$ | 插值多项式加权次数的上界 | @sec:ldec-gs |
| $t$ | 列表译码器需要的一致位置数 | @sec:ldec-gs |
