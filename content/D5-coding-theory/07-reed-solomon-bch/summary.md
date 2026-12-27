---
title: 本章小结
---

- 一个里德-所罗门码由次数小于 $k$ 的多项式在 $n \le q$ 个不同点处的取值构成。它是一个 $[n, k, n - k + 1]_q$ 码，因此是最大距离可分码。
- 广义里德-所罗门码的对偶码具有相同的点，但乘子不同。
- 对于点$1, \alpha, \dots, \alpha^{q-2}$，里德-所罗门码是循环码，其零点为$\alpha, \dots, \alpha^{n-k}$。
- BCH界：除$\{0\}$之外，定义集含$\delta - 1$个连续指数的循环码，其最小距离至少为$\delta$。实际距离可能更大。
- 长度为$q^m - 1$的BCH码是里德-所罗门码的子域子码。子域子码的对偶码是其对偶码的迹。
- 连接（concatenation）会使维度和长度相乘，其距离至少是乘积$dD$。交错会使突发错误分散到多个码字中。

## 符号

| 符号 | 含义 | 节 |
| --- | --- | --- |
| $\operatorname{RS}_q[n, k]$ | 在$\mathbb{F}_q$上以$n$个点、维数$k$构成的里德-所罗门码 | @sec:rsb-rs |
| $\alpha_i$, $v_i$, $u_i$ | 这些点、乘子以及对偶的乘子 | @sec:rsb-rs |
| $\alpha$, $g$ | 一个阶为 $n$ 的元素，以及生成多项式 | @sec:rsb-cyclic |
| $\delta$, $b$ | BCH码的设计距离和第一个指数 | @sec:rsb-bch |
| $C\vert_{\mathbb{F}_q}$ | $C$的子域子码，即所有字母都在$\mathbb{F}_q$中的码字 | @sec:rsb-subfield |
| $\operatorname{Tr}(D)$ | 满足$y \in D$的词$(\operatorname{Tr}(y_1), \dots, \operatorname{Tr}(y_n))$ | @sec:rsb-subfield |
| $I$ | 交错深度 | @sec:rsb-practice |
