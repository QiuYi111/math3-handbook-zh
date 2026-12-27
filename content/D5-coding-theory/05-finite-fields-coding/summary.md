---
title: 本章小结
---

- 次数为$m$的$\mathbb{F}_q$上多项式若$x$的类生成$\mathbb{F}_{q^m}^\times$，则称为原始多项式。共有$\varphi(q^m - 1)/m$个。它们的寄存器具有最长周期，为$q^m - 1$。
- 用生成器时，乘积化为对数之和，泽赫对数给出这些和。
- 当 $\gcd(n, q) = 1$ 时，$x^n - 1$ 在 $\mathbb{F}_q$ 上的每个不可约因子对应 $q$ 模 $n$ 的一个循环陪集，且该陪集的大小就是因子的次数。
- 从$\mathbb{F}_{q^m}$到$\mathbb{F}_q$的每一个线性映射都恰好对应一个$a$的$x \mapsto \operatorname{Tr}(ax)$。
- 变换$V_j = v(\alpha^j)$可逆，并把卷积变成乘积。对于 $\mathbb{F}_q$ 上的码字，有 $V_{qj} = V_j^q$。
- 在欧几里得算法中，对$a$和$b$用$\deg a \ge \deg b$，$\deg t_i + \deg r_{i-1} = \deg a$。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $Z(i)$ | $i$ 的泽赫对数 | @sec:ffc-primitive |
| $K_s$ | $s$ 所在的、由模 $n$ 的 $q$ 生成的循环陪集 | @sec:ffc-cyclotomic |
| $V_j$ | 字符串 $v$ 在有限域上的傅里叶变换 $V$ 的傅里叶变换 $j$ 的条目，$V_j = v(\alpha^j)$ | @sec:ffc-fourier |
