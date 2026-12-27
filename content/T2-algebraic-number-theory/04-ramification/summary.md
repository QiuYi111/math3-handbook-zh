---
title: 本章小结
---

- 对$K$的扩张$L$，$L$中位于$\mathfrak{p}$上方的各素理想的$e_if_i$之和为$[L : K]$（@thm:ramk-fundamental）。
- 如果$p$不整除$a$的指数，则$a$的最小多项式模$p$的因式给出$p$上方的素理想及其$e$和$f$（@thm:ramk-kummer-dedekind）。狄德金判别准则用同样的因式判断$p$是否整除指数（@thm:ramk-criterion）。
- 在一个域中，如果$2$分裂成三个范数为$2$的素理想，则没有整数具有奇指数（@prop:ramk-no-power-basis）。
- 素数$p$在$K$中分歧，当且仅当$p$整除$d_K$（@thm:ramk-discriminant）。
- 不同是$\mathcal{O}_L$关于迹的对偶的逆。$\operatorname{N}\mathfrak{D}_K = \lvert d_K \rvert$（@thm:ramk-different-norm）。$\mathfrak{P}$的指数至少为$e - 1$，并且当剩余特征不整除$e$时，它恰好等于$e - 1$（@thm:ramk-different-exponent）。在塔中，不同相乘（@cor:ramk-tower）。
- 在伽罗瓦扩张中，群对$\mathfrak{p}$上的素理想进行传递置换，且$efg = [L : K]$（@thm:ramk-transitive）。分解群的阶为$ef$，惯性群的阶为$e$（@prop:ramk-decomposition）。
- 无分歧的$\mathfrak{P}$有阶为$f$的弗罗贝尼乌斯元（@def:ramk-frobenius）。它在多项式的根上的循环长度，等于各因式模$p$的次数（@prop:ramk-cycles）。
- 在$\mathbb{Q}(\zeta_n)$中，当$p \nmid n$时，弗罗贝尼乌斯元是$\zeta_n \mapsto \zeta_n^p$，而$f$是$p$模$n$的阶（@thm:ramk-cyclotomic）。在域$\mathbb{Q}(\sqrt{q^*})$上，这正是二次互反律（@thm:ramk-reciprocity）。
- 如果$K$的伽罗瓦闭包在$\mathbb{Q}$上不是阿贝尔的，则没有同余能决定哪些素数在$K$中完全分解（@prop:ramk-no-congruence）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $e(\mathfrak{P}/\mathfrak{p})$, $f(\mathfrak{P}/\mathfrak{p})$ | $\mathfrak{P}$相对于$\mathfrak{p}$的分歧指数和剩余次数 | @sec:ramk-efg |
| $g$ | $\mathfrak{p}$上的素数个数 | @sec:ramk-efg |
| $\mathfrak{f}$ | 一个序的导子 | @sec:ramk-kummer-dedekind |
| $\mathcal{O}_L^{\vee}$ | $\mathcal{O}_L$的迹的对偶 | @sec:ramk-different |
| $\mathfrak{D}_{L/K}$, $\mathfrak{D}_K$ | $L$相对于$K$的不同，以及$K$相对于$\mathbb{Q}$的不同 | @sec:ramk-different |
| $D(\mathfrak{P})$, $I(\mathfrak{P})$ | $\mathfrak{P}$的分解群和惯性群 | @sec:ramk-galois |
| $L^D$, $L^I$ | 这些群的不变子域 | @sec:ramk-galois |
| $\operatorname{Frob}_{\mathfrak{P}}$ | $\mathfrak{P}$ 的 Frobenius 元素 | @sec:ramk-frobenius |
| $\sigma_a$ | 自同构 $\zeta_n \mapsto \zeta_n^a$ | @sec:ramk-frobenius |
| $q^*$ | 带符号 $(-1)^{(q-1)/2}$ 的素数 $q$ | @sec:ramk-frobenius |
