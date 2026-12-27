---
title: 本章小结
---

- 期望是关于概率的积分，$\mathbb{E}[X] = \int_\Omega X \, d\mathbb{P}$，所以 N6 的定理对它有适用。可以在样本空间上计算均值，也可以关于分布计算：对分布求期望，$\mathbb{E}[g(X)] = \int g \, d\mu_X$（@thm:pexp-change-variables），可用标准方法得到。
- 马尔可夫不等式以期望值来界定尾部概率，结合函数 $\varphi$ 可得切比雪夫不等式和切尔诺夫界。詹森不等式和霍尔德不等式对每个概率都成立。李亚普诺夫不等式说明 $(\mathbb{E}|X|^p)^{1/p}$ 随 $p$（@prop:pexp-lyapunov）非减。
- 由托内利定理，尾部公式$\mathbb{E}[X] = \int_0^\infty \mathbb{P}(X > t) \, dt$对每个$X \ge 0$成立。
- 单调收敛定理、Fatou 引理和控制收敛定理交换极限与积分。单调收敛定理为非负项给出 Wald 恒等式，不需要对$N$（@prop:pexp-random-sum）加矩条件。
- 极限情况下逸出的质量是 $\lim_K \limsup_n \mathbb{E}[(X_n - K)^+]$ (@prop:pexp-escape)。对于尖峰 $n \, \mathbf{1}\{U < 1/n\}$，它是 $1$。
- 一族随机变量一致可积，是指$\sup_i \mathbb{E}[|X_i| \mathbf{1}\{|X_i| > K\}] \to 0$当$K \to \infty$时成立。等价地，它在$L^1$中有界，且一致绝对连续（@prop:pexp-ui-forms）。若对某个$p > 1$，一族随机变量在$L^p$中有界，或存在一个可积的支配变量，则这已经足够（@prop:pexp-bounded-lp-ui）。de la Vallée Poussin 准则给出了精确条件：存在函数$G$，满足$G(x)/x \to \infty$（@thm:pexp-vallee-poussin）。
- Vitali 定理：若$X_n \to X$（依概率收敛），则$X_n \to X$在$L^1$中收敛当且仅当$(X_n)$一致可积（@thm:pexp-vitali）。Scheffé 引理：对非负变量或密度，若几乎处处收敛且均值收敛，则$L^1$中收敛；对密度，还可得总变差收敛（@prop:pexp-scheffe）。
- 四种收敛模式构成一个图（@thm:pexp-modes）：几乎必然收敛和在$L^p$中收敛的收敛模式都推出依概率收敛，依概率收敛又推出依分布收敛。尖峰、打字机和翻转的例子表明，没有其他箭头成立。依概率收敛可推出存在子列使该子列几乎必然收敛（@prop:pexp-subsequence），它是通过距离$\mathbb{E}[\min(|X - Y|, 1)]$得到的（@prop:pexp-metric-probability）。
- 若密度 $Z \ge 0$ 满足 $\mathbb{E}[Z] = 1$，它就定义一个新概率 $\mathbb{Q}(A) = \mathbb{E}[Z \mathbf{1}_A]$，且$\mathbb{E}_\mathbb{Q}[Y] = \mathbb{E}[YZ]$（@prop:pexp-change-law）。指数倾斜 $Z = e^{\theta X}/M(\theta)$ 把 $X$ 的均值移到 $M'(\theta)/M(\theta)$；第 8 章用它处理罕见事件。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\mathbb{E}[X]$ | 期望，积分 $\int_\Omega X \, d\mathbb{P}$ | @sec:pexp-two-ways |
| $\mathbf{1}_A$ | 事件 $A$的指示函数 | @sec:pexp-two-ways |
| $L^p$ | 随机变量 $X$ 有 $\mathbb{E}\lvert X \rvert^p < \infty$ | @sec:pexp-modes |
| $x^+$ | 正部 $\max(x, 0)$ | @sec:pexp-two-ways |
| $\mathbb{Q}$ | 一个具有关于 $\mathbb{P}$ 的密度的概率 $Z$ | @sec:pexp-change-measure |
| $d\mathbb{Q}/d\mathbb{P}$ | $\mathbb{Q}$相对于$\mathbb{P}$的密度 | @sec:pexp-change-measure |
| $\mathbb{E}_\mathbb{Q}$ | 在$\mathbb{Q}$下的期望 | @sec:pexp-change-measure |
| $M(\theta)$ | 矩生成函数 $\mathbb{E}[e^{\theta X}]$ | @sec:pexp-change-measure |
