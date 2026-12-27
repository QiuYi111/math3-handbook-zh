---
title: 本章小结
---

- 组合类是一组带有大小的对象，每个大小上只有有限多个对象。它的生成函数是其所有对象对应的$x^{\lvert \alpha \rvert}$之和。
- 可接受的构造会将其各部分的计数序列转化为结果的计数序列。类的和与积变为它们各自序列的和与积。
- $\mathcal{B}$中对象的序列（不含大小为0的对象）的生成函数是$1/(1 - B(x))$。部分属于$S$时$n$的组合，其生成函数为$1/(1 - \sum_{s \in S} x^s)$；当$n \ge 1$时，这样的组合有$2^{n-1}$个。
- 多重集类的生成函数是$\prod_n (1 - x^n)^{-b_n}$，即波利亚指数$\exp \sum_k B(x^k)/k$。其系数满足递推关系$n a_n = \sum_k c_k a_{n-k}$，其中$c_k = \sum_{d \mid k} d \, b_d$。
- 由互不相同的对象组成的集合，其生成函数是$\prod_n (1 + x^n)^{b_n}$；循环结构的生成函数是$\sum_k \frac{\varphi(k)}{k} \log \frac{1}{1 - B(x^k)}$，它计数项链。
- 递推描述给出一个关于生成函数的方程，该方程恰好有一个解是幂级数。莫茨金数满足$M = 1 + xM + x^2 M^2$，大施罗德数满足$R = 1 + xR + xR^2$。
- 双变量生成函数用第二个变量$u$来记录一个参数。它在$u = 1$处对$u$的导数，给出大小为$n$的对象上该参数的均值和方差。
- 纳拉亚纳数$\frac{1}{n} \binom{n}{k} \binom{n}{k-1}$计数有$n$条边和$k$片叶子的平面树，也计数有$k$个峰的迪克路径。
- 无标号的根树满足$H(x) = x \prod_n (1 - x^n)^{-h_n}$，这是凯利发现的；奥特公式$F = H - \frac12 (H^2 - H(x^2))$计数自由树。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\operatorname{SEQ}(\mathcal{B})$ | 类$\mathcal{B}$的对象的有限序列构成的类$\operatorname{SEQ}(\mathcal{B})$ | @sec:smb-sequence |
| $\operatorname{MSET}(\mathcal{B})$ | 类$\mathcal{B}$的对象的有限多重集构成的类$\operatorname{MSET}(\mathcal{B})$ | @sec:smb-multiset |
| $\operatorname{PSET}(\mathcal{B})$ | 类$\mathcal{B}$的对象的有限集合构成的类$\operatorname{PSET}(\mathcal{B})$ | @sec:smb-multiset |
| $\operatorname{CYC}(\mathcal{B})$ | 类$\mathcal{B}$的对象的非空序列在旋转下构成的类$\operatorname{CYC}(\mathcal{B})$ | @sec:smb-multiset |
