---
title: P2页的经验分布函数
---

## 射线，具有最佳常数 {#sec:vcu-p2-link link=P2}

P2 第1章研究直线上某个分布所抽取样本的经验分布函数$F_n$。用本章的语言说，$F_n(x) - F(x)$是经验测度在半直线$(-\infty, x]$上的误差。因此，@thm:desc-glivenko-cantelli就是VC维为$1$的类对应的均匀分布，而 P2 用$n$表示样本量$N$。

对于这个类，P2 给出了更多结论，但没有证明：最大误差超过$t$的概率至多为$2e^{-2Nt^2}$（@thm:desc-dkw）。把这一尾部对$t > 0$积分，得到
$$ \mathbb{E} \sup_{x} \lvert F_N(x) - F(x) \rvert \le \int_0^\infty 2 e^{-2Nt^2} \, dt = \sqrt{\frac{\pi}{2N}} . $$ {#eq:vcu-dkw-mean}
对于$N = 100$，这是$0.125$；把@thm:vcu-uniform与$\Pi(N) = N + 1$一起代入，得到$0.652$。因子$\sqrt{\log N}$是只用集合个数的方法所付出的代价。
