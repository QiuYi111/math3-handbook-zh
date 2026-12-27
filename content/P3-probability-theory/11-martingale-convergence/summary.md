---
title: 本章小结
---

- 波利亚坛中红球的比例是一个鞅，该比例在每次试验中收敛到服从贝塔分布的随机极限（@prop:mconv-polya）。
- 不收敛的路径会无限次穿过端点为有理数的区间。上穿不等式给出了下鞅穿越次数的期望的上界（@thm:mconv-upcrossing）。
- 在$L^1$中有界的下鞅几乎必然收敛到可积极限（@thm:mconv-doob），每个非负上鞅也是如此（@prop:mconv-supermartingale）。收敛不一定在$L^1$中成立（@prop:mconv-not-l1）。满足$m \le 1$和$p_1 < 1$的分支过程会灭绝，且$Z_n / m^n$收敛（@prop:mconv-branching）。
- 对鞅而言，一致可积、$L^1$中收敛以及可由可积变量闭合这三者等价（@thm:mconv-ui）。在$L^p$中有界且$p > 1$时，可得$L^p$中收敛（@prop:mconv-lp）。当停时鞅一致可积时，可选停止成立（@prop:mconv-ui-stopping）。
- $\mathbb{E}[X \mid \mathcal{F}_n] \to \mathbb{E}[X \mid \mathcal{F}_\infty]$ 几乎必然地且在 $L^1$（@thm:mconv-levy-upward）中成立。可积函数的二进制平均值收敛到该函数（@prop:mconv-dyadic），且 $\mathbb{P}(A \mid \mathcal{F}_n) \to 1_A$（@prop:mconv-levy-01）包含了柯尔莫哥洛夫的 0-1 定律。
- 一个反向鞅无需任何条件即收敛（@thm:mconv-backward），这给出了具有有限均值的独立同分布随机变量的强定律，也见于$L^1$（@prop:mconv-slln）。
- 独立非负因子的乘积，其期望为$1$，则该乘积是均匀可积的，或趋于$0$，这可通过平方根期望的乘积（@thm:mconv-kakutani）来说明。因此，两个具有等价因子的乘积律要么等价，要么奇异（@prop:mconv-kakutani-measures），且密度是有限划分上比值的极限（@prop:mconv-radon-nikodym）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $R_n$ | Pólya 罐模型中红球的数量 | @sec:mconv-polya |
| $B_n$ | Pólya 罐模型中蓝球的数量 | @sec:mconv-zero-one |
| $M_n$ | Pólya 罐模型中红球的比例 | @sec:mconv-polya |
| $\beta_{r,b}$ | 参数为$r$和$b$的贝塔密度 | @sec:mconv-polya |
| $\Theta$ | 随机偏差，其分布为 $\beta_{r,b}$ | @sec:mconv-polya |
| $U_n[a, b]$ | 到时间 $n$ 为止 $[a, b]$ 的上穿次数 | @sec:mconv-upcrossings |
| $\sigma_j$, $\tau_j$ | 第$j$笔交易开始和结束的时间 | @sec:mconv-upcrossings |
| $H_k$, $(H \cdot X)_n$ | 时间$k$的持仓及交易收益 | @sec:mconv-upcrossings |
| $X_\infty$ | 鞅的几乎必然极限 | @sec:mconv-doob |
| $\mathcal{F}_\infty$ | σ-代数 $\sigma\big(\bigcup_n \mathcal{F}_n\big)$ | @sec:mconv-levy-upward |
| $\mathcal{G}_n$ | 递减的 σ-代数序列 | @sec:mconv-backward |
| $\mathcal{G}_\infty$ | σ-代数 $\mathcal{G}_n$ 的交 | @sec:mconv-backward |
| $\mathcal{D}_n$ | 长度为 $2^{-n}$ 的二进制区间的 σ-代数 | @sec:mconv-levy-upward |
| $Z_n$, $m$ | 分支过程的规模与子代的平均数量 | @sec:mconv-doob |
| $W_n$ | 规范分支过程 $Z_n / m^n$ | @sec:mconv-doob |
| $L_n$ | 前 $n$ 个坐标的似然比 | @sec:mconv-likelihood |
| $\xi_k$ | 均值为 $1$ 的独立因子 $\ge 0$，其中 $g_k(X_k)$ | @sec:mconv-likelihood |
| $\rho_k$ | 均值 $\mathbb{E}\sqrt{\xi_k}$，或 $\int \sqrt{g_k} \, d\mu_k$ | @sec:mconv-likelihood |
