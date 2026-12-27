---
title: 本章小结
---

- 伪随机生成器是一个有限状态机，它的输出模仿独立的均匀随机数（@def:pseudorandom-generator）。它的周期不超过其状态数（@prop:sim-period）。Go使用PCG和ChaCha8算法，固定种子可使一次运行的结果可重现。
- 反变换：若$U$在$(0, 1)$上均匀分布，则$F^{-1}(U)$的分布函数为$F$。若$F$连续，且$X$服从分布$F$，则$F(X)$服从均匀分布（@thm:inverse-transform）。
- 有限分布可以通过在部分和表中搜索来采样。别名表有$n$列，每列至多含两个值，可在常数时间内对它采样（@def:alias-table，@prop:alias-correct，@alg:alias-method）。
- 拒绝采样：若$f \le M g$，则抽取$Y \sim g$，并以概率$f(Y)/(M g(Y))$接受它。输出的密度为$f$，试验次数服从几何分布，均值为$M$（@thm:rejection-correct）。该方法只需要知道$f$到相差一个常数倍。
- Box-Muller变换用两个均匀随机数生成两个相互独立的标准正态随机数（@thm:box-muller）。极坐标法通过从正方形中按拒绝法取点落入圆内，避免了正弦和余弦运算。
- 蒙特卡洛估计量是无偏的，由强大数定律收敛，标准误差为$\sigma/\sqrt n$，由$s/\sqrt n$估计（@def:monte-carlo-estimator，@thm:monte-carlo-error）。对单调函数$h$，对偶配对能减小方差（@prop:sim-antithetic）；而已知均值的控制变量可消去其中比例为$\rho_{hc}^2$的部分（@eq:sim-control）。
- Metropolis算法提出一个对称的步长，并以概率$\min(1, \pi(j)/\pi(i))$接受它。目标分布$\pi$满足细致平衡并且是平稳的（@thm:metropolis-stationary），所以遍历定理保证长期平均收敛。各状态相互依赖，批均值给出可信的误差范围。
- 卡方统计量的均值为$k - 1$（@prop:sim-chi-squared-mean），并趋于分布$\chi^2(k - 1)$。柯尔莫哥洛夫-斯米尔诺夫距离$D_n$对每个连续分布函数$F$都有相同的分布（@prop:sim-ks-free）；当$D_n > 1.36/\sqrt n$时，检验在水平$0.05$下拒绝原假设。RANDU把它的三元组放在15个平面上（@eq:sim-randu-planes）。通过检验只是证据，不是证明。
