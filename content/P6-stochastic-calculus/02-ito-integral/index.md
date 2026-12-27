---
title: 伊藤积分
---

一条布朗路径在每个区间上都有无穷变差，因此$\int_0^t H_s \, dB_s$不是路径上的斯蒂尔杰斯积分。形式为$\sum H(s_k)(B(t_{k+1}) - B(t_k))$的和在概率意义下仍收敛，但极限取决于点$s_k$在$[t_k, t_{k+1}]$中的位置。对于$H = B$在某条路径上，左端、中点和右端的和分别收敛于三个不同的值（@fig:itoi-three-sums）。伊藤选择的是左端。采用这一选择，有界过程的积分是一个鞅，其二阶矩由一个等距关系给出。

::: figure fig:itoi-three-sums {fig=p6-itoi-three-sums width=0.95}
(a)@ex:itoi-three-sums在$[0, 1]$上的路径，其中$B_1 = -0.0520$。(b) 对区间数$n$画出的左和、中点和右和，取$1000$从$10$开始的因数$n$，并以@eq:itoi-three-limits的三个极限为水平线。
:::

本章分四步建立积分。第2.2节对$\mathbb{H}^2$中的鞅积分阶梯过程。第2.3节利用稠密性把积分扩展到整个$L^2(M)$，并用$H \cdot M$与每个$N \in \mathbb{H}^2$的协变来刻画它。第2.4节证明运算法则，第2.5节通过停时推广到局部有界被积函数和连续半鞅。第2.6节研究确定性被积函数，它们给出高斯过程；第2.7节定义取中点的斯特拉托诺维奇积分。

## 目标

学完本章后，你可以：

- 计算$\int B \, dB$的左和、中点和右和，并求出它们的极限；
- 对$\mathbb{H}^2$中的鞅积分初等过程，并证明等距关系；
- 构造 $H \cdot M$ 以表示 $H \in L^2(M)$，并以其协变关系来刻画它。
- 对随机积分使用线性性、结合律、协变法则和停时；
- 对连续半鞅积分一个局部有界过程，并用左和近似该积分；
- 识别出维纳积分是高斯过程，并用它写出Ornstein-Uhlenbeck过程；
- 在斯特拉托诺维奇积分与伊藤积分之间相互转换。

## 预备知识

来自第1章：有限变差过程及其斯蒂尔杰斯积分（@def:qvs-finite-variation、@prop:qvs-stieltjes-pathwise），适应过程（@def:qvs-progressive），局部鞅（@def:qvs-local-martingale）。同样来自第1章：括号与协变（@thm:qvs-bracket、@def:qvs-covariation、@prop:qvs-covariation-properties），以及Kunita-Watanabe不等式（@thm:qvs-kunita-watanabe）。另外还有空间$\mathbb{H}^2$（@def:qvs-h2、@thm:qvs-h2-complete、@prop:qvs-h2-bracket）和半鞅（@def:qvs-semimartingale）。来自P4：布朗运动及其鞅（@prop:brown-martingales）、二次变差（@thm:brown-quadratic-variation）和可选停时定理（@thm:ctm-optional-stopping）。来自N7：Riesz-Fréchet定理（@thm:hilb-riesz-frechet）。

滤流$(\mathcal{F}_t)$满足通常条件（@def:ctm-usual-conditions），且$B$是$(\mathcal{F}_t)$上的布朗运动。$\mathbb{H}^2$是满足$M_0 = 0$和$\sup_t \mathbb{E} M_t^2 < \infty$（@def:qvs-h2）的连续鞅$M$构成的空间，其范数为$\lVert M \rVert = (\mathbb{E} M_\infty^2)^{1/2} = (\mathbb{E} \langle M \rangle_\infty)^{1/2}$。$[0, t]$的一个分割是$0 = t_0 < t_1 < \dots < t_n = t$，网格为$\max_k (t_{k+1} - t_k)$。$\tau$和$\sigma$是停时，$X^\tau$是过程$X_{t \wedge \tau}$。
