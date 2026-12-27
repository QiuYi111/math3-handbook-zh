---
title: 本章小结
---

- $A_q(n, d)$是长度为$n$、使用$q$个字母的码的最大规模，且所有码元间的距离至少为$d$。当$d$为奇数时，$A_2(n, d) = A_2(n + 1, d + 1)$。
- Singleton：$A_q(n, d) \le q^{n - d + 1}$。等号成立的码称为MDS码。线性码是MDS码，当且仅当其生成矩阵的任意$k$列都线性无关；此时它的对偶码也是MDS码，只要$k \le n - 1$。
- 汉明：$A_q(n, d) \, V_q(n, t) \le q^n$等于$t = \lfloor (d - 1)/2 \rfloor$。等号成立的码是完美码。
- 普洛特金：$A_q(n, d) \le d/(d - \theta n)$适用于$d > \theta n$。通过缩短码，它也对较小的$d$给出速率限制。
- 吉尔伯特-瓦尔沙莫夫：$A_q(n, d) \ge q^n/V_q(n, d - 1)$，由贪心选择得到。$H$的列的选择和随机线性码可得到大小几乎相同的线性码。
- 对于$0 < \delta < \theta$，长码的最佳速率介于$1 - h_q(\delta)$与$1 - \delta$、$1 - h_q(\delta/2)$和$1 - \delta/\theta$中的最小值之间。已知更好的上界，而对于二进制码，其真实值尚无定论。
- 随机线性码是渐近好的。汉明码和单纯码不是。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $A_q(n, d)$ | 长度为$n$、所有码字间距离至少为$d$的码的最大大小 | @sec:cbd-opening |
| $\theta$ | 数$1 - 1/q$ | @sec:cbd-plotkin |
| $\alpha_q(\delta)$ | 相对距离至少为$\delta$的长码的最佳速率 | @sec:cbd-asymptotic |
| $H_r$ | 一个从$\mathbb{F}_q^r$的每一行中取一列组成的矩阵 | @sec:cbd-explicit |
