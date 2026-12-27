---
title: 本章小结
---

- 线性码是$\mathbb{F}_q^n$的子空间。$[n, k]_q$码有$q^k$个码字，码率为$k/n$，其最小距离是它的最小非零权重。
- 生成矩阵的各行构成$C$的一组基。经过行变换和位置重排后它变为$[\, I_k \mid A \,]$，此时$[\, -A^{\mathsf T} \mid I_{n-k} \,]$是校验矩阵。
- 最小距离是$H$中线性相关的列数的最小值。
- 对偶码的维数为$n - k$，对偶的对偶是$C$。二元自正交码只含偶数权重。
- 校验子$H y^{\mathsf T}$标出$y$所在的陪集。一张列出$q^{n-k}$个陪集首的表可给出最近的码字。
- 参数为$[n, k]_q$的码共有$\binom{n}{k}_q$个。一个非零词落入随机码的概率为$(q^k - 1)/(q^n - 1)$，且对随机矩阵$G$和$m \ne 0$，$mG$服从均匀分布。
- 信息集解码法会猜测$k$个无错的位置。对一般的线性码，最近码字解码是 NP 难的。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $[n, k]_q$、$[n, k, d]_q$ | 定义在$\mathbb{F}_q$上的线性码，长度为$n$、维数为$k$、最小距离为$d$ | @sec:lcod-opening |
| $G$ | 生成矩阵 | @sec:lcod-generator |
| $\operatorname{Aut}(C)$ | 将$C$映到自身的位置置换，$C$为二元时 | @sec:lcod-generator |
| $H$ | 奇偶校验矩阵 | @sec:lcod-parity |
| $C^{\perp}$ | 对偶码 | @sec:lcod-dual |
| $s(y)$ | 校验子$H y^{\mathsf T}$ | @sec:lcod-syndrome |
| $e(s)$ | 校验子为$s$的陪集中选定的陪集首 | @sec:lcod-syndrome |
| $\binom{n}{k}_q$ | $[n, k]_q$码的个数 | @sec:lcod-counting |
