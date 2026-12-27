---
title: 本章小结
---

- 对一个非平凡的上集$\mathcal{F}$，$\mu_p(\mathcal{F})$从$0$增大到$1$，临界概率$p_c(\mathcal{F})$是满足$\mu_p(\mathcal{F}) = 1/2$的$p$。
- 一个覆盖在每个极小元素里都有一个成员，它在$p$处的费用是$\sum_T p^{|T|}$。期望阈值$q(\mathcal{F})$是最大的$p$，使得存在费用至多为$1/2$的覆盖；并且$q(\mathcal{F}) \le p_c(\mathcal{F})$。
- 一个$n \times n$网格的行，其$q < 1/n$和$p_c$都是$(\ln n)/n$阶的，所以可能需要一个$\ln \ell$的因子。
- 弱覆盖给出$q(\mathcal{F}) \le q_f(\mathcal{F}) \le p_c(\mathcal{F})$；极小元素上的$\tau$-散布测度给出$q_f(\mathcal{F}) \le \tau$。
- Park–Pham 定理：$p_c(\mathcal{F}) \le 16 \, q(\mathcal{F}) \big( \lfloor \log_2 \ell(\mathcal{F}) \rfloor + 1 \big)$。如果一个分轮构造的随机集没有命中$\mathcal{F}$，它的大片段就构成一个覆盖，而且这个覆盖平均来说很便宜。
- 散布测度给出哈密顿圈和次数有界的生成树的阈值$O(\log n / n)$，以及$k$-一致超图的完美匹配的阈值$O(\log n / n^{k-1})$。
- 超过$w! \, (r - 1)^w$个大小为$w$的集合一定包含一个有$r$个花瓣的太阳花。散布族给出了 Alweiss、Lovett、Wu 和 Zhang 的界$(C r^3 \ln w \ln \ln w)^w$。
- 该定理中的最佳常数仍是未解决的。2026 年的两篇预印本尚未经同行评审，它们声称证明了 Talagrand 的猜想$q_f \le K' q$和太阳花猜想。

## 符号表

| 符号 | 含义 | 小节 |
| --- | --- | --- |
| $p_c(\mathcal{F})$ | 上集$\mathcal{F}$的临界概率，即满足$\mu_p(\mathcal{F}) = 1/2$的$p$ | @sec:kkc-opening |
| $\ell(\mathcal{F})$ | 上集$\mathcal{F}$的极小元素的最大大小 | @sec:kkc-opening |
| $q(\mathcal{F})$ | 上集$\mathcal{F}$的期望阈值，即使$\mathcal{F}$是$p$-小的最大的$p$ | @sec:kkc-expectation |
| $q_f(\mathcal{F})$ | 上集$\mathcal{F}$的分数期望阈值 | @sec:kkc-conjecture |
