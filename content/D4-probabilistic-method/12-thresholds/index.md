---
title: 阈值、spread 族与卡恩-卡拉伊猜想的证明
---

以概率$p$独立选择$[n]$的$\binom{n}{3}$个三元组中的每一个。对于哪些$p$，被选中的三元组含有一个完美匹配，即$n/3$个互不相交的三元组，覆盖$[n]$？图@fig:kkc-opening给出了程序对$n = 6$、$9$和$12$的答案。当$n$较大时，这个问题被称为沙米尔问题。直到2008年，A. Johansson、J. Kahn 和 V. Vu 才找到答案的量级[@johanssonkahnvu2008]，之前它一直是未解问题。

::: figure fig:kkc-opening {fig=d4-kkc-opening width=1}
定义在$n$个顶点上、两端点在$3$个顶点上的随机均匀超图具有完美匹配的概率，随每个三元组被选中的概率$p$变化。当$n = 6$时，曲线是精确公式$1 - (1 - p^2)^{10}$，它在$p = 0.259$处等于$1/2$。当$n = 9$和$n = 12$时，每条曲线是$20000$个样本（随机种子2026）中含有完美匹配的比例，它分别在$p = 0.145$附近和$p = 0.090$附近等于$1/2$。
:::

两个简单的界来自计数。共有$n!/\big(6^{n/3} (n/3)!\big)$个完美匹配，每个出现的概率为$p^{n/3}$。当$p$低于约$2e^2/n^2$时，完美匹配数的期望小于$1$，因此完美匹配不大可能出现。但每个顶点还必须位于某个被选中的三元组中。没有落入任何被选中三元组的顶点数的期望是$n (1 - p)^{\binom{n-1}{2}}$，在$p$约为$2 \ln n / n^2$之前它都很大。第二个界比第一个界大，差距的阶是$\ln n$，Johansson、Kahn 和 Vu 证明了它给出了正确的阶。

2007年，J. Kahn 和 G. Kalai 对所有递增性质提出了一个大胆的猜想 [@kahnkalai2007]。以最佳方式取计数的期望，所得到的界与真实阈值相比，永远至多差一个对数因子。他们把这个最佳界称为期望阈值。2022年，J. Park 和 H. T. Pham 用几页纸证明了这一猜想 [@parkpham2024]。

@sec:kkc-opening和@sec:kkc-expectation定义了临界概率$p_c(\mathcal{F})$和期望阈值$q(\mathcal{F})$，其中$q(\mathcal{F}) \le p_c(\mathcal{F})$。@sec:kkc-conjecture陈述了该猜想及其分数形式。@sec:kkc-park-pham证明了$p_c(\mathcal{F}) \le 16 \, q(\mathcal{F}) \big( \lfloor \log_2 \ell(\mathcal{F}) \rfloor + 1 \big)$，其中$\ell(\mathcal{F})$是极小元的最大大小。@sec:kkc-consequences推出了哈密顿圈、超图中完美匹配以及生成树的阈值，误差不超过常数因子。@sec:kkc-sunflowers讨论了太阳花，其最新界使用了同样的思想；@sec:kkc-open列出了尚未解决的问题。

## 目标

学完本章后，你可以：

- 计算$\mu_p(\mathcal{F})$和小上集的临界概率，并从它的覆盖中求出它的期望阈值；
- 证明$q(\mathcal{F}) \le q_f(\mathcal{F}) \le p_c(\mathcal{F})$，并用 spread 测度给出$q(\mathcal{F})$的上界；
- 用片段的计数引理证明 Park 与 Pham 的定理，并给出显式常数；
- 推导哈密顿圈、均匀超图中的完美匹配以及有界度生成树的阈值上界；
- 证明 Erdős 和 Rado 关于太阳花的界，并解释太阳花与 spread 族之间的联系；
- 用程序在小规模的族上检查证明的每一步。

## 预备知识

来自 F1：幂集（@def:power-set）。来自 P1：并集界（@thm:union-bound）和马尔可夫不等式（@thm:markov-inequality）。来自 D1：完美匹配（@def:perfect-matching）、哈密顿圈（@def:hamiltonian-cycle）、生成树（@def:spanning-tree）和优惠券收集问题（@prop:coupon-collector）。来自第1章：均匀超图（@def:fmm-hypergraph）。来自第4章：随机图$G(n, p)$（@def:gnp-model）、递增性质（@def:gnp-monotone、@prop:gnp-monotone-coupling）、阈值函数（@def:gnp-threshold）以及 Bollobás 和 Thomason 的定理（@thm:gnp-bollobas-thomason）。来自第8章：上集（@def:corr-up-set）和乘积测度$\mu_p$（@eq:corr-product）。
